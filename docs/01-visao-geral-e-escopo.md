# 01 — Visão geral e escopo

## Contexto

Numa edtech que usa IA generativa em muitos lugares — atendimento ao público, vendas, suporte, tutoria, automações
internas e ferramentas que cada time constrói —, o gasto com modelos estava espalhado em três provedores (OpenAI,
Anthropic e Google), cada um com seu console, sua fatura, suas chaves e sua moeda. A pergunta "quanto gastamos com
IA este mês, em quê e de quem é" não tinha resposta com fonte.

A infraestrutura "física" da área de dados já tinha esse controle: custo da AWS por projeto (pela tag de workload e
pelo pool de nós do Kubernetes), créditos do warehouse por warehouse e por unidade de negócio, mensageria em reais
pela cotação oficial, tudo num relatório diário. O **Lens** é o mesmo controle para a IA, e a peça que falta para
dizer quanto custa, de verdade, manter um sistema de pé: tokens + infraestrutura + dados + mensageria.

O Lens é um projeto do Bruno, que propôs a prática de FinOps de IA e responde pela prática e pela plataforma; José
Gomes foi o patrocinador do projeto. **Status:** em produção na conta AWS dedicada da área de dados desde novembro
de 2026 (retrato deste documento: novembro de 2026).

## O problema, em cinco frases

1. **Há agentes em todo lugar**, e não existe um inventário único de quem usa qual modelo, com qual chave.
2. **Três provedores, nenhuma visão única.**
3. **A maior parte do uso é por assinatura de assento**, que não aparece em nenhuma API de desenvolvedor. Quando os
   provedores limitarem esse uso, o trabalho migra para chave de API — e chave de API sem dono e sem limite é gasto
   sem teto.
4. **Chave se cria e se solta**: sem dono, sem limite, sem rotação, às vezes a mesma chave em vários fluxos. O custo
   de uma chave compartilhada nunca mais se separa.
5. **Ninguém sabe o número.** A regra do projeto é escrever **NÃO MEDIDO** até o primeiro coletor rodar.

Havia também uma janela: a empresa estava migrando sistemas para contas AWS novas. Cada sistema que muda de casa
pode nascer com chave própria, dono e limite; depois da migração, refazer custa mais.

## O que o Lens entrega

| # | Entrega | Descrição |
|---|---|---|
| 1 | **Ver** | O custo de IA de ontem e do mês, por provedor, workload, agente, chave, modelo, unidade de negócio e time, todo dia, sem ninguém digitar nada, batendo com a fatura |
| 2 | **Dono para tudo** | Cada chave, projeto, workspace e assinatura com dono num catálogo versionado. A cobertura (% do custo com dono) é medida e tem meta |
| 3 | **Projetar** | Fim do mês pelo ritmo, ano pelo histórico, orçamento por workload |
| 4 | **Cruzar** | Custo total de um sistema (IA + AWS + warehouse + mensageria) e custo por unidade de negócio: por conversa atendida, por lead, por redação corrigida |
| 5 | **Agir** | Limite e orçamento por projeto e por agente, alerta de gasto fora da curva, chave sem dono ou sem uso, assento ocioso, alavancas de economia |
| 6 | **Escalar** | Começa na área de dados e vai para a empresa toda, com o mesmo catálogo e as mesmas regras |

## Público

| Perfil | O que precisa |
|---|---|
| Coordenação de dados (dono da prática) | Rotina diária, fechamento do mês, triagem de alertas, catálogo |
| Donos de workload e de agente | Responder pelo gasto, pelo limite e pela rotação da chave |
| Financeiro e TI | Faturas, contratos, contas de faturamento e assentos |
| Diretoria e board | Quanto se gasta com IA, em quê, de quem é, quanto traz de volta por unidade, e a garantia de que nada roda sem controle |

## Fora do escopo

- Custo de pessoas e de licença que não é de IA.
- Qualidade das respostas dos agentes (avaliação). O Lens mede custo por resultado; se o resultado é bom, é do dono
  do agente.
- Ler ou guardar o conteúdo das conversas com os modelos (regra inegociável do projeto).
- Gastos com provedores de IA que não são consumo de modelo.

## Fases (modelo crawl, walk, run da FinOps Foundation)

A primeira fase só precisa ver direito; controle vem depois de saber o que controlar. As datas eram propostas, não
compromissos.

