# 06 — Segurança e privacidade

O Lens precisa das credenciais mais poderosas que existem nos provedores de IA: as **admin keys** da OpenAI e da
Anthropic criam e apagam chaves, projetos e workspaces, e nenhuma das duas tem escopo só de leitura. A credencial do
Google lê o faturamento da conta. Desde novembro de 2026 o Lens também é um serviço web com login, acessível fora da
máquina de quem o construiu. O desenho de segurança parte dessas duas coisas.

## Regras inegociáveis do projeto

| # | Regra | Motivo |
|---|---|---|
| 1 | **Só dado oficial** (APIs de custo e uso, export de faturamento). Print, raspagem de console, planilha digitada e número de memória não entram | O número precisa sobreviver a uma reunião com o board |
| 2 | **Nenhum segredo no repositório nem no chat.** Uma chave aparece pelo id público que o provedor dá, ou pelo nome, nunca pelo valor | Valor em texto vaza; o histórico do Git não se apaga |
| 3 | **Só leitura nos provedores.** Sem pedido explícito, nunca criar, revogar ou rotacionar chave, mudar limite ou orçamento, convidar ou remover pessoa, mexer em projeto ou workspace | A credencial pode tudo; o processo é que limita |
| 4 | **Nada de conteúdo de prompt ou de resposta**, em nenhum lugar: coletor, gateway, log, teste, banco | O texto pode ter dado de aluno e cai na LGPD |
| 5 | **Nada fora do catálogo**: o que o provedor mostra e o catálogo não conhece é *sem dono*, à vista | Esconder num "outros" é como o gasto escapa |

## Cliente somente leitura com trava dupla

- A classe de cliente **não tem método de escrita** (um teste parametrizado confere a ausência de cada verbo).
- O cliente HTTP interno tem um **gancho antes do envio** que recusa qualquer requisição que não seja `GET`,
  levantando um erro próprio. Um teste exige essa recusa, e outro roda uma rodada inteira do coletor contra um
  provedor falso e confere que só houve `GET`.
- Erros do provedor carregam caminho e corpo, **nunca cabeçalhos** (onde está a chave); há teste para isso, e outro
  que garante que o relatório não contém e-mail.
- O pouso do bruto grava `path`, `params` e resposta de cada chamada, **nunca cabeçalho**.
- Repetição só em 429 e 5xx, com espera exponencial.
- Na nuvem a garantia é a mesma: o código do coletor é o mesmo, e o papel IAM dele não escreve fora do próprio prefixo
  no bucket de dados.

## Identidade e acesso ao hub

| Controle | Como |
|---|---|
| Provedor de identidade | **Amazon Cognito**, user pool próprio do Lens, **sem cadastro aberto**, login por e-mail sem diferença de maiúsculas, política de senha forte e recuperação só por e-mail |
| Login | A API do hub troca usuário e senha por tokens no Cognito (fluxo de usuário e senha, cliente sem segredo e sem OAuth); **a senha nunca é guardada pelo Lens**. Senha errada não diz qual parte errou, e o pool não revela se um usuário existe |
| Primeiro acesso | O administrador cria o usuário; o Cognito manda a senha temporária por e-mail, e o primeiro login **obriga a trocar** |
| Sessão | O ID token vai num **cookie `httpOnly`, `Secure`, `SameSite=Lax`**, nunca no `localStorage` nem no cabeçalho `Authorization` (que é ocupado pela assinatura do CloudFront) |
| Conferência | Em cada chamada: **assinatura pelo JWKS do pool, emissor, cliente e validade**; tokens de outro cliente, de outro emissor ou vencidos são recusados (há teste para cada caso) |
| Perfis | Grupo `admin`: edita o catálogo e as contas e cria usuários. Quem não está no grupo é `leitor`: vê tudo, usa o chat de ajuda e pode clicar em Atualizar, porque a trava de 5 minutos no servidor segura o custo |
| Administrador inicial | Criado uma única vez por comando de quem administra, fora do código; o e-mail não entra no repositório nem no CDK |
| Próximo passo | SSO Google como provedor federado **no mesmo** user pool, sem migrar ninguém |

O hub local continua sem login, mas só escuta em `localhost`; no container, a porta também é publicada só para a
própria máquina.

## Segredos

