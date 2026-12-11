# Roadmap — API de Finanças

Checklist de tarefas do projeto (o "o quê"). O checklist de habilidades e o
acompanhamento de progresso (o "o que eu sei de verdade") ficam no
[LEARNING_LOG.md](LEARNING_LOG.md).

Como ler: cada degrau tem **Objetivo**, **Tarefas** e **Pronto quando** (critério
verificável para marcar o degrau como concluído). A ordem é uma proposta e pode
ser ajustada. Regra de ouro daqui pra frente: **todo degrau novo nasce com testes**
(a partir do Degrau 5) e passa pelo fluxo branch, commit, PR, merge.

Entidade atual: `Expense` — `description` (texto até 200), `amount` (Decimal positivo), `date` (data ISO), `createdAt`.

---

## Parte 1 — Base da API (concluída)

### Degrau 0 — Hello World
- [x] Inicializar o projeto (`npm init`)
- [x] Instalar Express e TypeScript
- [x] Configurar `tsconfig.json`
- [x] Criar `index.ts` com um servidor Express
- [x] Rota `GET /` que responde `{ message: "ok" }`
- [x] Rodar o servidor e testar no navegador ou Postman/curl

### Degrau 1 — CRUD em memória (sem banco)
- [x] Array em memória (`let expenses = []`)
- [x] `POST /expenses`
- [x] `GET /expenses`
- [x] `GET /expenses/:id`
- [x] `PUT /expenses/:id`
- [x] `DELETE /expenses/:id`
- [x] Testar as 5 rotas manualmente

### Degrau 2 — Banco de dados de verdade (Prisma + Postgres)
- [x] Instalar Prisma
- [x] Schema com tabela `Expense { id, description, amount, date, createdAt }`
- [x] Primeira migration
- [x] Trocar o array pelas chamadas do Prisma, rota por rota
- [x] Confirmar que os dados persistem após reiniciar o servidor

### Degrau 3 — Validação com Joi
- [x] Instalar Joi
- [x] Schema de validação (`description` obrigatório, `amount` obrigatório e positivo, `date` obrigatória e válida)
- [x] Aplicar no `POST` e no `PUT`
- [x] Testar dados inválidos e confirmar erro 400

### Degrau 4 — Tratamento de erros
- [x] Classe de erro customizada (`AppError`)
- [x] Middleware central de erro
- [x] Trocar retornos de erro manuais pelas novas classes/middleware
- [x] Testar cenários de erro (não encontrado, validação, etc.)

---

## Parte 2 — Qualidade e infraestrutura

### Degrau 5 — Testes automatizados da base
**Objetivo:** passar a base a limpo com testes que rodam sozinhos, para poder mudar o código sem medo.
- [ ] Escolher e instalar a ferramenta de testes (Vitest ou Jest) e o Supertest
- [ ] Separar o app do `listen` (exportar o `app` em um arquivo e subir o servidor em outro), para o Supertest conseguir chamar a API sem abrir porta
- [ ] Banco de teste separado (`DATABASE_URL` de teste) e limpeza dos dados entre testes
- [ ] Testes de integração: os 5 endpoints de `/expenses` (caminho feliz)
- [ ] Testes de integração: erros (`404`, `400` de validação, JSON malformado)
- [ ] Teste unitário de uma peça isolada (ex.: o schema do Joi ou o `errorHandler`)
- [ ] Script `npm test` e relatório de cobertura
- **Pronto quando:** `npm test` roda tudo verde do zero, sem depender do banco de desenvolvimento, e eu sei explicar a diferença entre teste unitário e de integração.

### Degrau 6 — Variáveis de ambiente validadas
**Objetivo:** a API se recusa a subir se a configuração estiver errada, em vez de falhar no meio de uma requisição.
- [ ] Módulo de configuração (`src/config/env.ts`) que lê `process.env` em um lugar só
- [ ] Validação na inicialização (Joi ou Zod): `DATABASE_URL`, `PORT`, `NODE_ENV`
- [ ] `.env.example` atualizado (sem segredos) e `.env` fora do git
- [ ] Trocar o `3000` e os `process.env` espalhados pelo módulo de configuração
- [ ] Ambientes separados (`development`, `test`, `production`) com configurações próprias
- **Pronto quando:** apagar uma variável obrigatória derruba a API na subida com uma mensagem clara.

### Degrau 7 — Lint, formatação e padrões
**Objetivo:** código consistente e erros pegos antes do commit.
- [ ] ESLint + Prettier configurados
- [ ] Scripts `lint`, `format` e `typecheck` (`tsc --noEmit`)
- [ ] Corrigir os avisos existentes
- **Pronto quando:** `npm run lint` e `npm run typecheck` passam limpos.

### Degrau 8 — Docker
**Objetivo:** qualquer pessoa (ou servidor) roda o projeto com um comando.
- [ ] `Dockerfile` da API (build multi-estágio, sem devDependencies na imagem final)
- [ ] `docker-compose.yml` com API + Postgres
- [ ] Migrations aplicadas na subida do container
- [ ] `.dockerignore`
- **Pronto quando:** `docker compose up` sobe API e banco do zero e os endpoints respondem.

### Degrau 9 — CI com GitHub Actions
**Objetivo:** todo PR é verificado automaticamente.
- [ ] Workflow que roda `lint`, `typecheck`, `build` e `test` em cada PR
- [ ] Banco Postgres de serviço dentro do workflow para os testes de integração
- [ ] Proteção da branch `main` exigindo CI verde antes do merge
- **Pronto quando:** um PR com teste quebrado fica bloqueado de ser mergeado.

