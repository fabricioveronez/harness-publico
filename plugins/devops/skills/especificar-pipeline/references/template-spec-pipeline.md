---
spec_format_version: 2
projeto: <nome do projeto>
date_created: <AAAA-MM-DD>
last_updated: <AAAA-MM-DD>
---

# Especificação da pipeline — <nome do projeto>

> Contrato da pipeline de CI/CD do projeto, neutro de plataforma. Criado e mantido pela skill
> `especificar-pipeline`; implementado a partir dele (ex.: `pipeline-github-actions`).
> Descreve **política** (o quê e sob qual regra), nunca **mecanismo** (sintaxe, actions, runners).
> Termos com significado fixo: ver o glossário da skill.
> Item que não se aplica recebe "Não definido — <motivo>"; nenhuma seção é omitida.
> Origem de cada item: [usuário] decidido pelo usuário; [projeto] fato inferido dos arquivos;
> [busca: fonte, AAAA-MM-DD] fato verificado numa fonte externa. Item em aberto fica em Pendências.

---

## 1. Visão geral

<!-- Para que serve a pipeline do projeto, em 2-3 linhas. Liste cada pipeline lógica
     (ex.: CI da aplicação, deploy, infraestrutura, release) e o evento que dispara cada uma,
     em termos neutros: mudança na branch principal, proposta de mudança (PR/MR), criação de
     tag de versão, disparo manual, agendamento, conclusão de outra pipeline. -->

<propósito em 2-3 linhas>

| Pipeline | Eventos de disparo | O que entrega |
|---|---|---|
| `<ex.: CI da aplicação>` | `<ex.: proposta de mudança; mudança na branch principal>` | `<ex.: código validado e imagem publicada>` |
| `<ex.: Deploy>` | `<ex.: conclusão do CI na branch principal; manual>` | `<ex.: versão em staging e, após aprovação, em produção>` |

---

## 2. Estágios e dependências

<!-- Os estágios de cada pipeline, na ordem, com o que cada um entrega e de quem depende.
     Um estágio é uma unidade de trabalho com entrega própria — não um comando.
     "Roda em" diz em quais eventos o estágio executa (ex.: um estágio de publicação que não
     roda em proposta de mudança). -->

| Pipeline | Estágio | Entrega | Depende de | Roda em |
|---|---|---|---|---|
| `<CI>` | `<ex.: validar>` | `<ex.: lint, testes unitários e de integração aprovados>` | — | `<ex.: todos os eventos>` |
| `<CI>` | `<ex.: empacotar>` | `<ex.: imagem versionada no registry>` | `<validar>` | `<ex.: só branch principal e tag>` |

```mermaid
flowchart LR
  validar --> empacotar --> deploy_staging --> aprovacao{{aprovação}} --> deploy_producao
```

---

## 3. Gates

<!-- O que bloqueia o avanço. Cada gate tem critério objetivo e diz o que acontece se falhar.
     "Bypass" é quem pode passar por cima e em que condição — ou "nenhum". -->

| ID | Antes de | Critério | Se falhar | Bypass |
|---|---|---|---|---|
| GATE-001 | `<ex.: empacotar>` | `<ex.: todos os testes passam; cobertura ≥ 80%>` | `<ex.: pipeline para; nada é publicado>` | `<ex.: nenhum>` |
| GATE-002 | `<ex.: deploy em produção>` | `<ex.: aprovação humana de alguém do time de plataforma>` | `<ex.: deploy aguarda; expira em 24h>` | `<ex.: nenhum>` |

---

## 4. Ambientes e promoção

<!-- Os ambientes de destino, em ordem de promoção. Promoção = o MESMO artefato avançando de
     um ambiente para o próximo (não um rebuild). Diga como cada promoção acontece. -->

| Ordem | Ambiente | Destino | Como recebe a versão | Aprovação humana |
|---|---|---|---|---|
| 1 | `<ex.: staging>` | `<ex.: cluster Kubernetes de staging>` | `<ex.: automático após o CI na branch principal>` | `<não>` |
| 2 | `<ex.: produção>` | `<ex.: cluster Kubernetes de produção>` | `<ex.: promoção do artefato validado em staging>` | `<sim — GATE-002>` |

**Rollback:** `<ex.: reimplantar a versão anterior do mesmo artefato; manual>`

