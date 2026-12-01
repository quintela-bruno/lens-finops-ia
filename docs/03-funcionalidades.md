# 03 — Funcionalidades

Catálogo do que existe no retrato de novembro de 2026, com o Lens em produção na AWS, e do que está
especificado para depois.

## Linha de comando (desenvolvimento local)

| Comando (forma) | O que faz |
|---|---|
| `python -m lens.collectors.openai [--desde --ate --conta]` | Rodada completa da OpenAI pela Admin API: inventário, custo e uso; janela padrão de 90 dias |
| `python -m lens.collectors.anthropic [--desde --ate --conta]` | Rodada da Anthropic pela Usage and Cost Analytics API e pelo inventário da organização |
| `python -m lens.collectors.google [--desde --ate --conta]` | Conta de faturamento, projetos e o export do Cloud Billing no BigQuery, só as linhas da Gemini |
| `python -m lens.collectors.ptax [--desde --ate]` | Cotação de fechamento do dólar (PTAX) no Banco Central, do ano até a data |
| `python -m lens.normalize` | Monta o mart FOCUS em Parquet juntando todas as rodadas, o catálogo e os dados manuais |
| `uvicorn lens.api:app` | Sobe a API do hub e serve a tela compilada, sem login |
| `python -m lens.docker_up` | Constrói a imagem e sobe o hub no Docker, entregando as credenciais do cofre local como Docker secrets |
| `python -m lens.manual.capture` e `build` | Tira os prints do hub no ar (Playwright) e gera o manual em PDF, HTML e Markdown, e a base do chat de ajuda |

`--conta` escolhe a conta quando o provedor tem mais de uma; sem ela, roda a primeira.

## Funções na nuvem

| Função | Entrada | O que faz |
|---|---|---|
| Hub | Pedidos HTTP pelo CloudFront | A mesma API do local, com o catálogo no banco e o mart do S3; login, edição, Atualizar e chat |
| Coletor, `coleta` | Agenda das 06:00 ou botão Atualizar | Baixa a pasta de saída, roda os coletores de todas as contas, a PTAX e a normalização, anota quais contas têm credencial (só nomes) e sobe o que mudou |
| Coletor, `normalize` | Edição do catálogo no hub | Só refaz o mart, para a posse nova aparecer sem nova coleta |
| Renovação | Agenda das 07:00 | Renova os tokens de serviço do cofre do hub e do coletor |
| Criação da base | Uma única vez, em Lambda temporária | Cria os papéis, a base e as tabelas e migra o catálogo dos YAML, conferindo item a item; idempotente |

## Módulos

| Módulo | Função |
|---|---|
| `client` | Cliente HTTP somente `GET`, com trava dupla, retentativa com espera exponencial em 429 e 5xx, erros sem cabeçalho |
| `credentials` | Lê cada segredo pelo nome: do Vault (token do SSM, renovação ao ligar, uma leitura por processo) ou do cofre do SO; grava o arquivo de presença de credenciais |
| `landing` | Pouso por provedor, objeto e dia, com manifesto por rodada; lê `.json` e `.json.gz` |
| `storage` | Pasta de saída espelhada entre o S3 e o `/tmp`, subindo só o que mudou (MD5) |
| `accounts` e `account_setup` | As contas de cada provedor e o cadastro de conta nova, testado com um `GET` antes de guardar |
| `catalog`, `catalog_edit` e `catalog_db` | Leitura do catálogo; edição com campos permitidos, recusa de valor com cara de segredo e comentários preservados; tabelas no banco, histórico e a trava do Atualizar |
| `refresh` | A rodada completa do botão Atualizar, passo a passo, com a trava de 5 minutos |
| `collectors.openai`, `.anthropic`, `.google`, `.ptax` | Um coletor por fonte, todos sobre o cliente somente `GET` |
| `normalize` | Conversão para FOCUS, junção das rodadas, posse pelo catálogo, rateio diário do manual, dimensões de credenciais e de câmbio |
| `deprecations` | Calendário de desligamento de modelos e a regra de casamento por prefixo |
| `reports.openai` | Relatório em Markdown de uma rodada, com higiene de chaves e cobertura de dono |
| `api` | Rotas do hub sobre o mart, o catálogo e a fila |
| `auth` | Login pelo Cognito, sessão em cookie, conferência do token e perfis |
| `help_chat` | O chat de ajuda em *streaming*, sem guardar conversa |
| `lambda_app` | As três funções, o portão de partida do hub e a criação única da base |
| `manual` | Prints automáticos e geração do manual |

