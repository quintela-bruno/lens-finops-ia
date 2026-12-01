<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%202-Data%2C%20BI%20and%20governance-D97706?style=flat-square" alt="Track 2: Data, BI and governance">
<img src="https://img.shields.io/badge/project-8%20of%2018-64748B?style=flat-square" alt="Project 8 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 💸 Lens

### AI FinOps: cost and token usage per project, key and owner, straight from the vendor APIs

🇧🇷 Quanto a empresa gasta com inteligência artificial, e de quem é cada gasto

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/fastapi/fastapi-original.svg" height="40" alt="FastAPI" title="FastAPI">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/duckdb" height="40" alt="DuckDB" title="DuckDB">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/aws-color.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/aws-color.png" height="40" alt="AWS" title="AWS"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Compute/Lambda.png" height="40" alt="AWS Lambda" title="AWS Lambda">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/SecurityIdentityCompliance/Cognito.png" height="40" alt="Amazon Cognito" title="Amazon Cognito">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/vault/white"><img src="https://cdn.simpleicons.org/vault" height="40" alt="HashiCorp Vault" title="HashiCorp Vault"></picture>&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Anthropic Claude" title="Anthropic Claude">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/gemini-color.png" height="40" alt="Google Gemini" title="Google Gemini">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->

## Quick view · Visão rápida

### What it is · O que é

An AI cost observability platform (FinOps for AI): it shows cost and token usage per project, API key, AI agent and
accountable owner across OpenAI, Anthropic and Google, collected entirely from the providers' official APIs, with no
manual data entry and read-only access to the provider accounts. It runs serverless on AWS, behind a login. I
designed and built it at Descomplica, the edtech where I work as Lead AI Engineer.

🇧🇷 Uma plataforma de observabilidade de custos de IA (FinOps de IA): mostra custo e consumo de tokens por projeto,
chave de API, agente de IA e responsável na OpenAI, na Anthropic e no Google, coletados inteiramente pelas APIs
oficiais dos fornecedores, sem inserção manual e com acesso somente leitura às contas. Roda *serverless* na AWS, atrás
de login. Desenhei e construí a plataforma na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

AI runs across the company (customer service, sales, tutoring, automations) on three providers, each with its own
accounts and invoices. Nobody could answer with confidence "how much are we spending this month, on what, and who owns
it". Without that number there is no way to cut waste, set budgets or show leadership that AI spend is under control.

🇧🇷 A IA roda em toda a empresa (atendimento, vendas, tutoria, automações) em três fornecedores, cada um com suas
contas e faturas. Ninguém conseguia responder com segurança "quanto gastamos este mês, em quê e quem é o
responsável". Sem esse número, não dá para cortar desperdício, definir orçamento nem mostrar à diretoria que o gasto
com IA está sob controle.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  apis["🏦 Official cost and<br/>usage APIs<br/>OpenAI, Anthropic, Google"] --> lens["🔍 Daily read-only<br/>collection and FOCUS<br/>normalization"]
  cat["📇 Ownership catalog<br/>key → agent → workload<br/>→ owner"] --> lens
  lens --> hub["📊 Cost and token hub<br/>with login, per provider,<br/>key, agent and owner"]
  hub --> mgr["👔 Leadership sets<br/>budgets and cuts waste"]
  class mgr canal
  class hub app
  class cat dados
  class apis ext
  class lens destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Every morning Lens reads only the usage and cost metadata the providers publish, never conversation content. Every
cost line is matched against an ownership catalog with a full change history; anything without an owner is flagged
instead of disappearing into "other". Amounts are converted to BRL at the Central Bank's official rate (PTAX) at read
time, and the invoice is the source of truth.

🇧🇷 Toda manhã o Lens lê só os metadados de uso e custo que os fornecedores publicam, nunca o conteúdo das conversas.
Cada linha de custo é cruzada com um catálogo de responsáveis com histórico de todas as mudanças; o que não tem dono
aparece destacado, em vez de sumir num "outros". Os valores são convertidos para reais pela cotação oficial do Banco
Central (PTAX) na leitura, e a fatura é a fonte da verdade.

### Results · Resultados