---

## 5. Identidade e acessos

<!-- Com que identidade a pipeline age e o MÍNIMO que cada uso precisa. Política, não
     mecanismo: "lê o repositório", não "permissions: contents: read".
     Tipo de credencial: federada de curta duração (preferível quando o destino aceita) ou
     estática de longa duração (diga por quê). -->

| ID | Quem/qual estágio | Acessa | Nível mínimo | Tipo de credencial |
|---|---|---|---|---|
| SEC-001 | `<ex.: todos>` | `<repositório do projeto>` | `<leitura>` | `<identidade própria da pipeline>` |
| SEC-002 | `<ex.: empacotar>` | `<registry de imagens>` | `<escrita só no repositório da imagem>` | `<ex.: estática — o registry não aceita federação>` |
| SEC-003 | `<ex.: deploy>` | `<ex.: nuvem / cluster de produção>` | `<ex.: implantar no namespace da aplicação>` | `<federada de curta duração>` |

---

## 6. Dados sensíveis

<!-- Os dados sensíveis que a PIPELINE guarda e usa, um por linha. Só o escopo da pipeline:
     segredo da aplicação que a pipeline não toca fica fora (o limite de acesso a ele, se
     relevante, vai na seção 5). Descreva o dado, nunca o nome da variável que o guarda.
     Credencial federada não guarda dado sensível e não aparece aqui.
     "Quem pode ler" é o estágio e o ambiente; uma execução vinda de proposta de mudança é
     um leitor que precisa ser dito explicitamente (pode ou não pode).
     "Validade" de uma credencial emitida por fornecedor é fato verificado: fonte e data. -->

| ID | Dado | Serve a | Guardado em | Quem pode ler | Quem fornece o valor | Validade e renovação |
|---|---|---|---|---|---|---|
| DATA-001 | `<ex.: token de escrita no registry de imagens>` | `<SEC-002>` | `<ex.: cofre de segredos da plataforma de CI>` | `<ex.: estágio empacotar, inclusive em proposta de mudança (só leitura de imagens base)>` | `<ex.: pessoa; o valor nunca passa pelo agente>` | `<ex.: sem validade; renovação manual quando revogado>` |
| DATA-002 | `<ex.: credencial de acesso ao cluster>` | `<SEC-003>` | `<ex.: cofre de segredos, restrito ao ambiente de produção>` | `<ex.: só o estágio de deploy em produção; nunca proposta de mudança>` | `<ex.: pessoa>` | `<ex.: 7 dias [busca: docs do provedor, AAAA-MM-DD]; renovação manual>` |

Nenhum dado desta seção aparece em log, artefato ou imagem.

---

## 7. Restrições operacionais

<!-- Limites que a implementação precisa respeitar, como política. -->

| Dimensão | Restrição |
|---|---|
| Tempo máximo | `<ex.: CI completo em até 10 min; deploy em até 15 min>` |
| Orçamento de execução | `<ex.: limitado — não rodar em mudança só de documentação>` |
| Concorrência | `<ex.: um deploy por ambiente de cada vez; execução nova de CI na mesma branch cancela a anterior>` |
| Onde executa | `<ex.: sem restrição / precisa de rede interna porque <motivo>>` |
| Retenção de artefatos | `<ex.: imagens de branch por 30 dias; versões com tag para sempre>` |

---

## 8. Critério de entrega

<!-- O que, verificado FORA da plataforma de CI, prova que a pipeline entregou. "O job ficou
     verde" não é critério: é o que precisa ser verdade no mundo depois que ele fica verde. -->

| ID | Pipeline | Critério verificável | Como verificar |
|---|---|---|---|
| REQ-001 | `<CI>` | `<ex.: imagem com a tag do commit existe no registry>` | `<ex.: consultar o registry pela tag>` |
| REQ-002 | `<Deploy>` | `<ex.: a aplicação em staging responde 200 no health check com a versão nova>` | `<ex.: requisição ao endpoint de saúde e conferência da versão>` |

---

## Pendências

<!-- Itens Em aberto: decisões que o usuário adiou, cada uma com o motivo e o que a destrava.
     "Nenhuma" se não houver. -->

- <ex.: ferramenta do GATE-002 (lint) — o projeto não tem linter; destrava na implementação, com a escolha registrada no TRD>
