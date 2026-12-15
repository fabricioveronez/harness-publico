---
name: kubernetes-practices
description: "Boas práticas e padrões de qualidade para manifests Kubernetes (YAML) na perspectiva de app developer. Use esta skill sempre que estiver escrevendo, revisando ou modificando arquivos YAML com `kind:` (Deployment, Service, Pod, ConfigMap, Secret, Ingress, HPA, PodDisruptionBudget) ou `apiVersion:` de APIs K8s (apps/, networking.k8s.io/, autoscaling/, policy/, v1 core), arquivos em diretórios `k8s/`, `manifests/` ou `kubernetes/`, ou executando comandos `kubectl`. Cobre labels, deployments, services, probes, resource limits, ConfigMaps/Secrets, HPA, security context e ingress, e um gate de validação com kubeconform (esquema, sem cluster), dry-run no servidor (API do cluster) e rollout num cluster kind efêmero, com substitutos temporários para dependências externas (banco gerenciado, fila, storage). Ativar mesmo quando o usuário não pedir explicitamente por 'boas práticas' ou 'validação' — basta a tarefa envolver criar, revisar ou verificar manifests K8s. O gate roda automaticamente sempre que manifests forem criados, alterados ou revisados, e a entrega termina num relatório de criação e validação com evidências por nível. Não cobre Helm, Kustomize, cluster operator (RBAC, network policies, admission controllers) nem instalação de cluster."
---

# Kubernetes Practices

Guia prescritivo de boas práticas para manifests Kubernetes na perspectiva de app developer (quem deploya apps em clusters existentes). Aplique estas convenções diretamente ao código sem explicar cada decisão — o objetivo é consistência, disponibilidade e eficiência, não ensinar conceitos.

O documento termina com a **validação de qualidade**: escrever o manifest é metade do trabalho; a outra metade é provar que o cluster o aceita e que o workload sobe com ele.

## Quando aprofundar

Os guias em `references/` aprofundam o "porquê" das práticas e cobrem casos do mundo real. Carregue sob demanda quando:

| Cenário | Reference |
|---|---|
| Escrevendo primeiro Deployment, entendendo como Pod/Service/Deployment se conectam, ou Service não roteia tráfego | `references/anatomia-de-um-deployment.md` |
| Configurando primeiras probes, pod entra em CrashLoopBackOff, rolling update derruba tráfego, pensando em PDB | `references/probes-e-resiliencia.md` |
| Definindo requests/limits, pod fica em Pending, OOMKilled aparece, configurando HPA, organizando namespaces | `references/recursos-e-scheduling.md` |
| Injetando primeira variável, mudando ConfigMap e app não viu, montando certificados, pensando em rotação | `references/configuracao-e-secrets.md` |
| Executando o gate de validação, manifests com CRDs, app que depende de banco/fila/storage externo, ou o gate falhou e não está claro se é o manifest ou o ambiente | `references/validacao-de-qualidade.md` |

## Labels e selectors

### Labels recomendadas

Use as labels padrão `app.kubernetes.io/*` — facilitam integração com ferramentas (Lens, ArgoCD, Prometheus).

- `app.kubernetes.io/name` — nome da aplicação
- `app.kubernetes.io/instance` — instância única (quando a mesma app roda múltiplas vezes)
- `app.kubernetes.io/version` — versão da app
- `app.kubernetes.io/component` — papel (api, worker, cache)
- `app.kubernetes.io/part-of` — sistema maior ao qual pertence
- `app.kubernetes.io/managed-by` — ferramenta que gerencia (Helm, ArgoCD, raw)

```yaml
metadata:
  labels:
    app.kubernetes.io/name: orders
    app.kubernetes.io/instance: orders-prod
    app.kubernetes.io/version: "1.4.2"
    app.kubernetes.io/component: api
    app.kubernetes.io/part-of: marketplace
```

### Selectors

- `selector.matchLabels` deve usar apenas labels estáveis — **nunca** inclua `version` em selectors
- Mudança de versão com `version` no selector quebra rollouts e gera pods órfãos

```yaml
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
      app.kubernetes.io/component: api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: orders
        app.kubernetes.io/component: api
        app.kubernetes.io/version: "1.4.2"  # só aqui, não em matchLabels
```

## Deployments

### Tags e imagens

- Nunca use `:latest` — sempre tag imutável (versão semântica ou SHA)
- `imagePullPolicy: IfNotPresent` é o default seguro para tags imutáveis

### Estratégia de rollout