- In production on AWS since November 2026: daily collection at 06:00, an on-demand refresh button and login with admin and reader profiles.<br>🇧🇷 Em produção na AWS desde novembro de 2026: coleta diária às 06:00, botão de atualizar sob demanda e login com perfis de administrador e leitor.
- OpenAI, Anthropic and Google read through their official APIs, including multiple accounts per provider; the cloud collection was validated against the local one, day by day, with the same totals to the cent.<br>🇧🇷 OpenAI, Anthropic e Google lidos pelas APIs oficiais, inclusive várias contas por fornecedor; a coleta na nuvem foi validada contra a local, dia a dia, com os mesmos totais ao centavo.
- Cost and tokens broken down by project, API key, AI agent, workload and accountable owner.<br>🇧🇷 Custo e tokens abertos por projeto, chave de API, agente de IA, workload e responsável.
- No write path into provider accounts: the client is built so it can only read, and a test proves it.<br>🇧🇷 Nenhum caminho de escrita nas contas dos fornecedores: o cliente foi construído para só conseguir ler, e um teste prova isso.
- A full collection of every provider runs in about 3.5 minutes; filtering the Google billing export at the source cut each run from about 1.1 GB to under 300 KB.<br>🇧🇷 Uma coleta completa de todos os fornecedores roda em cerca de 3,5 minutos; filtrar o export de faturamento do Google na origem reduziu cada rodada de cerca de 1,1 GB para menos de 300 KB.
- Infrastructure cost well below the market average for a tool of this kind: nothing stays on, the hub wakes up only when someone opens it.<br>🇧🇷 Custo de infraestrutura bem abaixo da média de mercado para uma ferramenta desse tipo: nada fica ligado, o hub só acorda quando alguém o abre.

### My role · Meu papel

My project. Asked to bring AI spend under control, I proposed the FinOps practice and own both the practice and the
platform: I wrote the governance rules, the policies and the twelve architecture decision records, designed the data
model, built the collectors, the API and the hub, and designed, coded and deployed the AWS infrastructure (CDK,
Lambda, Cognito, secrets in the company vault), using Claude Code as my development pair. José Gomes sponsored the
project.

🇧🇷 Projeto meu. A partir do pedido de colocar o gasto com IA sob controle, propus a prática de FinOps e respondo pela
prática e pela plataforma: escrevi as regras de governança, as políticas e os doze registros de decisão de
arquitetura, desenhei o modelo de dados, construí os coletores, a API e o hub, e desenhei, codifiquei e implantei a
infraestrutura na AWS (CDK, Lambda, Cognito, segredos no cofre da empresa), com o Claude Code como par de
desenvolvimento. José Gomes foi o patrocinador do projeto.

### Skills · Habilidades demonstradas

- FinOps for cloud and AI.<br>🇧🇷 FinOps de nuvem e de IA.
- Data engineering: ingestion, normalization, dimensional modeling (FOCUS).<br>🇧🇷 Engenharia de dados: ingestão, normalização, modelagem dimensional (FOCUS).
- Integration with AI provider APIs (OpenAI, Anthropic, Google Cloud Billing).<br>🇧🇷 Integração com APIs de fornecedores de IA (OpenAI, Anthropic, Google Cloud Billing).
- Serverless AWS and infrastructure as code (Lambda, CloudFront, S3, Cognito, CDK).<br>🇧🇷 AWS *serverless* e infraestrutura como código (Lambda, CloudFront, S3, Cognito, CDK).
- Security: least privilege, centralized secrets (Vault), read-only client for high-privilege credentials.<br>🇧🇷 Segurança: menor privilégio, segredos centralizados (Vault), cliente somente leitura para credenciais de alto privilégio.
- Data protection (LGPD): no conversation content collected.<br>🇧🇷 Proteção de dados (LGPD): nenhum conteúdo de conversa é coletado.
- Governance, policy design and ADRs.<br>🇧🇷 Governança, definição de políticas e ADRs.
- Full-stack development (FastAPI, React) with AI-assisted engineering.<br>🇧🇷 Desenvolvimento full stack (FastAPI, React) com engenharia assistida por IA.

### Status · Status

**In production** on AWS since November 2026. Snapshot of November 2026; the technical figures below describe this
snapshot.

🇧🇷 **Em produção** na AWS desde novembro de 2026. Retrato de novembro de 2026; os números técnicos abaixo descrevem
esse retrato.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

