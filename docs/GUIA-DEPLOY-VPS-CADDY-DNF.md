# Guia de deploy em VPS com Docker Compose e Caddy

Este guia organiza o fluxo usado para publicar o Chess Lion e adapta os passos ao Navalha. A sequência é para uma VPS Linux da família Fedora/RHEL com `dnf`, Docker Compose, `systemd` e Caddy. Confirme a distribuição antes de usar comandos de pacote:

```bash
cat /etc/os-release
docker --version
docker compose version
```

## 1. Acesso SSH ao GitHub

Na VPS, confirme que a chave pública configurada para o usuário de deploy está autorizada no GitHub:

```bash
chmod 600 ~/.ssh/config
ssh -T git@github.com
```

A resposta de sucesso confirma a autenticação; o GitHub não oferece shell interativo. Se a VPS ainda não tiver uma chave autorizada, crie uma chave de deploy e cadastre a chave pública no repositório. Use uma chave somente para leitura quando o servidor precisar apenas clonar e atualizar o código.

## 2. Clonar o app e configurar o ambiente

Para o Navalha:

```bash
git clone --branch master git@github.com:rogesson/navalha.git /opt/navalha
cd /opt/navalha
cp .env.example .env
vim .env
chmod 600 .env
```

Antes do clone, envie ao GitHub os commits que devem entrar em produção; `git clone` traz somente o que já está no repositório remoto. Se `vim` não estiver instalado na VPS, em distribuições com DNF instale com `sudo dnf install -y vim`.

Defina senhas MySQL fortes e diferentes e configure `COOKIE_SECURE=true` na VPS. Não coloque senhas em comandos, no Makefile ou no histórico do shell. O `.env` fica fora do Git.

Se o projeto oferece envio de e-mail, configure também as variáveis SMTP suportadas pelo código. A seção **E-mail transacional opcional** no final deste guia explica o padrão. Variáveis no `.env` sozinhas não implementam envio.

O domínio do Navalha é `navalha.rsqstudio.cloud`. Antes de pedir certificado ao Caddy, crie no DNS um registro A para `navalha` apontando ao IPv4 público da VPS. Configure AAAA somente se a VPS tiver IPv6 público funcional. Confirme em um resolvedor público, não apenas no arquivo hosts local:

```bash
dig +short A navalha.rsqstudio.cloud @1.1.1.1
```

O resultado esperado é o IPv4 público da VPS. NXDOMAIN ou resposta vazia impede a emissão do certificado.

## 3. Subir a aplicação e o banco

Para um primeiro deploy sem dados anteriores:

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 app db
```

Para migrar a instalação anterior do Navalha em SQLite, siga primeiro o procedimento de transferência e importação em [`DEPLOY-VPS.md`](DEPLOY-VPS.md). Ele inicia o MySQL, importa para um banco vazio e preserva o volume SQLite de origem. Depois inicie o serviço `app`.

O MySQL usa volume próprio e não deve ter a porta 3306 publicada. Cada app precisa de uma porta de host livre e exclusiva. Veja as portas existentes com `ss -ltnp`; se 8080 já estiver ocupada, defina `APP_PORT=8081` no `.env`. No Navalha o container continua ouvindo na porta interna 8000, então Compose publica `127.0.0.1:8081:8000`. O Caddy deve apontar para essa porta de host. Verifique os endpoints antes de configurar o proxy:

```bash
curl -i http://127.0.0.1:8081/
curl -i http://127.0.0.1:8081/healthz
```

O healthcheck deve responder com status saudável e `/healthz` com `{"status":"ok"}`.

## 4. Verificar DNS, portas e firewall

O DNS público precisa apontar para a VPS. Na própria VPS:

```bash
getent ahostsv4 navalha.rsqstudio.cloud
ss -ltnp | grep -E ':(80|443|8080|8081)\b'
```

As portas de apps (8080/8081 no exemplo) devem ficar acessíveis apenas localmente; o proxy recebe conexões nas portas 80 e 443. Se a VPS usa `firewalld`, confira o estado e libere HTTP/HTTPS:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

Libere também 80/443 no firewall do provedor, se houver. Não abra 3306 na internet.

## 5. Instalar Caddy em sistemas com DNF

Use a instrução oficial adequada à distribuição. Em Rocky Linux, AlmaLinux, CentOS Stream ou RHEL:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf copr enable -y @caddy/caddy
sudo dnf install -y caddy
```