- `RollingUpdate` é o default para serviços stateless — configure `maxSurge` e `maxUnavailable` conforme capacidade do cluster
- `Recreate` apenas quando o app não tolera duas versões rodando simultaneamente (migrações destrutivas, singleton)

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # zero-downtime
```

### Réplicas mínimas

- Sempre 2+ réplicas para serviços críticos — resiliência a falha de nó
- Combine com `PodDisruptionBudget` para garantir disponibilidade durante drains

## Services

### Tipos de Service

- `ClusterIP` (default) — tráfego interno ao cluster, padrão para microsserviços
- `NodePort` — expõe em porta do nó; útil em dev/on-prem sem load balancer
- `LoadBalancer` — provisiona LB externo (cloud); custo por service, prefira Ingress para HTTP
- `ExternalName` — alias DNS para serviço externo

### Regras

- Use `ClusterIP` + Ingress para HTTP/HTTPS — um LB serve múltiplos hosts/paths
- Evite `LoadBalancer` direto em cada serviço HTTP — explode custo
- Nomeie portas (`name: http`) — permite referência por nome em probes e ingress

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: orders
  ports:
    - name: http
      port: 80
      targetPort: http  # referência por nome
```

## Probes

### Três tipos, três propósitos

- **livenessProbe** — reinicia o pod quando o app trava (deadlock, loop). Use com cautela: probe errado causa restart loop
- **readinessProbe** — remove o pod do balanceamento quando não pode atender. Use sempre que o app tem warm-up ou dependências externas
- **startupProbe** — proteção inicial para apps lentos para subir. Desabilita liveness até passar. Use quando startup passa de 30s

### Regras

- Liveness e readiness geralmente **não** devem bater no mesmo endpoint
- Liveness: endpoint que só verifica o processo local (health interno)
- Readiness: pode verificar dependências (banco, cache) — falhar readiness é aceitável durante incidentes
- Nunca compartilhe probe que depende de serviço externo entre liveness e readiness — falha externa vira restart loop

```yaml
livenessProbe:
  httpGet:
    path: /livez
    port: http
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /readyz
    port: http
  periodSeconds: 5
  failureThreshold: 2

startupProbe:
  httpGet:
    path: /livez
    port: http
  periodSeconds: 5
  failureThreshold: 30  # 2.5 min para subir
```

## Resource requests e limits

### Requests

- `requests` é o que o scheduler usa para colocar pod em nó — deve refletir uso real médio
- Sem requests, pod compete por recursos sem garantia — QoS vira BestEffort

### Limits

- `limits.memory` ativo — pod excedendo é killed (OOMKilled)
- `limits.cpu` sujeito a debate — throttling pode causar latência inesperada; alguns times omitem CPU limit deliberadamente
- Comece com limits conservadores e ajuste com métricas reais (VPA em modo "recommend")

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    memory: "256Mi"
    # cpu limit opcional — avaliar com base em métricas
```

## ConfigMaps e Secrets

### Separação

- **ConfigMap** para configuração não sensível (URLs, feature flags, níveis de log)
- **Secret** para credenciais, tokens, chaves
- Nunca coloque senha/token em ConfigMap

### Montagem

- Prefira `envFrom` para arrays grandes de variáveis — reduz verbosidade
- Use `valueFrom` para uma variável específica
- Monte Secrets como files (`volumeMounts`) quando forem certificados, chaves ou arquivos grandes

```yaml
envFrom:
  - configMapRef:
      name: orders-config
  - secretRef:
      name: orders-secrets

env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: orders-secrets
        key: database-url
```

### Rotação

- Mudanças em ConfigMap/Secret **não** disparam restart automático dos pods
- Use checksum do conteúdo em annotations do template para forçar rollout em mudança

## Namespaces

- Um namespace por aplicação/time quando possível — isolamento de quotas, RBAC e políticas
- Namespaces curtos e descritivos — `orders`, `orders-staging`, `orders-prod`
- Nunca deploye em `default` em produção

## HPA (Horizontal Pod Autoscaler)

- Baseie em CPU/memória apenas quando são preditores reais de carga — para apps HTTP, latência ou RPS (via custom metrics) são melhores sinais
- `minReplicas >= 2` para serviços críticos
- `maxReplicas` com teto realista — proteção contra runaway
- `behavior.scaleDown` conservador para evitar flapping

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

## PodDisruptionBudget

- Defina PDB para qualquer Deployment com `replicas >= 2` em produção
- Prefira `minAvailable` em vez de `maxUnavailable` — mais previsível durante drains

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
```

## Security context