### Coletor da OpenAI

- **Inventário:** projetos (inclusive arquivados), pessoas da organização, chaves da organização e, por projeto,
  chaves e contas de serviço. O dono de cada chave é lido do provedor (pessoa ou conta de serviço).
- **Custo diário em dois cortes** — por projeto e linha de cobrança, e por chave — que **têm de somar o mesmo
  total**. É a primeira conferência de reconciliação, feita sem fatura.
- **Uso diário** por projeto, chave e modelo, para cada tipo de uso.
- **Agrupamento adaptativo:** a documentação não diz quais combinações de `group_by` cada rota aceita. O coletor
  tenta da mais fina para a mais grossa, recua **só** em HTTP 400 e anota no manifesto o que a API recusou.
- **Nada é somado no coletor:** ele grava o bruto; quem lê é o relatório e a normalização.

### Coletor da Anthropic

- **Inventário:** a organização, os workspaces (inclusive o padrão e os arquivados), as chaves de API e as pessoas.
- **Custo e uso por dia** por chave, workspace, modelo, produto e tier, partidos por tipo de custo e de token.
- A API aceita até 31 dias por chamada, então a janela é cortada em pedaços; quando o dado atualiza no meio da
  paginação, o cursor expira (HTTP 410) e a página recomeça.
- A organização da API é diferente da organização dos planos de assento: o uso dos apps de chat não aparece ali.

### Coletor do Google

- Lê a conta de faturamento, os projetos e o **export do Cloud Billing no BigQuery**, partição a partição pela API de
  dados da tabela, **sem SQL**: continua só `GET`, e o esquema da tabela vai junto no bruto.
- Lê só a tabela padrão do export e guarda **só as linhas da Gemini**, comprimidas; o manifesto registra quantas
  linhas foram lidas e quantas ficaram.
- A partição é o dia em que o Google gravou a linha, não o dia do uso; por isso a releitura começa no dia 1 do mês
  anterior, e a normalização usa o início do uso.

### Normalização

- O custo é o do provedor; **nada é recalculado por tabela de preços**.
- Junta **todas** as rodadas de cada conta; a mais nova manda só nos dias da janela dela, para uma releitura curta
  não apagar o histórico.
- A posse vem do catálogo; o que não casa recebe `sem_dono`.
- **Um dia, uma fonte** no Google: o export assume os dias que já cobre por inteiro; nos dias anteriores ao export,
  vale o rateio do CSV oficial do console, marcado como manual. O valor de período de um dado manual vira linhas por
  dia, com `x_allocation_method = period_days` e o período original em colunas de procedência.
- Do Google, o modelo e o tipo de token saem do texto do SKU (com o rótulo do modelo como reserva); a normalização
  avisa se a Gemini sumir do export.
- Cada moeda fica como na fatura (dólar na OpenAI e na Anthropic, real no Google). A conversão é do hub, com a
  cotação do dia dita junto.
- A linha de cobrança da OpenAI é decomposta em modelo e tipo de token para formar o `sku_id`.

## Hub

### Telas