| Fase | Quando (proposta) | O que entra | Pronta quando |
|---|---|---|---|
| **0 · Fundação** | nov/2026 | Repositório, regras, taxonomia, catálogo, inventário conferido nos consoles, admin keys no cofre, export de faturamento do Google, política de chaves | As três fontes oficiais respondem a um `GET` com a credencial do Lens, e todo workload conhecido tem dono |
| **1 · Ver** (*crawl*) | dez/2026 | Coletores de OpenAI, Anthropic e Google; tabela normalizada no padrão FOCUS; relatório diário; reconciliação do mês | Um mês fechado com a diferença contra a fatura dentro da tolerância, e a cobertura de dono medida |
| **2 · Alocar e cruzar** (*walk*) | 1º tri/2027 | Uma chave por agente nos sistemas que migram; orçamento por workload; alertas; assinaturas; custo do sistema com AWS e warehouse; custo unitário | Cobertura ≥ 90%; todo workload com orçamento; um custo unitário por sistema de atendimento |
| **3 · Controlar** (*run*) | 2º tri/2027 | Gateway de IA com chave virtual e limite duro por agente; roteamento de modelo e cache; previsão; a empresa toda; *showback* virando *chargeback* | Nenhuma chave de produção fora do gateway ou do catálogo; cada time vê e responde pelo seu gasto |

**Outubro de 2026:** a fase 0 estava em andamento e a fase 1 começou pela OpenAI — coletor por
API, normalização FOCUS, câmbio oficial e um hub rodando localmente. Anthropic e o export do Google ainda não
estavam ligados (o Google entrava por um CSV oficial exportado do console, marcado como manual).

**Meados de novembro de 2026:** entraram o coletor da Anthropic, a leitura do export do Cloud Billing do
Google no BigQuery (no lugar do CSV, dia a dia, à medida que o export cobre), várias contas por fornecedor e um hub que
atualiza sob demanda e edita o catálogo de responsáveis, ainda rodando localmente.

**Fim de novembro de 2026:** o Lens foi para a AWS, num desenho sem servidor ligado: hub e coletor em
Lambda, tela no CloudFront, login no Cognito com perfis de administrador e leitor, segredos no Vault corporativo e o
catálogo numa base PostgreSQL com histórico de mudanças ([05 — Infraestrutura e implantação](05-infraestrutura-e-deploy.md)).
Antes disso, o hub ganhou um container Docker para rodar fora do Python da máquina, um manual em PDF e um chat de
ajuda. A coleta das 06:00 roda todo dia, validada contra a local, dia a dia, com os mesmos totais ao centavo. Os três
coletores e a tabela FOCUS da fase 1 (*crawl*) estão em operação; os próximos passos da fase são dar dono às chaves
pelo hub, o card diário e o primeiro fechamento contra a fatura.

## Indicadores da prática

| Indicador | O que mede | Meta inicial |
|---|---|---|
| Cobertura de dono | % do custo de IA com dono no catálogo | 70% no nível *crawl*, subindo para 90% |
| Diferença contra a fatura | Coletor × fatura, por provedor e mês | Definida no primeiro fechamento |
| Custo de IA do mês | Por provedor, workload, agente e modelo | — (é o número) |
| Projeção contra orçamento | Fim do mês pelo ritmo, por workload | Dentro do orçamento |
| Custo unitário | Por conversa, lead, aluno, redação | A primeira medida vira linha de base |
| Higiene de chaves | Sem dono, sem uso há 30 dias, pessoais em produção | Zero |
| Assentos sem uso há 30 dias | Desperdício em assinatura | Zero |
| Aproveitamento de cache e de batch | Tokens lidos do cache ÷ tokens de entrada; volume elegível em batch | Linha de base na fase 1 |
| Erro da previsão | Projeção do dia 15 contra o fechamento | Linha de base na fase 2 |

## Requisitos não funcionais

| Requisito | Como é atendido |
|---|---|
| Número defensável | Só dado oficial dos provedores; a fatura é a régua; todo número cita fonte e data |
| Segurança das credenciais de administração | Cliente HTTP que só faz `GET`, com trava dupla; na nuvem, chaves no Vault corporativo, numa pasta que só o coletor lê; localmente, no cofre do sistema operacional; nunca no repositório nem no chat |
| Acesso | Login no Cognito, sem cadastro aberto; perfil `admin` edita o catálogo e as contas e cria usuários; perfil `leitor` vê, usa o chat de ajuda e pode clicar em Atualizar (a trava de 5 minutos segura o custo) |
| Custo de operação | Nada ligado parado: hub e coletor em Lambda, acordados pelo acesso, pela agenda ou pelo botão; custo bem abaixo da média de mercado para uma ferramenta desse tipo |
| Privacidade | Só metadado (tokens, modelo, chave, custo, hora); nunca texto de prompt ou de resposta |
| Reprocessável | O bruto é guardado como veio, com procedência; a normalização pode ser refeita a qualquer momento |
| Integrável | Nomes e formato de pouso iguais aos da plataforma de dados da empresa, para a integração futura ser só uma carga |
