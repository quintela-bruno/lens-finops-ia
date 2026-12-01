# 08 — Qualidade e engenharia

## Níveis de rigor

O menor rigor que cabe, com os mesmos nomes usados na plataforma de dados da empresa, para quem circula entre os
projetos:

| Nível | Quando | O que exige |
|---|---|---|
| N0 · consulta | Resposta a uma pergunta | Fonte citada; sem commit |
| N1 · documento, fila, catálogo | Texto e configuração | Commit direto ou PR curta |
| N2 · código que ainda não alimenta ninguém | Coletor rodando local, script, teste | Teste que falha antes e passa depois, uma vez cada, colado no commit ou na PR |
| N3 · o que alguém lê para decidir | Relatório agendado, alerta, número para diretoria ou board, qualquer escrita na conta de um provedor | Spec, teste vermelho e verde, reconciliação contra a fatura e revisão de outra pessoa ou de um revisor cético |

## Testes

`pytest` **offline**: os testes não chamam provedor nenhum. Um módulo de *fakes* simula as respostas paginadas das
APIs dos provedores e do Banco Central; os testes de pouso e de mart usam diretórios temporários; o S3, o Cognito e a
Lambda entram como clientes falsos. O cofre do sistema operacional é **isolado em todos os testes**, por padrão: os
testes nunca leem nem gravam o cofre de quem os roda.

| Área | O que os testes garantem |
|---|---|
| Cliente | O `GET` devolve o JSON e manda a credencial; **não existe método de escrita** (teste parametrizado por verbo); o cliente interno **recusa** o que não for `GET`; repete em 429 e 5xx; o erro vira exceção própria **sem a chave** |
| Credenciais | Lê do cofre do SO; sem chave, a mensagem diz o comando para cadastrar; com o Vault configurado, lê o token do SSM, renova e lê a pasta uma vez por processo; erro do Vault sem o token; o hub sabe quais contas têm credencial **sem ler a chave** |
| Pouso e armazenamento | O id da rodada é o carimbo UTC; o bruto vai para a pasta da data com procedência; o manifesto conta o que entrou; a pasta do S3 desce para o `/tmp` e sobe só o que mudou |
| Coletores | OpenAI: dia em meia-noite UTC, paginação por cursor e por página, **recuo de agrupamento**, uma rodada inteira **só faz `GET`**. Anthropic: janelas de até 31 dias, só `GET` com recuo de agrupamento e custo em centavos convertido. Google: só a tabela padrão e **só as linhas da Gemini** no bruto, comprimido. PTAX: datas no formato do Banco Central |
| Relatório | Linhas de custo com data UTC; cobertura pelo catálogo; inventário de chaves com as marcas; **o relatório não tem e-mail** |
| Normalização | Linha de cobrança vira modelo e tipo de token; custo em FOCUS com o dono do catálogo; Google pelo export nos dias que ele cobre e pelo CSV nos outros, **sem contar o mesmo dia duas vezes**; a rodada nova **não apaga o histórico**; o mart gravado é lido pelo DuckDB |
| API e hub | Visão geral, custos agrupados, chaves de todos os provedores, Google, catálogo e fila, alertas derivados; edição do catálogo com campos permitidos e recusa de valor com cara de segredo; **trava de 5 minutos no servidor** e trava que segue enquanto a coleta roda |
| Login | Sem sessão, cookie, senha errada, troca de senha obrigatória, leitor contra admin, token vencido, de outro cliente e de outro emissor |
| Catálogo no banco | Os YAML vão e voltam do banco iguais, com os comentários; histórico de mudanças; trava por escrita condicional. Roda no SQLite e, quando há um **PostgreSQL 17 local** (a versão da produção), contra ele |
| Funções da nuvem | O hub responde à rota de saúde **na hora** e o resto espera ficar pronto; o coletor falha quando um passo falha; a criação da base cria os papéis, migra o catálogo, é idempotente e confere que o hub não cria tabela e o coletor não apaga o catálogo |
| Chat de ajuda | Modelo travado, resposta em *streaming*, **nada da conversa no log** |
| Infraestrutura (CDK, `vitest`) | Tags obrigatórias em todo recurso; o contrato das três funções com o código Python; logs de 14 dias; agendas no fuso de São Paulo; `/api/*` por OAC sem cache; CloudFront sem domínio quando não há certificado; **nenhuma VPC, subnet, rota, NAT, endpoint ou anexo criado** e grupo de segurança sem entrada |

