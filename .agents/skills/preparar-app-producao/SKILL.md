---
name: preparar-app-producao
description: Inspeciona e prepara uma aplicação web local existente para build e execução com Docker Compose em produção, incluindo seleção de runtime e banco quando a aplicação realmente precisar deles.
---

# Preparar aplicação para produção

Use esta skill quando o usuário pedir para containerizar, preparar deploy ou publicar uma aplicação local HTML/CSS/JavaScript, com backend e banco opcionais.

## Regras

- Inspecione o repositório e seus `AGENTS.md`, README, manifests, fontes, endpoints e configuração antes de editar. Identifique framework, comando de build, diretório de saída, runtime e dependências existentes.
- Preserve páginas, rotas, assets, comportamento e integrações. Não reescreva a aplicação nem migre linguagem ou banco sem pedido explícito.
- Não trate HTML/CSS estático como backend. Banco é opcional e só deve ser adicionado se a aplicação precisar de persistência e houver código backend capaz de acessá-lo.
- Não escolha banco pelo usuário se houver mais de uma opção razoável. Consulte a documentação e o código existentes; se a escolha alterar schema, driver ou modelo de dados e não estiver decidida, faça primeiro o trabalho independente e pergunte antes dessa decisão.
- Use versões de imagem suportadas e adequadas ao runtime encontrado. Nunca reproduza versões obsoletas apenas por aparecerem no projeto de referência.
- Use multi-stage build quando há compilação frontend. Sirva assets compilados por servidor HTTP apropriado (Nginx para estático, runtime esperado para backend); não rode servidor de desenvolvimento em produção.
- Configure healthcheck quando houver endpoint/comando estável, reinício apropriado, usuário sem privilégios quando suportado e porta publicada somente em localhost atrás de proxy reverso. Não exponha banco publicamente por padrão.
- Persistência: volume nomeado ou serviço gerenciado. Documente backup e restauração. Nunca dependa de arquivos graváveis no filesystem efêmero do container.
- Configuração via ambiente. Manter `.env.example` apenas com nomes e valores demonstrativos; adicionar `.env` e arquivos de dados ao `.gitignore`. Nunca ler, imprimir, copiar ou incluir segredo de `.env` nos artefatos ou respostas.
- Não remova ou substitua configuração já existente sem entender seu uso. Adapte Compose e Dockerfile às convenções do repositório.

## Fluxo

1. Inspecione estrutura, documentação, estado Git e arquivos de configuração sem mostrar conteúdo de segredos. Mapeie como a aplicação roda hoje e onde ficam os dados.
2. Classifique: site estático; frontend que precisa de build; backend/API; backend com banco. Registre pressupostos e lacunas.
3. Defina uma proposta compatível com a aplicação: Dockerfile, `.dockerignore`, Compose, configuração de servidor e env de exemplo. Para SPA configure fallback apenas se o projeto realmente usa rotas client-side; para site multipágina preserve 404 real.
4. Se banco não estiver definido, escolha nenhuma dependência até confirmação. Se já estiver definido, mantenha o banco/driver/schema existentes; documente volume, healthcheck, dependência por saúde, credenciais via ambiente e migrações. Não invente schema.
5. Edite e documente comandos locais, configuração de produção, deploy/rollback, logs, backup e restauração. Separe configuração de desenvolvimento da produção se diferirem.
6. Revise diff e procure vazamento de secrets, mounts de código fonte em produção, porta de DB exposta, uso de `latest`, dados sem volume, portas demais e configuração que contraria o stack detectado.
7. Se autorizado, valide com `docker compose config` e build. Não alegue sucesso sem executar. Não altere sistemas remotos nem faça deploy/push sem autorização explícita.

## Saída esperada

Informe o stack detectado, decisões tomadas, arquivos criados/alterados, comandos para executar localmente e passos restantes que dependem do usuário (por exemplo domínio, VPS ou seleção de banco). Aponte incompatibilidades reais, não recomendações genéricas.