AI FinOps platform in Python (`uv`) and React, deployed serverless on a dedicated AWS account. Read-only collectors
consume the official cost and usage APIs (OpenAI Admin API: Costs, Usage, projects, keys and service accounts;
Anthropic Usage and Cost Analytics API; Google Cloud Billing export to BigQuery, filtered to Gemini at the source)
through an `httpx` client that **has no write method and rejects, in a request hook, any verb other than `GET`**.
Raw data lands as received, per provider, object and day, with a manifest per run, in S3. Normalization builds a
Parquet mart in **FOCUS 1.4 `snake_case`** (`fct_ai_costs_daily` at UTC day × account × project × credential × SKU ×
tier grain, `fct_ai_usage_daily`, `dim_ai_credentials`, `dim_exchange_rates`), applies ownership from the catalog
(credential → agent → workload → business unit) and flags `sem_dono` (no owner) whatever does not match. The same
image runs three **AWS Lambda** functions: the collector (EventBridge Scheduler at 06:00 and an on-demand refresh with
a 5-minute lock), the hub API (FastAPI + DuckDB behind the **Lambda Web Adapter**, response streaming, Function URL
signed by **CloudFront OAC**) and the daily renewal of the **Vault** service tokens. The catalog and its change log
live in a dedicated **PostgreSQL** database; login is **Amazon Cognito** with admin and reader groups; everything is
**AWS CDK** with a test that fails any untagged resource. BRL comes from an *asof* join against the Central Bank PTAX
at read time; the invoice is the benchmark and no cost is recomputed from price lists.

🇧🇷 Plataforma de FinOps de IA em Python (`uv`) e React, implantada *serverless* numa conta AWS dedicada. Coletores
somente leitura consomem as APIs oficiais de custo e uso (OpenAI Admin API: Costs, Usage, projetos, chaves e contas de
serviço; Anthropic Usage and Cost Analytics API; export do Cloud Billing do Google para o BigQuery, filtrado na Gemini
na origem) por um cliente `httpx` que **não tem método de escrita e recusa, num gancho de requisição, qualquer verbo
diferente de `GET`**. O bruto pousa como veio, por provedor, objeto e dia, com manifesto por rodada, no S3. A
normalização gera um mart Parquet no padrão **FOCUS 1.4 em `snake_case`** (`fct_ai_costs_daily` com grão dia UTC ×
conta × projeto × credencial × SKU × tier, `fct_ai_usage_daily`, `dim_ai_credentials`, `dim_exchange_rates`), aplica
a posse pelo catálogo (credencial → agente → workload → unidade de negócio) e marca `sem_dono` o que não casa. A mesma
imagem roda três funções **AWS Lambda**: o coletor (EventBridge Scheduler às 06:00 e atualização sob demanda com
trava de 5 minutos), a API do hub (FastAPI + DuckDB atrás do **Lambda Web Adapter**, resposta em *streaming*,
Function URL assinada pelo **OAC do CloudFront**) e a renovação diária dos tokens de serviço do **Vault**. O catálogo
e o histórico de mudanças moram numa base **PostgreSQL** própria; o login é **Amazon Cognito** com grupos de
administrador e leitor; tudo é **AWS CDK**, com um teste que reprova recurso sem tag. O valor em reais sai de uma
junção *asof* contra a PTAX do Banco Central na leitura; a fatura é a régua e nenhum custo é recalculado por tabela de
preços.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph USR["Users   "]
    direction LR
    u1["Browser<br/>admin or reader"]
  end
  subgraph EDGE["Edge   "]
    direction LR
    cf["CloudFront<br/>HTTPS, own domain"] --> spa[("S3<br/>React SPA")]
  end
  subgraph APPL["AWS Lambda · one image   "]
    direction LR
    sch["EventBridge Scheduler<br/>daily 06:00"]
    col["Collector<br/>providers, PTAX, FOCUS"]
    hub["Hub API<br/>FastAPI + DuckDB<br/>Web Adapter, streaming"]
  end
  subgraph SEC["Security   "]
    direction TB
    cog["Cognito<br/>login, groups"] ~~~ vault["Company Vault<br/>path per Lambda"] ~~~ ro["GET-only<br/>HTTP client"]
  end
  subgraph DATA["Data   "]
    direction TB
    s3d[("S3<br/>raw, Parquet mart")] ~~~ pg[("PostgreSQL<br/>catalog, history")]
  end
  subgraph SRC["Official APIs   "]
    direction TB
    oa["OpenAI<br/>Admin API"] ~~~ an["Anthropic<br/>Cost API"] ~~~ gb["Google billing<br/>export"] ~~~ bcb["Central Bank<br/>PTAX"]
  end
  subgraph OPS["Operations   "]
    direction TB
    cw["CloudWatch<br/>alarms, e-mail"] ~~~ cdk["AWS CDK<br/>tag test"]
  end
  USR -->|"HTTPS"| EDGE
  EDGE -->|"/api, signed (OAC)"| APPL
  APPL -->|"login, secrets"| SEC
  APPL -->|"read and write"| DATA
  APPL -->|"GET only"| SRC
  APPL -.->|"logs, deploy"| OPS
  class u1 canal
  class sch,col app
  class spa,s3d,pg dados
  class cf,cdk infra
  class cog,vault,ro seg
  class cw obs
  class oa,an,gb,bcb ext
  class hub destaque
  style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style APPL fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style SEC fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style SRC fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style OPS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Use GitHub's zoom controls on the diagram to read the labels.