| Retrato | Testes Python | Código Python de produção | Tela | CDK |
|---|---|---|---|---|
| Outubro de 2026 (fundação) | 34 em 8 arquivos | ~1.450 linhas | ~1.850 linhas de TypeScript, 8 páginas | — |
| Novembro de 2026 (na AWS) | 114 em 18 arquivos | ~5.000 linhas em 25 módulos | ~4.500 linhas de TypeScript, 11 páginas | 4 pilhas, 15 testes |

## Ferramentas e gates locais

| Ferramenta | Uso |
|---|---|
| `uv` | Ambiente e dependências travadas (`uv.lock`), TLS nativo; as dependências da nuvem (`boto3`, `psycopg`) são um extra opcional, que o local não instala |
| `ruff` | Lint com regras de estilo, imports, *pyupgrade* e *bugbear*, linha de 120 |
| `pytest` | Antes de todo commit de código |
| TypeScript estrito + `oxlint` | Na tela; `npm run build` precisa passar |
| `tsc` + `vitest` | No CDK, antes de todo `diff` |
| Docker | As duas variantes da imagem de Lambda constroem e importam todo o código dentro do container |

## Processo

- **Decisão de estrutura vira ADR** (contexto, opções, decisão, consequências), com status explícito: *proposta* não
  é *decisão*. Sete ADRs foram escritas no primeiro dia, e doze até novembro de 2026 (ver [09 — Decisões e aprendizados](09-decisoes-e-aprendizados.md)).
- **Número cita a fonte e a data.** Endpoint, arquivo ou fatura, e quando. Sem medição, o texto diz **NÃO MEDIDO**;
  na documentação dos provedores, o que a doc não afirma é marcado **NÃO CONFIRMADO** (que não é o mesmo que "não
  existe").
- **Commit diz o porquê**, não só o quê.
- **Plano longo**: mostrar em três linhas e seguir; parar antes do que não se desfaz (escrita em provedor, apagar
  dado, push com força, merge).
- **Infraestrutura em etapas, cada uma com a sua autorização.** Nada é criado na AWS nem no cofre sem a etapa
  aprovada; antes de cada `deploy`, o `cdk diff` é mostrado e revisado. A ida para a nuvem foi feita em etapas
  (código, segredos e banco, base, aplicação) e validada comparando a coleta na nuvem com a local, dia a dia, com os
  mesmos totais.
- **Medir antes de decidir.** A duração da coleta foi medida passo a passo antes de escolher Lambda em vez de Fargate;
  o tamanho do bruto do Google foi medido antes de filtrar; o tempo de partida do hub ganhou log por fase antes de
  qualquer otimização.
- **Fora deste repositório, nada sem pedido**: os outros sistemas são só leitura; integração futura é PR no
  repositório dono, pelas regras de lá.
- **Clone local não é inventário.** Sistema ativo é o que aparece no retrato oficial da plataforma de dados, no
  console do provedor ou na palavra do dono; cópias locais têm projeto descontinuado e experimento.

## Convenções

- Código, tabela, coluna e arquivo de dado em inglês e `snake_case`, no padrão de nomes do dbt da plataforma de
  dados (`fct_`, `dim_`, `<sistema>_<entidade>_id`, `<evento>_at_brt`, `is_`/`has_`), para que um dia o modelo entre
  lá sem renomear nada. Colunas de custo no FOCUS em `snake_case`.
- Documentação, comentário e commit em português.
- Datas como dado em ISO; nos textos, dd/mm/aaaa.
- A tela segue o design system do projeto de atendimento: tokens, casca (barra lateral e topo) e componentes
  extraídos do código dele; cor nova só se estiver no brand kit.
- Infraestrutura: prefixo único do projeto em todo recurso da AWS e do cofre, e o conjunto de tags de custo da conta
  em todo recurso que aceita tag.

## Desenvolvimento assistido por IA

O repositório foi construído com Claude Code como par de desenvolvimento, a partir de regras explícitas num arquivo de
instruções que vale para pessoas e para sessões de agente: fontes oficiais, segredos fora do chat, só leitura nos
provedores, nada de texto de conversa, estado e fila como arquivos. As armadilhas conhecidas (TLS corporativo, custo
por chave inexistente no Google, dado de provedor que muda depois de publicado, alias de modelo que troca) foram
escritas antes de existir código. Cada mudança de código é commitada com o teste que falhou antes e passou depois, e
toda decisão de estrutura (doze até novembro de 2026) virou ADR com as opções descartadas.
