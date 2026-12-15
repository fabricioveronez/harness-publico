# kubernetes-practices

Skill prescritiva e didática para manifests Kubernetes (YAML) na perspectiva de app developer — labels, deployments, services, probes, resource limits, ConfigMaps/Secrets, HPA, security context e ingress. Aplica convenções diretamente aos manifests, e tem guias de aprofundamento para quando o aluno quer entender o "porquê" das práticas.

Além de escrever, a skill **valida**: um gate de qualidade em 3 níveis (esquema com kubeconform → validação pela API do cluster com `kubectl apply --dry-run=server` → rollout num cluster kind efêmero) prova que o cluster aceita os manifests e que os workloads sobem com eles antes do deploy. O nível 1 roda sem cluster; o nível 2 pega o que o esquema não vê — selector que não casa com o template, requests maior que limits, mudança em campo imutável; o nível 3 pega o que só aparece com o pod rodando — Secret ausente, `runAsNonRoot` com imagem root, probe na porta errada.

Quando a aplicação depende de recursos externos (banco gerenciado, cache, fila, storage), a skill faz a triagem de cada dependência: se for reproduzível ou emulável, sobe um substituto temporário no cluster efêmero (ex.: `postgres:16` no lugar de um RDS Postgres 16, MinIO no lugar do S3) e liga a aplicação a ele sem editar o repositório; se não for, reporta o nível como parcial e diz por quê. Nunca aponta a validação para o recurso real.

A validação é não-invasiva: não altera os manifests e não grava nada nos clusters do usuário — o nível 3 roda num cluster que o próprio gate cria, com kubeconfig temporário, e apaga ao final.

Ativa sempre que a tarefa envolver escrever, revisar ou validar manifests K8s, mesmo sem o usuário pedir explicitamente por "boas práticas".

## Estrutura

```
skills/kubernetes-practices/
├── SKILL.md                                 ← guia prescritivo (sempre carregado)
└── references/                              ← carregados sob demanda
    ├── anatomia-de-um-deployment.md         ← Pod/RS/Deployment/Service + ciclo de vida
    ├── probes-e-resiliencia.md              ← liveness/readiness/startup, PDB, replicas
    ├── recursos-e-scheduling.md             ← requests/limits, QoS, OOMKilled, HPA, namespaces
    ├── configuracao-e-secrets.md            ← ConfigMap, Secret, montagem, rotação
    └── validacao-de-qualidade.md            ← gate de 3 níveis: kubeconform + dry-run + rollout efêmero; substitutos de dependências externas
```

O `SKILL.md` cobre o "o que fazer" (regras prescritivas). Os references explicam o "porquê" e cobrem casos do mundo real — incidentes, erros comuns de iniciante, anatomia de manifests linha a linha.

## Pré-requisitos e configuração

- Familiaridade com conceitos core de K8s (Pod, Deployment, Service, Ingress)
- Nível 1 do gate: **kubeconform** via container (`ghcr.io/yannh/kubeconform:v0.8.0`) ou binário — não precisa de cluster; baixa os esquemas de `raw.githubusercontent.com`
- Nível 2 do gate: acesso a um cluster (kind, k3d, minikube ou gerenciado) e `kubectl` com contexto apropriado. Sem cluster, roda no cluster efêmero do nível 3 — ou é reportado como não executado
- Nível 3 do gate: Docker e **kind** para criar o cluster efêmero (e baixar as imagens dos substitutos). Sem eles, o nível 3 é reportado como não executado

## Quando os references são carregados

| Cenário | Reference |
|---|---|
| Escrevendo primeiro Deployment, Service não roteia, entendendo Pod/Service/Deployment | `anatomia-de-um-deployment.md` |
| Configurando probes, CrashLoopBackOff, rolling update derruba tráfego, PDB | `probes-e-resiliencia.md` |
| Definindo requests/limits, pod em Pending, OOMKilled, HPA, namespaces | `recursos-e-scheduling.md` |
| Variáveis de ambiente, mudou ConfigMap e app não viu, certificados, rotação | `configuracao-e-secrets.md` |
| Rodar o gate de validação, manifests com CRDs, app que depende de banco/fila/storage externo, entender por que o gate falhou | `validacao-de-qualidade.md` |

## Skills relacionadas

- **docker-practices** — imagens seguem práticas compatíveis com execução em pods
- **pipeline-github-actions** — deploy de manifests via pipeline de CI/CD

## Exemplos de uso

```
Revisa esse Deployment e aponta o que está fora do padrão

Adiciona probes, resource limits e security context nesse manifest

Cria um HPA para esse Deployment com scale baseado em CPU

Ajusta esse Service para usar ClusterIP + Ingress em vez de LoadBalancer direto

Converte esse manifest para rodar como non-root

Por que mudei o ConfigMap e a app não atualizou?

Valida esses manifests: kubeconform e dry-run no cluster

A app usa um RDS Postgres — valida o deploy subindo um banco temporário no lugar
```

## Limitações conhecidas

- Perspectiva restrita a **app developer** — não cobre RBAC, NetworkPolicy, admission controllers, instalação de cluster nem observabilidade de cluster
- Não cobre **Helm** nem **Kustomize** — manifests puros apenas. Packaging e overlays ficam fora do escopo desta skill
- Não ensina a escrever operadores customizados (CRDs, controllers) — o gate só valida recursos de CRD pelo catálogo de esquemas
- Cloud-agnóstico — não aborda integrações específicas (IRSA, Workload Identity, Azure AD Pod Identity). Consulte documentação do provider
- O gate valida **esquema e aceitação pelo API server**, não política: não cobra presença de probes nem de resources. Para isso, use linters de política (kube-linter, Polaris)
- O rollout do gate roda num cluster descartável, com a imagem carregada localmente e dependências substituídas — não prova que o registry real serve a imagem, que a credencial de produção funciona nem que a rede/IAM até o serviço gerenciado está liberada
- Dependências sem substituto possível (SaaS proprietário, auth por IAM, rede privada) deixam o nível 3 parcial quando o boot depende delas

## Para o aluno

Esta skill ilustra **progressive disclosure**: o `SKILL.md` é o "manual de bolso" prescritivo, e os references são as "aulas profundas" para entender de verdade os porquês. Você pode usar a skill sem nunca abrir os references — mas vai abrir quando quiser entender por que cada regra existe (ex: por que liveness e readiness não devem checar a mesma coisa), ou quando bater num problema real (ex: rolling update aparentemente correto, mas erros 502 nos logs).
