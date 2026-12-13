# Boilerplate para preparar aplicações web para produção

Modelo reutilizável para adaptar aplicações locais feitas em HTML, CSS e JavaScript, com API opcional e banco de dados selecionável. Foi inspirado no fluxo do projeto `chess-lion`: arquivos da interface, API separada, configuração por ambiente, persistência em volume e deploy atrás de proxy HTTPS. O boilerplate não copia código nem credenciais desse projeto.

## Comece por aqui

1. Abra o repositório da aplicação que quer preparar.
2. Use a skill [`preparar-app-producao`](.agents/skills/preparar-app-producao/SKILL.md) no Codex. Ela inspeciona o projeto antes de propor mudanças e escolhe a implantação adequada.
3. Leia [`docs/GUIA-PREPARACAO-PRODUCAO.md`](docs/GUIA-PREPARACAO-PRODUCAO.md) para as decisões de arquitetura e [`docs/DEPLOY-VPS.md`](docs/DEPLOY-VPS.md) para publicar em uma VPS.
4. Para um site estático simples, copie `templates/static/` para a raiz do projeto e ajuste `SITE_ROOT` no Dockerfile se necessário.
5. Para o fluxo de VPS usado no Navalha, consulte [`docs/GUIA-DEPLOY-VPS-CADDY-DNF.md`](docs/GUIA-DEPLOY-VPS-CADDY-DNF.md).

## O que vem neste repositório

- `templates/static/`: imagem Nginx pequena, configuração para SPA ou site multipágina e Compose local/proxy.
- `templates/compose/`: serviços de banco opcionais para PostgreSQL e MySQL, com volumes persistentes e healthcheck. Eles não presumem que a aplicação já tenha driver ou suporte ao banco.
- `.agents/skills/preparar-app-producao/`: procedimento para o Codex adaptar um projeto existente sem apagar funcionalidades ou inventar uma migração de banco.
- `docs/`: checklist técnico, decisões para escolher runtime/banco e procedimento de publicação.

## Site estático

```bash
cp templates/static/Dockerfile templates/static/nginx.conf templates/static/compose.yml .
cp templates/static/.dockerignore .dockerignore
docker compose up --build
```

Acesse `http://localhost:8080`. O template assume que `index.html` e os assets estão na raiz. Se estão em `public/` ou `dist/`, configure `SITE_ROOT` no Dockerfile.

Um HTML/CSS estático não precisa de banco. Se o produto precisa guardar usuários, partidas, pedidos ou outros dados, é necessário também ter uma API/backend que implemente esse acesso; incluir um container de banco sozinho não conecta a interface a ele.

## Banco de dados

Escolha um único exemplo de `templates/compose/` e combine com o serviço da aplicação. Compose é configuração de infraestrutura; a aplicação também precisa de driver, variáveis de conexão e migrações compatíveis. SQLite é um arquivo persistente, não um serviço de banco separado. Nunca use armazenamento efêmero do container para dados.

## Segredos

Copie `.env.example` para `.env` apenas para desenvolvimento local. O arquivo `.env` não deve ser versionado. Em produção, use o mecanismo de segredos/variáveis do servidor e restrinja permissões. Os exemplos não contêm senhas reais.

## Exemplo implantado: Navalha

O Navalha usa `navalha.rsqstudio.cloud`, com proxy HTTPS para a aplicação em `127.0.0.1:8081` (a 8080 já é usada pelo Chess Lion nesta VPS) e MySQL 8.4 em volume Docker próprio, sem porta pública. Consulte [`docs/DEPLOY-VPS.md`](docs/DEPLOY-VPS.md#exemplo-concreto-navalha) para essa configuração específica; ela não altera o uso genérico dos templates.

## Validação

O fluxo está descrito na skill e no checklist. Execute `docker compose config` e construa a imagem no projeto de destino depois de adaptar os templates; nenhum build pode ser validado até que haja uma aplicação nesse repositório.