> 🇧🇷 Use os controles de zoom do GitHub no diagrama para ler os rótulos.

### Main pipeline · Pipeline principal

One run, from the trigger to the hub: raw data lands as received, normalization applies FOCUS and catalog
ownership, and the BRL amount only appears at read time, at the PTAX rate of the day.

🇧🇷 Uma rodada, do gatilho ao hub: o bruto pousa como veio, a normalização aplica o padrão FOCUS e a posse do
catálogo, e o valor em reais só aparece na leitura, pela PTAX do dia.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  trg["Scheduler at 06:00<br/>or Refresh button"]
  lock{"5-minute lock<br/>conditional write<br/>in PostgreSQL"}
  subgraph S1["Official sources, read-only   "]
    direction LR
    oa["OpenAI Admin API<br/>costs, usage, keys"]
    an["Anthropic Usage and<br/>Cost Analytics API"]
    gcb["Google Billing export<br/>Gemini rows only"]
    bcb["Central Bank<br/>PTAX"]
  end
  vault["Vault<br/>admin keys"]
  col["Collector Lambda<br/>S3 folder synced to /tmp<br/>GET-only client"]
  raw[("Raw landing in S3<br/>provider, object, day<br/>+ manifest")]
  cat[("Catalog in PostgreSQL<br/>credential, agent,<br/>workload, BU")]
  norm["FOCUS 1.4 normalization<br/>ownership, sem_dono flag"]
  mart[("Parquet mart in S3<br/>fct_ai_costs_daily<br/>and dimensions")]
  api["Hub Lambda<br/>DuckDB, BRL via<br/>PTAX asof join"]
  hub["React hub<br/>behind Cognito login"]
  trg --> lock --> col
  S1 --> col
  vault -.->|"service token"| col
  col --> raw --> norm
  cat --> norm
  norm --> mart --> api --> hub
  class trg,lock canal
  class col,api app
  class raw,cat,mart dados
  class vault seg
  class hub canal
  class oa,an,gcb,bcb ext
  class norm destaque
  style S1 fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Collection<br>🇧🇷 Coleta | Python, `httpx`, `uv` with native TLS | Read-only calls to official APIs<br>🇧🇷 Chamadas somente leitura às APIs oficiais |
