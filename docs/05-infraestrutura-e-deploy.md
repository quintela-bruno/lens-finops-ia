# 05 — Infraestrutura e implantação

Desde novembro de 2026 o Lens roda na **conta AWS dedicada da área de dados**, num desenho **sem servidor
ligado**: a tela e a API só acordam quando alguém abre o hub, e o que roda sozinho é a coleta diária, a renovação do
token do cofre e os alarmes. Toda a infraestrutura é código (AWS CDK em TypeScript, no mesmo repositório), e a
implantação foi feita pelo Bruno, etapa por etapa, com o `diff` revisado antes de cada uma. Para desenvolvimento, o
mesmo código roda localmente, direto no Python ou num container Docker.

## O que o desenho precisava, e o que não precisava

| Essencial | Não precisa |
|---|---|
| Coleta diária automática (OpenAI, Anthropic, Google, PTAX) e o mart refeito | Ficar no ar 24 h: o uso é de minutos, poucas vezes por dia |
| O hub acessível fora da máquina de quem o construiu, com login | Alta disponibilidade, réplicas, várias zonas: o bruto guardado permite refazer qualquer rodada |
| O botão **Atualizar** sob demanda | Resposta em milissegundos na primeira tela depois de parado |
| Segredos num cofre central | Um banco analítico: o mart é Parquet de menos de 1 MB, lido pelo DuckDB |
| O bruto e o mart fora de qualquer máquina pessoal | Um ambiente de desenvolvimento na nuvem: o dev é o Docker local |

Dessa tabela saiu a escolha: **Lambda + S3 + CloudFront + Cognito**, no lugar do caminho que a fundação tinha previsto
(pod no Kubernetes da área com CronJob), que ficaria ligado 24 h e dividiria o cluster de um sistema de atendimento
em produção.

## Diagrama de implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    u["👤 Navegador<br/>perfis admin e leitor"]
    subgraph BORDA["Borda   "]
        direction LR
        dns["Route 53<br/>zona própria delegada"] --> cf["CloudFront<br/>HTTPS, HTTP/2 e 3"] --> web[("S3 da tela<br/>SPA React, só via OAC")]
    end
    subgraph VPC["Lambdas · subnets privadas   "]
        direction LR
        hub["Hub<br/>FastAPI + DuckDB<br/>Web Adapter, streaming"]
        col["Coletor<br/>mesma imagem<br/>concorrência 1"]
        ren["Renovação<br/>do token do cofre"]
    end
    subgraph GER["Serviços da AWS   "]
        direction TB
        cog["Cognito<br/>user pool próprio"] ~~~ s3d[("S3 de dados<br/>bruto e mart")] ~~~ ecr[("ECR<br/>duas variantes")]
        sch["EventBridge Scheduler<br/>06:00 e 07:00 BRT"] ~~~ ssm["SSM<br/>só os tokens do cofre"] ~~~ cw["CloudWatch e SNS<br/>logs, alarmes, e-mail"]
    end
    subgraph EMP["Via Transit Gateway   "]
        direction TB
        vault["Vault corporativo<br/>uma pasta por Lambda"] ~~~ pg[("PostgreSQL compartilhado<br/>base própria do Lens")]
        prov["APIs oficiais<br/>OpenAI, Anthropic,<br/>Google, Banco Central"]
    end
    u -->|"HTTPS"| BORDA
    BORDA -->|"/api/*, assinado (OAC)"| VPC
    VPC <-->|"login, agenda, token,<br/>bruto e mart, imagem, logs"| GER
    VPC -->|"segredos, catálogo,<br/>só GET nos provedores"| EMP
    class u canal
    class hub,col,ren app
    class web,s3d,pg,ecr dados
    class dns,cf,sch infra
    class cog,ssm,vault seg
    class cw obs
    class prov ext
    class hub destaque
    style BORDA fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style VPC fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style GER fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style EMP fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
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
> Use os controles de zoom do GitHub no canto do diagrama para ler os rótulos.

