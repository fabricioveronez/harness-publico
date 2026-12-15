# especificar-pipeline

Skill que especifica a pipeline de CI/CD de um projeto **antes** de implementá-la. Gera `docs/pipeline.md`, um contrato neutro de plataforma com eventos de disparo, estágios, gates, ambientes e promoção, identidade e acessos, dados sensíveis, restrições operacionais e critério de entrega. A implementação vem depois, com a skill `pipeline-github-actions`, que lê o documento e confere cada item no relatório final.

O documento registra **política, não mecanismo**. Cota de execução, permissões da identidade da pipeline e aprovação manual existem em todas as plataformas; o que muda é como cada uma cumpre a regra. Por isso a especificação diz "a pipeline lê o repositório e escreve só no registry", e a implementação decide que isso vira `permissions:` no GitHub Actions ou escopo de token no GitLab.

A conversa do Modo Criação é conduzida pela skill `brainstorm` (plugin `uso-geral`), da qual esta skill depende. A análise do projeto e a busca externa resolvem os **fatos**; as **escolhas de política** (rollback, concorrência, identidade, dados sensíveis, comportamento em PR) são sempre perguntadas ou confirmadas, com a opção recomendada marcada. Antes de gravar, a skill apresenta a consolidação da `brainstorm` (decisão, escolha, justificativa e estado de cada item) como portão: o documento só é escrito depois da validação explícita.

## Estrutura

```
skills/especificar-pipeline/
├── SKILL.md                          ← regra de neutralidade, composição com a brainstorm, modos Criação e Edição
└── references/
    ├── lente-pipeline.md             ← lente imposta à brainstorm: fato × escolha, temas, crítica, consolidação → documento
    ├── template-spec-pipeline.md     ← estrutura canônica de docs/pipeline.md (8 seções)
    └── glossario.md                  ← significado fixo de estágio, gate, ambiente, promoção...
```

## O documento gerado

`docs/pipeline.md`, um por projeto, cobrindo todas as pipelines dele:

1. **Visão geral**: pipelines do projeto e eventos de disparo
2. **Estágios e dependências**: o que cada estágio entrega
3. **Gates** (`GATE-nnn`): o que bloqueia o avanço
4. **Ambientes e promoção**: ordem, aprovação humana, rollback
5. **Identidade e acessos** (`SEC-nnn`): acesso mínimo e tipo de credencial
6. **Dados sensíveis** (`DATA-nnn`): o que a pipeline guarda, quem pode ler, quem fornece o valor e a validade, sem nome de variável
7. **Restrições operacionais**: tempo máximo, orçamento de execução, concorrência
8. **Critério de entrega** (`REQ-nnn`): o que prova, fora da plataforma de CI, que a pipeline entregou

O cabeçalho traz `spec_format_version`, para que mudanças futuras no formato não quebrem quem consome o documento.

## Modos

- **Criação**, quando `docs/pipeline.md` não existe: analisa Dockerfile, compose, Kubernetes, IaC, comandos de build e teste, estratégia de branches e `docs/trd.md`. Pipelines de outras plataformas entram só como insumo, por exemplo numa migração. Sem código, parte do `docs/trd.md` ou de outro documento.
- **Edição**, quando o documento existe: reanalisa o projeto, classifica as divergências e atualiza só o que o usuário aprovar. O YAML gerado a partir da especificação não é fonte: a especificação é a fonte da verdade.

## Skills relacionadas

- **pipeline-github-actions**: implementa o documento em GitHub Actions (`references/da-spec-ao-workflow.md`)
- **brainstorm** (plugin uso-geral): conduz a conversa do Modo Criação; dependência obrigatória
- **escrever-trd** (plugin spec-driven-development): o `docs/trd.md` é insumo; decisões globais da pipeline viram ADR por lá

## Exemplos de uso

```
Quero definir a pipeline desse projeto antes de implementar no GitHub Actions

Ainda não tem código, especifica a pipeline a partir do TRD

Como deveria ser o CI/CD daqui? Temos staging e produção no Kubernetes

O projeto ganhou um worker novo, atualiza a especificação da pipeline
```

## Limitações conhecidas

- Não escreve YAML nem escolhe a plataforma de CI/CD
- Não documenta uma pipeline já implementada a partir do workflow
- Não tem modo de verificação entre a especificação e o YAML; a conferência dos IDs acontece no relatório final da `pipeline-github-actions`