| Compute<br>🇧🇷 Execução | AWS Lambda (container images), Lambda Web Adapter, EventBridge Scheduler, ECR | Hub, collector and token renewal from one image; nothing stays on<br>🇧🇷 Hub, coletor e renovação do token numa imagem só; nada fica ligado |
| Edge<br>🇧🇷 Borda | CloudFront with OAC, S3, Route 53, ACM | SPA and signed API calls on an own domain<br>🇧🇷 SPA e chamadas assinadas à API num domínio próprio |
| Identity<br>🇧🇷 Identidade | Amazon Cognito (Lite plan) | Login, admin and reader groups, user management screen<br>🇧🇷 Login, grupos de administrador e leitor, tela de usuários |
| Secrets<br>🇧🇷 Segredos | HashiCorp Vault (company), SSM Parameter Store, `keyring` locally | Admin keys in the vault; only the vault tokens in SSM<br>🇧🇷 Admin keys no cofre; no SSM, só os tokens do cofre |
| Storage<br>🇧🇷 Armazenamento | S3, Parquet via `pyarrow`, date-partitioned landing layout | Reprocessable raw data and a mart under 1 MB<br>🇧🇷 Bruto reprocessável e um mart de menos de 1 MB |
| Catalog<br>🇧🇷 Catálogo | PostgreSQL 17 (`psycopg`), YAML locally | Ownership, accounts, change history and the refresh lock<br>🇧🇷 Posse, contas, histórico de mudanças e a trava do atualizar |
| Modeling<br>🇧🇷 Modelagem | FOCUS 1.4 in `snake_case`, `x_` extensions, declared grain (Kimball) | Open cost standard, compatible with FinOps tools<br>🇧🇷 Padrão aberto de custo, compatível com ferramentas de FinOps |
| Query and API<br>🇧🇷 Consulta e API | DuckDB in-process, FastAPI, Uvicorn | Analytical SQL over Parquet with no database server<br>🇧🇷 SQL analítico sobre Parquet sem servidor de banco |
| UI<br>🇧🇷 Tela | React 19, Vite, Tailwind 4, Recharts, TanStack Query | Hub on the design system of the customer service platform<br>🇧🇷 Hub no design system da plataforma de atendimento |
| Infrastructure as code<br>🇧🇷 Infraestrutura como código | AWS CDK (TypeScript), `vitest`, Docker | Four stacks, tag and network tests, local container<br>🇧🇷 Quatro pilhas, testes de tags e de rede, container local |
| Help<br>🇧🇷 Ajuda | PDF manual generated with Playwright, chat on a small pinned OpenAI model | Self-service onboarding to the hub<br>🇧🇷 Autoatendimento para quem chega ao hub |
| FX<br>🇧🇷 Câmbio | Central Bank PTAX open API | Add USD and BRL with the official rate stated alongside<br>🇧🇷 Somar dólar e real com cotação oficial dita junto |
| Quality<br>🇧🇷 Qualidade | Offline `pytest` with fakes, real PostgreSQL 17 when available, `ruff`, strict TypeScript, `oxlint` | Network-free tests and lint<br>🇧🇷 Testes sem rede e lint |

### Engineering highlights · Destaques de engenharia