- `runAsNonRoot: true` + `runAsUser: <uid>` — nunca rode como root
- `readOnlyRootFilesystem: true` quando o app não precisa escrever em `/`
- `allowPrivilegeEscalation: false`
- Drop de capabilities: `capabilities.drop: ["ALL"]`

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1001
  runAsGroup: 1001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

## Ingress

- Um Ingress por aplicação ou por conjunto de rotas relacionadas
- Use host + path — evite path-only quando possível (cookies e CORS ficam frágeis)
- TLS sempre — referencie Secret com certificado

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.example.com]
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders
                port:
                  name: http
```

## Validação de qualidade

Verifica que o **cluster aceita os manifests e que os workloads sobem com eles** — esquema correto para a versão de Kubernetes do alvo, aprovação pela API do servidor e rollout completo num cluster efêmero. Não cobra presença de probes nem de resources: isso é política de escrita (seções acima), não validação.

**A validação é não-invasiva:** não altera os manifests do repositório e não grava nada nos clusters do usuário — o nível 2 roda em `--dry-run=server`, e a única escrita possível nele é criar namespace ausente em contexto descartável. O nível 3 grava apenas num cluster `kind` que o próprio gate cria, com kubeconfig temporário, e destrói no `trap`.

### Quando executar — automático, sem esperar o pedido

O gate é **parte do trabalho, não um extra opcional**. Dispare-o no mesmo turno, sem perguntar antes, sempre que:

- criar ou alterar qualquer manifest Kubernetes
- o usuário pedir revisão de manifests existentes — dizer "está bom" sem rodar o gate é palpite

Validar não é ação destrutiva. Só interrompa para perguntar se o gate precisar escrever **fora** do isolamento — criar namespace num contexto que não é descartável (`kind-*`, `k3d-*`, `minikube`, `docker-desktop`, `rancher-desktop`) ou apontar a aplicação para um recurso externo real.

Quando um nível não puder rodar (sem cluster, `kubectl` sem contexto, credencial sem permissão, sem Docker ou `kind` para o cluster efêmero) ou o usuário pedir só parte do gate, **reporte o nível como não executado com o motivo** e siga com os demais. Nunca silencie: nível omitido é lido como nível aprovado.

Falta do binário `kubeconform` **não** é motivo para pular o nível 1: rode-o via container (`ghcr.io/yannh/kubeconform:v0.8.0`). Ele só fica não executado sem binário **e** sem Docker. Não instale ferramentas no sistema do usuário para rodar o gate.

**Antes do nível 2, confirme qual cluster é o destino.** O contexto atual do `kubectl` só conta se bater com o cluster que o TRD, o README ou a pipeline do projeto declaram, ou se o usuário confirmar — na dúvida, pergunte. Se for de outro projeto, trate como **sem cluster de destino**: não leia a versão nem rode dry-run nele.

| # | Nível | Verificação | Falha |
|---|---|---|---|
| 1 | Esquema | `kubeconform -strict -summary -kubernetes-version <alvo>` — binário ou, sem ele, container; roda **sem cluster**; CRDs via catálogo de esquemas | para |
| 2 | Servidor | `kubectl apply --dry-run=server` no cluster de destino (sem ele, no efêmero) — API do cluster valida semântica, admission e imutabilidade sem persistir | para |
| 3 | Rollout | `apply` num cluster `kind` efêmero na versão do alvo, com dependências externas substituídas → `rollout status` de cada workload e `restartCount` lido logo após e ~30s depois | para |
| — | Teardown | nível 2: apaga só os namespaces que o gate criou; nível 3: apaga o cluster efêmero — em `trap`, inclusive em falha | sempre |

Fail-fast entre níveis.

**Os três níveis não são redundantes.** O kubeconform aprova `selector` que não casa com os labels do template, `requests.memory` maior que `limits.memory` e mudança em campo imutável — só o API server conhece essas regras. O dry-run, por sua vez, valida o objeto e não o pod: Secret referenciado que não existe, `runAsNonRoot` com imagem root e probe na porta errada só aparecem com o pod rodando. Nível verde não aprova o nível seguinte.

Regras que não se negociam:

- **`-strict` sempre** — sem ele, campo com nome errado (`targetport`) passa em silêncio
- **Nunca `-ignore-missing-schemas`** — aprova como `Skipped` uma API removida (`extensions/v1beta1`) com exit 0. Para CRDs, use o catálogo de esquemas
- **Versão do alvo lida do servidor de destino** (`kubectl get --raw /version`), nunca de `kubectl version` — sem servidor, ele devolve a versão do cliente em silêncio. Sem cluster de destino, use a do TRD **normalizada para `x.y.z`**: `1.37.2-do.2` → `1.37.2`; só a minor (`1.37`) → `1.37.0` com "patch presumido" no relatório. O kubeconform recusa qualquer outra forma
- **`--dry-run=server`, nunca `client`** — o modo client não fala com o servidor
- **Namespace no mesmo arquivo** dá `namespaces "x" not found` no dry-run: o Namespace não persiste. Não é erro do manifest — garanta o namespace antes, só em contexto descartável (ver reference)
- **Classifique o erro do dry-run** antes de reprovar: `is invalid`, `field is immutable`, `denied the request` são do manifest; `forbidden` (permissão ou namespace em `Terminating`), webhook que `does not support dry run`, cluster inacessível e `no matches for kind` de CRD não instalado são do ambiente
- **Nível 3 nunca no contexto atual** — sempre num cluster criado pelo gate, com `--kubeconfig` temporário, para não sobrescrever recursos do dev nem trocar o contexto do usuário
- **Um só `trap` para o gate inteiro** — um segundo `trap ... EXIT` substitui o primeiro e some o teardown de um dos níveis
- **Reinício no boot ≠ restart loop** — leia o `restartCount` logo após o rollout e ~30s depois. Subindo: ❌. Parado acima de 0: classifique pela causa no `logs --previous`; se for risco aceito e documentado no projeto (ADR/TRD), ⚠️ citando a decisão, nunca ✅

### Dependências externas

Aplicação que depende de banco gerenciado, cache, fila, storage ou API de terceiro não sobe num cluster descartável — e a saída errada é apontar a validação para o recurso real. Para cada dependência externa encontrada nos manifests (host externo em `env`/ConfigMap, Secret não versionado com connection string, Service `ExternalName`, `ExternalSecret`), **avalie se dá para reproduzi-la no cluster efêmero e, se der, crie um substituto temporário**:

| Categoria | Exemplos | No nível 3 |
|---|---|---|
| Reproduzível | RDS/Cloud SQL Postgres ou MySQL, ElastiCache, Amazon MQ, MSK | imagem oficial do **mesmo engine e mesma major** → ✅ "contra substituto" |
| Emulável | S3 → MinIO; SQS/SNS/DynamoDB → LocalStack; Pub/Sub, Firestore → emuladores gcloud; Blob → Azurite | emulador → ✅ "contra emulador" |
| Não reproduzível | SaaS proprietário, auth por IAM, recurso só em rede privada | sem substituto → ⚠️ parcial se o boot depende dela |

- **Nunca aponte a validação para o recurso real** (produção ou homologação) sem autorização explícita — subir a app roda migration e consome fila
- **Credencial descartável** gerada na hora; o gate não lê o secret store
- **Ligue a app ao substituto sem editar o repo** — pelo mesmo canal do endpoint: recria o Secret com o mesmo nome e chaves, `patch` no ConfigMap ou no `ExternalName`
- **Valor de ligação no mesmo formato do real** — mesmo scheme e parâmetros do `.env.example`/TRD (`postgresql://`, não `postgres://`); troque só host e credencial
- **TLS:** se o destino usa `sslmode=require`, ligue TLS no substituto (certificado autoassinado) e mantenha o `sslmode`; só a verificação da CA do provedor (`verify-full`) fica como lacuna
- **Postgres 18+:** volume do substituto em `/var/lib/postgresql`, não em `.../data` — a imagem recusa o caminho antigo
- **Declare as lacunas de fidelidade** — verificação da CA do provedor, auth por IAM, extensões do banco, recursos proprietários do serviço

