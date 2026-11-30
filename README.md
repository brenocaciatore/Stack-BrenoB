# SmartStock — Plataforma Inteligente de Gestão de Estoque

> Projeto Integrador do **Programa de Estágio de Férias — Desenvolvimento de Software (DEV)**\
> **Dia 6:** planejamento · **Dia 7:** front-end em React · Dia 8: back-end e banco · Dia 9: IA e automação

O **SmartStock** é uma plataforma web que ajuda empresas a controlar o estoque: cadastro de produtos, entradas e saídas, estoque mínimo com alertas automáticos de reposição, dashboard com indicadores, relatórios gerenciais e, no Dia 9, integração com **Inteligência Artificial** e **N8N**.

![Dashboard do SmartStock em React](frontend/capturas/02-dashboard.png)

**Abrir o sistema online:** [brenocaciatore.github.io/Stack-BrenoB/app/](https://brenocaciatore.github.io/Stack-BrenoB/app/) (o GitHub Pages precisa estar ativado; veja [Publicação](#publicação-no-github-pages)).
Entre com uma das contas de demonstração (botões na tela de login) ou com `eduardo.meireles@smartstock.com` e a senha `SmartStock@2026`.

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

### Pronto para o Dia 8 (API e banco)

Todas as telas leem e gravam dados por uma única camada, [`frontend/src/services/api.js`](frontend/src/services/api.js):

- **Sem configuração:** usa a *API de demonstração*, que roda no navegador com os mesmos dados e as mesmas regras do banco (`database/`).
- **Com `VITE_API_URL`:** usa a **API REST real**, com os endpoints já planejados em [`docs/03-arquitetura.md`](docs/03-arquitetura.md). Nenhuma tela precisa ser alterada.

### Qualidade

| Verificação | Resultado |
|---|---|
| Testes unitários e de componentes (Vitest + Testing Library) | 38 testes passando (`npm test`) |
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
├── app/                       ← build do front-end publicado no GitHub Pages
├── docs/                      ← Dia 6: requisitos, banco, arquitetura, protótipo, planejamento
├── database/                  ← Dia 6: schema.sql, seed.sql e testes das regras (PostgreSQL)
├── diagramas/                 ← fontes editáveis dos diagramas (SVG e Mermaid)
├── prototipo/                 ← Dia 6: protótipo navegável em HTML + capturas
└── entrega/                   ← documentação em PDF/DOCX e vídeo de navegação do Dia 7
```

## Banco de dados (PostgreSQL 14+)

```bash
createdb smartstock
psql -d smartstock -f database/schema.sql
psql -d smartstock -f database/seed.sql
psql -d smartstock -f database/testes_regras.sql   # 25 testes; não altera os dados
```

Usuários de teste (senha `SmartStock@2026`): `eduardo.meireles@smartstock.com` (Administrador), `carlos.lima@smartstock.com` (Gestor) e `beatriz.rocha@smartstock.com` (Operador).

## Publicação no GitHub Pages

1. No repositório, acesse **Settings → Pages**.
2. Em *Source*, escolha **Deploy from a branch**; em *Branch*, escolha **main** e a pasta **/ (root)**; clique em **Save**.
3. Em 1 ou 2 minutos ficam disponíveis:
   - Front-end React (Dia 7): [brenocaciatore.github.io/Stack-BrenoB/app/](https://brenocaciatore.github.io/Stack-BrenoB/app/)
   - Protótipo do Dia 6: [brenocaciatore.github.io/Stack-BrenoB/prototipo/](https://brenocaciatore.github.io/Stack-BrenoB/prototipo/)

Para atualizar a versão publicada depois de mudar o código: `cd frontend && npm run build:pages` e envie a pasta `app/` ao GitHub.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end (Dia 7) | React 18, Vite, React Router, Recharts, Lucide, CSS com design tokens |
| Testes do front-end | Vitest, Testing Library, ESLint |
| Back-end (Dia 8) | Node.js, Express, JWT, bcrypt |
| Banco de dados (Dia 8) | PostgreSQL |
| Automação e IA (Dia 9) | N8N, agente de IA com LLM |
| Design | Figma |
| Versionamento | Git e GitHub |

---

*Dados de empresa, pessoas e produtos são fictícios e foram criados para fins de estudo.*
