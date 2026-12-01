# 04 — Dados e integrações

## O que cada provedor entrega (pesquisa nas documentações oficiais, outubro de 2026)

| Provedor | Fonte da verdade do custo | Custo por chave? | Custo por agente? | Limite nativo |
|---|---|---|---|---|
| OpenAI (API) | Costs API, diária | **Sim** (agrupamento por chave) | Só com uma chave por agente | Alerta e limite duro mensal por projeto |
| Anthropic (API) | Usage and Cost Analytics API, diária | **Sim** | Só com uma chave por agente | Limite de gasto por workspace |
| Google (Gemini) | Export do Cloud Billing para o BigQuery (padrão ou FOCUS) | **Não**: a chave cai no total do projeto | Só com um projeto por agente, ou labels no Vertex | Teto por projeto e budgets |
| AWS (Bedrock) | CUR 2.0 ou FOCUS do Data Exports | Por inference profile ou papel IAM | Só com um profile ou papel por agente | AWS Budgets (alerta, não trava) |
| Assinaturas de assento | Painel de admin (só planos Enterprise têm API) ou a fatura | Não se aplica | Não | Depende do plano |

Duas conclusões que moldaram o desenho:

1. **Nenhuma fonte nativa dá custo por agente, fluxo ou conversa.** Abaixo da chave, a granularidade só sai de um
   gateway ou de telemetria, e sempre como estimativa. Por isso a política é **uma chave por agente e ambiente**:
   com ela, as APIs oficiais já dão o custo por agente na OpenAI e na Anthropic.
2. **No Google a chave não separa nada.** A unidade é o projeto do Google Cloud: um projeto por workload (ou por
   agente), ou Vertex AI com labels — que admitem no máximo 1.000 valores por chave de label na vida da conta de
   faturamento, então label nunca leva pessoa nem conversa.

Outros fatos que viraram regra de coleta:

- **O dado muda depois de publicado.** A Anthropic revisa o mês até cerca de 7 dias depois de fechar; o Google
  carrega o dia ao longo do dia seguinte. O coletor relê uma janela.
- **Imposto e crédito não vêm nas APIs** da OpenAI nem da Anthropic; a fatura traz. A reconciliação os explica como
  linhas separadas.
- **Faturas Enterprise da OpenAI** emitidas a partir de abril de 2026 não detalham o custo de API; a Costs API passa
  a ser a única conta detalhada, e a fatura confere só o total.
- **O export do Google só volta ao início do mês anterior.** Ligado em novembro, cobre outubro; em dezembro, outubro
  se perde. Ligar cedo é parte da fase 0.
- **Uso em plano de assento não passa pelas APIs de desenvolvedor.** Entra como custo fixo por assento, com o uso
  medido pelos painéis de admin quando o plano tem.
- **A organização da API da Anthropic é outra que a dos planos de assento.** O plano de time dos apps de chat não
  aparece na Usage and Cost Analytics API.
- **A partição do export do Google é o dia em que o Google gravou a linha**, não o dia do uso. O uso de um dia chega
  ao longo dos dias seguintes, e o *backfill* inicial grava nas partições do mês anterior: por isso o coletor do Google
  relê desde o dia 1 do mês anterior, e a normalização usa o início do uso.

## Pipeline de dados

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph FON["Fontes oficiais, só GET   "]
        OA["OpenAI Admin API<br/>custo, uso, chaves"]
        AN["Anthropic Usage and<br/>Cost Analytics API"]
        GO["Google: export do<br/>Cloud Billing, só Gemini"]
        BCB["Banco Central<br/>PTAX"]
    end
    COL["Coletor na Lambda<br/>todas as contas,<br/>janela de 35 dias"]
    RAW[("Bruto no S3<br/>provedor, objeto, dia<br/>e manifesto")]
    subgraph ENT["Posse e entrada manual   "]
        PG[("Catálogo no PostgreSQL<br/>posse, contas, histórico")]
        CSV["CSV oficial do Google<br/>antes do export"]
        AS["Assinaturas<br/>pela fatura"]
    end
    NORM["Normalização FOCUS 1.4<br/>posse, sem_dono,<br/>um dia, uma fonte"]
    MART[("Mart Parquet no S3<br/>fatos, dimensões,<br/>procedência")]
    subgraph DST["Destinos   "]
        API["API do hub<br/>DuckDB, reais por asof"]
        REP["Relatórios e<br/>reconciliação"]
        DV["Plataforma de dados<br/>(depois, por contrato)"]
    end
    FON --> COL --> RAW --> NORM
    ENT --> NORM
    NORM --> MART --> DST
    class COL,API app
    class RAW,MART,PG dados
    class REP obs
    class OA,AN,GO,BCB,CSV,AS,DV ext
    class NORM destaque
    style FON fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style ENT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style DST fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Pouso do bruto