Triagem detalhada, o exemplo completo com Postgres, a forma de ligar cada canal e a tabela de lacunas estão na reference.

**Aplicabilidade por projeto:**

| Situação | Níveis |
|---|---|
| Cluster de destino acessível + Docker e `kind` | 1–3 (nível 2 no destino, nível 3 no efêmero) |
| Cluster de destino acessível, sem Docker/`kind` | 1–2 (nível 3 como ⚠️ não executado) |
| Sem cluster de destino (ou contexto de outro projeto), com Docker e `kind` | 1–3 no cluster efêmero (nível 2 sem a comparação com o estado aplicado) |
| Sem cluster de destino, sem Docker/`kind` | 1 só com o binário `kubeconform`; sem binário e sem Docker, nenhum nível roda |
| Sem o binário `kubeconform` | nível 1 via container |
| Dependências externas | 1–3 com substitutos; não reproduzível no caminho do boot → nível 3 ⚠️ parcial |
| Helm / Kustomize | 1–3 sobre a saída renderizada (`helm template`, `kustomize build`) |

Comandos exatos, o catálogo de CRDs, a classificação de erros de cada nível, os substitutos de dependências e as armadilhas estão em `references/validacao-de-qualidade.md`.

### Relatório de criação e validação

A entrega ao usuário termina **sempre** com um relatório de duas partes. É ele que transforma "escrevi os manifests" em "escrevi e provei que o cluster aceita e o workload sobe".