| Tela | O que mostra |
|---|---|
| Visão geral | Custo do mês em reais pela PTAX (com a data da cotação), comparação com o mês anterior no mesmo dia, projeção do mês pelo ritmo, cobertura de dono, custo por dia e por provedor, top de workloads, de projetos e de modelos |
| Provedores | Um cartão por conta de cada provedor, na moeda da fatura e em reais, com o estado da credencial; **Adicionar conta** |
| OpenAI | Projetos (mês atual e anterior) e modelos (custo e tokens) |
| Google | Custo por projeto, modelo, SKU e mês, com a marca "manual" no que vem do CSV |
| Chaves | As chaves de todos os provedores (no Google, o projeto) numa tabela com filtro por coluna e exportação em CSV: dono no provedor, último uso, custo do mês e de 90 dias, tokens e requisições, e as marcas da política |
| Detalhe da chave | Série diária, modelos e picos de uma chave; **Identificar dono** |
| Catálogo | Workloads, agentes, credenciais, provedores e assinaturas, **editáveis** pelo perfil `admin`; **Adicionar agente e sistema** |
| Alertas | Em três gravidades (crítico, atenção, informação), cada um com o custo do mês afetado e a tarefa da fila: modelo que desliga em breve ou já desligou e ainda aparece, chaves sem dono, de pessoa, sem uso ou nunca usadas, provedor não conectado, fonte ainda manual, export do Google carregando ou parado, agentes a confirmar |
| Fila | As tarefas abertas, por frente |
| Entrar | Login, troca obrigatória da senha temporária no primeiro acesso e Sair no topo |
| Usuários | Só para `admin`: cria usuários e escolhe o perfil |

Em todo cartão há um ícone de informação que explica o número. Toda tela que soma dado manual o mostra com a marca
"manual".

### Botões que escrevem

| Botão | Local | Na nuvem |
|---|---|---|
| **Atualizar** | Roda os coletores em segundo plano e grava em `_saida/` | Pega a trava de 5 minutos no banco e invoca o coletor; a tela mostra "Coletando…" e depois a contagem até liberar, igual para todos |
| **Identificar dono**, **Adicionar agente e sistema**, edição do catálogo | Grava nos YAML do repositório, preservando os comentários, e refaz o mart | Grava nas tabelas do catálogo com o usuário do Cognito no histórico, e dispara só a normalização |
| **Adicionar conta** | Testa a credencial com um `GET`, guarda no cofre local e grava a conta | Grava a conta com o estado "esperando o segredo"; uma pessoa grava a credencial no Vault com o nome que a tela mostra. O hub nunca recebe nem guarda segredo na nuvem |

Toda edição aceita só os campos documentados e **recusa valor com cara de segredo** (prefixos conhecidos de chaves da
OpenAI, da Anthropic e do Google, chave privada, JWT).

### Ajuda

O **?** ao lado do sino oferece duas coisas:

- **Manual em PDF**, gerado de uma fonte única em YAML: o Playwright tira os prints do hub no ar e mede onde fica cada
  botão para o destaque; o gerador monta o PDF em folhas A4 de tamanho fixo (o índice sabe o número de cada página) e
  para quando um texto não cabe. Antes de cada print, e-mails e nomes de pessoas viram exemplos.
- **Chat de ajuda**, que responde só pelo manual, em *streaming*. O modelo é um "nano" **datado e travado no código**,
  sem raciocínio, porque explicar o manual é tarefa simples e o alias poderia trocar de modelo sozinho. O manual
  inteiro vai no prompt de sistema e aproveita o cache de prompt do provedor. Usa uma chave de projeto própria, não a
  admin key dos coletores. Nada da conversa é guardado nem vai para log: só tokens, custo e tempo. Há um limite de
  taxa para o hub inteiro.

### Rotas da API

