# Relatório final

Em pt-BR, neste formato. A tabela de resultado é por job, não por run: `skipped` aparece como **não testado**.

```markdown
## Resultado

| Workflow | Gatilho testado | Job | Resultado |
|---|---|---|---|
| CI | pull_request | verificar | ✅ |
| CI | push main | publicar | ✅ |
| Provisionamento | workflow_dispatch | plan | ⚪ skipped — não testado |

## Atendimento da especificação
(só quando existe `docs/pipeline.md`; um ID por linha)

| ID | Item | Situação | Evidência |
|---|---|---|---|
| GATE-001 | Testes antes de empacotar | ✅ atendido | job `verificar` é `needs` de `publicar` |
| SEC-003 | Credencial federada para a nuvem | ✅ atendido | OIDC com role restrita ao namespace |
| DATA-001 | Token do registry legível só no deploy | ✅ atendido | `gh secret list --env producao` lista o secret; ausente no nível do repositório |
| REQ-002 | Staging responde com a versão nova | ⚪ não exercitado | deploy de staging não foi disparado |

## Verificação externa
- (o que foi conferido fora do GitHub e como: curl, certificado, portas, API do provedor, registry)

## Correções feitas
- `abc1234` fix(escopo): ... — causa: ...

## Não exercitado
- (caminhos/jobs que não rodaram e como testá-los)

## Pendências
- (docs que ficaram desatualizados, segredo que vazou e deve ser rotacionado, follow-ups)
```