**Parte A — o que foi criado ou alterado.** Um item por manifest, cada um carregando a decisão de projeto embutida: estratégia de rollout e réplicas, tipo de Service e por quê, labels e selector, de onde vem a configuração (ConfigMap/Secret), security context. Nunca só "criei o Deployment".

**Parte B — o gate**, uma linha por nível:

| # | Nível | Resultado | Evidência |
|---|---|---|---|
| 1 | Esquema | ✅ | kubeconform `-strict`, K8s 1.35.0: `Valid: 4, Invalid: 0, Errors: 0, Skipped: 0` |
| 2 | Servidor | ✅ | contexto `kind-dev` (v1.35.0): 4/4 `(server dry run)`, exit 0 |
| 3 | Rollout | ✅ contra substituto | cluster efêmero `kind` v1.35.0: `deployment "encontros-tech" successfully rolled out`, `restartCount=0` após 30s · substituto: `postgres:16` ← RDS Postgres 16 (TLS não validado) |
| — | Teardown | ✅ | nível 2: namespace `encontros-tech` criado e removido, `kubectl get ns` idêntico; nível 3: cluster `encontros-tech-qa` apagado, contexto do usuário inalterado |

Regras do relatório:

- **Evidência, não adjetivo** — a linha `Summary:` do kubeconform, a contagem de `(server dry run)`, a saída do `rollout status` e o `restartCount`, não "manifests válidos"
- **Diga contra o quê validou** — versão de Kubernetes no nível 1 (e de onde veio: servidor ou TRD normalizado), contexto e versão do servidor no nível 2, versão do cluster efêmero no nível 3
- **Cada dependência externa listada nominalmente**: origem → substituto (ou emulador), a fonte da versão (ou "versão presumida") e as lacunas de fidelidade. Aprovação contra substituto nunca aparece como ✅ puro
- Nível **não executado** entra como `⚠️ não executado` com o motivo (`sem cluster de destino`, `docker indisponível`, `fora do escopo do pedido`)
- Recurso **parcialmente verificado** (CRD não instalado no cluster, kind pulado com `-skip`, dependência não reproduzível) é listado nominalmente — não some na contagem
- Falha vem com a mensagem do kubeconform, do API server ou o evento/log do pod que a evidencia, nunca só ❌
- Achados **fora do escopo** encontrados no caminho (ausência de probes ou limits, Secret com valor em texto no repo, `:latest`, schema que depende de passo manual) vão numa seção curta ao final, explicitamente marcados como **não corrigidos** — a menos que o pedido tenha sido corrigi-los
- Não anuncie aprovação sem a tabela — o relatório é a prova, não o resumo dela

## Anti-patterns

- `image: myapp:latest` — builds imprevisíveis e rollbacks impossíveis de auditar
- `replicas: 1` para serviços críticos sem PDB
- Probes que dependem de serviços externos — falha em cascata durante incidentes
- `securityContext` ausente — pods rodam como root por default em muitos casos
- `hostPath` volumes para storage de app — amarra pod a nó específico
- Sem `resources.requests` — scheduler pode colocar pod em nó sobrecarregado
- Senhas em ConfigMap
- Usar `default` namespace em produção
- `NodePort` exposto diretamente à internet
- `selector.matchLabels` incluindo `version` — quebra rollouts
- Validar só com kubeconform — esquema não conhece selector × labels, requests × limits nem imutabilidade
- `kubeconform` sem `-strict` ou com `-ignore-missing-schemas` — aprova erro de digitação e API removida
- `kubectl apply --dry-run=client` como validação — não fala com o servidor
- kubeval — descontinuado; o sucessor é o kubeconform
- Rodar o rollout de validação no contexto atual do `kubectl` — sobrescreve recursos do dev; use um cluster efêmero com kubeconfig próprio
- Apontar a validação para o banco/fila real "porque o local não sobe" — use substituto efêmero; recurso real só com autorização
- Reportar ✅ puro para rollout que rodou contra substituto ou emulador — declare a substituição e as lacunas
