# 09 — Decisões e aprendizados

## ADRs

Doze decisões de estrutura foram registradas entre outubro e novembro de 2026, cada uma com contexto,
opções, decisão e consequências. O status distingue o que foi **aceito** do que é **proposta** à espera do time, e uma
decisão nova que muda uma antiga é um registro novo que diz o que substitui.

| ADR | Decisão | Status | Opções descartadas e por quê |
|---|---|---|---|
| 0001 | **O Lens nasce num repositório próprio**, independente da plataforma de dados, com um contrato de saída (pouso por data com manifesto) que ela possa ler depois | Aceita | Tudo no orquestrador da plataforma: dependeria do ritmo e do rigor de um sistema de produção com consumidores, que estava no fim de uma migração de conta, antes de saber o que se queria medir. Produto à parte com banco e tela próprios: mais uma peça para operar antes de saber se precisa |
| 0002 | **A fonte da verdade do custo é o faturamento oficial**; tabela de preços e metadado por chamada só rateiam dentro dele e servem para prever e comparar | Proposta | Tokens × preço como verdade (não fecha com a fatura); cada fonte com seu número (vira discussão de qual está certo) |
| 0003 | **Um projeto ou workspace por workload, uma chave por agente e ambiente**; no Google, um projeto por workload; posse no catálogo (credencial → agente → workload → unidade de negócio e time) | Proposta | Chave por workload com agente pelo gateway (sem gateway, o agente não aparece); chave por time (não junta com o custo de infra, que é por sistema) |
| 0004 | **Modelo de dados no FOCUS 1.4, em `snake_case`**, com extensões `x_` e uma view em `PascalCase` | Proposta | Esquema próprio (cada provedor e ferramenta pede um mapeamento); FOCUS em `PascalCase` (briga com o padrão de nomes da plataforma) |
| 0005 | **Segredos no cofre do sistema operacional de quem roda e no SSM** da conta AWS da área de dados | Aceita; **substituída em parte pela 0011** | Vault (só se o coletor rodasse junto de um sistema que já o usasse); segredo de CI (admin key de organização num repositório, auditoria fraca) |
| 0006 | **Gateway de IA só na fase 3**; até lá, APIs oficiais e uma chave por agente | Proposta | Gateway desde o início (o maior risco operacional antes de saber o número: entra no caminho de toda chamada, guarda todas as chaves, precisa de alta disponibilidade e plantão, e mal configurado guarda texto); nunca (sem limite duro por agente nem custo por conversa) |
| 0007 | **O hub: Python no servidor (FastAPI + DuckDB) e React na tela**, com o design system da plataforma de atendimento | Aceita; **o caminho para a nuvem foi substituído pela 0010** | Tudo em TypeScript (duplicaria a leitura do catálogo e do pouso em duas linguagens); ferramenta de BI pronta (não segue o design interno, SSO e DNS viram improviso, e o BI corporativo é o lugar do produto de dados, não de um app de gestão) |
| 0008 | **O hub escreve, localmente:** dono de chave, agente novo e conta nova nos mesmos YAML (comentários preservados, valor com cara de segredo recusado) e o botão Atualizar em segundo plano | Aceita para o local; **substituída em parte pela 0012** | Continuar só lendo (o dado envelhecia e o catálogo não andava); banco para o catálogo já ali (tiraria o catálogo do Git e da revisão por PR antes de haver vários usuários) |
| 0009 | **Manual em PDF gerado de uma fonte única**, com prints automáticos, e **chat de ajuda com um modelo pequeno datado e travado** no código | Aceita | Manual só em Markdown (sem print, e quem usa o hub não abre o repositório); PDF feito à mão (envelhece na primeira tela nova); modelo configurável (a primeira troca "só para testar" vira custo) |
| 0010 | **A infraestrutura na AWS, apartada e sem servidor ligado:** CloudFront, S3, Lambda e Cognito, nas subnets que a conta já tem, tags no padrão da conta, coleta às 06:00 e Atualizar com trava de 5 minutos | Aceita e **implantada** | Pod no Kubernetes da área com CronJob (fica ligado 24 h e divide o cluster de um sistema de atendimento em produção); Fargate 24 h com balanceador (pagar 24 h por minutos de uso); EC2 pequena (servidor ligado, com patch e disco único); VPC própria (o anexo de rede custaria mais que todo o resto); coletar só quando alguém abre (a primeira pessoa do dia espera, e os alertas param no fim de semana) |
| 0011 | **Os segredos no Vault corporativo**, uma pasta, uma política e um token por função; no SSM, só o token | Aceita e implantada | Manter as chaves no SSM (o padrão da conta passou a ser o Vault, e cada rotação viraria três trocas); reusar o token ou a política de outro projeto (um leria as chaves do outro, e a troca de token de um derrubaria o outro) |
| 0012 | **O catálogo e tudo o que se digita no hub num banco:** uma base própria do Lens numa instância PostgreSQL da área de dados compartilhada com outras aplicações de pouca demanda, para reduzir custo e simplificar a manutenção, com histórico de mudanças | Aceita e **implantada** | Aurora Serverless próprio com pausa (custa mais e leva segundos para acordar; é a saída planejada); DynamoDB (fora do padrão da casa, não é SQL); RDS pequeno só do Lens (servidor ligado só para isso); base num cluster de produção de outro time |