| Rota | Função |
|---|---|
| `GET /api/health` | Saúde, pública, para o Lambda Web Adapter |
| `POST /api/auth/login`, `POST /api/auth/new-password`, `POST /api/auth/logout`, `GET /api/auth/me` | Login, troca de senha, saída e quem está logado (só com o login ligado) |
| `POST /api/auth/users` | Cria usuário no Cognito (só `admin`) |
| `GET /api/meta` | Procedência do mart: quando foi montado, de quais rodadas |
| `GET /api/overview?month=` | Totais, projeção, cobertura, série diária e rankings do mês |
| `GET /api/costs?group_by=&provider=&from=&to=` | Custo em reais, em dólar e na moeda nativa, agrupado pela dimensão escolhida, com a origem (API ou manual) |
| `GET /api/openai/projects`, `/models`, `/keys` | Projetos, modelos e chaves da OpenAI |
| `GET /api/google` | Projetos, modelos, SKUs e meses do Google, com o período ainda manual |
| `GET /api/keys` e `GET /api/keys/{id}` | Chaves de todos os provedores e o detalhe de uma chave |
| `GET` e `POST /api/refresh` | Estado do Atualizar (passos, quando libera) e o disparo |
| `GET /api/catalog/{nome}`, `POST` e `PUT` | Um arquivo do catálogo, item novo e edição de item |
| `GET` e `POST /api/accounts` | Contas por provedor e conta nova |
| `GET /api/queue` | A fila de tarefas |
| `GET /api/alerts` | Alertas calculados e ordenados por gravidade |
| `POST /api/help/chat` | O chat de ajuda, em *streaming* |

São 25 rotas, mais a OpenAPI gerada pelo FastAPI e a rota que serve a SPA no local.

## Catálogo

| Arquivo (local) / tabela (nuvem) | Uma linha por | Chave |
|---|---|---|
| Provedores | Conta de faturamento, a credencial de leitura do Lens nela (com dono, criação e próxima rotação) e o nome da entrada no cofre | Id do provedor e da conta |
| Workloads | Sistema que chama modelo | Mesmo valor da tag `Workload` da AWS |
| Agentes | Agente ou fluxo | Id em `kebab-case`, começando pelo workload |
| Credenciais | Chave de API ou conta de serviço | Id público do provedor (nunca o valor) |
| Assinaturas | Plano de assento, com a fatura citada | Provedor + plano + conta |
| Histórico de mudanças (só na nuvem) | Cada edição | Quem, quando, a tabela, o item, o antes e o depois |

Na nuvem, cada tabela guarda os campos do item e também **os comentários de cada campo**, porque o comentário costuma
ser a fonte e a data do valor; os YAML gerados a partir do banco voltam iguais, com os comentários.

Estados de uma linha: `ativo` (conferido no provedor e com dono), `a_confirmar` (sabe-se que existe; conta como sem
dono), `a_migrar` (fora do padrão, troca planejada), `desligado` (fica para o histórico de custo). Exceção a uma
regra é registrada no próprio item, com regra, motivo, quem decidiu e data de fim — exceção sem data de fim não
vale.

No retrato de novembro de 2026 o catálogo tinha 8 workloads e 31 agentes (`a_confirmar`, em confirmação com os donos) e
dezenas de chaves e projetos vindos dos provedores; dar dono a eles pelo hub é o próximo passo da operação.

## Especificado, ainda não construído

- **Cadastros com busca:** dono, responsável, projeto e agentes como caixas suspensas com busca que criam o item na
  hora, para cada pessoa não escrever um nome de um jeito; projeto e agente avulsos, sem escanear um repositório
  inteiro.
- **Responsável com Slack:** o contato do responsável pela chave, para um aviso futuro quando ela chegar a um limite
  configurado.
- **Gate do catálogo no CI:** reprova campo obrigatório vazio, id repetido, agente com workload inexistente,
  credencial com agente inexistente, data fora do ISO e qualquer coisa que pareça valor de chave.
- **Card diário** no mesmo desenho dos relatórios de custo da plataforma de dados: no máximo três números grandes —
  ontem e o mês por provedor, a projeção, o top de workloads e de agentes, e a cobertura de dono num selo.
- **Alertas** de queima rápida, queima lenta, orçamento consumido, fora da curva, chave nova sem dono e preço ou SKU
  novo (regras em [07 — Observabilidade](07-observabilidade-e-operacao.md) e
  [10 — Políticas e taxonomia](10-politicas-e-taxonomia.md)).
- **Resumo semanal** (não alerta): chaves sem uso há 30 dias, rotações que vencem em 15 dias, modelos que desligam em
  menos de 60 dias, assentos ociosos, cobertura.
