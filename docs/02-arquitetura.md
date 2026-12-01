# 02 — Arquitetura

Retrato de novembro de 2026, com o Lens em produção na AWS. A infraestrutura em si (serviços, dimensionamento,
rede, CDK e esteira) está em [05 — Infraestrutura e implantação](05-infraestrutura-e-deploy.md).

## Seis princípios

1. **A fatura é a régua.** O custo vem do faturamento oficial de cada provedor. Tudo o que é estimativa (tabela de
   preços, gateway, telemetria) é **rateado dentro** desse custo, nunca somado por fora.
2. **A posse mora no catálogo.** O provedor diz o que existe; o catálogo diz de quem é. O que não casa é
   **sem dono**, à vista, e não some num "outros".
3. **O bruto fica como veio.** A resposta da API é guardada sem regra nenhuma, com a procedência (endpoint,
   parâmetros, hora, execução). Recalcular é sempre possível. A única exceção consciente é o export do Google,
   filtrado na Gemini na origem; a resposta inteira continua no BigQuery da empresa, relível a qualquer hora.
4. **Metadado, nunca texto.** Tokens, modelo, chave, custo, hora. O conteúdo das conversas não entra em lugar
   nenhum.
5. **Independente agora, pronto para integrar depois.** Nomes e formatos seguem a plataforma de dados da empresa
   (inglês, `snake_case`, pouso por data com manifesto) e o padrão FOCUS.
6. **Nada ligado parado.** O uso é de minutos por dia: a tela e a API acordam quando alguém abre o hub, e a coleta
   liga, grava e desliga.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph PROV["Provedores (somente GET)   "]
        OA["OpenAI<br/>Admin API"]
        AN["Anthropic<br/>Cost API"]
        GO["Google<br/>export de faturamento"]
        BCB["Banco Central<br/>PTAX"]
        AS["Assinaturas<br/>fatura, manual"]
    end
    subgraph LENS["Lens na AWS   "]
        C["Coletor<br/>bruto + procedência"]
        N["Normalização<br/>FOCUS 1.4"]
        K[("Catálogo<br/>PostgreSQL")]
        API["Hub<br/>API + tela"]
    end
    subgraph OUT["Quem usa   "]
        P["Pessoas com login<br/>admin e leitor"]
        AL["Alertas no hub"]
        DV["Plataforma de dados<br/>(depois, por contrato)"]
    end
    PROV -->|"diário e sob demanda"| C
    C --> N
    K --> N
    N --> API
    API --> P
    API --> AL
    N -.-> DV
    class P canal
    class C,API app
    class K dados
    class AL obs
    class OA,AN,GO,AS,BCB,DV ext
    class N destaque
    style PROV fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style LENS fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style OUT fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O AWS Bedrock está previsto no desenho (CUR 2.0 ou FOCUS do Data Exports) e entra quando houver uso. As assinaturas
de assento entram pelo catálogo, com a fatura citada, porque os planos usados não têm API de custo.

## Componentes

| Componente | Responsabilidade | Detalhe |
|---|---|---|
| Cliente HTTP somente leitura | Toda chamada a provedor | Não tem método de escrita e, num gancho antes do envio, recusa qualquer requisição que não seja `GET`. Repete em 429 e 5xx com espera exponencial. A mensagem de erro traz caminho e corpo, **nunca cabeçalhos**. TLS com os certificados do sistema operacional (a rede corporativa inspeciona TLS) |
| Credenciais | Ler cada segredo pelo nome | Na nuvem, lê o token de serviço do SSM, renova-o e lê a pasta do Vault da própria função uma vez por processo; localmente, o cofre do sistema operacional (`keyring`) com os **mesmos nomes**. O código não muda entre os dois |
| Pouso (landing) | Gravar o bruto | Uma pasta por provedor, objeto e dia (`dt=AAAA-MM-DD`), um manifesto por rodada com linhas, arquivos e marca d'água; nunca grava cabeçalho; lê `.json` e `.json.gz` |
| Pasta de saída no S3 | Dar à Lambda um disco que dura | Espelha um prefixo do S3 no `/tmp`: baixa o que a função precisa, roda o mesmo código e sobe só o que é novo ou mudou (por MD5). O hub baixa só o mart e o estado |
| Coletores | Inventário, custo e uso | OpenAI (Admin API), Anthropic (Usage and Cost Analytics API), Google (export do Cloud Billing no BigQuery, só as linhas da Gemini) e PTAX; cada um aceita a conta como parâmetro, para várias contas por provedor |
| Atualizar | Uma rodada completa | Roda um coletor por conta com credencial, a PTAX e a normalização, e relê os últimos 35 dias (o Google, desde o dia 1 do mês anterior). Grava o andamento passo a passo |
| Normalização | O mart | Lê **todas** as rodadas (a mais nova manda só nos dias da janela dela), o catálogo e os dados manuais; escreve Parquet (`fct_ai_costs_daily`, `fct_ai_usage_daily`, `dim_ai_credentials`, `dim_exchange_rates`) e um arquivo de procedência |
| Catálogo | A posse | Na nuvem, tabelas no PostgreSQL com histórico de mudanças; a função gera os YAML a partir do banco ao ligar, e cada edição volta ao banco com o usuário. Localmente, os YAML do repositório |
| API do hub | Consultas e edições | FastAPI; abre o mart com DuckDB a cada consulta; converte para reais com junção *asof* contra a PTAX; edita o catálogo e as contas; dispara o Atualizar |
| Login | Quem entra e o que pode | Cognito por trás da API: a senha vai ao Cognito, a sessão fica num cookie, cada chamada confere o token. Desligado no local |
| Hub | A tela | React 19, Vite, Tailwind 4, Recharts, TanStack Query; tokens e componentes do design system da plataforma de atendimento (ver `descoflow-atendimento-omnichannel-ia` neste portfólio) |
| Ajuda | Autoatendimento | Manual em PDF gerado a partir de uma fonte única, e um chat que responde só pelo manual, com um modelo pequeno travado |
| Relatórios | Leitura de uma rodada | Projetos, chaves com as marcas de higiene, custo por projeto, chave, linha e dia, tokens por modelo, cobertura de dono, conferência entre os dois cortes de custo |
| Calendário de desligamento | Modelos que vão sair do ar | Lista lida nas páginas dos provedores, cruzada com os modelos que aparecem no custo e no uso dos últimos 30 dias |