### Critérios para reabrir o gateway (ADR 0006)

A fase 2 avalia o gateway com dado, respondendo três perguntas: que custo a chave por agente não explica; quanto o
limite nativo por projeto e workspace já segura; e que sistema novo, nascido na migração de contas, poderia entrar
atrás dele como piloto.

## Trade-offs aceitos

| Trade-off | Consequência assumida |
|---|---|
| Independente agora | O cruzamento com AWS e warehouse espera a integração, ou o Lens lê o Cost Explorer por conta própria |
| Fatura como régua | O custo de um dia ainda aberto é provisório, e o relatório diz quando é |
| Chave por agente | Mais chaves para administrar e rotacionar, em troca de custo por agente sem nada novo no caminho das chamadas |
| Duas linguagens no repositório (três com o CDK) | Duas cadeias de ferramentas (`uv` e `npm`), documentadas no README |
| Sem servidor ligado | A primeira chamada depois de um período parado inclui o *cold start* da Lambda; em troca, nada é pago enquanto ninguém usa |
| Instância PostgreSQL compartilhada | Instância, manutenção e backup comuns a várias aplicações de pouca demanda, com menos custo e menos operação; o custo coletado mora no S3, independente do banco. A saída para um banco próprio está escrita |
| Lambdas na rede da conta | É o caminho até o Vault; a coleta depende do cofre e, sem ele, para com erro e avisa por alarme |
| Do Google, só a Gemini | Um serviço de IA do Google que não seja Gemini não apareceria; a resposta inteira continua no BigQuery da empresa, relível a qualquer hora |
| Catálogo no banco | A revisão por PR deu lugar ao histórico com quem mudou o quê, e só o perfil `admin` edita |

## Aprendizados registrados antes e durante o código

- **Custo por chave existe na OpenAI e na Anthropic, não no Google.** No Gemini, a chave não tem custo próprio; a
  unidade é o projeto. Isso mudou a política de projetos do Google.
- **Nenhuma fonte oficial dá custo por agente ou por conversa.** Só a chave por agente resolve sem gateway. Chave
  compartilhada não se divide depois: duas automações na mesma chave viram um número só, para sempre.
- **Assinatura não é API.** O que se faz pelos apps de chat com plano de assento não passa pelas APIs de uso. A
  política responde a isso: assinatura é para trabalho de pessoa e protótipo; produto em produção usa chave de API,
  com dono, limite e orçamento — para estar no lugar certo quando os provedores limitarem os planos.
- **A documentação não diz tudo.** Quais combinações de agrupamento cada rota da OpenAI aceita não estava escrito;
  o coletor passou a tentar da mais fina para a mais grossa e registrar o que a API recusou.
- **Modelo tem data para desligar e alias troca de modelo.** Por isso o calendário de desligamento cruzado com o uso
  real e a regra de versão fixa em produção.
- **Nem todo gasto com o nome de um provedor de IA é consumo de modelo.** O catálogo separa o que é uso de modelo do
  que não é, e só o primeiro entra no Lens.
- **TLS inspecionado pela rede corporativa** quebra clientes Python que usam o pacote de certificados próprio; a
  solução é usar os certificados do sistema operacional, nunca desligar a verificação.
- **Clone local não é inventário.** O inventário inicial veio do retrato oficial da plataforma de dados, dos consoles
  dos provedores e dos donos, não das cópias de repositórios na máquina.

## Aprendizados da ida para a nuvem (novembro de 2026)

