---
name: especificar-pipeline
description: >
  Especifica a pipeline de CI/CD de um projeto ANTES de implementá-la, como um contrato neutro
  de plataforma em `docs/pipeline.md`: eventos de disparo, estágios e dependências, gates,
  ambientes e promoção, identidade e acessos, dados sensíveis, restrições operacionais e critério
  de entrega.
  Registra política (o quê e sob qual regra), nunca mecanismo (YAML, actions, runners) — a
  tradução para GitHub Actions é feita depois pela skill `pipeline-github-actions`, que usa o
  documento como referência. Conduzida pela skill `brainstorm`: analisa o projeto, pergunta as
  escolhas de política e só grava depois da consolidação validada pelo usuário.

  Use sempre que o usuário quiser definir, desenhar, planejar, especificar ou "pensar" a
  pipeline antes de escrever o workflow; disser "quero montar o CI/CD desse projeto", "como
  deveria ser a pipeline daqui", "define o fluxo de deploy antes de implementar", "o projeto
  mudou, atualiza a spec da pipeline"; ou quando a `pipeline-github-actions` for começar uma
  pipeline do zero sem `docs/pipeline.md` — mesmo sem a palavra "especificação". Não use para
  escrever ou corrigir o YAML (isso é a `pipeline-github-actions`) nem para documentar uma
  pipeline que já existe.
---

# Especificar pipeline

Cria e mantém `docs/pipeline.md`: o contrato da pipeline de CI/CD do projeto. Um documento por
projeto, cobrindo todas as pipelines dele (CI, deploy, release), porque é na relação entre elas
(o CI que libera o deploy, o deploy que promove para produção) que moram as decisões que mais
custam caro quando ficam implícitas.

O documento é **neutro de plataforma**. Ele descreve política, e a implementação escolhe o
mecanismo. Quem consome é a `pipeline-github-actions` (ou qualquer pessoa/agente que implemente
em outra plataforma), por isso o formato é fixo: `references/template-spec-pipeline.md`.

A conversa é conduzida pela skill `brainstorm` (ver **Composição com o `brainstorm`**): a análise
do projeto resolve os fatos, a entrevista resolve as escolhas, e nada é gravado antes de o
usuário validar a consolidação.

## Política, não mecanismo

É a regra que dá valor ao documento. Quase todo conceito de pipeline existe em todas as
plataformas — cota de execução, permissões da identidade da pipeline, aprovação manual,
concorrência. O que muda entre elas é o mecanismo e o número. Então o critério não é "isso
existe em outra plataforma?", é "isso é **regra** ou é **como cumprir a regra**?".

| Na especificação (política) | Fica para a implementação (mecanismo) |
|---|---|
| "Execução completa em até 10 min" | `timeout-minutes`, tipo de runner, cache |
| "A pipeline lê o repositório e escreve só no registry de imagens" | `permissions:` por job, escopo do token |
| "Credencial federada de curta duração para a nuvem" | OIDC + role, `id-token: write` |
| "Produção exige aprovação humana" | `environment` com reviewers |
| "Orçamento de execução limitado; evitar rodar em toda mudança" | filtros de `paths`, minutos do plano |

**Sinais de alerta** de que mecanismo vazou para o documento: nome de action (`actions/checkout`),
sintaxe de YAML (`on:`, `runs-on`, `${{ }}`), versão de runner ou imagem de build, nome de
token ou variável de ambiente da plataforma (`GITHUB_TOKEN`, `CI_JOB_TOKEN`) — inclusive dentro
de uma citação de fonte. Antes de gravar, releia o documento procurando esses sinais. Quando aparecer, reescreva como a regra que aquilo cumpre.
Se o usuário fizer questão de um mecanismo ("tem que ser self-hosted"), registre-o como
restrição com o motivo ("runner na rede interna, porque o banco não tem acesso público") — o
motivo é a política; o mecanismo vira consequência.