- **Invoice as the benchmark** → nothing is recomputed from price lists → numbers close with what finance pays; price lists and per-call metadata only allocate within the official cost.<br>🇧🇷 **Fatura como régua** → nada é recalculado por tabela de preços → o número fecha com o que o financeiro paga; tabela de preços e metadado por chamada só rateiam dentro do custo oficial.
- **Double read-only lock** → the admin key can do anything, the client cannot → no run can change a provider account, proven by a test that runs the whole collector against a fake provider and asserts only `GET` happened.<br>🇧🇷 **Trava dupla de somente leitura** → a admin key pode tudo, o cliente não → nenhuma rodada consegue alterar uma conta de provedor, provado por teste que roda o coletor inteiro contra um provedor falso e confere que só houve `GET`.
- **Serverless with no server on** → usage is minutes a day → the hub and the collector are Lambdas from one image, woken by CloudFront, the scheduler or the refresh button.<br>🇧🇷 **Serverless sem servidor ligado** → o uso é de minutos por dia → hub e coletor são Lambdas da mesma imagem, acordadas pelo CloudFront, pela agenda ou pelo botão de atualizar.
- **Same code locally and in the cloud** → collectors and normalization read a folder → the Lambda syncs its S3 prefix to `/tmp`, runs the unchanged code and uploads only what changed (by MD5); the catalog is exported from PostgreSQL to YAML at start-up.<br>🇧🇷 **O mesmo código no local e na nuvem** → coletores e normalização leem uma pasta → a Lambda espelha o prefixo do S3 no `/tmp`, roda o código sem mudança e sobe só o que mudou (por MD5); o catálogo é exportado do PostgreSQL para YAML ao ligar.
- **Least privilege split by function** → the hub must not see admin keys → one vault path, policy and token per Lambda; the collector writes only a "has credential: yes/no" file the hub reads; database roles where the collector can only write the refresh state.<br>🇧🇷 **Menor privilégio por função** → o hub não pode ver as admin keys → uma pasta, política e token do cofre por Lambda; o coletor grava só um arquivo "tem credencial: sim/não" que o hub lê; papéis de banco em que o coletor só grava o estado do atualizar.
- **Start-up gate for the 10-second Lambda init** → the hub reads vault, database and S3 over the network before serving → the server starts at once with a health route, the app is assembled in parallel and the first real call waits only for what is missing.<br>🇧🇷 **Portão de partida para o init de 10 s da Lambda** → o hub lê cofre, banco e S3 pela rede antes de servir → o servidor sobe na hora com uma rota de saúde, a montagem corre em paralelo e a primeira chamada de verdade espera só o que falta.
- **Refresh lock on the server** → each click is a full collection → a conditional write in PostgreSQL blocks new runs for 5 minutes system-wide, across tabs, users and Lambdas; collector concurrency is 1.<br>🇧🇷 **Trava do atualizar no servidor** → cada clique é uma coleta completa → uma escrita condicional no PostgreSQL bloqueia novas rodadas por 5 minutos no sistema todo, entre abas, pessoas e Lambdas; a concorrência do coletor é 1.
- **Failed runs never retry on their own** → a retry re-reads every provider and hides the failure → scheduler and async retries are zero, an alarm e-mails the admin and a person decides.<br>🇧🇷 **Coleta com erro não se repete sozinha** → repetir relê todos os provedores e esconde a falha → repetição zero na agenda e na chamada assíncrona, um alarme avisa por e-mail e uma pessoa decide.
- **Filter Google at the source** → the billing export carries every service of the account and only ~1% was AI cost → the collector keeps only Gemini rows and gzips them, still `GET` only.<br>🇧🇷 **Filtro do Google na origem** → o export de faturamento traz todos os serviços da conta e só ~1% era custo de IA → o coletor guarda só as linhas da Gemini, comprimidas, e continua só com `GET`.
- **Catalog in a database with history** → the cloud has no Git checkout to commit edits to → one table per catalog file plus a change log with who, when, before and after, written with the Cognito user.<br>🇧🇷 **Catálogo num banco com histórico** → na nuvem não há repositório para commitar a edição → uma tabela por arquivo do catálogo e um histórico com quem, quando, antes e depois, gravado com o usuário do Cognito.
- **Tags as a tested contract** → AI cost must join infrastructure cost → every resource carries the account's tag set, enforced by a CDK test, and the workload vocabulary equals the AWS `Workload` tag.<br>🇧🇷 **Tags como contrato testado** → o custo de IA precisa juntar com o de infraestrutura → todo recurso leva o conjunto de tags da conta, cobrado por um teste do CDK, e o vocabulário de workload é igual à tag `Workload` da AWS.
- **No conversation content, no e-mail addresses** → LGPD by design → collectors read metadata only, the help chat never logs text, and a test ensures the report contains no e-mail.<br>🇧🇷 **Nenhum conteúdo de conversa, nenhum e-mail** → LGPD por desenho → os coletores leem só metadado, o chat de ajuda nunca grava texto em log e um teste garante que o relatório não contém e-mail.

### Technical figures · Números técnicos

