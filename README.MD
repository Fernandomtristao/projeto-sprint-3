# Projeto 3 — README

> **Resumo**: Este documento descreve o objetivo, escopo, arquitetura e instruções de uso do **Projeto 3**. É um ponto único de referência para desenvolvedores, QA, PMs e stakeholders.

---

## Sumário
- [Visão Geral](#visão-geral)
- [Objetivos e Métricas de Sucesso](#objetivos-e-métricas-de-sucesso)
- [Escopo (In/Out)](#escopo-inout)
- [Arquitetura e Stack](#arquitetura-e-stack)
- [Requisitos](#requisitos)
- [Como Executar](#como-executar)
  - [Com Docker](#com-docker)
  - [Sem Docker](#sem-docker)
- [Configuração](#configuração)
  - [Variáveis de Ambiente](#variáveis-de-ambiente)
  - [Banco de Dados](#banco-de-dados)
- [Scripts Úteis](#scripts-úteis)
- [Estrutura de Pastas](#estrutura-de-pastas)
- [Padrões e Convenções](#padrões-e-convenções)
- [Qualidade e Testes](#qualidade-e-testes)
- [CI/CD](#cicd)
- [Observabilidade](#observabilidade)
- [Roadmap / Sprint](#roadmap--sprint)
- [Backlog e Tarefas](#backlog-e-tarefas)
- [Riscos e Mitigações](#riscos-e-mitigações)
- [Checklist de Entrega](#checklist-de-entrega)
- [Contribuição](#contribuição)
- [Licença](#licença)

---

## Visão Geral
Descreva em 2–3 frases **o problema**, **para quem** e **o valor entregue**.

**Exemplo**: O Projeto 3 é um serviço de [domínio] que permite [ação do usuário] com foco em [benefício]. Ele expõe uma API REST/GraphQL e um painel web para operação.

## Objetivos e Métricas de Sucesso
- **Objetivo 1**: _ex.: reduzir tempo de processamento em 30%._
- **Objetivo 2**: _ex.: aumentar conversão em 10%._
- **Métricas**: _ex.: p95 < 400ms, erro < 0,5%, uptime 99,9%._

## Escopo (In/Out)
**Inclui**
- [ ] Feature A
- [ ] Integração X

**Não inclui**
- [ ] Relatório avançado (postergado)

## Arquitetura e Stack
- **Frontend**: _ex.: React + Vite + Tailwind_
- **Backend**: _ex.: Node.js/Express **ou** Python/FastAPI_
- **Banco**: _ex.: PostgreSQL_
- **Mensageria/Cache**: _ex.: Redis_
- **Infra**: _ex.: Docker + Docker Compose_

> **Diagrama** (alto nível):
```
[Cliente] → [API Gateway/Backend] → [Banco de Dados]
                 ↓
               [Cache]
```

## Requisitos
- **Obrigatórios**: Docker 24+, Docker Compose 2+, Node 20+ **ou** Python 3.11+
- **Opcional**: Make, Git, psql

## Como Executar

### Com Docker
```bash
# 1) Copiar variáveis de exemplo
cp .env.example .env

# 2) Subir serviços
docker compose up --build

# 3) Acessar
# API: http://localhost:8080
# Web: http://localhost:5173
```

### Sem Docker
**Node.js**
```bash
cp .env.example .env
npm install
npm run dev
```

**Python (FastAPI)**
```bash
cp .env.example .env
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8080
```

## Configuração

### Variáveis de Ambiente
Crie um arquivo `.env` baseado no `.env.example`.

| Variável | Exemplo | Descrição |
|---|---|---|
| `APP_ENV` | `dev` | Ambiente de execução |
| `PORT` | `8080` | Porta da API |
| `DATABASE_URL` | `postgres://user:pass@localhost:5432/db` | Conexão PostgreSQL |
| `REDIS_URL` | `redis://localhost:6379/0` | Conexão Redis |
| `JWT_SECRET` | `changeme` | Segredo para tokens |

### Banco de Dados
- **Migrações**: _ex.: Prisma/Knex/Alembic_
```bash
# exemplo Node + Prisma
npx prisma migrate dev
npx prisma studio
```

## Scripts Úteis
```bash
# Node
npm run dev        # inicia em modo desenvolvimento
npm run build      # build de produção
npm run test       # testes unitários
npm run lint       # lint

# Python
pytest -q          # testes
ruff check .       # lint
```

## Estrutura de Pastas
```
project-3/
├─ docs/                # documentação adicional
├─ src/                 # código-fonte (backend ou frontend)
│  ├─ app/              # regras de negócio
│  ├─ api/              # controladores/rotas
│  ├─ domain/           # modelos/entidades
│  └─ infra/            # gateways, repositórios
├─ web/                 # (opcional) frontend
├─ tests/               # testes
├─ .env.example
├─ docker-compose.yml
└─ README.md
```

## Padrões e Convenções
- **Commits**: Conventional Commits (`feat:`, `fix:`, `chore:` …)
- **Estilo**: ESLint/Prettier **ou** Ruff/Black
- **Branching**: `main` estável, `feat/*` para features
- **PRs**: cobertura > 80%, checklist preenchido

## Qualidade e Testes
- **Tipos**: unitários, integração, end-to-end
- **Cobertura alvo**: 80%+
- **Exemplo de teste (pseudo)**:
```ts
it('deve criar usuário', async () => {
  const r = await api.post('/users', { name: 'Ana' })
  expect(r.status).toBe(201)
})
```

## CI/CD
- **CI**: build → lint → testes → análise estática
- **CD**: homolog → produção com _blue/green_ ou _canary_
- **Artefatos**: imagens Docker versionadas

## Observabilidade
- Logs estruturados (JSON)
- Métricas (ex.: Prometheus)
- Tracing distribuído (ex.: OpenTelemetry)

## Roadmap / Sprint
Referencie o plano da **Sprint 17 (3ª)** e os itens priorizados.

| Issue | Título | Status | Responsável | Estimativa |
|---|---|---|---|---|
| # |  | ☐/☑ |  |  |

> Dica: preencha a partir do arquivo da sprint (ex.: `17º sprint 3º.xlsx`).

## Backlog e Tarefas
- [ ] Tarefa 1 — **descrição curta**
- [ ] Tarefa 2 — **descrição curta**
- [ ] Tarefa 3 — **descrição curta**

## Riscos e Mitigações
| Risco | Prob. | Impacto | Mitigação |
|---|---:|---:|---|
| Dependência externa instável | Média | Alto | Retentativas, circuit breaker |
| Custo de infra | Baixa | Médio | Autoscaling, limites |

## Checklist de Entrega
- [ ] README atualizado
- [ ] `.env.example` revisado
- [ ] Scripts de migração executam do zero
- [ ] Cobertura de testes ≥ 80%
- [ ] Pipelines verdes
- [ ] Dashboard de observabilidade configurado

## Contribuição
1. Crie uma branch: `git checkout -b feat/nome-feature`
2. Faça commits pequenos e descritivos
3. Abra PR com descrição, evidências e checklist

## Licença
Defina a licença do projeto (ex.: MIT, Apache-2.0). Inclua `LICENSE` na raiz.

