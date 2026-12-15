# Validação de qualidade

> **Quando ler:** antes de considerar um manifest "pronto". Quando o YAML "parece certo" mas ninguém provou que o cluster aceita. Ao montar um gate de manifests em CI. Quando o gate falhou e a mensagem não deixa claro se o problema é o manifest ou o ambiente. Quando a aplicação depende de algo fora do cluster — banco gerenciado, fila, storage, API de terceiros — e "validar localmente" parece impossível.

## Índice

1. [O que esta validação verifica (e o que não verifica)](#o-que-esta-validação-verifica-e-o-que-não-verifica)
2. [Por que três níveis](#por-que-três-níveis)
3. [Qual cluster é o destino](#qual-cluster-é-o-destino)
4. [Nível 1 — Esquema com kubeconform](#nível-1--esquema-com-kubeconform)
5. [Nível 2 — Validação pela API do cluster](#nível-2--validação-pela-api-do-cluster)
6. [Nível 3 — Rollout em cluster efêmero](#nível-3--rollout-em-cluster-efêmero)
7. [Dependências externas: substitutos efêmeros](#dependências-externas-substitutos-efêmeros)
8. [Isolamento e teardown](#isolamento-e-teardown)
9. [Adaptando ao projeto](#adaptando-ao-projeto)
10. [Erros comuns de iniciante](#erros-comuns-de-iniciante)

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

## Qual cluster é o destino

O nível 2 só vale contra o cluster onde o projeto **vai rodar**. O contexto atual do `kubectl` pode ser de outro projeto: validar ali produz "validado pelo servidor" contra o cluster errado — e ainda lê dele a versão usada no nível 1.

Antes de rodar, decida:

- **O contexto atual é o destino** quando o nome do cluster ou do contexto bate com o que o TRD, o README ou a pipeline do projeto declaram, ou quando o usuário confirmou. Na dúvida, pergunte
- **Caso contrário, não há cluster de destino** — não leia a versão nem faça dry-run no contexto atual. O nível 2 roda no cluster efêmero do nível 3, criado **antes** do nível 2

Todo comando dos níveis 2 e 3 passa por uma função que fixa o cluster. Nenhum usa o `kubectl` puro — é isso que impede o gate de cair no contexto atual por acidente:

```bash
PROJ=$(basename "$PWD" | tr '[:upper:]_.' '[:lower:]--')-qa
MANIFESTS="$PWD/k8s"              # diretório dos manifests do projeto, caminho absoluto
CRIADOS=$(mktemp)                 # namespaces que o gate criar no nível 2

# Escolha UM — nenhum dos dois é padrão:
# A — contexto atual confirmado como destino
#   CTX=$(kubectl config current-context); k2() { kubectl --context "$CTX" "$@"; }
# B — sem cluster de destino: k2 usa o cluster efêmero do nível 3, criado antes do nível 2
#   k2() { kubectl --kubeconfig "$KCFG" "$@"; }

# um único trap para o gate inteiro
limpar() {
  while read -r ns; do k2 delete ns "$ns" --timeout=120s >/dev/null 2>&1; done < "$CRIADOS"
  if [ -n "${KCFG:-}" ]; then kind delete cluster --name "$PROJ" --kubeconfig "$KCFG" >/dev/null 2>&1; rm -f "$KCFG"; fi
  rm -f "$CRIADOS"
}
trap limpar EXIT
```

**Um só `trap` para o gate.** Um segundo `trap ... EXIT` no mesmo shell **substitui** o primeiro: se o nível 3 registrar o próprio trap, o teardown dos namespaces do nível 2 some — e vice-versa, o cluster efêmero fica de pé.

## Nível 1 — Esquema com kubeconform

Roda **sem cluster**. Com o binário, se `command -v kubeconform` o encontrar:

```bash
kubeconform -strict -summary -kubernetes-version "$K8S_VERSION" "$MANIFESTS"
```

**Sem o binário, use o container** — zero instalação, mesmo resultado:

```bash
docker run --rm -v "$MANIFESTS:/m:ro" ghcr.io/yannh/kubeconform:v0.8.0 \
  -strict -summary -kubernetes-version "$K8S_VERSION" /m
```

Falta do binário **não** é motivo para pular o nível. Ele só entra como `⚠️ não executado` quando não há binário **nem** Docker — motivo: `kubeconform ausente e docker indisponível`. Não instale ferramenta no sistema do usuário para rodar o gate.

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

Sem `-kubernetes-version`, o kubeconform valida contra o esquema `master` — a versão em desenvolvimento, não a do seu cluster. API removida numa versão e presente em outra só é detectada se a versão for a do alvo. Quando o contexto atual for o destino ([seção anterior](#qual-cluster-é-o-destino)), leia a versão **do servidor**:

```bash
K8S_VERSION=$(k2 get --raw /version | sed -n 's/.*"gitVersion": *"v\([0-9.]*\).*/\1/p')
# 1.35.0 — o endpoint /version só existe no servidor
[ -n "$K8S_VERSION" ] || echo "versão do servidor não lida — não caia para a do cliente"
```

Não use `kubectl version -o json`: com o servidor inacessível, o JSON traz só o `clientVersion`, e qualquer parser que pegue "o último `gitVersion`" devolve a versão do kubectl em silêncio — o nível 1 valida contra a versão errada e aprova.

Sem cluster de destino, use a versão escrita no TRD/README do projeto, **normalizada para `x.y.z`**. O kubeconform recusa qualquer outra forma (`is not a valid version ... full version x.y.z`, exit 1):

| Escrito no projeto | Use | Registre no relatório |
|---|---|---|
| `1.37.2-do.2`, `1.30.2-eks-1234`, `1.31.1-gke.100` | `1.37.2`, `1.30.2`, `1.31.1` — sem o sufixo do provedor | a versão original e a normalizada |
| só a minor: `1.37`, "DOKS 1.37" | `1.37.0` | **patch presumido** |
| nada | pergunte; sem resposta, a última minor estável | **versão presumida** |

Pine também a tag da imagem do kubeconform: um gate que reprova `image: ...:latest` não pode rodar em `:latest`.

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
  "$MANIFESTS"
# Summary: 12 resources found in 6 files - Valid: 12, Invalid: 0, Errors: 0, Skipped: 0
```

A saída errada é `-ignore-missing-schemas`. Ela não distingue "CRD sem esquema" de "API que não existe mais": um Ingress em `extensions/v1beta1` — removido há anos — sai como `Skipped: 1` e **exit 0**. A flag transforma o erro que o nível 1 mais precisa pegar em aprovação silenciosa. Se um CRD não está no catálogo, use `-skip <Kind>` nominal e reporte o kind como não validado pelo esquema.

### Rede

Os esquemas são baixados de `raw.githubusercontent.com` na hora — e, na forma via container, a imagem vem de `ghcr.io`. Em CI sem internet ou atrás de proxy, espelhe os dois: a imagem num registry interno e os esquemas num diretório passado em `-schema-location`. Falha de download aparece como `Errors`, não como `Invalid` — leia a mensagem antes de culpar o manifest.

Se **todos** os recursos, inclusive os nativos (Deployment, Service), caem em `could not find schema`, o problema não é CRD: é a versão. Não existe esquema publicado para ela — confira o `K8S_VERSION`.

## Nível 2 — Validação pela API do cluster

```bash
k2 apply --dry-run=server -f "$MANIFESTS"
```

O API server executa o caminho completo de um `apply` — decodificação estrita, validação, defaults, admission webhooks, comparação com o objeto já existente — e **não persiste nada**. A saída de sucesso é uma linha por recurso com o sufixo `(server dry run)`:

```
deployment.apps/encontros-tech created (server dry run)
service/encontros-tech created (server dry run)
```

Critério: **exit 0 aprova.** Exit diferente de 0 exige classificar cada erro (abaixo) — nem todo erro é do manifest.

**É `--dry-run=server`, nunca `--dry-run=client`.** O modo client não fala com o servidor: só monta o objeto localmente. Ele não pega nada que o kubeconform já não pegue — é um nível 2 de mentira.

**Contra qual cluster:** o de destino, decidido [antes](#qual-cluster-é-o-destino) — é ali que vale a comparação com o que já está aplicado. Sem cluster de destino, o `k2` aponta para o cluster efêmero do nível 3: o nível 2 roda igual, só perde a checagem de imutabilidade contra o estado existente. Registre no relatório contra qual dos dois rodou.

### A armadilha do Namespace no mesmo arquivo

É o erro que mais confunde na primeira execução. Com um manifest que declara o próprio Namespace:

```
namespace/encontros-tech created (server dry run)
Error from server (NotFound): ... namespaces "encontros-tech" not found
Error from server (NotFound): ... namespaces "encontros-tech" not found
```

O Namespace "foi criado" — em dry-run, ou seja, não foi. Todos os recursos dentro dele falham com `NotFound`. O manifest está correto; o erro é da validação.

Resolução: antes do dry-run, garantir que os namespaces referenciados pelos manifests existem. Criar namespace **é escrita no cluster** — por isso o bloco só cria em cluster descartável e registra o que criou em `$CRIADOS`, que o `limpar` apaga no fim:

```bash
case "${CTX:-kind-$PROJ}" in      # sem CTX (caso B), o alvo é o cluster efêmero
  kind-*|k3d-*|minikube|docker-desktop|rancher-desktop) PODE_CRIAR=1 ;;
  *) PODE_CRIAR=0 ;;
esac

# um namespace por linha. O --dry-run=client ainda consulta o servidor (discovery):
# só o erro de CRD não instalado pode ser ignorado; falha de conexão para o nível
ERR=$(mktemp)
NS_LIST=$(k2 create --dry-run=client -f "$MANIFESTS" -o jsonpath='{.metadata.namespace}{"\n"}' 2>"$ERR" \
  | sort -u | sed '/^$/d')
if grep -v -e 'no matches for kind' -e 'ensure CRDs are installed' "$ERR" | grep -q .; then
  cat "$ERR"; echo "namespaces não lidos: nível 2 ⚠️ não executado"
fi
rm -f "$ERR"

for ns in $NS_LIST; do
  k2 get ns "$ns" >/dev/null 2>&1 && continue
  if [ "$PODE_CRIAR" = 1 ]; then
    k2 create ns "$ns" --save-config && echo "$ns" >> "$CRIADOS"
  else
    echo "namespace $ns ausente no destino (não descartável): recursos dele ficam ⚠️ não verificados pelo servidor"
  fi
done
```

Três detalhes:

- **Não cale o stderr inteiro.** Apesar do `client`, o comando baixa o discovery do servidor. Sem servidor, ele falha com `connection refused`; com `2>/dev/null`, a lista sai **vazia em silêncio** e o gate segue como se não houvesse namespace a criar
- **`--save-config`** grava a anotação de `apply`. Sem ela, o `apply` do Namespace logo depois avisa `missing the kubectl.kubernetes.io/last-applied-configuration annotation` — inofensivo, mas parece falha
- **Fora de cluster descartável, o gate não cria:** pergunte antes ou reporte os recursos daquele namespace como não verificados — nunca crie sozinho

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

O nível 3 aplica os manifests **de verdade** e espera os workloads subirem. Como isso grava no cluster, ele **nunca roda no contexto atual do usuário** — nem em `kind-*` de desenvolvimento, onde poderia sobrescrever recursos do dev. O gate cria um cluster próprio, com kubeconfig próprio, e o destrói no `limpar` registrado [no início](#qual-cluster-é-o-destino) — não registre outro `trap`:

```bash
KCFG=$(mktemp)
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
# 1. imagens: toda imagem buildada localmente entra no nó com o NOME EXATO do manifest.
#    Vale também para nome de registry público ainda não publicado (ex.: docker.io/org/app:0.1.0)
docker tag "$IMG_LOCAL" "$IMG_MANIFEST"          # só se o build usou outro nome
kind load docker-image "$IMG_MANIFEST" --name "$PROJ"

# 2. namespaces dos manifests (no cluster efêmero tudo é descartável)
for ns in $NS_LIST; do k get ns "$ns" >/dev/null 2>&1 || k create ns "$ns" --save-config; done

# 3. substitutos das dependências externas + Secrets que apontam para eles
#    (seção seguinte) — ANTES do apply, para o primeiro pod já nascer ligado

# 4. aplicar
k apply -f "$MANIFESTS"

# 5. esperar cada workload
for d in $(k get deploy,sts,ds -A -l '!gate-qa' -o jsonpath='{range .items[*]}{.metadata.namespace}/{.kind}/{.metadata.name}{"\n"}{end}' \
          | grep -v '^kube-system/\|^local-path-storage/'); do
  ns=${d%%/*}; obj=${d#*/}
  k -n "$ns" rollout status "$obj" --timeout=180s || echo "FALHOU $d"
done
# Jobs (migrations, seeds): k -n "$ns" wait --for=condition=complete job/<nome> --timeout=180s

# 6. sustentação: leia reinícios e prontidão logo após o rollout (t0) e ~30s depois (t1)
pods() { k get pods -A -l '!gate-qa' -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name} ready={.status.containerStatuses[*].ready} restarts={.status.containerStatuses[*].restartCount}{"\n"}{end}' \
  | grep -v '^kube-system/\|^local-path-storage/'; }
T0=$(mktemp); T1=$(mktemp)
pods > "$T0"; sleep 30; pods > "$T1"
diff "$T0" "$T1"; cat "$T1"; rm -f "$T0" "$T1"
```

Critério:

- **Todo `rollout status` com exit 0** e todo Job de migração `complete`
- **`restartCount == 0` e `ready=true` em todos os containers** em t1 — mesmo raciocínio do nível 5 do gate Docker: restart loop precisa de tempo para aparecer, e um rollout "completo" no primeiro start não prova sustentação
- As duas leituras separam os casos: contador **subindo entre t0 e t1** é restart loop (❌); contador **parado acima de 0** é reinício só no boot — classifique pela causa no `logs --previous` (tabela abaixo)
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
| `CrashLoopBackOff` com erro de conexão **com o substituto** (`NoSuchModuleError`, `SSL was required`, autenticação) | valor de ligação montado errado pelo gate | ambiente — corrija o Secret do gate (ver regras dos substitutos); não culpe o manifest |
| reinício só no boot (contador parado entre t0 e t1) cuja causa é **risco aceito e documentado** no projeto (ADR, TRD) — ex.: corrida de `create_all` entre réplicas | comportamento conhecido da app | ⚠️ citando a decisão (`reinício no boot — risco aceito no ADR 003`); nunca ✅ |
| reinício só no boot **sem** causa documentada | app ou manifest | ❌ reprova — evidência no `logs --previous` |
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
- **O valor de ligação tem o mesmo formato do valor real.** Monte a connection string do substituto copiando o formato que o projeto documenta (`.env.example`, TRD): mesmo scheme, mesmos parâmetros de query. Troque só host, credencial e o que uma lacuna de fidelidade obrigar. `postgres://` no lugar de `postgresql://` derruba o SQLAlchemy 2 com `NoSuchModuleError: Can't load plugin: sqlalchemy.dialects:postgres` — e a tabela de falhas levaria a culpar o manifest
- **Volume no caminho da versão da imagem**: a partir do Postgres 18, a imagem oficial guarda os dados em `/var/lib/postgresql/<major>/docker` e **recusa** volume em `/var/lib/postgresql/data` (`in 18+ ... /var/lib/postgresql/data (unused mount/volume)`, restart loop). Monte o volume em `/var/lib/postgresql` — funciona em todas as majors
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

Exemplo — o encontros-tech lê `DATABASE_URL` e `SECRET_KEY` das chaves `database-url` e `secret-key` do Secret `encontros-tech-secrets`, que não está no repo. O TRD diz Postgres 18 gerenciado da DigitalOcean, com `postgresql://...?sslmode=require`:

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
          image: postgres:18        # ← DO Managed Postgres 18 (TRD). Tag Debian: traz o certificado snakeoil
          # TLS ligado porque o destino usa sslmode=require — assim a app sobe com o sslmode original
          args: ["-c", "ssl=on",
                 "-c", "ssl_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem",
                 "-c", "ssl_key_file=/etc/ssl/private/ssl-cert-snakeoil.key"]
          env:
            - {name: POSTGRES_PASSWORD, value: "$DB_PASS"}
            - {name: POSTGRES_DB, value: app}
          ports: [{containerPort: 5432}]
          readinessProbe:
            exec: {command: [pg_isready, -U, postgres]}
            periodSeconds: 2
          volumeMounts: [{name: data, mountPath: /var/lib/postgresql}]   # não .../data: o 18+ recusa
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

# mesmo formato do .env.example: scheme postgresql://, mesmo sslmode do destino
k -n "$NS" create secret generic encontros-tech-secrets \
  --from-literal=database-url="postgresql://postgres:$DB_PASS@qa-postgres.$NS.svc.cluster.local:5432/app?sslmode=require" \
  --from-literal=secret-key="$(openssl rand -hex 32)"
```

A senha em `env:` literal violaria as regras desta skill num manifest de verdade; aqui ela é aceitável porque o substituto, a senha e o cluster deixam de existir no `limpar`.

### 5. Lacunas de fidelidade

Substituto aprovado não é serviço gerenciado aprovado. Algumas diferenças mudam o resultado — avalie cada uma e declare no relatório:

| Lacuna | Por que importa | Como tratar |
|---|---|---|
| TLS obrigatório **sem** verificar a CA (`sslmode=require`) | sem TLS no substituto, a app morre com `server does not support SSL, but SSL was required` | **ligue TLS no substituto** (certificado autoassinado, como no exemplo) e mantenha o `sslmode` original — a lacuna some |
| TLS com verificação da CA do provedor (`sslmode=verify-ca`/`verify-full`, `rediss://` com CA) | o substituto não tem o certificado do provedor | ligue com `sslmode=require` e declare "verificação da CA não validada" |
| Autenticação por IAM (RDS IAM auth, IRSA, Workload Identity) | a app busca credencial no provedor; não existe no cluster efêmero | ⚠️ parcial se o boot depende disso |
| Recurso proprietário do serviço (Aurora Data API, DynamoDB Streams, regras específicas do Cosmos) | a imagem oficial ou o emulador não implementa | ⚠️ parcial — liste o recurso |
| Rede privada, VPC endpoint, allowlist de IP | o caminho de rede real nunca é exercitado | fora do escopo — só o deploy real prova |

## Isolamento e teardown

| Nível | Onde roda | O que pode escrever | Teardown |
|---|---|---|---|
| 1 | local, sem cluster | nada | — |
| 2 | cluster de destino confirmado (ou, sem ele, o cluster efêmero) | só namespace ausente, e só em contexto descartável | apaga os namespaces que o próprio gate criou |
| 3 | cluster efêmero criado pelo gate | qualquer coisa — o cluster é dele | `kind delete cluster` |

`--dry-run=server` não grava nada: é seguro em qualquer cluster, inclusive produção, desde que a credencial seja a de quem já poderia aplicar. Mas confirme que o contexto é o **destino do projeto** antes de usá-lo, e **registre o contexto no relatório**. "Validado pelo servidor" sem dizer **qual** servidor não é evidência.

No nível 2, contextos descartáveis são `kind-*`, `k3d-*`, `minikube`, `docker-desktop` e `rancher-desktop`; em qualquer outro, o gate não cria namespace. O `delete` do teardown **espera** o namespace sumir (`--timeout`, não `--wait=false`): namespace apagado fica em `Terminating` por alguns segundos, e um dry-run nesse intervalo falha com `unable to create new content in namespace x because it is being terminated` — é o que acontece ao rodar o gate duas vezes seguidas se o teardown não esperar. O `limpar` só apaga o que está em `$CRIADOS`. Confira com `kubectl get ns` antes e depois: a lista tem que ficar idêntica.

No nível 3, o teardown é apagar o cluster inteiro. Confira `kind get clusters` antes e depois, e que `kubectl config current-context` do usuário não mudou.

## Adaptando ao projeto

| Situação | Níveis | Observação |
|---|---|---|
| Cluster de destino acessível + Docker e kind disponíveis | 1–3 | caso completo: nível 2 no destino, nível 3 no efêmero |
| Cluster acessível, sem Docker ou sem kind | 1–2 | nível 3 entra como ⚠️ não executado, com o motivo |
| Sem cluster de destino (ou contexto atual de outro projeto), com Docker e kind | 1–3 | nível 2 roda no cluster efêmero, sem a comparação com o estado aplicado |
| Sem cluster, sem Docker/kind | 1 só com o binário `kubeconform` | níveis 2 e 3 ⚠️ não executado; sem binário e sem Docker, o nível 1 também |
| Sem o binário `kubeconform` | 1 via container | não é motivo para pular o nível |
| Usuário pediu só alguns níveis | os pedidos | os demais entram como ⚠️ não executado — `fora do escopo do pedido` |
| App com dependências externas | 1–3 | substitutos conforme a triagem; não reproduzíveis → nível 3 ⚠️ parcial se o boot depende delas |
| Manifests com CRDs | 1 com catálogo de CRDs; 2–3 | CRD ausente no cluster → recurso ⚠️ parcial nos níveis 2 e 3 |
| Helm / Kustomize | 1–3 sobre a saída renderizada | valide o que vai ser aplicado, não o template |
| Manifest com placeholder trocado no CD (ex.: tag da imagem) | 1–2; 3 com a imagem local | valide o arquivo do repo; o placeholder precisa ser YAML válido. No nível 3, substitua só a imagem no cluster (`k set image`) |

## Erros comuns de iniciante

### "O dry-run falhou com namespace not found, mas o Namespace está no arquivo"

O Namespace foi "criado" em dry-run — ou seja, não existe. Veja [a armadilha do Namespace](#a-armadilha-do-namespace-no-mesmo-arquivo). Não é erro do manifest.

### "O kubeconform aprovou e o `kubectl apply` falhou"

Esperado: o esquema não conhece regras semânticas (selector × labels, requests × limits, imutabilidade). É exatamente para isso que existe o nível 2. Nível 1 verde não é aprovação.

### "A app não conecta no substituto"

O valor de ligação foi montado fora do formato real. `postgres://` em vez de `postgresql://` (o SQLAlchemy 2 recusa), `sslmode=require` contra substituto sem TLS, chave do Secret com outro nome. Copie o formato do `.env.example`/TRD e troque só host e credencial. É erro do gate, não do manifest.

### "O Postgres substituto fica em restart loop"

Postgres 18+ com volume em `/var/lib/postgresql/data`. A imagem recusa esse caminho a partir da 18; monte em `/var/lib/postgresql`.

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