| Metric · Métrica | Value (snapshot of November 2026) · Valor (retrato de novembro de 2026) |
|---|---|
| Production Python code<br>🇧🇷 Código Python de produção | ~5,000 lines in 25 modules<br>🇧🇷 ~5.000 linhas em 25 módulos |
| UI<br>🇧🇷 Tela | ~4,500 lines of TypeScript, 11 pages<br>🇧🇷 ~4.500 linhas de TypeScript, 11 páginas |
| Tests<br>🇧🇷 Testes | 114 Python tests in 18 files, offline; 15 CDK tests<br>🇧🇷 114 testes Python em 18 arquivos, offline; 15 testes do CDK |
| API routes<br>🇧🇷 Rotas da API | 25 (data, catalog, accounts, refresh, auth, help chat)<br>🇧🇷 25 (dados, catálogo, contas, atualizar, login, chat de ajuda) |
| Lambdas | 3 from one image: hub 2 GB, collector 3 GB (15 min limit, concurrency 1), token renewal 256 MB<br>🇧🇷 3 da mesma imagem: hub 2 GB, coletor 3 GB (limite de 15 min, concorrência 1), renovação 256 MB |
| Full collection<br>🇧🇷 Coleta completa | ~3.5 min measured locally; 128 s on the first cloud run<br>🇧🇷 ~3,5 min medidos no local; 128 s na primeira rodada na nuvem |
| Google raw per run<br>🇧🇷 Bruto do Google por rodada | ~1.1 GB → under 300 KB (Gemini rows only, gzip)<br>🇧🇷 ~1,1 GB → menos de 300 KB (só Gemini, gzip) |
| Data at rest<br>🇧🇷 Dado guardado | raw ~65 MB; Parquet mart under 1 MB<br>🇧🇷 bruto ~65 MB; mart Parquet com menos de 1 MB |
| Mart tables<br>🇧🇷 Tabelas do mart | 4 (cost fact, usage fact, credentials, FX)<br>🇧🇷 4 (fato de custo, fato de uso, credenciais, câmbio) |
| ADRs | 12 (0001–0012)<br>🇧🇷 12 (0001 a 0012) |
| Collection window<br>🇧🇷 Janela de coleta | re-read of the last 35 days; Google from the 1st of the previous month<br>🇧🇷 releitura dos últimos 35 dias; Google desde o dia 1 do mês anterior |
| Retention<br>🇧🇷 Retenção | logs 14 days; old S3 object versions 30 days<br>🇧🇷 logs 14 dias; versões antigas no S3, 30 dias |

### Challenges solved · Desafios resolvidos

