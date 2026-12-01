# SmartStock — Plataforma Inteligente de Gestão de Estoque

> Projeto Integrador do **Programa de Estágio de Férias — Desenvolvimento de Software (DEV)**\
> **Dia 6:** planejamento · **Dia 7:** front-end em React · **Dia 8:** back-end (API REST) e banco de dados · Dia 9: IA e automação

O **SmartStock** é uma plataforma web que ajuda empresas a controlar o estoque: cadastro de produtos, entradas e saídas, estoque mínimo com alertas automáticos de reposição, dashboard com indicadores, relatórios gerenciais e, no Dia 9, integração com **Inteligência Artificial** e **N8N**.

![Dashboard do SmartStock em React](frontend/capturas/02-dashboard.png)

**Abrir o sistema online:** [brenocaciatore.github.io/Stack-BrenoB/app/](https://brenocaciatore.github.io/Stack-BrenoB/app/) (o GitHub Pages precisa estar ativado; veja [Publicação](#publicação-no-github-pages)).
Entre com uma das contas de demonstração (botões na tela de login) ou com `brenocaciatore@gmail.com` e a senha `SmartStock@2026`.
A versão online roda no modo demonstração (dados no navegador); para usar a API e o PostgreSQL, rode o projeto localmente ([como rodar](#como-rodar-tudo-front-end--api--banco)).

---

## Entregáveis do Dia 8 — Back-end e Banco de Dados

| Entregável exigido | Onde está |
|---|---|
| **Link do repositório GitHub atualizado** | [github.com/brenocaciatore/Stack-BrenoB](https://github.com/brenocaciatore/Stack-BrenoB) · API em [`backend/`](backend/) |
| **Link da documentação Swagger** | Online: [brenocaciatore.github.io/Stack-BrenoB/swagger/](https://brenocaciatore.github.io/Stack-BrenoB/swagger/) · com a API rodando: `http://localhost:3000/api-docs` |
| **Modelo do banco de dados (DER)** | [`docs/img/02-der.png`](docs/img/02-der.png) · detalhes em [`docs/02-banco-de-dados.md`](docs/02-banco-de-dados.md) · script em [`database/schema.sql`](database/schema.sql) |
| **README atualizado** | Este arquivo e o [`backend/README.md`](backend/README.md) (rotas, regras, erros, segurança) |
| **Capturas de tela da documentação da API** | [`backend/capturas/`](backend/capturas/) (9 capturas do Swagger) |
| **Vídeo da integração Front-end + API + Banco** | [`entrega/dia8-video-integracao.mp4`](entrega/dia8-video-integracao.mp4) (1 min 39 s, com legendas) |

![Documentação Swagger da API](backend/capturas/01-swagger-visao-geral.png)

### Funcionalidades obrigatórias

| Pedido | Rotas da API |
|---|---|
| **Gestão de produtos:** cadastrar, listar, atualizar, excluir e pesquisar (nome, categoria, descrição, quantidade, estoque mínimo, preço, data de cadastro) | `POST` · `GET` · `PUT` · `DELETE /api/produtos[/:id]` e `GET /api/produtos?busca=&categoria=&situacao=` |
| **Movimentação de estoque:** entrada, saída, histórico e atualização automática da quantidade (produto, tipo, quantidade, data, observação) | `POST /api/movimentacoes` e `GET /api/movimentacoes?tipo=&produto=&inicio=&fim=` |
| **Dashboard:** total de produtos, quantidade em estoque, produtos com estoque baixo, últimas movimentações | `GET /api/dashboard` (tudo em uma chamada) e `/api/dashboard/indicadores`, `/estoque-baixo`, `/ultimas-movimentacoes`, `/movimentacoes-mensais`, `/valor-por-categoria` |
| **Documentação** de todas as rotas com Swagger | `/api-docs` — 32 operações, com exemplos e *Try it out* |

Além disso: autenticação com **JWT**, permissões por perfil (Administrador, Gestor e Operador), categorias, usuários, relatórios, alertas de reposição e uma chave de API para o N8N do Dia 9.

### Requisitos atendidos

| Requisito | Como foi atendido |
|---|---|
| API REST com Node.js e Express | [`backend/src/`](backend/src/) — Express 5, rotas → controllers → services |
| PostgreSQL como banco de dados | Biblioteca `pg`, consultas parametrizadas e transações; tabelas, triggers e views de [`database/`](database/) |
| Todas as operações CRUD | Produtos, categorias e usuários (movimentações são criadas e consultadas; por regra, não são alteradas nem apagadas) |
| Integrar o front-end da Atividade 7 | `VITE_API_URL` liga o React na API real; login, produtos, movimentações e Dashboard usam a API |
| Tratamento básico de erros | Middleware central: 400, 401, 403, 404, 409, 422, 429 e 500 sempre no formato `{ erro, mensagem, detalhes }` |
| Documentar todas as rotas com Swagger | [`backend/src/docs/openapi.js`](backend/src/docs/openapi.js); um teste falha se alguma rota ficar sem documentação |
| Boas práticas de organização | Pastas por responsabilidade, validação separada, variáveis no `.env`, testes automatizados |
| README atualizado e código no GitHub | Este repositório |

**Diferenciais (Pro Nível):** validação de dados de entrada com mensagem por campo · paginação nas consultas (`?pagina=&limite=` + cabeçalhos `X-Total-*`) · filtros dinâmicos de pesquisa (busca, categoria, situação, tipo, produto, usuário, período e ordenação) · arquitetura clara (Routes, Controllers, Services).

### Qualidade

| Verificação | Resultado |
|---|---|
| Testes da API (node:test + supertest, com PostgreSQL real) | 55 testes passando (`cd backend && npm test`) |
| Testes do front-end (Vitest) | 40 testes passando (`cd frontend && npm test`) |
| Teste ponta a ponta no navegador (Playwright) | Login → Dashboard → cadastro de produto → saída de estoque → conferência no PostgreSQL |
| Consistência | Indicadores da API iguais aos do Dia 7: 12 produtos, 318 itens, R$ 66.514,00, 4 com estoque baixo e 42 movimentações em novembro |

### Como rodar tudo (front-end + API + banco)

Requisitos: Node.js 18+ e PostgreSQL 14+.

```bash
# 1) API
cd backend
npm install
cp .env.example .env          # ajuste DATABASE_URL e JWT_SEGREDO
npm run db:setup              # cria o banco, as tabelas e os dados de exemplo
npm run dev                   # http://localhost:3000  ·  Swagger: http://localhost:3000/api-docs
```

```bash
# 2) Front-end (em outro terminal)
cd frontend
echo "VITE_API_URL=http://localhost:3000" > .env
npm install
npm run dev                   # http://localhost:5173
```

Detalhes em [`backend/README.md`](backend/README.md).

---

## Entregáveis do Dia 7 — Front-end

| Entregável exigido | Onde está |
|---|---|
| **Link do GitHub** | [github.com/brenocaciatore/Stack-BrenoB](https://github.com/brenocaciatore/Stack-BrenoB) · código em [`frontend/`](frontend/) |
| **Capturas de tela das telas desenvolvidas** | [`frontend/capturas/`](frontend/capturas/) (26 imagens: telas, estados, tema escuro, perfil Operador e celular) |
| **README atualizado** | Este arquivo e o [`frontend/README.md`](frontend/README.md) (detalhes técnicos) |
| **Link do protótipo no Figma** | `<cole aqui o link do Figma>` (veja o [passo a passo](docs/04-prototipo.md#46-como-montar-o-protótipo-no-figma-e-gerar-o-link)) |
| **Vídeo demonstrando a navegação** | [`entrega/dia7-video-navegacao.mp4`](entrega/dia7-video-navegacao.mp4) (2 min 16 s, com legendas, mostrando as animações) |

### Telas obrigatórias

| Tela | O que foi pedido | O que foi entregue |
|---|---|---|
| **Login** | E-mail, senha, botão de acesso, layout profissional | Validação dos campos, mostrar/ocultar senha, "Manter conectado", "Esqueci minha senha", mensagem de erro, bloqueio após 5 tentativas e contas de demonstração |
| **Dashboard** | Total de produtos, quantidade em estoque, estoque baixo, movimentações recentes, indicadores visuais | 5 indicadores, gráfico de entradas x saídas (Recharts), valor por categoria, alertas com botão **Repor** e movimentações recentes |
| **Gestão de Produtos** | Visualizar, cadastrar, editar e excluir | Tabela com busca, filtros e paginação; cadastro e edição com validação; exclusão com confirmação (inativa se houver histórico); exportação CSV |
| **Movimentação de Estoque** | Entrada, saída e histórico | Formulário com prévia do saldo, bloqueio de saída sem saldo, avisos de alerta e histórico com filtros e paginação |
| **Relatórios** | Produtos cadastrados, estoque baixo, resumo das movimentações | Os 3 relatórios pedidos + valor por categoria, com totais, filtro de período e exportação para Excel (CSV) e PDF |
| + **Configurações** | (prevista no protótipo do Dia 6) | Empresa, categorias, alertas, usuários e perfis, integrações e tema |

| Login | Gestão de Produtos | Movimentação de Estoque |
|---|---|---|
| ![](frontend/capturas/01-login.png) | ![](frontend/capturas/03-produtos.png) | ![](frontend/capturas/04-movimentacoes-entrada.png) |
| **Relatórios** | **Tema escuro** | **Celular** |
| ![](frontend/capturas/05b-relatorios-estoque-baixo.png) | ![](frontend/capturas/07-tema-escuro-dashboard.png) | ![](frontend/capturas/09b-celular-dashboard.png) |

### Requisitos atendidos

| Requisito | Como foi atendido |
|---|---|
| Ser responsivo | Layout em grade que se adapta a computador, tablet (menu recolhido) e celular (menu inferior), sem rolagem lateral |
| Navegação funcional | React Router com rotas protegidas por login e por perfil de acesso, página 404 |
| Componentes reutilizáveis | Biblioteca própria em [`frontend/src/components/ui/`](frontend/src/components/ui/): Botão, Campo, Seleção, Cartão, Indicador, Selo, Tabela, Paginação, Modal, Diálogo de confirmação, Aviso, Alternador, Chave |
| Seguir o protótipo da Atividade 6 | Mesmas telas, cores, tipografia, componentes e dados do protótipo do Dia 6 |
| Layout profissional | Design system com tokens, hierarquia visual e estados de carregamento, vazio e erro |
| Boas práticas de organização | Pastas por responsabilidade (páginas, componentes, contextos, hooks, serviços, utilitários), ESLint e testes automatizados |
| README atualizado e publicado no GitHub | Este repositório |

**Diferenciais:** bibliotecas de componentes ([Recharts](https://recharts.org) para gráficos, [Lucide](https://lucide.dev) para ícones e React Router), dashboard com gráficos, **tema personalizado claro/escuro** e interface inspirada em sistemas corporativos. Também há controle de acesso por perfil (Administrador, Gestor e Operador) e um assistente de IA que serve de base para o Dia 9.

### Animações e interações

| Onde | O que acontece |
|---|---|
| Troca de tela | A nova tela entra deslizando suavemente; cartões e linhas de tabela aparecem em sequência |
| Indicadores do dashboard | Os números contam de 0 até o valor; o cartão sobe e o ícone gira ao passar o mouse |
| Gráfico de entradas x saídas | As barras crescem a partir do eixo; a coluna sob o mouse fica em destaque com dica de valores e saldo do mês; a **legenda é clicável** e esconde ou mostra cada série |
| Valor por categoria e alertas | As barras crescem uma após a outra; a linha sob o mouse é destacada |
| Botões e menus | Sobem levemente ao passar o mouse, "afundam" ao clicar e mostram uma **onda** no ponto do clique |
| Entrada / Saída | Uma pílula desliza até a opção escolhida |
| Formulários | Campos com erro tremem e a mensagem aparece suavemente |
| Janelas (modais) e avisos | Abrem com efeito de escala; os avisos têm barra de tempo |
| Barra superior | O sino balança quando há alertas; o ícone do tema gira; a troca de tema tem transição suave |
| Assistente de IA | O botão pulsa e muda de cor; o painel abre a partir do canto e mostra "digitando..." antes da resposta |
| Carregamento | Esqueleto com brilho no lugar de uma tela vazia |

Quem ativou **"reduzir movimento"** nas configurações de acessibilidade do sistema vê tudo sem animação.

### Conexão com a API (Dia 8)

Todas as telas leem e gravam dados por uma única camada, [`frontend/src/services/api.js`](frontend/src/services/api.js):

- **Sem configuração:** usa a *API de demonstração*, que roda no navegador com os mesmos dados e as mesmas regras do banco (`database/`). É assim que funciona a versão do GitHub Pages.
- **Com `VITE_API_URL=http://localhost:3000`:** usa a **API REST real** de [`backend/`](backend/), com os dados no PostgreSQL.

### Qualidade

| Verificação | Resultado |
|---|---|
| Testes unitários e de componentes (Vitest + Testing Library) | 40 testes passando (`npm test`) |
| Lint (ESLint) | Sem erros (`npm run lint`) |
| Teste ponta a ponta no navegador (Playwright) | 54 verificações: login, cadastro, edição, exclusão, entradas, saídas, relatórios, exportação, perfis, tema, celular e animações |
| Consistência com o banco | Indicadores idênticos aos do PostgreSQL: 12 produtos, 318 itens, R$ 66.514,00, 4 com estoque baixo e 42 movimentações no mês |

### Como rodar o front-end

Requisito: [Node.js](https://nodejs.org) 18 ou superior.

```bash
cd frontend
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente `http://localhost:5173`). Outros comandos: `npm test`, `npm run lint` e `npm run build`.

---

## Entregáveis do Dia 6 — Planejamento

| Entregável exigido | Onde está |
|---|---|
| **Documento de requisitos** | [`docs/01-requisitos.md`](docs/01-requisitos.md) (também em PDF e DOCX na pasta [`entrega/`](entrega/)) |
| **Modelo do banco de dados** | [`docs/02-banco-de-dados.md`](docs/02-banco-de-dados.md) · DER em [`docs/img/02-der.png`](docs/img/02-der.png) · script em [`database/schema.sql`](database/schema.sql) |
| **Fluxograma da arquitetura da solução** | [`docs/03-arquitetura.md`](docs/03-arquitetura.md) · imagem em [`docs/img/01-arquitetura.png`](docs/img/01-arquitetura.png) |
| **Protótipo das telas** | [`docs/04-prototipo.md`](docs/04-prototipo.md) · protótipo navegável em [`prototipo/index.html`](prototipo/index.html) |
| **Link do protótipo no Figma** | `<cole aqui o link do Figma>` |
| **Capturas de tela do protótipo** | [`prototipo/capturas/`](prototipo/capturas/) (22 imagens) |
| Planejamento (roadmap, backlog e riscos) | [`docs/05-planejamento.md`](docs/05-planejamento.md) |

## Arquitetura

![Arquitetura da solução](docs/img/01-arquitetura.png)

**Usuário → Front-end (React) → API REST (Node.js + Express) → PostgreSQL**, com integração futura do **N8N** (alertas por e-mail ou WhatsApp e resumo diário) e de um **Agente de IA** (chat em linguagem natural) **através da API**.

## Estrutura do repositório

```
Stack-BrenoB/
├── README.md                  ← você está aqui
├── frontend/                  ← Dia 7: aplicação React (Vite)
│   ├── src/                   ← páginas, componentes, contextos, hooks, serviços
│   ├── capturas/              ← capturas de tela das telas desenvolvidas
│   └── README.md              ← detalhes técnicos do front-end
├── backend/                   ← Dia 8: API REST (Node.js + Express + PostgreSQL)
│   ├── src/                   ← rotas, controllers, services, validações, middlewares, Swagger
│   ├── tests/                 ← 55 testes automatizados da API
│   ├── capturas/              ← capturas de tela da documentação Swagger
│   └── README.md              ← como rodar, rotas, regras e erros
├── app/                       ← build do front-end publicado no GitHub Pages
├── swagger/                   ← Dia 8: documentação Swagger estática (GitHub Pages)
├── docs/                      ← Dia 6: requisitos, banco, arquitetura, protótipo, planejamento
├── database/                  ← Dia 6: schema.sql, seed.sql e testes das regras (PostgreSQL)
├── diagramas/                 ← fontes editáveis dos diagramas (SVG e Mermaid)
├── prototipo/                 ← Dia 6: protótipo navegável em HTML + capturas
└── entrega/                   ← documentação em PDF/DOCX e vídeos dos Dias 7 e 8
```

## Banco de dados (PostgreSQL 14+)

O jeito mais simples é `cd backend && npm run db:setup` (veja [Como rodar tudo](#como-rodar-tudo-front-end--api--banco)). Manualmente, com o `psql`:

```bash
createdb smartstock
psql -d smartstock -f database/schema.sql
psql -d smartstock -f database/seed.sql
psql -d smartstock -f database/testes_regras.sql   # 25 testes; não altera os dados
```

Usuários de teste (senha `SmartStock@2026`): `brenocaciatore@gmail.com` (Administrador), `carlos.lima@smartstock.com` (Gestor) e `beatriz.rocha@smartstock.com` (Operador).

## Publicação no GitHub Pages

1. No repositório, acesse **Settings → Pages**.
2. Em *Source*, escolha **Deploy from a branch**; em *Branch*, escolha **main** e a pasta **/ (root)**; clique em **Save**.
3. Em 1 ou 2 minutos ficam disponíveis:
   - Front-end React (Dia 7): [brenocaciatore.github.io/Stack-BrenoB/app/](https://brenocaciatore.github.io/Stack-BrenoB/app/)
   - Documentação Swagger da API (Dia 8): [brenocaciatore.github.io/Stack-BrenoB/swagger/](https://brenocaciatore.github.io/Stack-BrenoB/swagger/)
   - Protótipo do Dia 6: [brenocaciatore.github.io/Stack-BrenoB/prototipo/](https://brenocaciatore.github.io/Stack-BrenoB/prototipo/)

Para atualizar a versão publicada depois de mudar o código: `cd frontend && npm run build:pages` (front-end) e `cd backend && npm run docs:exportar` (Swagger), e envie as pastas `app/` e `swagger/` ao GitHub.

O GitHub Pages só hospeda arquivos estáticos: a API e o PostgreSQL rodam localmente (ou em um serviço como Render, Railway ou Neon, configurando `DATABASE_URL`, `DB_SSL=true` e `CORS_ORIGEM`).

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end (Dia 7) | React 18, Vite, React Router, Recharts, Lucide, CSS com design tokens |
| Testes do front-end | Vitest, Testing Library, ESLint |
| Back-end (Dia 8) | Node.js, Express 5, JWT (jsonwebtoken), bcrypt, helmet, cors, express-rate-limit |
| Banco de dados (Dia 8) | PostgreSQL (biblioteca `pg`), triggers e views |
| Documentação da API | Swagger / OpenAPI 3 (swagger-ui-express) |
| Testes do back-end | node:test, supertest |
| Automação e IA (Dia 9) | N8N, agente de IA com LLM |
| Design | Figma |
| Versionamento | Git e GitHub |

---

*Dados de empresa, pessoas e produtos são fictícios e foram criados para fins de estudo.*