### Degrau 10 — Primeiro deploy (AWS)
**Objetivo:** a API rodando em uma URL pública, com deploy repetível.
- [ ] Escolher o serviço AWS para a primeira entrega (ex.: App Runner, ECS ou Elastic Beanstalk) e registrar o motivo
- [ ] Banco Postgres gerenciado (RDS) e segredos fora do código
- [ ] Migrations rodando no deploy
- [ ] Deploy automatizado a partir da `main` (CD no GitHub Actions)
- [ ] Endpoint `/health` para verificação
- **Pronto quando:** um merge na `main` atualiza a API pública e o `/health` responde.

---

## Parte 3 — Domínio: usuários e segurança

### Degrau 11 — Modelagem de usuário e relacionamento
**Objetivo:** primeira relação entre entidades (1 usuário tem N despesas).
- [ ] Desenhar o modelo (diagrama ER simples) antes de codar
- [ ] Model `User` (`id`, `name`, `email` único, `passwordHash`, `createdAt`) e relação com `Expense` (`userId`)
- [ ] Migration com a nova tabela e a chave estrangeira (e decidir o que fazer com despesas existentes)
- [ ] Cadastro de usuário (`POST /users`) com validação e senha com hash (bcrypt ou argon2)
- [ ] Tratar erro de e-mail duplicado (`409`, traduzindo o erro do Prisma)
- [ ] Testes do cadastro
- **Pronto quando:** consigo criar usuários e despesas ligadas a um usuário, com testes passando.

### Degrau 12 — Autenticação
**Objetivo:** saber quem está fazendo a requisição.
- [ ] Entender JWT (o que é, o que contém, como é assinado) antes de implementar
- [ ] `POST /auth/login` que devolve um token
- [ ] Middleware que valida o token e coloca o usuário em `req`
- [ ] Rotas de `/expenses` protegidas
- [ ] Refresh token (decidir se entra agora ou depois)
- [ ] Testes de login e de acesso sem token (`401`)
- **Pronto quando:** sem token válido, `/expenses` responde `401`.

### Degrau 13 — Autorização
**Objetivo:** cada usuário só mexe nos próprios dados.
- [ ] Despesas filtradas pelo usuário logado em todas as rotas
- [ ] Acesso a despesa de outro usuário responde `403` ou `404` (decidir e justificar)
- [ ] Papéis (usuário e admin) e uma rota exclusiva de admin
- [ ] Testes de autorização (usuário A não enxerga nem altera dados do usuário B)
- **Pronto quando:** os testes provam o isolamento entre usuários.

### Degrau 14 — Segurança de borda
**Objetivo:** proteger a API contra uso abusivo.
- [ ] Helmet
- [ ] CORS configurado (e entender o que o navegador bloqueia)
- [ ] Rate limiting nas rotas de login e cadastro
- [ ] Revisão: nenhum segredo commitado e `npm audit` avaliado
- **Pronto quando:** consigo explicar o que cada proteção evita.

---

## Parte 4 — Maturidade da API

### Degrau 15 — Listagens de verdade
- [ ] Paginação (`page`/`limit` ou cursor)
- [ ] Ordenação (`orderBy`) com padrão definido (hoje o `findMany` não garante ordem)
- [ ] Filtros por data (`from`/`to`) e por faixa de valor (aqui entra `req.query`)
- [ ] Índices nas colunas mais consultadas, com explicação do porquê
- [ ] Testes de paginação e filtros
- **Pronto quando:** a listagem é previsível e testada com muitos registros.

### Degrau 16 — Arquitetura e consistência
- [ ] Camada `service` onde houver regra de negócio (hoje controller chama repository direto)
- [ ] Formato de resposta padronizado em todas as rotas (sucesso e erro)
- [ ] Versionamento da API (`/v1`)
- [ ] Tradução de erros do Prisma no repository (ex.: único duplicado e chave estrangeira)
- [ ] Transações onde há mais de uma escrita
- **Pronto quando:** controller só fala HTTP, service só regra, repository só dados, e o formato de resposta é único.

### Degrau 17 — Observabilidade e documentação
- [ ] Logs estruturados (pino) com um identificador por requisição
- [ ] Swagger/OpenAPI em `/docs`
- [ ] README com como rodar em um comando, endpoints, diagrama e decisões técnicas
- **Pronto quando:** uma pessoa nova consegue rodar e entender o projeto só lendo o README.

---

## Dívidas técnicas (de degraus anteriores)
Itens pequenos que ficaram para trás; resolver quando o degrau relacionado aparecer.
- [ ] `amount` com precisão adequada (`@db.Decimal(12, 2)`) em vez do padrão `DECIMAL(65,30)`
- [ ] `PUT` exige os três campos; decidir entre `PUT` completo e `PATCH` parcial
- [ ] `AppError` com status `5xx` não deve expor a própria mensagem ao cliente
- [ ] `NotFoundError` e demais erros: padronizar uso nos controllers
- [ ] Vulnerabilidades da CLI do Prisma (`npm audit`) a reavaliar antes do deploy
- [ ] Mensagens de validação: revisar idioma e consistência

---

## Extras opcionais (só depois de tudo acima)
- [ ] `GET /expenses/total` (soma dos `amount` com `aggregate`; lembrar de registrar antes do `/:id`)
- [ ] Resumo por período (total por mês ou por categoria)
- [ ] Entidade `Category` ligada a `Expense`
- [ ] Redis para cache de uma rota
- [ ] Fila para tarefa em segundo plano (BullMQ, RabbitMQ ou SQS)
- [ ] Projeto de integração: serviço que recebe webhooks e consome uma API externa, com retry, backoff e idempotência
- [ ] Um projeto em NestJS