1. **A credential that can do anything in a system that should only read.** OpenAI and Anthropic admin keys have no read-only scope. Solution: a client with no write method, a hook rejecting any verb other than `GET`, errors and landing files without headers, the keys in the company vault on a path only the collector's token can read. Result: the guarantee is verified by a test, not by discipline, and the public-facing hub cannot reach the keys.<br>🇧🇷 **Credencial que pode tudo num sistema que só deveria ler.** As admin keys da OpenAI e da Anthropic não têm escopo de leitura. Solução: cliente sem método de escrita, gancho que recusa qualquer verbo diferente de `GET`, erros e pouso sem cabeçalho, as chaves no cofre da empresa numa pasta que só o token do coletor lê. Resultado: a garantia é verificada por teste, não por disciplina, e o hub, que é a parte exposta, não alcança as chaves.
2. **A network-heavy start-up inside the 10-second Lambda init phase.** Before serving, the hub reads the vault, the database and S3 over the account network, more than the init phase is meant to hold. Solution: a start-up gate that brings the server up at once with a health route while the app is assembled in a background thread, so the first real call waits only for what is missing, plus a per-phase timing log. Result: the init phase stays within the Lambda limit, and the per-phase log guides the next optimization step, the cold start.<br>🇧🇷 **Uma partida com muita rede dentro dos 10 s da fase de init da Lambda.** Antes de servir, o hub lê cofre, banco e S3 pela rede da conta, mais do que a fase de init comporta. Solução: um portão de partida que sobe o servidor na hora com uma rota de saúde enquanto a montagem corre numa thread, para a primeira chamada de verdade esperar só o que falta, e um log com o tempo de cada fase. Resultado: a fase de init fica dentro do limite da Lambda, e o log por fase orienta o próximo passo de otimização, o *cold start*.
3. **Google has no cost per key, and its export carries everything.** In Gemini, cost lands on the Google Cloud project, and the billing export brings every service of the billing account. Solution: one project per workload, the official export to BigQuery read by API, and a source filter that keeps only Gemini rows, gzipped; one day, one source when the export and the old console CSV overlap. Result: Google shows up from official data, and each run shrank from about 1.1 GB to under 300 KB with the same totals.<br>🇧🇷 **Google sem custo por chave, e um export que traz tudo.** No Gemini, o custo cai no projeto do Google Cloud, e o export de faturamento traz todos os serviços da conta. Solução: um projeto por workload, o export oficial para o BigQuery lido por API e um filtro na origem que guarda só as linhas da Gemini, comprimidas; um dia, uma fonte, quando o export e o antigo CSV do console se sobrepõem. Resultado: o Google aparece com dado oficial, e cada rodada caiu de cerca de 1,1 GB para menos de 300 KB, com os mesmos totais.
4. **From a laptop tool to a multi-user cloud service without rewriting it.** The hub wrote to YAML files in Git and read a local folder. Solution: a storage layer that mirrors an S3 prefix into `/tmp`, a catalog database that regenerates the YAML at start-up and records every edit with the user, and the cloud collection validated against the local one, day by day. Result: the same totals to the cent, with the collectors and the normalization unchanged.<br>🇧🇷 **De ferramenta de notebook a serviço multiusuário na nuvem, sem reescrever.** O hub gravava em YAML no Git e lia uma pasta local. Solução: uma camada de armazenamento que espelha um prefixo do S3 no `/tmp`, uma base de catálogo que regera os YAML ao ligar e grava cada edição com o usuário, e a coleta na nuvem validada contra a local, dia a dia. Resultado: os mesmos totais ao centavo, com coletores e normalização sem mudança.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Problem, deliverables, audience, out of scope, *crawl/walk/run* phases and practice KPIs<br>🇧🇷 Problema, entregas, público, fora do escopo, fases *crawl/walk/run* e indicadores da prática |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Principles, context, components, collection and hub-read sequences on AWS, attribution layers, cadence and structural decisions<br>🇧🇷 Princípios, contexto, componentes, sequência da coleta e da leitura no hub na AWS, camadas de atribuição, cadência e decisões estruturais |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Commands, modules, collectors and normalization, hub screens and the 25 API routes, catalog, refresh lock, help chat and manual<br>🇧🇷 Comandos, módulos, coletores e normalização, telas do hub e as 25 rotas da API, catálogo, trava do atualizar, chat de ajuda e manual |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | What each provider exposes, landing in S3, FOCUS model column by column, catalog tables, Google export, reconciliation, FX, gateways evaluated, infrastructure cost join<br>🇧🇷 O que cada provedor entrega, pouso no S3, modelo FOCUS coluna a coluna, tabelas do catálogo, export do Google, reconciliação, câmbio, gateways avaliados, cruzamento com infraestrutura |
| [05 — Infrastructure and deployment · Infraestrutura e implantação](docs/05-infraestrutura-e-deploy.md) | Serverless deployment diagram, Lambda sizing, network, images, the four CDK stacks, delivery pipeline, environments, rollout stages and cost techniques<br>🇧🇷 Diagrama de implantação *serverless*, dimensionamento das Lambdas, rede, imagens, as quatro pilhas do CDK, esteira de entrega, ambientes, etapas da implantação e técnicas de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Non-negotiable rules, read-only client, Cognito login and profiles, Vault per function, IAM, network, LGPD, key policy and leak response<br>🇧🇷 Regras inegociáveis, cliente somente leitura, login e perfis no Cognito, Vault por função, IAM, rede, LGPD, política de chaves e resposta a vazamento |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Routine, Lambda logs and alarms, *burn rate* alert rules, runbook procedures and task queue<br>🇧🇷 Rotina, logs e alarmes das Lambdas, alertas com regras de *burn rate*, procedimentos do runbook e fila de tarefas |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Rigor levels, offline and PostgreSQL tests, CDK tests, tooling, staged rollout, ADR process and conventions<br>🇧🇷 Níveis de rigor, testes offline e com PostgreSQL, testes do CDK, ferramentas, implantação por etapas, processo de ADR e convenções |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | The twelve ADRs with discarded options, trade-offs, lessons from the cloud move and next steps<br>🇧🇷 As doze ADRs com opções descartadas, trade-offs, aprendizados da ida para a nuvem e próximos passos |
| [10 — Policies and taxonomy · Políticas e taxonomia](docs/10-politicas-e-taxonomia.md) | Key policy, limits, subscriptions, shared cost, optimization and the allocation vocabulary<br>🇧🇷 Política de chaves, limites, assinaturas, custo compartilhado, otimização e o vocabulário de alocação |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/power-bi-cli-e-migracao">⬅️ 📊 <b>CLI do Power BI</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/n8n-lgpd-anonimizacao"><b>Automação LGPD</b> 🔐 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | 📍 **💸 Lens** | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