## Fluxo de uma coleta

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Gatilho
        participant G as Agenda 06:00 ou Atualizar
    end
    box rgb(220,252,231) Coleta
        participant C as Lambda do coletor
    end
    box rgb(254,226,226) Segredos
        participant V as Vault
    end
    box rgb(254,243,199) Dados
        participant S as S3
        participant DB as PostgreSQL
    end
    box rgb(245,245,244) Provedores
        participant P as APIs oficiais
    end
    G->>C: invoca, sem repetição
    C->>V: admin keys (token da função)
    C->>S: pasta de saída para o /tmp
    C->>DB: catálogo em YAML
    loop cada conta de cada provedor, e a PTAX
        C->>P: GET inventário, custo, uso
        Note over C,P: recua o agrupamento só em 400
        P-->>C: páginas
        C->>C: bruto como veio + manifesto
        C->>DB: andamento do passo
    end
    C->>C: normalização FOCUS
    C->>S: sobe só o que mudou
    C->>DB: fim (ok ou erro)
    Note over C: erro em um passo: a função falha e o alarme avisa
```

O botão **Atualizar** passa antes por uma trava: a API grava no banco, com escrita condicional, quando o botão libera
de novo (5 minutos), e só então invoca o coletor. Duas abas, duas pessoas ou duas Lambdas clicando juntas não furam a
trava, e ela segue fechada enquanto a coleta roda. Uma edição no catálogo dispara só a normalização, para a posse nova
aparecer sem nova coleta.

## Fluxo de leitura no hub

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Usuário
        participant B as Navegador
    end
    box rgb(226,232,240) Borda
        participant CF as CloudFront
    end
    box rgb(220,252,231) API
        participant H as Lambda do hub
    end
    box rgb(254,226,226) Identidade
        participant CG as Cognito
    end
    box rgb(254,243,199) Dados
        participant M as Mart no S3
    end
    B->>CF: POST /api/auth/login
    CF->>H: assinado (OAC)
    H->>CG: usuário e senha
    CG-->>H: tokens
    H-->>B: cookie httpOnly
    B->>CF: GET /api/overview
    CF->>H: assinado
    H->>H: confere o token
    H->>M: mart espelhado no /tmp
    H->>H: DuckDB, asof com a PTAX
    H-->>B: JSON, moeda de origem e reais
```

A tela manda o hash SHA-256 do corpo em `POST` e `PUT`, que a assinatura do CloudFront exige; a sessão vai num cookie
`httpOnly` e `Secure`; cada chamada confere assinatura, emissor, cliente e validade do token; o hub reconfere a cada
30 s se outra função refez o mart ou editou o catálogo; e a resposta traz a moeda de origem e os reais com a data da
PTAX.

Na primeira chamada depois de parada, a função sobe o servidor na hora e monta o hub (cofre, banco e mart) numa
thread; a rota de saúde responde de imediato para o Lambda Web Adapter, e a primeira chamada de verdade espera só o
que falta (ver [09 — Decisões e aprendizados](09-decisoes-e-aprendizados.md)).

## Três camadas de atribuição

| Camada | Pergunta | De onde vem | Fase |
|---|---|---|---|
| 1. Nativa | Qual conta, projeto ou workspace e chave gastou | O provedor: custo por chave na OpenAI e na Anthropic; por projeto no Google | 1 |
| 2. Catálogo | De que agente, workload, unidade de negócio e time é a chave | O catálogo, com histórico | 1 e 2 |
| 3. Por chamada | De que conversa, cliente ou unidade é cada chamada de um agente que serve várias | Metadado por chamada, de um gateway ou ferramenta de observabilidade de LLM | 3 |

A camada 3 **rateia** o custo da camada 1 pela proporção de tokens; ela não cria dinheiro. Se o gateway estima um
valor e a chave custou outro no provedor, a conversa recebe a sua fração do valor do provedor. Quando a camada 1 não
separa (chave compartilhada; Google por projeto com vários agentes), o custo fica no nível que se sabe e é marcado
como tal; não se inventa rateio sem regra escrita na política.

