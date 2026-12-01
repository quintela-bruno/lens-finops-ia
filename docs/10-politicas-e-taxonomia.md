# 10 — Políticas e taxonomia

As políticas foram escritas como proposta, para revisão com o time e divulgação aos times que criam agentes. A regra
que as organiza: **uma política sem como ser cobrada é desejo**; cada uma diz como o Lens vê se está sendo seguida.

## Política de chaves

| # | Regra | Por quê | Como o Lens cobra |
|---|---|---|---|
| C1 | **Uma chave por agente e por ambiente**; nunca a mesma em dois agentes, workloads ou times | O custo de uma chave compartilhada nunca mais se separa | Credencial com mais de um agente no catálogo reprova no gate |
| C2 | **Um projeto ou workspace por workload**, e um `sandbox` por provedor para experimento | Limite e orçamento nativos são por projeto ou workspace | Projeto sem workload no catálogo aparece como sem dono |
| C3 | **No Google, um projeto do Google Cloud por workload** (e por agente, se o dono quiser o custo do agente) | A chave do Gemini não tem custo próprio | Idem |
| C4 | **Chave de produção é de conta de serviço**, nunca de pessoa | Gente sai da empresa; a chave não pode sair junto, nem continuar valendo | Tipo de dono no inventário do provedor |
| C5 | **Toda chave nasce no catálogo** no mesmo dia, com dono, agente, workload, ambiente e onde está guardada | Nada fora do catálogo | Inventário diário compara provedor com catálogo |
| C6 | **O nome segue a taxonomia** | Ler o console sem abrir o catálogo | O gate acusa `fora_do_padrao` |
| C7 | **A chave mora num cofre** | Chave em texto vaza | Campo "onde está" no catálogo; varredura de segredo no CI recomendada aos donos |
| C8 | **Rotação**: admin key a cada 90 dias, chave de serviço a cada 180, qualquer uma na hora de um desligamento ou exposição | Limitar o estrago de um vazamento | Data de rotação no catálogo; o relatório semanal lista o que vence em 15 dias |
| C9 | **Sem uso há 30 dias: aviso ao dono; há 60: revogar** | Chave parada é risco sem benefício | Último uso por chave |
| C10 | **Modelo com versão fixa em produção**; alias `-latest` só em experimento | O alias troca de modelo, e de preço, sem aviso | O SKU novo acusa na conferência uso × preço |

O que já existe fora do padrão **não para às pressas**: entra no catálogo como está, marcado como fora do padrão e
"a migrar", com a troca planejada nesta ordem — primeiro as chaves compartilhadas entre times, depois os sistemas que
estão migrando de conta AWS (a janela barata), por último o resto.

## Limites e orçamentos

- Todo workload de produção tem **orçamento mensal**, proposto pelo dono e decidido pelo time; o primeiro sai do
  primeiro mês medido.
- **Alerta antes de limite**: o alerta de orçamento é o controle principal.
- **Limite duro nativo** (por projeto na OpenAI, por workspace na Anthropic, teto ou budget por projeto no Google):
  baixo e duro nos projetos de experimento e no `sandbox`; alto, como freio de emergência (cerca de 2× o orçamento),
  nos agentes que falam com aluno ou cliente — limite apertado derruba atendimento.
- **Todo limite duro tem caminho de exceção** escrito no runbook ("a cap with no runway just blocks work").
- Configurar limite é escrita na conta do provedor: nível N3, com pedido explícito.

## Assinaturas

- Toda assinatura de IA paga pela empresa entra no catálogo, inclusive a reembolsada a uma pessoa e a do cartão de
  um time.
- **Plano de time no lugar de assinatura individual**, sempre que existir: tem painel de admin e, em alguns casos,
  API de uso.
- Assento sem uso há 30 dias é recuperado, quando o plano mostra o uso por pessoa.
- **Assinatura serve para trabalho de pessoa e protótipo; produto em produção usa chave de API.**
- Antes de comprar plano novo, o Lens diz se os assentos existentes bastam.

| Tipo de plano | Tem API de uso? | O que o Lens faz |
|---|---|---|
| Planos Enterprise / Edu dos apps de chat | Sim (Analytics API do workspace) | Coleta uso por pessoa e por dia; custo pelo contrato |
| Planos Team, Business, Pro, Plus e afins | Não | Catálogo + fatura; painel de admin para achar assento ocioso |
| IA embutida na suíte de produtividade | Log de auditoria, não custo | Catálogo + contrato |
| Assistentes de código | A levantar | Catálogo + fatura |

## Modelos (fase 2)