- **A Lambda dá 10 s para a fase de início.** O hub lê cofre, banco e S3 pela rede da conta antes de servir, mais do
  que essa fase comporta. A solução foi um portão de partida: o servidor sobe na hora com a rota de saúde, a montagem
  corre numa thread, e a primeira chamada de verdade espera só o que falta. O log por fase mostra que o tempo de
  partida é rede, não código, e orienta o próximo passo de otimização do *cold start*.
- **Medir antes de escolher o serviço.** A rodada completa foi medida passo a passo (cerca de 3,5 minutos) antes de
  decidir: cabe com folga nos 15 minutos da Lambda, e o coletor não precisou de Fargate nem de orquestrador.
- **Filtrar na origem.** O export do Google traz todos os serviços da conta: cerca de 1,1 GB por rodada, dos quais
  ~1% vira custo de IA. Filtrar na origem reduziu a rodada para menos de 300 KB com os mesmos totais, e evitou que o
  maior custo variável da solução crescesse sozinho.
- **Repetição zero, por desenho.** Repetir a coleta automaticamente relê todos os provedores e mascara a causa. A
  agenda e a chamada assíncrona têm repetição zero, o alarme avisa por e-mail e uma pessoa decide.
- **Mesma tag, mesmo código.** A Lambda guarda o *digest* da imagem; empurrar de novo a mesma tag não troca nada, e o
  `cdk diff` não vê diferença. Toda versão sai com tag nova.
- **O OAC do CloudFront para Lambda tem duas exigências:** em `POST` e `PUT` o navegador precisa mandar o hash do
  corpo, e a assinatura ocupa o cabeçalho `Authorization`, então a sessão vai em cookie.
- **A imagem base importa.** A base de Lambda em Python 3.11 roda numa distribuição com `glibc` antiga demais para
  as *wheels* de alguns pacotes (DuckDB); a de 3.12 resolveu sem compilar nada.
- **O banco nasce de dentro da rede.** A porta do banco não abre de fora da VPC; em vez de abrir uma exceção, a
  criação da base rodou uma vez numa Lambda temporária com a imagem do Lens, idempotente, e foi apagada.
- **Reusar o código em vez de reescrever.** Espelhar o S3 numa pasta e gerar os YAML a partir do banco manteve
  coletores, normalização e API sem mudança; a coleta na nuvem foi validada contra a local, dia a dia, com os mesmos
  totais.
- **Segredo centralizado no cofre corporativo.** Com o Vault, nenhuma máquina é a única cópia de uma credencial, cada
  função lê só a própria pasta e a rotação acontece num lugar só.

## Referências que fundamentam o método

| Fonte | O que o Lens usa |
|---|---|
| FinOps Framework e grupos de trabalho de FinOps para IA (FinOps Foundation) | Fases *crawl, walk, run*; chave amarrada a um time, aplicação e centro de custo; *guardrails* de modelo |
| FOCUS 1.4 | O modelo de dados |
| *Cloud FinOps* (Storment e Fuller) | Alocação, *showback*, custo unitário, cultura de dono do gasto |
| *AI Engineering* (Chip Huyen) | Otimização de inferência, roteador de modelo, gateway e cache |
| *The Data Warehouse Toolkit* (Kimball e Ross) | Declarar o grão antes da tabela |
| *Site Reliability Engineering* e *The Site Reliability Workbook* | Alerta acionável e alerta por *burn rate* |
| FrugalGPT | Cascata de modelos: o barato primeiro |
| Cases públicos de gateway de IA (empresas de mobilidade, marketplace e fintech) | Porta única, custo por tarefa e por time, remoção de dado pessoal, limite com caminho de exceção |

## Próximos passos (fila, novembro de 2026)

1. Dar dono às chaves e aos projetos pelo hub, começando pelos de maior custo, e fechar o inventário de agentes com os
   donos.
2. Reconciliar a OpenAI com a fatura do primeiro mês fechado.
3. Levar a esteira de entrega ao GitHub Actions, com um papel OIDC próprio do Lens.
4. Cadastros com busca e o responsável com Slack, para o aviso de limite (especificação escrita).
5. SSO Google como provedor no mesmo user pool do Cognito.
6. Otimizar o *cold start* do hub, a partir do log por fase.
7. Gate de validação do catálogo no CI.
8. Fase 2: orçamento por workload, alertas de queima, cruzamento com AWS e warehouse, custo unitário.

Da fila de outubro de 2026, já foram feitos: ligar o export de faturamento do Google, criar a admin key da Anthropic e
escrever o coletor dela, e levar o hub à nuvem com login, coleta agendada e pouso em S3 (pelo caminho da ADR 0010, e
não pelo Kubernetes previsto na fundação).