```
<saída>/raw/<provedor>/<objeto>/dt=AAAA-MM-DD/<arquivos da rodada>   .json, ou .json.gz no Google
<saída>/raw/<provedor>/_manifest_<run_id>.json      linhas lidas e mantidas, arquivos, marca d'água, agrupamentos recusados
<saída>/mart/*.parquet + _meta.json                 o mart e a procedência
<saída>/state/                                      quais contas têm credencial (só nomes) e o estado das rodadas
<saída>/relatorios/                                 relatórios em Markdown
```

A `<saída>` é a pasta `_saida/` fora do Git no local e um prefixo no bucket de dados do S3 na nuvem, com o **mesmo
layout**: a Lambda espelha o prefixo no `/tmp`, roda o código de sempre e sobe só o que mudou. No retrato de
novembro de 2026, o bruto somava cerca de 65 MB e o mart menos de 1 MB; o hub baixa só o mart e o estado.

O layout imita o contrato de pouso da plataforma de dados da empresa (uma pasta por objeto e por dia, um manifesto
por rodada). Se um dia a plataforma quiser carregar o Lens, é uma DAG de ingestão lá e nenhuma mudança aqui.

## O modelo de dados

O grão é declarado antes da tabela, como pede a modelagem dimensional de Kimball.

### `fct_ai_costs_daily` — o custo de IA, com dono

**Grão: um dia UTC × conta × projeto ou workspace × credencial × SKU (modelo e tipo de cobrança) × tier.** Uma linha
por tipo de token (entrada, saída, cache lido, cache escrito), não uma por chamada.

| Coluna | FOCUS 1.4 | Conteúdo |
|---|---|---|
| `billing_period_start`, `billing_period_end` | BillingPeriodStart/End | Mês da fatura |
| `charge_period_start`, `charge_period_end` | ChargePeriodStart/End | O bucket do provedor (UTC) |
| `charge_category` | ChargeCategory | `Usage` (token), `Purchase` (assento, crédito), `Tax`, `Credit`, `Adjustment` |
| `charge_class` | ChargeClass | `Correction` quando o provedor revisa um dia já lido |
| `charge_description` | ChargeDescription | A linha de cobrança do provedor |
| `service_provider_name`, `host_provider_name`, `invoice_issuer_name` | idem | Diferem quando o modelo de um provedor roda na nuvem de outro |
| `service_name`, `service_category` | idem | Ex.: Gemini API, AI and Machine Learning |
| `billing_account_id`, `billing_account_name` | idem | Organização ou conta de faturamento |
| `sub_account_id`, `sub_account_name` | SubAccountId/Name | Projeto ou workspace |
| `resource_id`, `resource_name` | ResourceId/Name | Id público e nome da credencial (vazio no Google) |
| `sku_id` | SkuId | `<modelo>:<tipo de token>:<tier>` |
| `consumed_quantity`, `consumed_unit` | idem | Tokens ou requisições |
| `pricing_quantity`, `pricing_unit` | idem | Como o provedor cobra (por milhão de tokens) |
| `list_cost` | ListCost | Preço de tabela |
| `billed_cost` | BilledCost | **O que vai para a fatura**; a soma do mês bate com ela |
| `effective_cost` | EffectiveCost | Com desconto e compromisso amortizado |
| `contracted_cost` | ContractedCost | Preço negociado, quando houver contrato |
| `billing_currency` | BillingCurrency | A moeda da fatura (dólar ou real) |
| `x_workload`, `x_agent_id`, `x_bu`, `x_team`, `x_owner`, `x_environment`, `x_use_case` | extensão `x_` | A posse, vinda do catálogo; `sem_dono` quando não casa |
| `x_allocation_method` | extensão | `credential` (o provedor deu por chave), `sub_account` (só por projeto), `proportional` (rateio escrito na política), `period_days` (manual rateado por dia) |
| `x_model`, `x_token_type` | extensão | Modelo e tipo de token decompostos da linha de cobrança, para o hub agrupar sem reparsear o SKU |
| `x_origin`, `x_source_period_*` | extensão | API ou manual, e o período original do dado manual |
| `x_source_endpoint`, `x_run_id`, `x_loaded_at` | extensão | A procedência |