## As peças

| Peça | Serviço | Configuração |
|---|---|---|
| Tela | S3 + CloudFront | O build do React num bucket privado, com bloqueio público, criptografia SSE-S3 e TLS obrigatório; lido só pelo CloudFront, por OAC assinado (SigV4). Uma CloudFront Function devolve o `index.html` para as rotas da SPA. HTTP/2 e HTTP/3, TLS 1.2 no mínimo, classe de preço mais barata |
| API do hub | Lambda de imagem com o **Lambda Web Adapter** | O mesmo `FastAPI` do local, servido por `uvicorn` atrás do adaptador oficial da AWS, em modo **response streaming** (o chat de ajuda responde aos pedaços). Exposta por Function URL **só com autenticação IAM**: quem chega é o CloudFront, que assina cada pedido |
| Coletor | Lambda da mesma imagem, outro comando | Roda os coletores de todas as contas, a PTAX e a normalização, gravando no S3. **Concorrência reservada 1**: uma rodada por vez. **Nenhuma repetição automática** em caso de erro (nem pela agenda, nem pela chamada assíncrona) |
| Renovação | Lambda pequena | Renova todo dia os tokens de serviço do cofre do hub e do coletor |
| Agenda | EventBridge Scheduler, fuso de São Paulo | Coleta às 06:00; renovação dos tokens às 07:00 |
| Dados coletados | S3 | O bruto e o mart com o mesmo layout da pasta local; bloqueio público, SSE-S3, TLS obrigatório, **versionamento** com versões antigas apagadas em 30 dias e limpeza de upload incompleto |
| O que se digita no hub | PostgreSQL 17 | Uma **base própria do Lens** numa instância RDS PostgreSQL compartilhada da área de dados, com dois papéis de menor privilégio (ver abaixo) |
| Login | Amazon Cognito, plano Lite | User pool próprio, sem cadastro aberto, grupo `admin`; ver [06 — Segurança](06-seguranca-e-privacidade.md) |
| Segredos | Vault corporativo + SSM | No SSM ficam **só** os dois tokens de serviço do cofre (`SecureString`); as chaves ficam no Vault |
| Imagens | ECR | Varredura na entrada (*scan on push*) e ciclo de vida que guarda as 5 últimas de cada variante |
| Domínio | Route 53 + ACM | Zona própria do Lens, delegada pela zona-mãe da empresa (que mora em outra conta), e certificado em `us-east-1`, como o CloudFront exige |
| Logs e alarmes | CloudWatch + SNS | Um log group por função, com 14 dias de retenção; alarmes de erro com aviso por e-mail ([07 — Observabilidade](07-observabilidade-e-operacao.md)) |
| Guarda de custo | AWS Budgets | Orçamento mensal filtrado pela tag `Application` do Lens, com aviso a 80% do real e a 100% do previsto |

### As três funções

| Função | Gatilho | Memória | Tempo máximo | Disco temporário | Detalhe |
|---|---|---|---|---|---|
| Hub | CloudFront → Function URL | 2 GB | 120 s | 1 GB | Baixa só o mart e o estado do S3; reconfere a cada 30 s se outra função mudou algo |
| Coletor | Agenda das 06:00, botão Atualizar, edição do catálogo | 3 GB | 15 min | 4 GB | Baixa a pasta de saída para o `/tmp`, roda o mesmo código do local e sobe só o que mudou |
| Renovação | Agenda das 07:00 | 256 MB | 60 s | padrão | Renova os dois tokens; as outras funções também renovam o próprio token ao ligar |

Uma rodada completa medida localmente levou **cerca de 3,5 minutos** (PTAX 1 s, OpenAI 46 s, Anthropic 16 s,
Google 106 s, normalização 43 s); a primeira rodada na AWS levou **128 s**. As duas cabem com folga nos 15 minutos da
Lambda; o plano B, se uma rodada um dia passar de ~10 minutos, é levar o coletor para uma tarefa Fargate Spot.

