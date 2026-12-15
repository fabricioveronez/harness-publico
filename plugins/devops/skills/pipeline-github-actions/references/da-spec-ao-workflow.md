# Da especificação ao workflow

Como traduzir `docs/pipeline.md` (contrato neutro gerado pela skill `especificar-pipeline`) para
GitHub Actions. A especificação diz **qual regra** vale; aqui está **o mecanismo** que a cumpre.
Os termos da especificação têm significado fixo (glossário da `especificar-pipeline`): um
"gate" é bloqueio, não qualquer `if:`; "promoção" é o mesmo artefato avançando, não rebuild.

## Regras da tradução

- **Cada ID vira algo rastreável.** Gate, item de segurança e critério de entrega aparecem no
  YAML com um comentário `# GATE-001` (ou `SEC-`, `DATA-`, `REQ-`) no job ou step que o cumpre. É o que
  torna a conferência do relatório final uma busca, não uma interpretação.
- **Sem tradução clara, não invente.** Se o mecanismo depende de algo que a especificação não
  diz (nome do role na nuvem, URL do registry), use `# CONFIRMAR: <o que falta> (SEC-002)` e
  liste no relatório. Item que o GitHub Actions não consegue cumprir no plano/visibilidade do
  repositório vai para o usuário **antes** de escrever o YAML, com as alternativas.
- **A especificação manda.** Se a regra parece errada ou cara de cumprir, proponha a mudança
  ao usuário para ela entrar em `docs/pipeline.md` primeiro. Não ajuste a regra calado no YAML.
- **"Não definido"** numa seção significa que não se aplica: não crie mecanismo para ela.

## Tabela de tradução

| Na especificação | Em GitHub Actions | Atenção |
|---|---|---|
| Evento: proposta de mudança | `on: pull_request` | Fork não recebe secrets; nunca `pull_request_target` com checkout do código do PR (ver `seguranca-em-pipelines.md`) |
| Evento: mudança na branch principal | `on: push: branches: [main]` | Confirme o nome real da branch |
| Evento: tag de versão | `on: push: tags: ['v*']` | Padrão da tag vem da estratégia de versionamento |
| Evento: manual | `on: workflow_dispatch` | Jobs com `if:` precisam aceitar o evento (`boas-praticas-yaml.md`) |
| Evento: agendamento | `on: schedule: - cron:` | Cron em UTC; atrasos em horário de pico |
| Evento: conclusão de outra pipeline | `on: workflow_run` (mesmo repo) ou `repository_dispatch` (outro repo) | `workflow_run` roda com o código da branch padrão; dispatch entre repos exige token (ver `comandos-gh.md`) |
| Pipeline | Um arquivo em `.github/workflows/` | Pipelines que compartilham estágios → reusable workflow (`performance-e-reuso.md`) |
| Estágio | Job | Estágio com várias etapas internas continua sendo um job com vários steps |
| "Depende de" | `needs:` | |
| "Roda em" | `if:` no job com `github.event_name` / `github.ref` | Isso é regra de disparo, não gate |
| Artefato entre estágios | `actions/upload-artifact` / `download-artifact`, ou registry | Imagem de container: passe a tag/digest como `outputs` do job |
| Gate automático (teste, lint, cobertura, scan) | Job que falha + `needs:` dos estágios seguintes; em PR, required status check na proteção da branch | Gate que só existe como job não bloqueia merge sem a regra de proteção |
| Gate com aprovação humana | `environment:` com required reviewers | **Required reviewers só existem em repositório público nos planos Free, Pro e Team** (privado exige Enterprise). Fora disso, leve ao usuário: tornar público, Enterprise, ou aprovação via disparo manual (`workflow_dispatch`) restrito por quem pode disparar |
| Bypass "nenhum" | Proteção de branch/ruleset sem bypass; environment com "prevent self-review" | Depende de plano e permissões de admin — preflight |
| Ambiente | `environment: <nome>` no job de deploy | Secrets e variables de ambiente ficam no environment, não no repositório. Environments em repo privado exigem Pro, Team ou Enterprise |
| Promoção do mesmo artefato | Build uma vez; deploy por **digest** da imagem, passado entre jobs/workflows | Rebuild por ambiente viola a regra — só se a especificação registrar como restrição |
| Rollback | `workflow_dispatch` com input da versão/digest a implantar | |
| Identidade da pipeline com acesso mínimo | `permissions:` no topo com o mínimo (`contents: read`) e ampliação por job | Default do `GITHUB_TOKEN` depende da configuração da org/repo — declare sempre |
| Credencial federada de curta duração | OIDC: `permissions: id-token: write` no job + action de login do provedor com role/identidade federada | A confiança no provedor restringe repo, branch ou environment (`seguranca-em-pipelines.md`) |
| Credencial estática | `secrets.NOME` (de environment, se for por ambiente) | Registrar no relatório que exige rotação |
| Dado sensível (`DATA-`) | Secret no escopo que "Quem pode ler" define: environment quando só um ambiente lê; repositório quando uma execução de proposta de mudança também lê | Comentário `# DATA-00N` no step que consome o secret. "Quem fornece o valor: pessoa" → o secret é gravado pelo usuário (`! gh secret set`), e a data no `gh secret list` confirma a gravação |
| Escrita só no registry | `packages: write` (GHCR) ou credencial do registry externo restrita ao repositório da imagem | |
| Tempo máximo | `timeout-minutes` no job (e soma coerente com o limite da pipeline) | Default de 360 min mascara travamentos |
| Orçamento de execução limitado | `paths` / `paths-ignore`, `concurrency` com `cancel-in-progress`, cache | `paths` deve incluir o próprio workflow (`boas-praticas-yaml.md`) |
| Um deploy por ambiente de cada vez | `concurrency: group: deploy-<ambiente>` com `cancel-in-progress: false` | Cancelar um deploy no meio é pior que esperar |
| Execução nova cancela a anterior (CI) | `concurrency: group: ${{ github.workflow }}-${{ github.ref }}` com `cancel-in-progress: true` | |
| Precisa de rede interna | Runner self-hosted com label dedicada | Self-hosted em repo público é risco (`seguranca-em-pipelines.md`) |
| Retenção de artefatos | `retention-days` no upload; política de limpeza no registry | Retenção do registry não é configurada no workflow |
| Critério de entrega (REQ-) | Step de verificação no fim do job (curl, consulta ao registry/API) **e** fase 8 da skill | O step no YAML prova a cada execução; a fase 8 prova uma vez, de fora |

Fonte das restrições de plano (environments e required reviewers): documentação do GitHub
Actions, "Deployments and environments", consultada em 2026-12-15. Reconfirme no preflight —
regra de plano muda.
