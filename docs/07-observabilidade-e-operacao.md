# 07 — Observabilidade e operação

O Lens é, ele mesmo, uma ferramenta de observabilidade de custo. Este documento trata de como a própria plataforma
é observada na AWS, da rotina de quem opera a prática de FinOps de IA e dos procedimentos do runbook, escrito antes do
código: cada procedimento diz **quando**, **quem**, **passos** e **pronto quando**.

## A plataforma na AWS: logs, alarmes e orçamento

| Sinal | Onde | O que mostra |
|---|---|---|
| Log de cada função | CloudWatch Logs, um grupo por função, 14 dias de retenção | Hub, coletor e renovação, separados |
| Montagem do hub, por fase | Log do hub | Quanto levou cada fase da partida: imports, download do mart e do estado do S3, conexão ao banco, catálogo gerado, pronto. Mostra que o tempo de partida é rede, não código, e orienta a otimização do *cold start* |
| Resultado da coleta | Log do coletor, em JSON | O tipo de rodada, o gatilho (agenda, botão ou edição), cada passo com o seu estado e quantos arquivos subiram. **Só nomes e estados**: nenhum segredo, nenhum texto |
| Andamento do Atualizar | Tabela de estado no banco, lida pelo hub | Cada passo da rodada em tempo real ("Coletando…"), o fim e quando o botão libera de novo |
| Manifesto de cada rodada | Bruto no S3 | Linhas, arquivos, marca d'água, agrupamentos recusados pela API e, no Google, linhas lidas e mantidas |
| Custo de cada pergunta do chat | Log do hub | Tokens, custo e tempo, nunca o texto |
| Custo da própria plataforma | AWS Budgets e Cost Explorer pela tag da aplicação | Aviso por e-mail a 80% do orçamento real e a 100% do previsto |

### Alarmes

| Alarme | Regra | Aviso |
|---|---|---|
| Coleta falhou | 1 ou mais erros do coletor em 24 h | E-mail ao administrador, por um tópico SNS próprio |
| Renovação do token falhou | 1 ou mais erros da renovação em 24 h | Idem |
| Hub com erro | 5 ou mais erros da API em 1 h | Idem |

- **Uma coleta com erro em qualquer passo faz a função falhar**, de propósito, para o alarme pegar; o resultado de
  cada passo fica no log e no banco.
- **Nenhuma coleta se repete sozinha.** A agenda e a chamada assíncrona do botão têm repetição zero: repetir às cegas
  relê todos os provedores, gasta e esconde a falha. Quem recebe o alarme lê o log e clica em Atualizar.
- A renovação dos tokens tem duas novas tentativas na agenda, porque é idempotente e barata, e um token vencido
  derrubaria o hub e a coleta.

## Rotina

| Quando | O quê |
|---|---|
| Todo dia útil | Ler o relatório do dia (ontem, o mês, a projeção, a cobertura); tratar alerta aberto; achar o dono de chave nova e cadastrá-la |
| Toda segunda | Resumo da semana: rotações que vencem em 15 dias, chaves sem uso, modelos que desligam em 60 dias, assentos ociosos; triagem da fila |
| Todo mês, a partir do dia 8 | Fechamento: reconciliar com as faturas, publicar o *showback* por workload e por time, revisar orçamentos e a tabela de preços |
| Todo trimestre | Assinaturas que renovam; revisão das políticas e das exceções vencidas; inventário inteiro contra o catálogo |

O dia 8 não é arbitrário: a Anthropic revisa o mês até cerca de 7 dias depois de fechar.

## Alertas

Seguem o padrão de observabilidade já adotado na conta AWS da área de dados:

- **Dois níveis**: crítico (Slack e e-mail — "para agora ou queima dinheiro em horas") e atenção (só Slack — "vai
  estourar se ninguém agir").
- **Uma causa, uma mensagem**, com **Problema, Fato, Impacto, Ação e Dono**.
- Todo alerta pede uma ação (o princípio de SRE de que todo *page* deve ser acionável); o que só informa vai para o
  relatório semanal.

| Alerta | Nível | Regra inicial (a calibrar com o primeiro mês medido) |
|---|---|---|
| Queima rápida | Crítico | O gasto da chave ou do workload nas últimas 6 h, projetado, passa de 5% do orçamento mensal (adaptado do *burn rate* do SRE Workbook). Pega loop de agente e chave vazada |
| Queima lenta | Atenção | O ritmo dos últimos 3 dias fecha o mês acima do orçamento |
| Orçamento consumido | Atenção a 80%, crítico a 100% | Por workload, no mês |
| Fora da curva | Atenção | O dia passa de 2× a mediana dos últimos 14 dias do mesmo tipo (útil ou fim de semana), por chave e por workload |
| Chave nova sem dono | Atenção | Apareceu no provedor e não está no catálogo |
| Preço ou SKU novo | Atenção | A conferência uso × preço diverge |

O atraso dos provedores (até ~4 h na Anthropic, até 24 h no Google) limita a velocidade do alerta crítico. Para
vazamento grave, **o freio é o limite duro nativo** do projeto ou workspace, não o alerta.

No retrato de novembro de 2026, o hub calcula os alertas derivados do inventário (chaves sem dono, de pessoa, sem uso ou
nunca usadas; modelos que desligam; fontes ainda manuais ou não conectadas; export do Google carregando ou parado há
3 dias), em três gravidades. A coleta já é agendada; os alertas de queima e de orçamento esperam o primeiro mês
medido com donos e orçamentos no catálogo.

## Procedimentos do runbook

| Procedimento | Essência |
|---|---|
| Ligar o export de faturamento do Google | Fazer cedo: o export só volta ao início do mês anterior |
| Admin key de cada provedor | Criada por uma pessoa, com o nome-padrão do Lens, só o necessário; cadastrada no cofre local e no Vault, na pasta do coletor, sem imprimir nem passar pelo chat; testada com um `GET`; data de rotação no catálogo |
| Chave nova para um agente | Nome pela taxonomia, conta de serviço, projeto do workload, cofre, linha no catálogo no mesmo dia |
| Rotacionar ou trocar uma chave | Criar a nova, trocar nos consumidores, conferir uso na nova, revogar a antiga, atualizar o catálogo |
| Chave vazada | A única escrita que não espera o dono: revogar, substituir, medir o estrago pelo custo por chave, achar a origem, registrar |
| Alguém saiu ou mudou de time | Tirar das organizações e planos, dono novo para as chaves dela, rotacionar o que ela via, garantir outro owner na conta |
| Alerta de queima ou fora da curva | Triagem: qual chave, modelo e desde quando; volume ou preço; estava previsto; se não e continua queimando, o dono decide limitar ou parar |
| Limite estourou | Confirmar que é limite de gasto; o dono escolhe subir (com exceção registrada e data de fim) ou aceitar a parada. Agente que fala com aluno ou cliente não fica parado esperando reunião |
| Fechamento do mês | Reler o mês inteiro, comparar `billed_cost` com cada fatura (imposto e crédito em linhas próprias), conferir assinaturas, publicar o *showback*, revisar preços e orçamentos |
| Agente ou workload novo | Workload com o mesmo valor da tag da AWS (ou novo, no mesmo estilo), agente no catálogo com dono |
| Comprar ou cancelar assinatura | Antes de comprar, o Lens diz se os assentos existentes bastam |
| Modelo vai desligar | Achar quem usa pelo uso por modelo e por chave; trocar pelo substituto ou por um do tamanho certo, medindo antes e depois |
| Conta nova de outro time | No hub, **Adicionar conta**: a conta entra com o estado "esperando o segredo"; uma pessoa grava a credencial no Vault com o nome que a tela mostra; a próxima coleta já a lê |
| Dar acesso a uma pessoa | O `admin` cria o usuário na tela **Usuários** e escolhe o perfil; a pessoa recebe a senha temporária por e-mail e troca no primeiro login |
| Rodar localmente | Coletores, PTAX, normalização, build da tela e API local, ou o hub no Docker |
| Publicar uma versão nova | Gates locais, imagem com **tag nova** no ECR, `cdk diff` revisado, `cdk deploy`, tela no S3 e invalidação do CloudFront ([05 — Infraestrutura](05-infraestrutura-e-deploy.md)) |
| Coleta falhou (alarme) | Ler o log da função e o andamento no hub; ler o manifesto da rodada (inclusive os agrupamentos recusados); corrigir a causa (credencial, cofre, provedor) e clicar em Atualizar; nunca colar dado bruto no chat além de totais e nomes |
| Otimizar o *cold start* do hub | Ler o log de montagem por fase do hub antes de mexer em qualquer coisa |

## Fila de tarefas

Uma tarefa por arquivo, numa pasta por frente, com o id igual ao carimbo de entrada no relógio de São Paulo (nunca
número em série, para duas PRs não colidirem). Cada tarefa diz quem executa — o responsável, o time, uma sessão de
agente de IA ou uma área externa — e aponta para o documento onde o assunto mora. Fechar é remover o arquivo no
commit que conclui, com o porquê na mensagem; o histórico do Git é o histórico da fila.

| Frente | Assunto |
|---|---|
| SEG | Segurança e LGPD |
| ACE | Acessos: admin keys, exports de faturamento, cofre |
| CAT | Catálogo e taxonomia |
| COL | Coletores |
| MOD | Modelo de dados e reconciliação |
| REL | Relatórios, alertas e o hub |
| GOV | Políticas, orçamentos e limites |
| ASS | Assinaturas |
| DEC | Decisões em aberto (cada uma vira ADR quando fecha) |

## Estado como documento

Um arquivo de estado é a primeira leitura de toda sessão de trabalho e é atualizado no mesmo commit que muda o
estado: o que está decidido, o que é só proposta, o que roda e os próximos passos em ordem.