| Onde | O que guarda | Quem lê |
|---|---|---|
| **Vault corporativo** (KV v2), pasta do coletor | As admin keys da OpenAI e da Anthropic, a conta de serviço do Google, a senha do papel do coletor no banco | Só o token do coletor |
| **Vault corporativo**, pasta do hub | A chave do chat de ajuda e a senha do papel do hub no banco | Só o token do hub |
| **SSM Parameter Store** (`SecureString`) | **Só os dois tokens de serviço do Vault**, um por função | O papel IAM de cada função, só o próprio parâmetro; `kms:Decrypt` só quando o pedido vem do SSM |
| Cofre do sistema operacional (`keyring`) | As mesmas entradas, com os mesmos nomes, para o desenvolvimento local | Quem roda na própria máquina |
| Docker secrets | As entradas do cofre local entregues ao container em memória, fora do `docker inspect` | O container local |

- **Duas políticas no Vault, uma por função:** cada uma lê só a própria pasta e pode consultar e renovar o próprio
  token. **O hub não lê as admin keys.** Na implantação conferiu-se que cada token lê a sua pasta, não lê a do outro e
  renova.
- **Papel de token próprio**, com tokens periódicos e órfãos, sem a política padrão. Uma função de renovação os renova
  todo dia, e as funções renovam o próprio token ao ligar. Nada é compartilhado com o Vault de outros sistemas: reusar
  o token de outro projeto daria a um as chaves do outro.
- **O código é o mesmo nos dois cofres:** com o endereço do Vault definido, lê do Vault; sem ele, do cofre local. Um
  erro do Vault diz o código HTTP e o que fazer, **nunca o token**.
- **O hub nunca recebe nem grava segredo na nuvem.** Para mostrar quais contas têm credencial sem ler as admin keys,
  o coletor grava um arquivo só com o nome de cada entrada e "sim" ou "não".
- **Migração sem resíduo:** os segredos foram gravados no Vault por um script que lê o cofre local sem imprimir valor;
  os parâmetros antigos do SSM, conferidos iguais por hash, foram apagados, para o mesmo segredo não morar em três
  lugares.
- **Rotação:** admin key a cada 90 dias; rotacionar é trocar no cofre local e no Vault no mesmo dia. Toda admin key
  tem dono, data de criação e data da próxima rotação no catálogo.

**Por que o Vault agora.** Na fundação, o Vault foi descartado porque só faria sentido se o coletor rodasse junto de
outro sistema que já o usasse; os segredos ficaram no cofre local e numa cópia no SSM. Na ida para a nuvem, o padrão
da conta passou a ser o Vault (outra aplicação da área já seguia esse molde), e o SSM ficou só com o token. O cofre
local continua no desenvolvimento.

## Permissões na AWS (menor privilégio)

| Papel | Pode |
|---|---|
| Coletor | Ler e gravar objetos só no prefixo do Lens no bucket de dados, listar só esse prefixo, ler o próprio token no SSM, logs e interface de rede |
| Hub | **Só ler** objetos do prefixo de dados, ler o próprio token, **invocar só a função do coletor** e criar usuário e incluir no grupo **só no user pool do Lens** |
| Renovação | Ler os dois tokens no SSM |
| Agenda | Invocar o coletor e a renovação, aceita só para a própria conta |

## Rede e borda

- **As funções não aceitam entrada de rede:** o grupo de segurança delas não tem nenhuma regra de entrada. Estar na
  subnet da conta não dá acesso a cluster, banco ou máquina de outro sistema, que têm os próprios grupos.
- **A API só aceita o CloudFront:** a Function URL do hub exige autenticação IAM, e o CloudFront assina cada pedido
  (OAC, SigV4). Em `POST` e `PUT`, a tela manda o hash SHA-256 do corpo, que a assinatura exige.
- **A tela só sai pelo CloudFront:** os buckets bloqueiam acesso público, exigem TLS e criptografam em repouso
  (SSE-S3); o da tela só é lido pelas distribuições da própria conta.
- HTTPS obrigatório (redirecionamento na tela, só HTTPS na API) e TLS 1.2 no mínimo no domínio próprio.
- **Banco com SSL obrigatório** e acessível só de dentro da rede da conta.
- A rede corporativa inspeciona TLS. Em vez de desligar a verificação, o cliente usa os certificados do sistema
  operacional, o gerenciador de pacotes roda com TLS nativo e o container local recebe as raízes de certificado do
  Windows. Nenhuma verificação de certificado é desligada em lugar nenhum.

## Banco de dados

| Papel no PostgreSQL | Pode |
|---|---|
| Hub | Ler e gravar as tabelas do catálogo e o estado do Atualizar |
| Coletor | Ler o catálogo e gravar **só** a trava e o andamento do Atualizar |

- A base do Lens revoga a conexão de `PUBLIC`: só os dois papéis entram.
- **As tabelas pertencem ao usuário mestre:** os papéis do Lens não criam nem apagam tabela (há teste de que o hub não
  cria tabela e o coletor não apaga o catálogo).
