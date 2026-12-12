# Guia de preparação para produção

Este guia transforma uma aplicação local em artefatos reproduzíveis para Docker Compose. A aplicação de referência `chess-lion` motivou os conceitos de interface/API separadas, configuração externa, persistência Docker e publicação atrás de Caddy; este modelo é genérico e não assume PHP, SQLite, Caddy, AlmaLinux ou um provedor específico.

## 1. Descubra o que existe

Antes de criar containers, registre:

- Como instalar dependências e iniciar/buildar localmente.
- Se há framework, bundler ou apenas arquivos HTML/CSS/JS.
- Diretório publicado (`.`, `public/`, `dist/`, `build/`).
- Rotas: páginas servidas pelo servidor ou rotas de SPA.
- API/backend, versão de runtime, extensões e serviços externos.
- Onde dados são lidos e gravados, banco atual, schema e estratégia de migração.
- Variáveis necessárias, sem copiar valores secretos.

## 2. Escolha o desenho de execução

| Aplicação | Container de aplicação | Banco |
| --- | --- | --- |
| HTML/CSS/JS sem build | Nginx servindo arquivos | Nenhum |
| Frontend com build | estágio Node de build e Nginx/runtime para servir saída | Nenhum, salvo backend que persiste dados |
| Frontend + API | Serviço de frontend e serviço da API, ou uma imagem combinada se o app já foi desenhado assim | Só se a API persiste dados |
| Backend monolítico | Runtime e servidor adequados à linguagem | Manter banco atual ou selecionar um com suporte real da aplicação |

Não conecte navegador diretamente a credenciais de banco. O browser não é um backend seguro. Uma aplicação só HTML/CSS não ganha persistência ao adicionar PostgreSQL ou MySQL ao Compose: implemente/identifique uma API e um driver primeiro.

## 3. Arquivos de container

- **Dockerfile**: reproduz build e execução; fixe versão principal suportada, use multi-stage quando necessário e copie apenas artefatos necessários.
- **`.dockerignore`**: exclua `.git`, `.env*` (libere somente exemplos seguros), dependências locais, caches, dados e backups.
- **Compose**: descreva app, banco se necessário, rede interna, volumes, healthchecks e configuração. Banco sem porta host por padrão.
- **Servidor HTTP**: configure MIME, cache de assets versionados e fallback de SPA apenas para SPA. Não esconda erros de rota de site multipágina.
- **Configuração**: ambiente injeta URL, modo, conexões e integrações. Nunca bake segredos na imagem.

## 4. Persistência e banco

Prefira banco gerenciado para produção quando disponível. Se o banco for containerizado, use volume persistente, credenciais fortes por secret/env, rede privada e política de backup testada. Uma dependência `depends_on` sem healthcheck não garante que o banco está pronto. A aplicação deve fazer retry ou aguardar readiness.

- **PostgreSQL/MySQL**: use versão compatível com aplicação, volume e healthcheck. Usuário da aplicação deve ter privilégios mínimos. `templates/compose/` contém serviços demonstrativos sem publicar porta externa.
- **SQLite**: persistir o diretório do arquivo em volume; conferir permissões de escrita, concorrência e cópia consistente. SQLite é apropriado a certos cenários pequenos; não converter automaticamente schema ou código.
- **Migrações**: devem ser explícitas, versionadas, repetíveis conforme ferramenta e executadas em release. Backup antes de migração destrutiva.

## 5. Ambiente local e produção

Em desenvolvimento, um bind mount pode facilitar edição. Em produção, a imagem deve conter uma versão identificável do código, sem mount do repositório sobre o diretório da aplicação. Configure `restart`, limites de exposição de portas e política de atualização conforme o ambiente. Em VPS com proxy reverso, publique app como `127.0.0.1:PORTA:PORTA_INTERNA`; em plataformas com rede própria, use o mecanismo de rede delas.

O arquivo `.env` é configuração local e não deve entrar no Git. Em produção use secrets do orquestrador/servidor. `env_file` injeta valores no container, mas não é um cofre de segredos.

## 6. Verificação antes de publicar

- Compose renderiza e imagem constrói.
- Container inicia como esperado; healthcheck torna-se saudável.
- Páginas, assets, refresh de rota SPA e respostas 404 funcionam.
- Rotas de API e conexão ao banco funcionam; migrações e dados existentes foram tratados.
- Reiniciar/recriar containers mantém dados.
- Logs não revelam tokens, senhas ou dados pessoais.
- Não há porta de banco exposta, secret na imagem ou modo debug ativo.
- Backup e restauração foram exercitados para dados importantes.

## 7. Referência e limites

O projeto local `chess-lion` já separava `api/` do HTML, carregava variáveis via ambiente e montava SQLite em volume. Esse padrão é uma referência útil para persistência, mas sua imagem PHP antiga não deve servir como base de versão. O guia de deploy no projeto também descreve Caddy e uma VPS AlmaLinux; consulte [`DEPLOY-VPS.md`](DEPLOY-VPS.md) para uma receita genérica que deve ser ajustada ao provedor e sistema atuais.