No Fedora, instale `dnf5-plugins` antes de habilitar o mesmo COPR:

```bash
sudo dnf install -y dnf5-plugins
sudo dnf copr enable -y @caddy/caddy
sudo dnf install -y caddy
```

A referência atual está na [documentação oficial de instalação do Caddy](https://caddyserver.com/docs/install). O pacote instala o serviço systemd, mas ele pode não estar habilitado ainda. Se Caddy já estiver instalado e ativo para outros sites, não o reinstale; acrescente apenas o novo bloco de domínio.

## 6. Configurar o domínio no Caddy

Edite `/etc/caddy/Caddyfile` e acrescente um bloco para o Navalha. Preserve os blocos dos outros sites que já usam o Caddy na VPS:

```caddy
navalha.rsqstudio.cloud {
    reverse_proxy 127.0.0.1:8081
}
```

Se Caddy ainda não estiver instalado, siga a seção anterior. Valide o arquivo e inicie/recarregue o serviço:

```bash
sudo caddy fmt --overwrite /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl enable --now caddy
sudo systemctl reload caddy
sudo systemctl status caddy --no-pager
```

Com DNS correto e 80/443 alcançáveis, o Caddy provisiona e renova o certificado HTTPS automaticamente.

Um aviso de formatação do Caddyfile não significa que a validação falhou. `caddy fmt` pode formatar o arquivo; preserve todos os blocos de domínio antes de recarregar.

## 7. Verificar o site público

```bash
curl -I https://navalha.rsqstudio.cloud/
curl -i https://navalha.rsqstudio.cloud/healthz
dig +short A navalha.rsqstudio.cloud @1.1.1.1
```

Abra o painel em `https://navalha.rsqstudio.cloud/`, crie/acesse a conta e copie o link individual de booking. Confira também um agendamento de ponta a ponta e a chegada dele ao admin.

Para investigar falhas:

```bash
docker compose ps
docker compose logs --tail=100 app db
sudo journalctl -u caddy -n 100 --no-pager
```

Se o TLS falhar, confira primeiro o A/AAAA em DNS público e os logs do Caddy. Um `NXDOMAIN` indica que o nome ainda não existe no DNS público; aguarde a propagação e deixe Caddy tentar novamente antes de investigar o proxy.

## 8. Atualização e dados

Antes de atualizar, gere e copie o backup MySQL para fora da VPS. Depois:

```bash
./scripts/backup.sh
git pull --ff-only origin master
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 app db
```

Não use `docker compose down -v`: isso apaga volumes persistentes. Para detalhes de importação SQLite, backup e restauração MySQL, consulte [`DEPLOY-VPS.md`](DEPLOY-VPS.md).

O histórico do Chess Lion também contém verificações SMTP. O Navalha ainda não implementa envio de e-mail ou recuperação por e-mail, então esses comandos não fazem parte do fluxo deste app.

## E-mail transacional opcional

Use SMTP apenas quando o backend do projeto já implementa envio de e-mail. Os nomes variam entre aplicações; alinhe o `.env` ao código. Um conjunto comum é:

```dotenv
SMTP_HOST=smtp.provedor.example
SMTP_PORT=587
SMTP_USER=usuario-smtp
SMTP_PASS=segredo-configurado-na-vps
SMTP_SECURE=tls
RESET_FROM=no-reply@seudominio.example
```

O `.env.example` do boilerplate contém essas chaves comentadas, sem credenciais. Em produção, edite o `.env` na VPS, restrinja-o com `chmod 600` e recrie somente o serviço que recebe as variáveis:

```bash
docker compose up -d --force-recreate app
```

Confira apenas se as variáveis chegaram ao container, sem imprimir valores:

```bash
docker compose exec app python -c 'import os; keys=("SMTP_HOST","SMTP_PORT","SMTP_USER","SMTP_PASS","SMTP_SECURE","RESET_FROM"); [print("{}={}".format(k, "configurado" if os.getenv(k) else "ausente")) for k in keys]'
```

Para projetos PHP, adapte o serviço e use `getenv()` para fazer a mesma checagem sem revelar os valores. Teste o envio pela função real da aplicação para uma caixa de e-mail que você controla e confira os logs e a caixa de entrada. Uma resposta de aceitação do servidor SMTP não garante que a mensagem chegou. O destinatário precisa ser um endereço de e-mail válido; um domínio isolado não é um endereço de destino.