- **Os papéis do Lens não recebem nenhum direito nas bases das outras aplicações** com quem a instância é
  compartilhada.
- As senhas dos papéis moram no Vault, cada uma na pasta da função que a usa.
- Cada edição grava no histórico **quem** (o usuário do Cognito), **quando**, o antes e o depois.
- Toda edição recusa valor com cara de segredo (prefixos conhecidos de chaves dos três provedores, chave privada, JWT).

## Privacidade e LGPD

- **Só metadado:** tokens, modelo, chave, custo, hora. O texto das conversas não é lido nem guardado.
- **Dono é uma pessoa, pelo nome**, sem e-mail, telefone ou outro dado pessoal no catálogo nem no hub.
- O relatório nunca leva e-mail; o único dado de pessoa é o nome que o provedor mostra como dono da chave.
- **Chat de ajuda:** nada da conversa fica no servidor; o log tem só tokens, custo e tempo. O chat usa uma chave de
  projeto própria, não a admin key dos coletores, e tem limite de taxa para o hub inteiro.
- **Manual:** antes de cada print automático, e-mails e nomes de pessoas viram exemplos.
- **Logs das funções:** a coleta registra só nomes de passo e estados; nenhum segredo nem texto de prompt.
- **Ferramentas de log com texto** (gateway, observabilidade de LLM, log de invocação de nuvem): o texto fica
  desligado ou com retenção curta e acesso restrito, por decisão do dono do sistema; o Lens nunca o lê. A avaliação
  de gateways registrou um bug aberto num deles em que o texto continuava nos logs de gasto mesmo com o log
  desligado.
- **Metadado por chamada** (fase 3) usa id interno ou hash, nunca dado de pessoa.

## Política de chaves como controle de segurança

| Regra | Efeito de segurança |
|---|---|
| Chave de produção é de **conta de serviço**, nunca de pessoa | Quem sai da empresa não leva a chave, e a chave não continua valendo |
| **Toda chave mora num cofre** (Vault, SSM, Secrets Manager ou o cofre do próprio app) | Nunca em código, planilha, chat, documento ou `.env` versionado |
| **Rotação**: admin key a cada 90 dias, chave de serviço a cada 180, qualquer uma na hora em que alguém com acesso sai ou ela aparece onde não devia | Limita o estrago de um vazamento |
| **Sem uso há 30 dias: aviso; há 60: revogar** | Chave parada é risco sem benefício |
| **Uma chave por agente e ambiente** | Isola o raio de explosão e permite medir abuso por chave |

O hub marca, em cada chave, se ela é de pessoa, se está fora do catálogo e se está sem uso, e transforma isso em
alertas.

## Resposta a incidente: chave vazada

É a **única escrita em provedor que não espera pedido**, porque cada minuto custa:

1. Revogar no console do provedor.
2. Criar a substituta e trocar nos consumidores; avisar o dono e, se for agente que atende cliente, o time de
   atendimento.
3. Medir o estrago pela API de custo por chave desde a data provável do vazamento; uso fora do padrão pode ser abuso.
4. Achar a origem e tirar de lá. Se estava num repositório, apagar do texto não basta — o histórico guarda; a
   revogação é que resolve.
5. Registrar na fila de acessos, com o id público, a origem, o custo do período e o que mudou para não repetir.

## Ameaças tratadas

| Ameaça | Controle |
|---|---|
| Automação do Lens alterar a conta de um provedor | Cliente sem método de escrita + recusa de não-`GET` antes do envio + regra de processo |
| Vazamento da admin key | Vault, numa pasta que só o coletor lê; nunca impressa; erros e pouso sem cabeçalho; rotação de 90 dias |
| A parte exposta (o hub) alcançar as admin keys | Política e token separados no Vault; arquivo de presença só com nomes |
| Acesso indevido ao hub | Cognito sem cadastro aberto, sessão em cookie `httpOnly`, conferência do token a cada chamada, perfis |
| Chamada direta à API sem passar pelo CloudFront | Function URL só com IAM; o CloudFront assina cada pedido |
| Edição sem rastro no catálogo | Só `admin` edita; histórico com usuário, antes e depois |
| Clique repetido gerando custo | Trava de 5 minutos no servidor, concorrência 1 no coletor, nenhuma repetição automática |
| Vazamento de conteúdo de conversa | O Lens não coleta texto; o chat não grava conversa; regra para ferramentas de terceiros |
| Gasto descontrolado por chave vazada ou loop de agente | Alerta de queima rápida; limite duro nativo como freio de emergência |
| Chave de pessoa em produção | Marca no inventário e alerta |
| Número contestado | Só fonte oficial, reconciliação contra a fatura, procedência em cada linha |
