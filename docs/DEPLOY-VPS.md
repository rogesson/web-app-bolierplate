# Publicar em VPS atrás de proxy HTTPS

Guia genérico baseado no fluxo usado no `chess-lion` (container acessível localmente e Caddy como proxy). Comandos de instalação variam por distribuição; confirme a documentação oficial do sistema, Docker e proxy que você escolher.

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

O serviço web deve escutar em uma porta local, por exemplo `127.0.0.1:8080:80`. Configure o proxy HTTPS para encaminhar o domínio a essa porta. Não publique diretamente a porta do banco. Se o provedor oferece proxy ou ingress, use o mecanismo correspondente em vez desta configuração.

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