Por dentro, `snake_case`, como a plataforma de dados; para quem consome FOCUS puro (uma ferramenta de FinOps de
mercado), uma view renomeia para `PascalCase`. Quando o FOCUS 1.5 trouxer colunas de modelo e de token, a tabela
ganha essas colunas e o `sku_id` continua igual.

### Demais tabelas

| Tabela | Grão | Para quê | Estado |
|---|---|---|---|
| `fct_ai_usage_daily` | Dia × tipo de uso × projeto × credencial × modelo × batch × tier | Tokens de entrada, saída, cache lido e cache escrito, e número de requisições; base da taxa de acerto do cache | Existe |
| `dim_ai_credentials` | Uma linha por credencial | Projeto, tipo e nome do dono no provedor (pessoa ou conta de serviço), criação, último uso, se está no catálogo, posse e marcas de política | Existe |
| `dim_exchange_rates` | Um dia útil | PTAX de fechamento | Existe |
| `fct_ai_seats_monthly` | Mês × plano × conta | Assentos contratados, ativos, custo | Planejada |
| `dim_ai_agents`, `dim_workloads` | Item do catálogo, com histórico | Quem é dono de quê, e desde quando | Planejada |
| `ai_price_list` | Provedor × modelo × tipo de token × tier × vigência | Estimar o que só tem uso, prever, comparar modelos, acusar preço novo | Planejada |
| `rpt_ai_reconciliation_monthly` | Provedor × conta × mês | Coletor contra fatura, com a diferença absoluta e percentual | Planejada |
| `rpt_ai_model_deprecations` | Modelo em uso × data de desligamento | A troca que vem, com o substituto | Planejada (no retrato, calculada no hub) |

### O catálogo no banco

O que se digita no hub mora numa **base PostgreSQL própria do Lens**, numa instância compartilhada com outras
aplicações de pouca demanda da área de dados (ver [05 — Infraestrutura e implantação](05-infraestrutura-e-deploy.md)). O custo coletado continua no S3 em Parquet: são
milhares de linhas gravadas uma vez por dia e lidas em análise.

| Tabela | O que guarda |
|---|---|
| `catalog_workloads`, `catalog_agents`, `catalog_credentials`, `catalog_providers`, `catalog_subscriptions` | Uma linha por item, na ordem do arquivo, com os campos e os comentários de cada campo (fonte e data do valor) |
| `catalog_changes` | Cada mudança: quando, quem (o usuário do Cognito), a tabela, o item, o antes e o depois. É o que o histórico do Git dava |
| `refresh_state` | Quando o botão Atualizar libera de novo, gravado com escrita condicional |
| `refresh_status` | O andamento da rodada, passo a passo, gravado pelo coletor |

- **Os leitores do catálogo não mudaram:** ao ligar, a função gera os YAML a partir do banco, e cada edição volta ao
  banco. A ida e volta YAML → banco → YAML devolve os arquivos iguais, com os comentários (há teste para isso).
- **A migração foi única:** os 44 itens dos YAML do repositório entraram nas tabelas, conferidos item a item.
  Depois disso, o banco é a fonte.
- **Nunca entra no banco:** segredo e conteúdo de prompt ou de resposta.
- **O mesmo SQL roda no SQLite e no PostgreSQL**, para os testes rodarem sem rede e, quando há um PostgreSQL 17
  local, contra o banco de verdade.

## O export do Google: o que vem e o que fica

O Google não tem uma API de custo como a da OpenAI: o custo sai do **export de faturamento** que o próprio Google
grava no BigQuery, ligado para o Lens em novembro de 2026. O export traz **todos os serviços de toda a conta de
faturamento**, não só os de IA, em duas tabelas: a padrão (projeto, serviço, SKU e hora) e a detalhada (a mesma
coisa, aberta por recurso).

| Medida (rodadas de novembro de 2026, janela de ~50 dias) | Antes do filtro | Depois do filtro |
|---|---|---|
| Tabelas lidas | Padrão e detalhada | Só a padrão |
| Linhas | ~627 mil (a detalhada era 88% do volume, e a normalização nunca a usou) | ~89 mil lidas, ~6,4 mil guardadas (7%) |
| Bruto gravado | ~1,1 GB em JSON | ~277 KB em JSON comprimido |
| Parte que virava custo de IA | ~1% do que se baixava | Só a Gemini fica |
| Custo do Google no mart | — | Igual ao de antes, centavo a centavo |