Os termos do documento (estágio, gate, ambiente, promoção, identidade, orçamento de execução)
têm significado fixo em `references/glossario.md`. Use-os com esse sentido: é o que permite à
implementação traduzir sem adivinhar.

## Composição com o `brainstorm`

O Modo Criação roda dentro da skill `brainstorm`. Ela traz o Protocolo de rigor (Decidido,
Inferido, Verificado, Em aberto), a análise crítica e a consolidação como portão; esta skill traz
a lente de pipeline, o template e a gravação.

Antes de começar, confira que a `brainstorm` está disponível. Se faltar, diga ao usuário que ela é
dependência obrigatória (plugin `uso-geral`) e pare: sem ela, a entrevista volta a decidir escolha
por inferência, que é o defeito que esta composição corrige.

Invoque a `brainstorm` e siga-a por inteiro, com estas sobreposições:

1. **Lente já confirmada.** Carregue `references/lente-pipeline.md` desta skill, sem a pergunta de
   confirmação de área.
2. **Fase 1.** Os Passos 0 a 2 do Modo Criação (análise e enriquecimento) vêm antes da primeira
   pergunta. O Passo 3 define o que se pergunta.
3. **Fase 2.** A análise crítica inclui os pontos da seção "Análise crítica" da lente.
4. **Portão estendido.** A consolidação (Passo 4) substitui a prévia do documento. A validação
   explícita da consolidação autoriza gravar `docs/pipeline.md`; nenhum outro arquivo é escrito
   durante a conversa. O documento de brainstorm (Fase 5) só é gerado se o usuário pedir.

O Modo Edição não passa pela `brainstorm`: ele parte do documento existente e tem fluxo próprio.

## Modos

Detectados pela presença de `docs/pipeline.md`; o usuário não precisa dizer qual.

- **Criação** — `docs/pipeline.md` não existe: analisa, enriquece, entrevista as escolhas,
  consolida e, depois da validação, gera o documento a partir do template.
- **Edição** — `docs/pipeline.md` existe: reanalisa o projeto, compara com o documento,
  entrevista só o que divergiu e atualiza preservando o resto.

Pedidos como "recria do zero" forçam Criação; avise que o arquivo atual será substituído e só
grave depois da confirmação.

## Modo Criação

### Passo 0 — Projeto sem código

Sem código para analisar, a fonte é um documento: `docs/trd.md` se existir (stack, arquitetura,
requisitos não-funcionais e dependências externas alimentam estágios, ambientes e restrições),
ou o documento que o usuário indicar (consolidação de brainstorm, PRD, descrição). Extraia o que
der, pule o Passo 1 e siga para o Passo 2. Itens que o documento marca como verificados entram
com a fonte.

Mesmo com código, leia `docs/trd.md` quando existir: requisitos não-funcionais e dependências
externas dele costumam virar gates e restrições.

### Passo 1 — Análise automática

Antes de perguntar qualquer coisa, inspecione o projeto. Para cada achado, anote o que ele
implica para a pipeline — o achado em si não interessa ao documento, a consequência sim.