## Rede

O Vault corporativo só responde em endereço privado. Por isso as três funções rodam **nas subnets privadas que a
conta já tem**, com um grupo de segurança **só do Lens e sem nenhuma regra de entrada**; a saída para o cofre, o
banco, o S3 e as APIs dos provedores passa pelo Transit Gateway da empresa.

| Opção avaliada | Por que não |
|---|---|
| Subnets e endpoint S3 próprios na VPC da conta | Mexeria na tabela de rotas dividida com os nós de outro sistema e pediria o aval do time de rede |
| VPC própria com anexo no Transit Gateway | Isolamento total, mas o anexo sozinho custaria mais que todo o resto do Lens, e exigiria o time de rede |
| **Subnets existentes, grupo de segurança próprio** (escolhida) | Nada muda na VPC; estar na subnet não dá acesso a cluster, banco ou máquina de outro sistema, que têm os próprios grupos |

O CDK **não cria** VPC, subnet, rota, NAT, endpoint nem anexo, e um teste reprova a síntese se criar.

## Imagens

Um `Dockerfile` de Lambda, com duas variantes da mesma base:

| Variante | Para | O que tem |
|---|---|---|
| `coletor` | Coletor e renovação | Base oficial de Lambda em Python 3.12 (Amazon Linux 2023), dependências exportadas do `uv.lock` congelado, o código e os cabeçalhos do catálogo. O handler é escolhido pelo comando que o CDK passa |
| `hub` | API do hub | A mesma base mais a extensão do Lambda Web Adapter, com o `uvicorn` como ponto de entrada |

- A base em Python 3.12 foi escolhida porque a de 3.11 roda em Amazon Linux 2, com uma `glibc` antiga demais para as
  *wheels* de alguns pacotes (DuckDB).
- O adaptador fica só na variante do hub: nas funções de handler ele atrapalharia a chamada direta.
- Cada imagem tem cerca de 1,3 GB, e o build confere os imports dentro do container.
- Para o desenvolvimento local há outro `Dockerfile` (build da tela em Node e API em Python) e um `compose.yaml`
  que publica a porta só na própria máquina (`localhost`).

## Infraestrutura como código

AWS CDK em TypeScript, em quatro pilhas:

| Pilha | Região | O que cria |
|---|---|---|
| DNS | principal | A zona pública própria do Lens (retida se a pilha sair) |
| Certificado | `us-east-1` | O certificado do CloudFront, validado por DNS na zona |
| Base | principal | Os dois buckets, o ECR, o Cognito (pool, grupo `admin`, cliente sem segredo e sem OAuth), o grupo de segurança sem entrada, o tópico de alertas e o Budget |
| App | principal | As três Lambdas, as duas agendas, os alarmes, o CloudFront e os registros A e AAAA |

Decisões do CDK:

- **Sintetizador legado e nenhum *asset*:** as pilhas não dependem do *bootstrap* do CDK na conta. A imagem vai ao
  ECR por `docker push`, e a tela ao S3 por `sync`.
- **A política de leitura do bucket da tela mora na pilha Base**, aberta às distribuições da própria conta, para as
  pilhas Base e App não dependerem uma da outra (um ciclo de *exports*).
- **Recursos que guardam dado** (buckets, ECR, user pool) são **retidos** se a pilha sair; logs são apagados.
- **Nada pessoal no repositório:** o e-mail dos alarmes e o autor da implantação entram por contexto do CDK na hora
  do comando.
- **Tags de custo em tudo**, no padrão da conta: as chaves fixas (`Application`, `Workload`, `BusinessUnit`,
  `Company`, `Owner`, `Team`, `Project`, `Environment`, `Lifecycle`, `ManagedBy`, `Repo`, `Runbook`) por
  `Tags.of(app)`, o `Component` por um *Aspect* conforme o tipo de recurso (Compute, Storage, Network, Security,
  Monitoring) e o `CreateBy` pelo contexto. O que nasce fora do CDK (os tokens no SSM, o primeiro usuário do Cognito)
  recebe as mesmas tags no comando que o cria. Assim o custo do Lens aparece no Cost Explorer pela tag da aplicação.