Lista de modelos aprovados por caso de uso (atendimento, conteúdo, análise…): um modelo padrão barato; o modelo caro
só com justificativa registrada. O Lens mede o *model fit*: a fatia de chamadas mandadas a um modelo mais caro do que
o caso pede.

## Custo compartilhado

- **Fase 1: *informed ignore*.** O custo de uma chave compartilhada fica com o workload que se sabe (ou `sem_dono`),
  não é dividido e aparece como "compartilhado" com a lista de quem usa.
- **Fase 2: rateio por uso**, só quando o sistema der o metadado por chamada.
- Rateio fixo ou igual só com a regra escrita, quem decidiu e quando.

## Otimização (backlog, medido antes e depois pelo próprio Lens)

1. **Desligamentos e aliases**: toda troca forçada é chance de escolher o modelo do tamanho certo.
2. **Cache de prompt**: prompt de sistema longo e repetido (agentes de atendimento) é o melhor candidato; leitura de
   cache custa uma pequena fração do preço da entrada nos três provedores. Indicador: tokens lidos do cache ÷ tokens
   de entrada.
3. **Batch e Flex**, com desconto sobre o preço padrão, para o que não é urgente: fluxos noturnos de automação,
   indexação, posts, diagnósticos.
4. **Roteamento e *model fit***: o modelo barato primeiro, o caro quando precisa.
5. **Teto de saída e corte de histórico**: o contexto que cresce sozinho é o custo escondido mais comum.

## Exceções

Qualquer regra pode ter exceção, se estiver escrita no próprio item do catálogo: regra, motivo, quem decidiu e data
de fim. Exceção sem data de fim não vale.

## Taxonomia

### As sete perguntas de alocação

Todo dólar de IA responde a sete perguntas: as quatro primeiras o provedor responde; as outras, o catálogo.

| # | Dimensão | O que é | Quem responde |
|---|---|---|---|
| 1 | `service_provider_name` | Quem cobra | O provedor |
| 2 | `billing_account_id` | A conta que recebe a fatura | O provedor |
| 3 | `sub_account_id` | O projeto ou workspace | O provedor |
| 4 | `resource_id` | A credencial que chamou | O provedor |
| 5 | `workload` | O sistema que faz a chamada | O catálogo |
| 6 | `agent` | O agente ou fluxo dentro do sistema | O catálogo |
| 7 | `bu`, `team`, `owner`, `environment`, `use_case` | De quem é, para quê e onde roda | O catálogo |

### Workload

- **Valor igual ao da tag `Workload` da AWS**, grafia exata. É a chave que junta o custo de IA com o custo de infra
  de cada sistema.
- Sistema que usa IA e não tem infra na AWS (uma extensão de navegador, um script) ganha um valor novo no mesmo
  estilo, e o mesmo valor vira a tag se um dia ele for para a nuvem.
- **Uma plataforma de automação compartilhada é workload, não dono.** Ela hospeda fluxos de vários times: o custo de
  IA de um fluxo tem o workload da plataforma (é ela quem chama a API) e o dono vem do agente. A conta fecha dos dois
  lados: a infra da plataforma por workload, o gasto por time pelo agente.

### Agente

- Id `<workload>-<agente>` em `kebab-case`, único no catálogo. O prefixo do workload evita colisão entre sistemas que
  têm agentes com a mesma função.
- Um agente pertence a um workload e a um dono. Se dois times usam o mesmo fluxo, são dois agentes, ou o outro time
  vira consumidor registrado.
- Caso de uso, para a visão de diretoria: atendimento, vendas, suporte, tutoria, conteúdo, análise, desenvolvimento,
  operação.

### Dono, time, unidade de negócio, ambiente

- **Unidade de negócio**: a mesma lista fechada da plataforma de dados, mais um valor para "várias ou não se sabe".
  Quando um agente atende várias unidades e o sistema sabe de qual é cada chamada, a divisão vem do dado de uso.
- **Time**: a área dona do orçamento.
- **Dono**: uma pessoa, pelo nome, sem dado de contato.
- **Ambiente**: `production`, `development` ou `sandbox`.

### Nomes nos provedores

| Coisa | Regra | Exemplo genérico |
|---|---|---|
| Projeto, workspace ou projeto do Google Cloud | Um por workload, nome do workload em `kebab-case` minúsculo | `meusistema` |
| Sandbox | Um por provedor, com limite baixo e duro | `sandbox` |
| Chave de API | Uma por agente e ambiente: `<id do agente>-<prd\|dev>` | `meusistema-triagem-prd` |
| Conta de serviço | Dona da chave de produção | `svc-meusistema-triagem` |
| Credencial num cofre de app | O mesmo nome da chave | `meusistema-triagem-prd` |