| Onde olhar | O que revela |
|---|---|
| `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `Cargo.toml`, `Makefile`, `justfile` | comandos de build, teste e lint → estágios e gates de qualidade |
| `Dockerfile`, `docker-compose*.yml` | artefato é imagem → estágio de empacotamento e publicação em registry; serviços que os testes de integração precisam |
| `k8s/`, `helm/`, `charts/`, `kustomization.yaml` | destino de deploy e número de ambientes (overlays `dev`/`staging`/`prod`) |
| `terraform/`, `infra/`, `pulumi/`, `ansible/` | pipeline de infraestrutura separada, com plano revisável antes de aplicar → gate de aprovação |
| `.env.example`, `.env.sample` | credenciais e serviços externos → identidade e acessos necessários e dados sensíveis que a pipeline guarda |
| `git branch -r`, `git tag`, `CONTRIBUTING.md` | estratégia de branches e de release → eventos de disparo e versionamento |
| `.gitlab-ci.yml`, `Jenkinsfile`, `azure-pipelines.yml`, `.circleci/`, `.github/workflows/` já existentes | **só como insumo**: o que a pipeline atual faz ajuda a não esquecer etapas numa migração. Não copie a estrutura dela — extraia as regras |
| `docs/trd.md` | requisitos não-funcionais e dependências externas → gates e restrições |

Ao final, separe internamente: fatos inferidos (com o arquivo de origem), fatos a verificar no
Passo 2 e escolhas, que seguem para o Passo 3.

### Passo 2 — Enriquecimento externo

Para cada destino ou serviço externo identificado (registry, nuvem, cluster gerenciado, serviço
de terceiro), busque com as ferramentas disponíveis (MCP de documentação, `context7`, busca web)
os fatos que mudam a política: se a nuvem aceita identidade federada, limites de push do
registry, cotas que afetam o orçamento de execução. Prefira a ferramenta mais especializada.

**Busque sobre o destino, nunca sobre a plataforma de CI.** A pergunta é "a AWS aceita
identidade federada de uma pipeline externa?", não "como o GitHub Actions se autentica na AWS?".
Documentação de plataforma de CI (guias de actions, tokens da plataforma, exemplos de workflow)
responde *como cumprir* a regra — é mecanismo, e citá-la como fonte traz o mecanismo junto para
o documento (nome de action, nome de token). Se a única fonte que confirma um fato é da
plataforma de CI, registre só o fato neutro ("o registry aceita credencial de curta duração
emitida por execução") e deixe a fonte de fora; a implementação reencontra o mecanismo quando
precisar.

O resultado é **fato Verificado**, não decisão: entra na consolidação com a fonte e a data da
consulta, e a escolha que ele informa continua com o usuário. Página de fornecedor descreve o
caminho feliz e vende o produto — registre o que ela afirma, não adote a recomendação dela como
escolha do projeto. Sistemas internos não se buscam: vêm da entrevista.

### Passo 3 — Entrevista e rodada de confirmação

Classifique cada lacuna como **fato** ou **escolha** (seção "Fato ou escolha" da lente). Fato se
infere dos arquivos ou se verifica numa fonte, com a data. Escolha se pergunta, mesmo quando a
busca do Passo 2 aponta a opção mais segura: o resultado da busca entra na pergunta como
justificativa da recomendação. Os temas que a lente lista como "sempre escolha" passam pela
entrevista ou pela rodada de confirmação em todo projeto.

A entrevista fica curta por não perguntar fato, e não por um limite de perguntas. Siga o formato
da seção "Perguntas" da lente, usando a ferramenta de perguntas com opções quando o harness
oferecer uma.

**Rodada de confirmação.** Antes da consolidação, apresente toda escolha que a entrevista não
cobriu com a opção recomendada já marcada e o impacto em uma linha. As de alto impacto
(identidade, dados sensíveis, rollback, comportamento em proposta de mudança, promoção) vão uma a
uma; as demais, em bloco. O passo termina quando nenhuma escolha está em **Inferido**: cada uma
foi decidida pelo usuário ou adiada por ele como **Em aberto**.

### Passo 4 — Consolidação e gravação

Apresente a consolidação da Fase 4 da `brainstorm`: a tabela `Decisão | Escolha | Justificativa |
Estado`, agrupada pelas seções de `references/template-spec-pipeline.md`, com o ID que cada item
vai receber e o estado de cada linha (Verificado sempre com fonte e data). Depois dela, os pontos
Em aberto, cada um com o motivo e o que o destrava. Essa tabela é o portão; o documento não é
mostrado antes de ser gravado.

Correção do usuário volta para a tabela, que é reapresentada até a validação explícita. Validada,
monte o documento a partir do template seguindo "Da consolidação ao documento" (lente): cada item
do documento corresponde a uma linha validada, com a marcação do estado dela.

Numere os IDs em sequência por prefixo (`GATE-001`, `SEC-001`, `DATA-001`, `REQ-001`). Seção que
não se aplica recebe "Não definido" com o motivo — nunca some do documento, senão a implementação
não distingue "não se aplica" de "esquecido".

Crie `docs/` se não existir. Se o usuário cancelar, não grave nada.

## Modo Edição

### Passo 1 — Leitura

Leia `docs/pipeline.md` inteiro. Se estiver vazio ou sem as seções reconhecíveis, trate como
Criação e avise. Se `spec_format_version` for diferente da versão do template atual, migre a
estrutura preservando o conteúdo e mostre o que mudou de lugar. Da versão 1 para a 2: a linha
"Segredos" da seção 5 vira insumo da seção 6 (Dados sensíveis), que entra como divergência (d);
cada item marcado `[premissa]` entra como divergência (c), porque escolha não confirmada não fica
no documento.

### Passo 2 — Reanálise

Repita a análise do Modo Criação (Passo 1) sobre o projeto. **Não use o YAML de pipeline gerado
a partir deste documento como fonte**: o documento é a fonte da verdade e o workflow deriva dele.
Se o workflow diverge da especificação, quem está errado é o workflow — isso é assunto da
implementação, não motivo para mudar o contrato. A exceção é o usuário dizer que a mudança no
workflow foi intencional e deve subir para a especificação.

Destinos ou serviços externos **novos** passam pelo enriquecimento (Passo 2 da Criação). Os já
documentados não são rebuscados.

### Passo 3 — Divergências

Compare o documento com o estado reanalisado e classifique, em todas as seções:

- **(a) Mudança no projeto não refletida** — serviço novo no compose, novo ambiente nos overlays,
  nova credencial no `.env.example`, nova pipeline de infraestrutura
- **(b) Item do documento que não se verifica mais** — destino removido, estágio sem o que
  construir, ambiente que deixou de existir
- **(c) Ambíguo** — algo mudou, mas não dá para saber se é mudança real de política
- **(d) Seção ausente** — documento criado antes de uma seção existir no template

Sem divergências: diga que o documento está sincronizado e encerre sem editar.

### Passo 4 — Entrevista focada e gravação

Para cada divergência, ofereça **atualizar**, **manter** ou **ignorar**. Não reentreviste o que
continua correto — é trabalho que o usuário já aprovou. Itens novos ganham o próximo número do
prefixo; IDs existentes nunca são renumerados, porque a implementação e os relatórios os
referenciam. Item removido sai do documento, e o ID dele não é reaproveitado.

Mostre o resumo (seções alteradas × preservadas), atualize `last_updated` e grave só no fim.
Cancelar em qualquer ponto deixa o arquivo original intacto.

## Depois da gravação

Diga em uma linha o próximo passo: implementar com a `pipeline-github-actions`, que lê
`docs/pipeline.md` na fase de mapeamento e confere cada ID no relatório final. Não comece a
implementação sem o pedido do usuário.

## Referências

- `references/lente-pipeline.md` — lente imposta à `brainstorm`: fato × escolha, temas que sempre
  são escolha, formato das perguntas, pontos da análise crítica e mapeamento da consolidação para
  o documento. Carregar no início do Modo Criação.
- `references/template-spec-pipeline.md` — estrutura canônica do documento. Consultar sempre
  ao gerar ou editar.
- `references/glossario.md` — significado fixo dos termos. Consultar quando houver dúvida sobre
  em que seção um item cabe ou como nomeá-lo.

## Fora do escopo

Esta skill **não**:

- Escreve, revisa ou corrige YAML de pipeline (papel da `pipeline-github-actions`)
- Documenta uma pipeline existente a partir do workflow (é outro problema: descreve o que já
  está feito, em vez de decidir o que deve ser feito)
- Cria TRD ou ADR (papel da `escrever-trd`) — decisão técnica durável e global da pipeline, como
  a escolha da plataforma de CI, vai para um ADR por lá
- Escolhe a plataforma de CI/CD
- Grava `docs/pipeline.md` antes da validação explícita da consolidação
