# Publicar em VPS atrás de proxy HTTPS

Guia genérico baseado no fluxo usado no `chess-lion` (container acessível localmente e Caddy como proxy). Comandos de instalação variam por distribuição; confirme a documentação oficial do sistema, Docker e proxy que você escolher. Para o passo a passo específico com DNF e o domínio do Navalha, veja [`GUIA-DEPLOY-VPS-CADDY-DNF.md`](GUIA-DEPLOY-VPS-CADDY-DNF.md).

## Pré-requisitos

- VPS com Docker Engine e plugin Compose instalados e atualizados.
- Repositório acessível pela VPS, preferencialmente chave de deploy somente leitura.
- DNS do domínio apontando para o IP da VPS; tráfego 80/443 liberado para o proxy.
- Arquivo de configuração/segredos criado na VPS fora do Git.

## Deploy inicial

```bash
git clone URL_DO_REPOSITORIO /opt/minha-aplicacao
cd /opt/minha-aplicacao
cp .env.example .env
# Edite .env com valores do ambiente. Restrinja permissões: chmod 600 .env
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail=100
```

O serviço web deve escutar em uma porta local, por exemplo `127.0.0.1:8080:80`. Em uma VPS com vários sites, confirme que a porta de host está livre com `ss -ltnp`; escolha outra (por exemplo 8081) se necessário e ajuste o destino do proxy. Preserve os blocos de outros domínios no Caddyfile. Não publique diretamente a porta do banco. Se o provedor oferece proxy ou ingress, use o mecanismo correspondente em vez desta configuração.

## Atualização

```bash
cd /opt/minha-aplicacao
git pull --ff-only
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail=100
```

Faça backup de dados antes de mudanças de schema. Tenha procedimento de rollback que considere tanto a imagem anterior quanto migrações já aplicadas. `docker compose down -v` remove volumes e pode apagar dados; não use em atualização normal.

## Operação

- Verifique saúde, logs, espaço em disco, certificados, backups e atualizações de imagem.
- Restrinja SSH e portas públicas pelo firewall da VPS/provedor.
- Faça backup fora da mesma VPS e teste restauração periodicamente.
- A política de deploy e downtime depende da aplicação, do banco e do proxy; os comandos acima não configuram CI/CD nem garantem zero downtime.

## Exemplo concreto: Navalha

O projeto Navalha usa o domínio `navalha.rsqstudio.cloud`. Crie um registro DNS `A` para `navalha` apontando ao IPv4 público da VPS e libere 80/443 para o proxy HTTPS. O proxy encaminha para `127.0.0.1:8081` (8080 já era usada pelo Chess Lion nesta VPS); a aplicação usa MySQL 8.4 em rede interna Docker, com volume `navalha_mysql_data`, sem publicar a porta 3306. No `.env` privado do Navalha, defina `COOKIE_SECURE=true` e senhas MySQL fortes e distintas. O Compose, a migração do SQLite, o backup e os detalhes do Caddy estão no repositório do app, em `docs/DEPLOY-VPS.md`.