## Cadência e releitura

O dado dos provedores muda depois de publicado. O coletor nunca lê só "ontem": relê uma janela e a normalização
substitui o que mudou.

| Fonte | Bucket | Atraso do provedor (pela documentação) | Releitura em cada rodada |
|---|---|---|---|
| OpenAI | 1 dia (UTC) | não confirmado na documentação | Últimos 35 dias |
| Anthropic | 1 dia | até ~4 h, às vezes 24 h; o mês muda até ~7 dias depois de fechar | Últimos 35 dias, em janelas de até 31 dias por chamada |
| Google | 1 dia | até 24 h, carga ao longo do dia | Desde o dia 1 do mês anterior (o *backfill* do export grava nas partições do mês anterior) |
| PTAX | dia útil | — | Do ano até a data |
| Assinaturas | 1 mês | — | O mês, pela fatura |

A primeira rodada de uma conta traz o histórico desde o início do ano. Todos os buckets são em **UTC**, como a fatura;
hora de São Paulo só em coluna `_at_brt`. A coleta agendada roda às 06:00 de Brasília.

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph LOCAL["Desenvolvimento: máquina local   "]
        T["uv + uvicorn<br/>ou Docker compose"]
        KR["Cofre do SO<br/>Docker secrets"]
        S[("_saida/ e catálogo<br/>YAML no repositório")]
    end
    subgraph NUVEM["Produção: conta AWS dedicada   "]
        CF["CloudFront + S3<br/>a tela"] ~~~ S3[("S3<br/>bruto e mart")]
        L["Lambdas<br/>hub, coletor, renovação"] ~~~ PG[("PostgreSQL<br/>catálogo")]
        VA["Vault + Cognito"]
    end
    LOCAL -->|"mesmo código, mesma imagem de dados"| NUVEM
    class T,L app
    class S,S3,PG dados
    class CF infra
    class KR,VA seg
    style LOCAL fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style NUVEM fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

| Item | Local | Produção (desde novembro de 2026) |
|---|---|---|
| Código | `lens/` (Python) e `hub/` (React) no mesmo repositório | O mesmo, em duas variantes de uma imagem de Lambda |
| Execução | Linha de comando ou botão Atualizar no hub local | Agenda às 06:00 e botão Atualizar com trava, na Lambda do coletor |
| Dado | `_saida/` local, fora do Git | S3 com o mesmo layout e manifesto, espelhado no `/tmp` |
| Catálogo | YAML no repositório, editado pelo hub e revisado no `git diff` | Tabelas no PostgreSQL com histórico de quem mudou o quê |
| Tela | Local, sem login | CloudFront, login no Cognito, perfis `admin` e `leitor` |
| Segredos | Cofre do SO (ou Docker secrets no container) | Vault, uma pasta e um token por função |

A fundação (outubro de 2026) previa um pod no Kubernetes da área com CronJob e login Google; a decisão de novembro de
2026 trocou esse caminho pelo desenho sem servidor ligado. O motivo e as opções estão em
[09 — Decisões e aprendizados](09-decisoes-e-aprendizados.md).

## Decisões estruturais

| Decisão | Alternativa descartada | Motivo |
|---|---|---|
| Repositório próprio, independente da plataforma de dados | DAG e card no orquestrador existente | Começar já, sem depender do rigor e do ritmo de um sistema de produção com consumidores; o formato de pouso torna a integração futura uma carga, sem mudança aqui |
| Faturamento oficial como verdade | Tokens × tabela de preços | O cálculo por tabela erra com desconto, cache, batch, tier, preço novo e alias que muda de modelo |
| FOCUS 1.4 em `snake_case` + view em `PascalCase` | Esquema próprio ou FOCUS em `PascalCase` | Compatível com ferramentas de FinOps e com o padrão de nomes da plataforma de dados |
| Python no servidor, React na tela | Tudo em TypeScript; ferramenta de BI pronta | Coletores e normalização já são Python; DuckDB lê Parquet sem banco para operar; a tela segue o design system interno |
| DuckDB sobre Parquet para o custo | Postgres ou warehouse para tudo | Milhares de linhas gravadas uma vez por dia e lidas em análise: é o que o Parquet faz bem e barato |
| PostgreSQL só para o que se digita, numa instância compartilhada com outras aplicações de pouca demanda | Catálogo em YAML na nuvem; DynamoDB | Na nuvem não há repositório para commitar; o banco aceita escrita concorrente, guarda o histórico e é o padrão da casa; a instância compartilhada reduz custo e simplifica a manutenção |
| Lambda + CloudFront + Cognito | Pod no Kubernetes da área; Fargate 24 h com balanceador; EC2 pequena | O uso é de minutos por dia; as outras opções ficam ligadas 24 h, e o Kubernetes dividiria o cluster de um sistema de atendimento |
| Gateway de IA só na fase 3 | Gateway desde o início | Gateway entra no caminho de toda chamada; o "ver" sai já com uma chave por agente |