- A tabela detalhada não traz nem a chave da Gemini (o nome do recurso vem vazio), então não acrescentava nada à
  atribuição.
- O que se perde é a visão do que não é IA na conta do Google, e um serviço de IA do Google que não seja Gemini não
  apareceria no Lens; a normalização avisa se a Gemini sumir do export. Nenhum outro serviço de IA do Google tinha
  custo no período medido.
- Sem o filtro, a coleta diária somaria dezenas de GB por mês no S3 e no tráfego pelo Transit Gateway.
- **Um dia, uma fonte:** o export assume os dias que já cobre por inteiro (até a véspera da última gravação); nos
  dias anteriores ao export, vale o rateio do CSV oficial do console, marcado como manual. O *backfill* do export
  terminou e cobriu o mês anterior inteiro, e o CSV deixou de ser usado nesse período.

## Reconciliação: três conferências

1. **Por dentro do provedor.** A soma das chaves de um projeto é igual ao custo do projeto, no mesmo dia. O coletor
   da OpenAI já busca os dois cortes, e o relatório confere.
2. **Contra a fatura.** O mês fechado do coletor contra a fatura de cada conta, com tolerância definida no primeiro
   fechamento. OpenAI em mês UTC; Anthropic só depois de 7 dias do fim do mês; imposto e crédito explicados em
   linhas próprias.
3. **Uso × preço.** Tokens × tabela de preços contra o custo do provedor. Diferença grande quer dizer preço novo, SKU
   novo ou modelo trocado por alias — isso vira **alerta, não correção silenciosa**.

## Câmbio

O total em reais usa a **PTAX** do Banco Central, pela API aberta (sem chave), uma cotação de fechamento por dia
útil. A junção é *asof*: cada dia de custo usa a última cotação disponível até aquele dia, e a tela diz de que dia
é. Cada linha do mart fica na moeda da fatura; a conversão acontece só na leitura.

## Calendário de desligamento de modelos

Uma lista curada das páginas de desligamento dos provedores (com o substituto indicado por eles) é cruzada com os
modelos que aparecem no custo e no uso dos últimos 30 dias. Modelo que desliga em breve vira alerta de atenção; o que
já desligou e ainda aparece é crítico. Quem usa cada modelo sai do coletor (uso por modelo e por chave), não de
varredura de código. Toda troca forçada é chance de escolher o modelo do tamanho certo.

## Gateways avaliados (para a fase 3)

Todos calculam custo pela própria tabela de preços, ou seja, **estimativa**. O valor que fecha com a fatura é o do
provedor.

| Gateway | Roda no Kubernetes | Orçamento por chave | Desligar o texto |
|---|---|---|---|
| LiteLLM | Sim (chart Helm), núcleo MIT | Sim, por chave, time e tag | Existe a opção, mas havia bug aberto em que o texto seguia nos *spend logs* |
| Portkey | Gateway aberto em Docker; Kubernetes só no enterprise | Enterprise e parte do plano pago | Não confirmado na documentação |
| Cloudflare AI Gateway | Não (gerenciado) | Por gateway | Por cabeçalho |
| Helicone | Docker; Helm no enterprise | Não confirmado | Não confirmado |
| Kong AI | Sim | Limite por custo só no Enterprise | Por configuração de log |

## Metadado por chamada (fase 3)

O padrão escolhido é o das convenções semânticas de GenAI do OpenTelemetry (`gen_ai.*`: tokens de entrada, saída,
cache e raciocínio; provedor; id do agente; id da conversa), que ainda não tem atributo de custo. O Lens pedirá no
mínimo `workload`, `agent` e `environment` iguais aos do catálogo, `bu` quando o sistema sabe, e `conversation_id`
como id interno ou hash — **nunca** e-mail, telefone ou nome.

## Cruzamento com o custo de infraestrutura (fase 2)

| Parcela | Fonte | Chave de junção |
|---|---|---|
| IA | O Lens | `x_workload` |
| AWS | Cost Explorer pela tag `Workload` e pelo pool de nós | O valor da tag `Workload` (o vocabulário de workload do Lens é o mesmo, de propósito) |
| Warehouse | Créditos por tag de consulta e por warehouse | A definir (a tag de consulta tem a unidade de negócio, não o workload) |
| Mensageria | WhatsApp e e-mail em reais | O sistema que envia |

O **custo unitário** divide o total pelo volume do negócio (conversas atendidas, leads, alunos ativos, redações
corrigidas), com o denominador vindo do produto de dados, apresentado como faixa (p50 e p95) e com um critério de
qualidade combinado com o dono.
