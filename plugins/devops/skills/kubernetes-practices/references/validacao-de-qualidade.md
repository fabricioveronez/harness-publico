# Validação de qualidade

> **Quando ler:** antes de considerar um manifest "pronto". Quando o YAML "parece certo" mas ninguém provou que o cluster aceita. Ao montar um gate de manifests em CI. Quando o gate falhou e a mensagem não deixa claro se o problema é o manifest ou o ambiente.

## Índice

1. [O que esta validação verifica (e o que não verifica)](#o-que-esta-validação-verifica-e-o-que-não-verifica)
2. [Por que dois níveis](#por-que-dois-níveis)
3. [Nível 1 — Esquema com kubeconform](#nível-1--esquema-com-kubeconform)
4. [Nível 2 — Validação pela API do cluster](#nível-2--validação-pela-api-do-cluster)
5. [Isolamento e teardown](#isolamento-e-teardown)
6. [Adaptando ao projeto](#adaptando-ao-projeto)
7. [Erros comuns de iniciante](#erros-comuns-de-iniciante)

---

## O que esta validação verifica (e o que não verifica)

A pergunta que este gate responde é **"o cluster aceita estes manifests?"** — não "a aplicação funciona no cluster?" nem "os manifests seguem todas as boas práticas?".

Concretamente:

1. Cada recurso bate com o esquema da API para a versão de Kubernetes do alvo — campo existe, tipo está certo, `apiVersion` não foi removida (nível 1)
2. O API server do cluster aceita o recurso: validação semântica, defaults, admission e o estado atual do que já está aplicado (nível 2)

O que ele **não** faz:

- **Não checa presença de probes nem de resources.** Exigir `livenessProbe` ou `limits.memory` é política, não esquema — fica a cargo das regras desta skill na escrita e de linters de política (kube-linter, Polaris). O gate valida o que está escrito, não cobra o que falta
- **Não faz rollout.** Não sobe pod, não espera `Ready`, não testa a imagem. O dry-run não verifica se a imagem existe no registry, nem se o ConfigMap/Secret referenciado em `envFrom` existe
- **Não cobre Helm nem Kustomize** — valida manifests renderizados. Se o projeto usa um deles, renderize antes (`kustomize build`, `helm template`) e passe a saída para o gate

## Por que dois níveis

Os níveis se complementam — cada um pega o que o outro não pega. Verificado com manifests reais:

| Erro no manifest | kubeconform (nível 1) | dry-run no servidor (nível 2) |
|---|---|---|
| `replicas: "2"` (string no lugar de inteiro) | ❌ barra | ❌ barra |
| `targetport` em vez de `targetPort` | ❌ barra (só com `-strict`) | ❌ barra |
| `apiVersion: extensions/v1beta1` para Ingress | ❌ barra (sem esquema) | — |
| `selector` que não casa com os labels do template | ✅ **aprova** | ❌ barra |
| `requests.memory` maior que `limits.memory` | ✅ **aprova** | ❌ barra |
| Nome de container com maiúscula/underscore | ✅ **aprova** | ❌ barra |
| Mudar `selector` de Deployment já aplicado (campo imutável) | ✅ **aprova** | ❌ barra |

O esquema JSON descreve **forma**: tipos e nomes de campo. As regras que cruzam campos, formatos de nome e imutabilidade vivem no código do API server — só ele as conhece. Por isso o nível 1 sozinho dá falsa segurança, e o nível 2 sozinho exige cluster para qualquer verificação. O nível 1 roda em qualquer lugar e barra cedo; o nível 2 dá a palavra final.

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

Sem `-kubernetes-version`, o kubeconform valida contra o esquema `master` — a versão em desenvolvimento, não a do seu cluster. API removida numa versão e presente em outra só é detectada se a versão for a do alvo. Quando houver cluster, leia a versão dele:

```bash
K8S_VERSION=$(kubectl version -o json | sed -n 's/.*"gitVersion": "v\([0-9.]*\).*/\1/p' | tail -1)
# 1.35.0 — a última gitVersion do JSON é a do servidor
```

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

### A armadilha do Namespace no mesmo arquivo

É o erro que mais confunde na primeira execução. Com um manifest que declara o próprio Namespace:

```
namespace/encontros-tech created (server dry run)
Error from server (NotFound): ... namespaces "encontros-tech" not found
Error from server (NotFound): ... namespaces "encontros-tech" not found
```

O Namespace "foi criado" — em dry-run, ou seja, não foi. Todos os recursos dentro dele falham com `NotFound`. O manifest está correto; o erro é da validação.

Resolução: antes do dry-run, garantir que os namespaces referenciados existem.

```bash
# um namespace por linha; o 2>/dev/null cala o erro de CRD não instalado, que não importa aqui
NS_LIST=$(kubectl create --dry-run=client -f k8s/ -o jsonpath='{.metadata.namespace}{"\n"}' 2>/dev/null \
  | sort -u | sed '/^$/d')

for ns in $NS_LIST; do
  kubectl get ns "$ns" >/dev/null 2>&1 && continue
  kubectl create ns "$ns" && echo "$ns" >> "$CRIADOS"
done
```

Criar namespace **é escrita no cluster**. Só faça isso sozinho em contexto descartável (veja [Isolamento e teardown](#isolamento-e-teardown)). Em qualquer outro contexto, pergunte antes — ou reporte os recursos daquele namespace como não verificados pelo servidor.

### Classificando os erros do dry-run

O `kubectl apply` continua processando os demais recursos depois de um erro, e o exit code é 1 independente da causa. Leia cada linha de erro:

| Mensagem | Causa | Resultado do nível |
|---|---|---|
| `is invalid:` / `cannot be handled as` / `strict decoding error` / `field is immutable` | **manifest errado** | ❌ reprova |
| `denied the request` (admission webhook) | política do cluster rejeitou o manifest | ❌ reprova — reporte a política |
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

## Isolamento e teardown

`--dry-run=server` não grava nada: é seguro em qualquer cluster, inclusive produção, desde que a credencial seja a de quem já poderia aplicar. A única escrita possível do gate é a criação de namespace ausente.

Regra:

- **Contexto descartável** (`kind-*`, `k3d-*`, `minikube`, `docker-desktop`, `rancher-desktop`) → o gate cria o namespace ausente sozinho e apaga no `trap`
- **Qualquer outro contexto** → não cria. Pergunte antes ou reporte os recursos daquele namespace como não verificados

```bash
CTX=$(kubectl config current-context)
CRIADOS=$(mktemp)
trap 'while read -r ns; do kubectl delete ns "$ns" --timeout=120s >/dev/null 2>&1; done < "$CRIADOS"; rm -f "$CRIADOS"' EXIT
```

O `delete` **espera** o namespace sumir (`--timeout`, não `--wait=false`). Namespace apagado fica em `Terminating` por alguns segundos, e um dry-run nesse intervalo falha com `unable to create new content in namespace x because it is being terminated` — é o que acontece ao rodar o gate duas vezes seguidas se o teardown não esperar.

O `trap` só apaga o que está em `$CRIADOS` — os namespaces que o **próprio gate** criou. Nunca apague namespace que já existia antes da validação. Confira com `kubectl get ns` antes e depois: a lista tem que ficar idêntica.

Registre o contexto no relatório. "Validado pelo servidor" sem dizer **qual** servidor não é evidência.

## Adaptando ao projeto

| Situação | Níveis | Observação |
|---|---|---|
| Cluster acessível (local ou remoto) | 1–2 | caso completo |
| Sem cluster / sem `kubectl` configurado | 1 | nível 2 entra como ⚠️ não executado, com o motivo |
| Manifests com CRDs | 1 com catálogo de CRDs; 2 | se o cluster não tem o CRD, o recurso é ⚠️ parcial no nível 2 |
| Helm / Kustomize | 1–2 sobre a saída renderizada | valide o que vai ser aplicado, não o template |
| Manifest com placeholder trocado no CD (ex.: tag da imagem) | 1–2 | valide o arquivo do repo; o placeholder precisa ser YAML válido |

## Erros comuns de iniciante

### "O dry-run falhou com namespace not found, mas o Namespace está no arquivo"

O Namespace foi "criado" em dry-run — ou seja, não existe. Veja [a armadilha do Namespace](#a-armadilha-do-namespace-no-mesmo-arquivo). Não é erro do manifest.

### "O kubeconform aprovou e o `kubectl apply` falhou"

Esperado: o esquema não conhece regras semânticas (selector × labels, requests × limits, imutabilidade). É exatamente para isso que existe o nível 2. Nível 1 verde não é aprovação.

### "O kubeconform aprovou um campo com nome errado"

Rodou sem `-strict`. Sem a flag, propriedade desconhecida não é erro.

### "Passou com `-ignore-missing-schemas` e quebrou no cluster"

A flag aprovou uma API removida como `Skipped`. Use o catálogo de CRDs e `-skip` nominal.

### "Rodei o gate de novo e tudo deu `being terminated`"

O namespace criado pela execução anterior ainda está em `Terminating`. O teardown precisa esperar a remoção (`kubectl delete ns ... --timeout=120s`). Confira com `kubectl get ns`: espere o namespace sumir e rode de novo.

### "Usei `--dry-run=client` e passou"

O modo client não fala com o servidor. Não valida nada além do que o kubeconform já validou.

### "Ainda falam em kubeval"

O kubeval foi descontinuado pelo próprio autor e não acompanha as versões novas do Kubernetes. O kubeconform é o sucessor direto — mesma proposta, esquemas atualizados, suporte a CRDs.
