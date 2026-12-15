# Validação de qualidade

> **Quando ler:** antes de considerar um manifest "pronto". Quando o YAML "parece certo" mas ninguém provou que o cluster aceita. Ao montar um gate de manifests em CI. Quando o gate falhou e a mensagem não deixa claro se o problema é o manifest ou o ambiente. Quando a aplicação depende de algo fora do cluster — banco gerenciado, fila, storage, API de terceiros — e "validar localmente" parece impossível.

## Índice

1. [O que esta validação verifica (e o que não verifica)](#o-que-esta-validação-verifica-e-o-que-não-verifica)
2. [Por que três níveis](#por-que-três-níveis)
3. [Nível 1 — Esquema com kubeconform](#nível-1--esquema-com-kubeconform)
4. [Nível 2 — Validação pela API do cluster](#nível-2--validação-pela-api-do-cluster)
5. [Nível 3 — Rollout em cluster efêmero](#nível-3--rollout-em-cluster-efêmero)
6. [Dependências externas: substitutos efêmeros](#dependências-externas-substitutos-efêmeros)
7. [Isolamento e teardown](#isolamento-e-teardown)
8. [Adaptando ao projeto](#adaptando-ao-projeto)
9. [Erros comuns de iniciante](#erros-comuns-de-iniciante)

---

## O que esta validação verifica (e o que não verifica)

A pergunta que este gate responde é **"o cluster aceita estes manifests, e a aplicação sobe e se sustenta com eles?"** — não "os manifests seguem todas as boas práticas?" nem "o código está correto?".

Concretamente:

1. Cada recurso bate com o esquema da API para a versão de Kubernetes do alvo — campo existe, tipo está certo, `apiVersion` não foi removida (nível 1)
2. O API server do cluster aceita o recurso: validação semântica, defaults, admission e o estado atual do que já está aplicado (nível 2)
3. Aplicados de verdade num cluster **efêmero** criado pelo gate, os workloads completam o rollout e se sustentam sem reiniciar — com as dependências externas trocadas por substitutos temporários quando for possível reproduzi-las (nível 3)

O que ele **não** faz:

- **Não checa presença de probes nem de resources.** Exigir `livenessProbe` ou `limits.memory` é política, não esquema — fica a cargo das regras desta skill na escrita e de linters de política (kube-linter, Polaris). O gate valida o que está escrito, não cobra o que falta
- **Não valida contra o ambiente real.** O nível 3 roda num cluster descartável, com a imagem carregada localmente e dependências substituídas. Ele não prova que o registry real serve a imagem, que a credencial de produção funciona, nem que a rede/IAM até o serviço gerenciado está liberada — isso só o deploy no ambiente de destino prova
- **Não cobre Helm nem Kustomize** — valida manifests renderizados. Se o projeto usa um deles, renderize antes (`kustomize build`, `helm template`) e passe a saída para o gate

## Por que três níveis

Os níveis se complementam — cada um pega o que o anterior não pega. Verificado com manifests reais nos níveis 1 e 2:

| Erro no manifest | kubeconform (nível 1) | dry-run no servidor (nível 2) |
|---|---|---|
| `replicas: "2"` (string no lugar de inteiro) | ❌ barra | ❌ barra |
| `targetport` em vez de `targetPort` | ❌ barra (só com `-strict`) | ❌ barra |
| `apiVersion: extensions/v1beta1` para Ingress | ❌ barra (sem esquema) | — |
| `selector` que não casa com os labels do template | ✅ **aprova** | ❌ barra |
| `requests.memory` maior que `limits.memory` | ✅ **aprova** | ❌ barra |
| Nome de container com maiúscula/underscore | ✅ **aprova** | ❌ barra |
| Mudar `selector` de Deployment já aplicado (campo imutável) | ✅ **aprova** | ❌ barra |

O esquema JSON descreve **forma**: tipos e nomes de campo. As regras que cruzam campos, formatos de nome e imutabilidade vivem no código do API server — só ele as conhece. Por isso o nível 1 sozinho dá falsa segurança, e o nível 2 sozinho exige cluster para qualquer verificação.

O nível 2, por sua vez, valida o **objeto**, não o **pod rodando**. Os dois primeiros níveis aprovam e só o nível 3 barra:

- Secret ou ConfigMap referenciado em `envFrom`/`secretKeyRef` que não existe → pod em `CreateContainerConfigError`
- `runAsNonRoot: true` com imagem que roda como root → `CreateContainerConfigError`
- `readinessProbe` na porta ou path errado → o rollout nunca completa
- aplicação que crasha no boot por variável faltando ou dependência inalcançável → `CrashLoopBackOff`

O nível 1 roda em qualquer lugar e barra cedo; o nível 2 dá a palavra do API server; o nível 3 prova que o workload sobe.

## Nível 1 — Esquema com kubeconform

Roda **sem cluster**. Via container, zero instalação:

```bash
docker run --rm -v "$PWD/k8s:/m:ro" ghcr.io/yannh/kubeconform:v0.8.0 \
  -strict -summary -kubernetes-version "$K8S_VERSION" /m
```

Ou com o binário (release em `github.com/yannh/kubeconform`):

```bash
kubeconform -strict -summary -kubernetes-version "$K8S_VERSION" k8s/
```

Saída de referência, com os manifests do encontros-tech:

```
Summary: 4 resources found in 1 file - Valid: 4, Invalid: 0, Errors: 0, Skipped: 0
```

Critério: **exit code diferente de 0 reprova** — vale tanto para `Invalid` quanto para `Errors`.

### `-strict` não é opcional

Sem `-strict`, campo desconhecido passa. `targetport` (com `p` minúsculo) num Service é aprovado em silêncio — e o erro só aparece no deploy — ou nunca, se o cliente que aplica descarta campo desconhecido em vez de recusar, e o Service passa a rotear para a porta errada. Com `-strict`:

```
Service x is invalid: ... at '/spec/ports/0': additional properties 'targetport' not allowed
```

Erro de digitação em nome de campo é o erro mais comum em YAML de Kubernetes. Um gate sem `-strict` não pega justamente ele.

### Pine a versão do Kubernetes

Sem `-kubernetes-version`, o kubeconform valida contra o esquema `master` — a versão em desenvolvimento, não a do seu cluster. API removida numa versão e presente em outra só é detectada se a versão for a do alvo. Quando houver cluster, leia a versão **do servidor**:

```bash
K8S_VERSION=$(kubectl get --raw /version | sed -n 's/.*"gitVersion": *"v\([0-9.]*\).*/\1/p')
# 1.35.0 — o endpoint /version só existe no servidor
[ -n "$K8S_VERSION" ] || echo "versão do servidor não lida — não caia para a do cliente"
```

Não use `kubectl version -o json`: com o servidor inacessível, o JSON traz só o `clientVersion`, e qualquer parser que pegue "o último `gitVersion`" devolve a versão do kubectl em silêncio — o nível 1 valida contra a versão errada e aprova.

Sem cluster, use a versão do ambiente de destino escrita no TRD/README do projeto. Pine também a tag da imagem do kubeconform: um gate que reprova `image: ...:latest` não pode rodar em `:latest`.

### CRDs: catálogo, nunca `-ignore-missing-schemas`

Recursos de CRD (`ServiceMonitor`, `PrometheusRule`, `Certificate`...) não têm esquema no repositório padrão:

```
ServiceMonitor encontros-tech failed validation: could not find schema for ServiceMonitor
Summary: 12 resources found in 6 files - Valid: 10, Invalid: 0, Errors: 2, Skipped: 0
```

A saída certa é apontar um catálogo de esquemas de CRD **depois** do padrão:

```bash
kubeconform -strict -summary -kubernetes-version "$K8S_VERSION" \
  -schema-location default \
  -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' \
  k8s/
# Summary: 12 resources found in 6 files - Valid: 12, Invalid: 0, Errors: 0, Skipped: 0
```

A saída errada é `-ignore-missing-schemas`. Ela não distingue "CRD sem esquema" de "API que não existe mais": um Ingress em `extensions/v1beta1` — removido há anos — sai como `Skipped: 1` e **exit 0**. A flag transforma o erro que o nível 1 mais precisa pegar em aprovação silenciosa. Se um CRD não está no catálogo, use `-skip <Kind>` nominal e reporte o kind como não validado pelo esquema.

### Rede

Os esquemas são baixados de `raw.githubusercontent.com` na hora. Em CI sem internet ou atrás de proxy, espelhe os esquemas localmente e passe `-schema-location` para o diretório. Falha de download aparece como `Errors`, não como `Invalid` — leia a mensagem antes de culpar o manifest.

## Nível 2 — Validação pela API do cluster

```bash
kubectl apply --dry-run=server -f k8s/
```

O API server executa o caminho completo de um `apply` — decodificação estrita, validação, defaults, admission webhooks, comparação com o objeto já existente — e **não persiste nada**. A saída de sucesso é uma linha por recurso com o sufixo `(server dry run)`:

```
deployment.apps/encontros-tech created (server dry run)
service/encontros-tech created (server dry run)
```

Critério: **exit 0 aprova.** Exit diferente de 0 exige classificar cada erro (abaixo) — nem todo erro é do manifest.

**É `--dry-run=server`, nunca `--dry-run=client`.** O modo client não fala com o servidor: só monta o objeto localmente. Ele não pega nada que o kubeconform já não pegue — é um nível 2 de mentira.

**Contra qual cluster:** o do contexto atual do `kubectl`, quando houver — é ali que vale a comparação com o que já está aplicado. Sem contexto, rode o nível 2 contra o cluster efêmero do nível 3 (perde só a checagem de imutabilidade contra o estado existente).

### A armadilha do Namespace no mesmo arquivo

É o erro que mais confunde na primeira execução. Com um manifest que declara o próprio Namespace:

```
namespace/encontros-tech created (server dry run)
Error from server (NotFound): ... namespaces "encontros-tech" not found
Error from server (NotFound): ... namespaces "encontros-tech" not found
```

O Namespace "foi criado" — em dry-run, ou seja, não foi. Todos os recursos dentro dele falham com `NotFound`. O manifest está correto; o erro é da validação.

Resolução: antes do dry-run, garantir que os namespaces referenciados pelos manifests existem. Criar namespace **é escrita no cluster** — por isso o bloco só cria em contexto descartável e registra o que criou para o teardown:

```bash
CTX=$(kubectl config current-context)
CRIADOS=$(mktemp)
trap 'while read -r ns; do kubectl --context "$CTX" delete ns "$ns" --timeout=120s >/dev/null 2>&1; done < "$CRIADOS"; rm -f "$CRIADOS"' EXIT

case "$CTX" in
  kind-*|k3d-*|minikube|docker-desktop|rancher-desktop) PODE_CRIAR=1 ;;
  *) PODE_CRIAR=0 ;;
esac

# um namespace por linha; o 2>/dev/null cala o erro de CRD não instalado, que não importa aqui
NS_LIST=$(kubectl --context "$CTX" create --dry-run=client -f k8s/ -o jsonpath='{.metadata.namespace}{"\n"}' 2>/dev/null \
  | sort -u | sed '/^$/d')

for ns in $NS_LIST; do
  kubectl --context "$CTX" get ns "$ns" >/dev/null 2>&1 && continue
  if [ "$PODE_CRIAR" = 1 ]; then
    kubectl --context "$CTX" create ns "$ns" && echo "$ns" >> "$CRIADOS"
  else
    echo "namespace $ns ausente em $CTX (não descartável): recursos dele ficam ⚠️ não verificados pelo servidor"
  fi
done
```

O `--context` explícito em toda chamada impede que uma troca de contexto no meio do gate faça o teardown apagar namespace no cluster errado. Fora de contexto descartável, o gate não cria: pergunte antes ou reporte os recursos daquele namespace como não verificados — nunca crie sozinho.

### Classificando os erros do dry-run

O `kubectl apply` continua processando os demais recursos depois de um erro, e o exit code é 1 independente da causa. Leia cada linha de erro:

| Mensagem | Causa | Resultado do nível |
|---|---|---|
| `is invalid:` / `cannot be handled as` / `strict decoding error` / `field is immutable` | **manifest errado** | ❌ reprova |
| `denied the request` (admission webhook) | política do cluster rejeitou o manifest | ❌ reprova — reporte a política |
| `does not support dry run` (admission webhook) | webhook do cluster declara `sideEffects` sem suporte a dry-run | ⚠️ parcial — ambiente; o recurso não passou pelo webhook |
| `namespaces "x" not found` | namespace não existe no cluster | ambiente — veja a armadilha acima |
| `no matches for kind "X"` + `ensure CRDs are installed first` | CRD não instalado neste cluster | ⚠️ parcial — recurso validado só no nível 1 |
| `forbidden: unable to create new content in namespace x because it is being terminated` | namespace ainda em `Terminating` (teardown anterior) | ambiente — espere o namespace sumir e rode de novo |
| `forbidden` (demais casos) | credencial sem permissão de `create` | ⚠️ não executado — não é falha do manifest |
| `connection refused` / `Unable to connect` | cluster inacessível | ⚠️ não executado |

`no matches for kind` para um kind **nativo** (ex.: Ingress em `extensions/v1beta1`) seria erro de manifest — mas o nível 1 já barrou isso antes, por fail-fast. No nível 2, `no matches` sobra só para CRD.

Para checar permissão antes de rodar: `kubectl auth can-i create deployments -n <ns>`.

### O bônus do recurso já aplicado

Quando o recurso já existe no cluster, o dry-run valida a **mudança**, não só o objeto. Mudar o `selector` de um Deployment existente — por exemplo, incluindo `app.kubernetes.io/version`, o que esta skill proíbe — passa no kubeconform e é barrado aqui:

```
The Deployment "imu" is invalid: spec.selector: Invalid value: {...}: field is immutable
```

Sem o gate, esse erro aparece no meio do deploy em CD. Com o gate, aparece antes do commit.

## Nível 3 — Rollout em cluster efêmero

O nível 3 aplica os manifests **de verdade** e espera os workloads subirem. Como isso grava no cluster, ele **nunca roda no contexto atual do usuário** — nem em `kind-*` de desenvolvimento, onde poderia sobrescrever recursos do dev. O gate cria um cluster próprio, com kubeconfig próprio, e o destrói no `trap`:

```bash
PROJ=$(basename "$PWD" | tr '[:upper:]_.' '[:lower:]--')-qa
KCFG=$(mktemp)
trap 'kind delete cluster --name "$PROJ" --kubeconfig "$KCFG" >/dev/null 2>&1; rm -f "$KCFG"' EXIT

kind create cluster --name "$PROJ" --kubeconfig "$KCFG" \
  --image "kindest/node:v$K8S_VERSION" --wait 120s
k() { kubectl --kubeconfig "$KCFG" "$@"; }
```

Três decisões embutidas:

- **`--kubeconfig` temporário.** Sem ele, o `kind create` troca o contexto atual do usuário para o cluster novo, e o `kind delete` deixa o kubeconfig sem contexto atual — o próximo `kubectl` do usuário falha ou, pior, cai noutro cluster. Com o arquivo temporário, o `~/.kube/config` não é tocado
- **Versão do nó = versão do alvo.** `kindest/node:v<versão>` alinha o cluster efêmero com o `K8S_VERSION` do nível 1. Se não houver imagem do kind para o patch exato, use o patch mais próximo da mesma minor e registre a diferença no relatório
- **Nome derivado do projeto com sufixo `-qa`**, normalizado para minúsculas — o kind recusa nome com maiúscula ou underscore. É o equivalente ao `-p "$PROJ"` do gate Docker: duas execuções do mesmo projeto colidem de forma explícita, nunca com o cluster de outro

### Sequência

```bash
# 1. imagens: a que foi buildada localmente não existe no registry — carregue no nó
kind load docker-image "$IMG" --name "$PROJ"   # $IMG: cada image: dos manifests que não vem de registry público

# 2. namespaces dos manifests (no cluster efêmero tudo é descartável)
for ns in $NS_LIST; do k create ns "$ns" 2>/dev/null; done

# 3. substitutos das dependências externas + Secrets que apontam para eles
#    (seção seguinte) — ANTES do apply, para o primeiro pod já nascer ligado

# 4. aplicar
k apply -f k8s/

# 5. esperar cada workload
for d in $(k get deploy,sts,ds -A -l '!gate-qa' -o jsonpath='{range .items[*]}{.metadata.namespace}/{.kind}/{.metadata.name}{"\n"}{end}' \
          | grep -v '^kube-system/\|^local-path-storage/'); do
  ns=${d%%/*}; obj=${d#*/}
  k -n "$ns" rollout status "$obj" --timeout=180s || echo "FALHOU $d"
done
# Jobs (migrations, seeds): k -n "$ns" wait --for=condition=complete job/<nome> --timeout=180s

# 6. sustentação: espere ~30s e leia reinícios e prontidão
sleep 30
k get pods -A -l '!gate-qa' -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name} ready={.status.containerStatuses[*].ready} restarts={.status.containerStatuses[*].restartCount}{"\n"}{end}' \
  | grep -v '^kube-system/\|^local-path-storage/'
```

Critério:

- **Todo `rollout status` com exit 0** e todo Job de migração `complete`
- **`restartCount == 0` e `ready=true` em todos os containers** depois de ~30s — mesmo raciocínio do nível 5 do gate Docker: restart loop precisa de tempo para aparecer, e um rollout "completo" no primeiro start não prova sustentação
- Pods dos substitutos (label `gate-qa`) ficam fora da contagem: eles são ambiente, não o que está sendo validado

Na falha, a explicação vem de `k -n <ns> describe pod <pod>` (seção `Events`) e de `k -n <ns> logs <pod> --previous` — eventos dizem **por que** o pod não subiu (`CreateContainerConfigError`, `ImagePullBackOff`, `Insufficient memory`), logs dizem por que a aplicação morreu.

### Classificando as falhas do rollout

| Sinal | Causa | Resultado |
|---|---|---|
| `CreateContainerConfigError` com Secret/ConfigMap **do repo** ausente ou chave errada | manifest errado | ❌ reprova |
| `CreateContainerConfigError` por `runAsNonRoot` com imagem root | manifest × imagem incoerentes | ❌ reprova |
| readiness nunca passa, `CrashLoopBackOff` com erro de configuração da app | manifest ou app errados | ❌ reprova — evidência no log |
| `CreateContainerConfigError` com Secret que **vem de fora do repo** (secret store, CD) e o gate não recriou | ambiente | ⚠️ parcial — recrie-o como na seção de dependências |
| `ImagePullBackOff` / `ErrImagePull` | imagem não carregada, registry privado sem pull secret, ou `imagePullPolicy: Always` ignorando a imagem carregada | ambiente — carregue com `kind load` ou reporte ⚠️ não executado |
| `Pending` com `Insufficient cpu/memory` | nó do kind menor que a soma dos requests | ambiente — reporte; não reduza os requests do manifest para passar |
| `CrashLoopBackOff` com `connection refused`/timeout para host externo | dependência externa não substituída | ⚠️ parcial — veja a seção seguinte |
| `no matches for kind` | CRD não instalado no cluster efêmero | ⚠️ parcial — recurso validado só nos níveis 1–2 |

## Dependências externas: substitutos efêmeros

Um app que depende de banco gerenciado (RDS, Cloud SQL, Azure Database), cache (ElastiCache, Memorystore), fila (SQS, Amazon MQ, Pub/Sub), storage (S3, GCS, Blob) ou API de terceiro **não sobe** num cluster descartável: a readiness depende do banco, o boot roda migration, o consumer conecta na fila. Sem tratar isso, o nível 3 reprova por causa do ambiente — ou, pior, alguém aponta a validação para o recurso real.

A regra é: **para cada dependência externa, avalie se dá para reproduzi-la no cluster efêmero e, se der, crie um substituto temporário.** Se não der, declare.

### 1. Inventário

A dependência aparece nos manifests de algumas formas — procure todas:

- **valores com host externo** em `env:` e ConfigMaps: `*.rds.amazonaws.com`, `*.cache.amazonaws.com`, `*.database.windows.net`, `*.mongodb.net`, `sqs.*.amazonaws.com`, ou connection strings `postgres://`, `mysql://`, `redis://`, `amqp://`, `mongodb+srv://`
- **Secrets referenciados e não versionados** (`secretKeyRef`, `envFrom.secretRef`) — quase sempre carregam a connection string
- **Service `type: ExternalName`**
- **`ExternalSecret` / `SecretProviderClass`** — o Secret vem de um secret store externo

Para saber **o quê** está do outro lado (engine e versão), leia o contexto do projeto: Terraform/Pulumi (`engine_version = "16.4"`), TRD, README, `.env.example`, `compose.yaml` de desenvolvimento.

### 2. Triagem

| Categoria | Exemplos | O que o gate faz | Resultado do nível 3 |
|---|---|---|---|
| **Reproduzível** — existe imagem oficial do mesmo engine | RDS/Cloud SQL Postgres ou MySQL → `postgres`, `mysql`; ElastiCache → `redis`/`valkey`; Amazon MQ → `rabbitmq`; MSK → Kafka | sobe a imagem oficial **com o mesmo engine e a mesma major** | ✅ com a anotação "contra substituto" |
| **Emulável** — o provedor ou a comunidade mantém emulador de API | S3 → MinIO; SQS/SNS/DynamoDB → LocalStack; Pub/Sub, Firestore, Spanner → emuladores do gcloud; Blob/Queue → Azurite | sobe o emulador | ✅ com a anotação "contra emulador" |
| **Não reproduzível** | SaaS proprietário (gateway de pagamento, provedor de identidade, API de LLM), autenticação por IAM, recurso só alcançável por rede privada | não inventa substituto | ⚠️ parcial — dependência listada pelo nome |

Para os não reproduzíveis, o rollout ainda vale se o boot não depende deles (a app sobe e só chama a API sob demanda). Se a readiness ou o boot dependem deles, o nível 3 fica ⚠️ parcial com o motivo — nunca ❌, porque o manifest não está errado, e nunca ✅.

### 3. Regras dos substitutos

- **Nunca aponte a validação para o recurso real** — nem produção, nem homologação, sem autorização explícita do usuário. Subir a aplicação roda migration, consumer consome mensagem real, job dispara e-mail. O nível 3 existe justamente para não precisar disso
- **Credencial descartável gerada na hora** (`openssl rand -hex 16`), nunca copiada da real. O gate não lê o secret store
- **Mesmo engine e mesma major** do serviço gerenciado. Se a versão não está escrita em lugar nenhum do projeto, use a major estável mais recente e marque no relatório como **versão presumida**
- **Extensões contam como versão**: se o banco usa PostGIS ou pgvector, o substituto é `postgis/postgis` ou `pgvector/pgvector` na mesma major — `postgres` puro faz a migration falhar e o gate culpar o manifest à toa
- **Mínimo e sem persistência**: uma réplica, `emptyDir`, requests baixos, label `gate-qa`. O substituto não imita a produção em escala — ele só prova que a app se liga, migra e sobe
- **Migrations rodam pelo caminho do projeto.** Se o repo tem Job ou initContainer de migration, ele roda contra o substituto naturalmente. Se a app espera o schema pronto e o repo não tem mecanismo de migration, a readiness falha: reporte ⚠️ parcial ("schema não provisionado pelos manifests") e liste como achado — o deploy depende de passo manual

### 4. Ligando a app ao substituto sem editar o repo

O manifest do repositório não muda. A troca acontece só no cluster efêmero, pelo mesmo canal por onde o endpoint chega ao pod:

| Como o endpoint chega ao pod | Como o gate troca |
|---|---|
| Secret fora do repo (`secretKeyRef`, `envFrom`) | cria o Secret **com o mesmo nome e as mesmas chaves** que o manifest referencia, apontando para o substituto, antes do `apply` |
| `ExternalSecret` / `SecretProviderClass` | o CRD não existe no cluster efêmero: cria direto o Secret alvo (`spec.target.name`) e reporta o `ExternalSecret` como ⚠️ parcial |
| ConfigMap do repo com o host real | `apply` do repo, depois `k patch configmap` com o host do substituto e `k rollout restart` dos workloads que o consomem |
| Service `ExternalName` | `k patch svc <nome> -p '{"spec":{"externalName":"qa-postgres.<ns>.svc.cluster.local"}}'` |
| valor literal em `env:` do Deployment | `k set env deploy/<nome> CHAVE=<valor do substituto>` depois do `apply` |

Exemplo — app que lê `DATABASE_URL` da chave `database-url` do Secret `encontros-tech-db`, e o Terraform diz RDS Postgres 16:

```bash
NS=encontros-tech
DB_PASS=$(openssl rand -hex 16)   # descartável, morre com o cluster

k -n "$NS" apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qa-postgres
  labels: {gate-qa: "true"}
spec:
  replicas: 1
  selector: {matchLabels: {app.kubernetes.io/name: qa-postgres}}
  template:
    metadata:
      labels: {app.kubernetes.io/name: qa-postgres, gate-qa: "true"}
    spec:
      containers:
        - name: postgres
          image: postgres:16        # ← RDS Postgres 16 (engine_version no terraform)
          env:
            - {name: POSTGRES_PASSWORD, value: "$DB_PASS"}
            - {name: POSTGRES_DB, value: app}
          ports: [{containerPort: 5432}]
          readinessProbe:
            exec: {command: [pg_isready, -U, postgres]}
            periodSeconds: 2
          volumeMounts: [{name: data, mountPath: /var/lib/postgresql/data}]
      volumes: [{name: data, emptyDir: {}}]
---
apiVersion: v1
kind: Service
metadata:
  name: qa-postgres
  labels: {gate-qa: "true"}
spec:
  selector: {app.kubernetes.io/name: qa-postgres}
  ports: [{port: 5432}]
EOF
k -n "$NS" rollout status deploy/qa-postgres --timeout=120s

k -n "$NS" create secret generic encontros-tech-db \
  --from-literal=database-url="postgres://postgres:$DB_PASS@qa-postgres.$NS.svc.cluster.local:5432/app?sslmode=disable"
```

A senha em `env:` literal violaria as regras desta skill num manifest de verdade; aqui ela é aceitável porque o substituto, a senha e o cluster deixam de existir no `trap`.

### 5. Lacunas de fidelidade

Substituto aprovado não é serviço gerenciado aprovado. Algumas diferenças mudam o resultado — avalie cada uma e declare no relatório:

| Lacuna | Por que importa | Como tratar |
|---|---|---|
| TLS obrigatório com a CA do provedor (`sslmode=verify-full`, `rediss://`) | o substituto não tem o certificado; trocar para `sslmode=disable` valida uma configuração diferente | ligue sem TLS e declare "TLS não validado" |
| Autenticação por IAM (RDS IAM auth, IRSA, Workload Identity) | a app busca credencial no provedor; não existe no cluster efêmero | ⚠️ parcial se o boot depende disso |
| Recurso proprietário do serviço (Aurora Data API, DynamoDB Streams, regras específicas do Cosmos) | a imagem oficial ou o emulador não implementa | ⚠️ parcial — liste o recurso |
| Rede privada, VPC endpoint, allowlist de IP | o caminho de rede real nunca é exercitado | fora do escopo — só o deploy real prova |

## Isolamento e teardown

| Nível | Onde roda | O que pode escrever | Teardown |
|---|---|---|---|
| 1 | local, sem cluster | nada | — |
| 2 | contexto atual do `kubectl` (ou o cluster efêmero) | só namespace ausente, e só em contexto descartável | apaga os namespaces que o próprio gate criou |
| 3 | cluster efêmero criado pelo gate | qualquer coisa — o cluster é dele | `kind delete cluster` |

`--dry-run=server` não grava nada: é seguro em qualquer cluster, inclusive produção, desde que a credencial seja a de quem já poderia aplicar. Mas o nível 2 roda no contexto atual — **registre o contexto no relatório**. "Validado pelo servidor" sem dizer **qual** servidor não é evidência.

No nível 2, contextos descartáveis são `kind-*`, `k3d-*`, `minikube`, `docker-desktop` e `rancher-desktop`; em qualquer outro, o gate não cria namespace. O `delete` do teardown **espera** o namespace sumir (`--timeout`, não `--wait=false`): namespace apagado fica em `Terminating` por alguns segundos, e um dry-run nesse intervalo falha com `unable to create new content in namespace x because it is being terminated` — é o que acontece ao rodar o gate duas vezes seguidas se o teardown não esperar. O `trap` só apaga o que está em `$CRIADOS`. Confira com `kubectl get ns` antes e depois: a lista tem que ficar idêntica.

No nível 3, o teardown é apagar o cluster inteiro. Confira `kind get clusters` antes e depois, e que `kubectl config current-context` do usuário não mudou.

## Adaptando ao projeto

| Situação | Níveis | Observação |
|---|---|---|
| Cluster acessível + Docker e kind disponíveis | 1–3 | caso completo: nível 2 no contexto atual, nível 3 no efêmero |
| Cluster acessível, sem Docker ou sem kind | 1–2 | nível 3 entra como ⚠️ não executado, com o motivo |
| Sem cluster, com Docker e kind | 1–3 | nível 2 roda no cluster efêmero, sem a comparação com o estado aplicado |
| Sem cluster, sem Docker/kind | 1 | níveis 2 e 3 entram como ⚠️ não executado |
| App com dependências externas | 1–3 | substitutos conforme a triagem; não reproduzíveis → nível 3 ⚠️ parcial se o boot depende delas |
| Manifests com CRDs | 1 com catálogo de CRDs; 2–3 | CRD ausente no cluster → recurso ⚠️ parcial nos níveis 2 e 3 |
| Helm / Kustomize | 1–3 sobre a saída renderizada | valide o que vai ser aplicado, não o template |
| Manifest com placeholder trocado no CD (ex.: tag da imagem) | 1–2; 3 com a imagem local | valide o arquivo do repo; o placeholder precisa ser YAML válido. No nível 3, substitua só a imagem no cluster (`k set image`) |

## Erros comuns de iniciante

### "O dry-run falhou com namespace not found, mas o Namespace está no arquivo"

O Namespace foi "criado" em dry-run — ou seja, não existe. Veja [a armadilha do Namespace](#a-armadilha-do-namespace-no-mesmo-arquivo). Não é erro do manifest.

### "O kubeconform aprovou e o `kubectl apply` falhou"

Esperado: o esquema não conhece regras semânticas (selector × labels, requests × limits, imutabilidade). É exatamente para isso que existe o nível 2. Nível 1 verde não é aprovação.

### "O dry-run aprovou e o pod não sobe"

Esperado: o dry-run valida o objeto, não o pod. Secret ausente, `runAsNonRoot` com imagem root e probe na porta errada só aparecem com o pod rodando — é o nível 3.

### "O kubeconform aprovou um campo com nome errado"

Rodou sem `-strict`. Sem a flag, propriedade desconhecida não é erro.

### "Passou com `-ignore-missing-schemas` e quebrou no cluster"

A flag aprovou uma API removida como `Skipped`. Use o catálogo de CRDs e `-skip` nominal.

### "Rodei o gate de novo e tudo deu `being terminated`"

O namespace criado pela execução anterior ainda está em `Terminating`. O teardown precisa esperar a remoção (`kubectl delete ns ... --timeout=120s`). Confira com `kubectl get ns`: espere o namespace sumir e rode de novo.

### "Usei `--dry-run=client` e passou"

O modo client não fala com o servidor. Não valida nada além do que o kubeconform já validou.

### "Depois do gate, meu `kubectl` apontava para outro cluster"

O cluster efêmero foi criado sem `--kubeconfig` temporário: o `kind create` trocou o contexto atual e o `kind delete` o removeu. Sempre crie e apague o cluster do gate com um kubeconfig próprio.

### "O nível 3 deu `ImagePullBackOff`"

A imagem foi buildada localmente e não existe no registry, ou o registry é privado. Carregue com `kind load docker-image`. Se o manifest tem `imagePullPolicy: Always`, o nó ignora a imagem carregada e tenta o pull — reporte como ambiente, não altere o manifest para passar.

### "O rollout falhou com `connection refused` para o banco"

A app depende de um banco gerenciado que não foi substituído. Faça a [triagem das dependências externas](#dependências-externas-substitutos-efêmeros). O erro é do ambiente, não do manifest.

### "Para validar, apontei para o banco de homologação"

Funcionou, e é exatamente o que não se faz sem autorização: a validação rodou migration e subiu consumers contra um ambiente compartilhado. Use um substituto efêmero; o recurso real só com permissão explícita.

### "Ainda falam em kubeval"

O kubeval foi descontinuado pelo próprio autor e não acompanha as versões novas do Kubernetes. O kubeconform é o sucessor direto — mesma proposta, esquemas atualizados, suporte a CRDs.