**Teste do CDK** (`vitest`, 15 casos): nenhum recurso tagueável sem as chaves obrigatórias e com um `Component`
válido; o contrato das Lambdas com o código Python (imagem, *handler*, variáveis, concorrência, logs de 14 dias);
agendas no fuso de São Paulo; `/api/*` indo à Function URL por OAC, sem cache e com todos os métodos; o CloudFront
sem domínio quando não há certificado; e a rede da conta intocada.

## Esteira de entrega

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph G1["1 · Gates locais   "]
        direction LR
        py["pytest offline<br/>ruff"]
        ts["tsc estrito<br/>oxlint, build da tela"]
        cdkt["vitest do CDK<br/>tags, contrato, rede"]
    end
    subgraph G2["2 · Imagens   "]
        bld["docker build<br/>variantes coletor e hub"]
        push[("push no ECR<br/>tag nova por versão")]
    end
    subgraph G3["3 · Infraestrutura   "]
        diff["cdk diff<br/>por pilha"]
        ok{"revisado e<br/>autorizado?"}
        dep["cdk deploy"]
    end
    subgraph G4["4 · Tela   "]
        sync["sync do build<br/>para o S3"]
        inv["invalidação<br/>do CloudFront"]
    end
    G1 --> bld --> push --> diff --> ok
    ok -->|"sim"| dep --> sync --> inv
    ok -.->|"não"| G1
    class py,ts,cdkt,bld app
    class push dados
    class diff,dep,sync,inv infra
    class ok destaque
    style G1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style G2 fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style G3 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style G4 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **No retrato de novembro de 2026, a esteira é executada pelo Bruno**, comando a comando, com o perfil da conta; o próximo passo é levá-la ao
  GitHub Actions com um papel OIDC próprio do Lens, sem chave de acesso guardada.
- **Toda versão nova sai com uma tag nova de imagem.** A Lambda guarda o *digest* da imagem do dia em que foi criada:
  empurrar de novo a mesma tag não troca o código, e o `cdk diff` não vê diferença. Com a tag nova, o `diff` mostra a
  troca e o `deploy` atualiza as três funções.
- O ECR guarda as 5 últimas imagens de cada variante; apagar uma imagem que uma Lambda ainda usa a deixaria sem
  partir, então a publicação e a atualização das funções andam juntas.

## Ambientes

| Ambiente | Onde | Login | Segredos | Dados |
|---|---|---|---|---|
| Local | `uv` + `uvicorn` na máquina | Sem login, só `localhost` | Cofre do sistema operacional (`keyring`) | Pasta `_saida/` fora do Git; catálogo nos YAML do repositório |
| Docker local | `compose.yaml`, porta só em `localhost` | Sem login | O `keyring` do host entregue como **Docker secrets** em memória (fora do `docker inspect`), com as raízes de certificado do Windows para a rede com inspeção de TLS | As pastas do repositório montadas no container |
| Produção | Conta AWS dedicada da área de dados | Cognito, perfis `admin` e `leitor` | Vault, um caminho por função | S3 (bruto e mart) e PostgreSQL (catálogo) |

Não há ambiente de desenvolvimento na nuvem: o mesmo código e a mesma imagem de dados rodam no Docker local, e o
catálogo em banco é testado contra um PostgreSQL 17 local.

## A implantação, em etapas

Cada etapa teve a sua autorização explícita e o `diff` revisado antes:

| Etapa | O quê | Resultado (novembro de 2026) |
|---|---|---|
| 0 · Código | Armazenamento trocável (disco ou S3), credenciais do Vault, login, catálogo no banco, trava do Atualizar, filtro do Google, imagens e o CDK com testes | Testes verdes e tempo de coleta medido |
| 1 · Segredos e banco | Pasta, políticas e papel de token no Vault; segredos gravados por script que lê o cofre local sem imprimir valor; tokens no SSM; os parâmetros antigos do SSM conferidos por hash e apagados; base e papéis no PostgreSQL | Cada token lê a própria pasta, não lê a do outro e renova |
| 2 · Base e App | Zona, delegação, certificado, buckets, ECR, Cognito, funções, agenda, alarmes e CloudFront | Hub no ar com login e coleta das 06:00 agendada |
| 3 · Validação | Coleta na AWS comparada com a local, dia a dia, nos três provedores | **Mesmos totais ao centavo, dia a dia** |
| 4 · SSO | Login Google como provedor no **mesmo** user pool, sem migrar usuário | Próximo passo |

A base do Lens **nasceu de dentro da rede da conta**: a porta do banco não abre de fora da VPC, então a criação
(papéis, base, tabelas e a migração dos 44 itens do catálogo, conferidos item a item) rodou uma única vez numa Lambda
temporária com a imagem do Lens, apagada em seguida. O script é idempotente: rodar de novo só confere.

## O banco: uma base própria numa instância compartilhada

O hub precisa gravar (catálogo, donos, contas, histórico, a trava do Atualizar), e na Lambda não existe disco que
dure. Avaliadas cinco opções (Aurora Serverless próprio com pausa, DynamoDB, um RDS pequeno só do Lens, uma base num
cluster de produção de outro time e uma base própria numa instância PostgreSQL da área de dados compartilhada com
outras aplicações de pouca demanda), a escolha foi a última, para reduzir custo e simplificar a manutenção:

- a instância já fica ligada, então responde na hora, sem os segundos de despertar de um banco que pausa;
- já alcança a rede das Lambdas, sem mudar grupo de segurança;
- é PostgreSQL, o padrão da casa, e a carga medida da instância tem folga larga de CPU, memória, disco e conexões;
- uma instância, uma janela de manutenção e um backup atendem várias aplicações pequenas, em vez de um servidor
  ligado para cada uma.

O isolamento fica na própria base: papéis do Lens sem direito nas bases vizinhas e conexão revogada de `PUBLIC`
([06 — Segurança](06-seguranca-e-privacidade.md)). Se a demanda do Lens crescer, a saída está escrita: `pg_dump` da
base para um Aurora Serverless próprio com pausa, em minutos, mudando só o endereço no cofre.

## Custo

Nenhum valor é publicado. As técnicas que mantêm o custo da infraestrutura **bem abaixo da média de mercado para uma
ferramenta desse tipo**:

- **Nada ligado parado:** Lambda sob demanda no hub e no coletor; sem servidor, sem balanceador, sem nó dedicado.
- **Coleta que cabe na Lambda**, sem Fargate nem orquestrador.
- **Filtro na origem do Google:** do export de faturamento, só as linhas da Gemini entram no bruto, comprimido; a
  rodada caiu de cerca de 1,1 GB para menos de 300 KB, o que corta S3 e tráfego pelo Transit Gateway.
- **Sem NAT, sem endpoint e sem anexo de rede próprios:** a rede da conta já existia.
- **Base própria numa instância PostgreSQL compartilhada** com outras aplicações de pouca demanda, com plano de saída
  para um banco próprio se a demanda crescer.
- **Cognito no plano Lite**, logs com 14 dias, versões antigas do S3 apagadas em 30 dias, ECR com ciclo de vida.
- **Trava de 5 minutos no Atualizar**, que põe teto no número de coletas por hora.
- **Orçamento no AWS Budgets** pela tag da aplicação, com aviso antes de estourar, e o custo de AWS do próprio Lens
  visível pela mesma tag que ele usa para cruzar IA com infraestrutura.
