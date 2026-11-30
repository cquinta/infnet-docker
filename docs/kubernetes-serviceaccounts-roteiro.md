# Service Accounts no Kubernetes

Roteiro prático para entender, criar e usar Service Accounts para controlar o acesso de pods à API do Kubernetes.

---

## Conceitos

| Objeto | O que é |
|--------|---------|
| `ServiceAccount` | Identidade atribuída a um pod para autenticação na API do Kubernetes |
| `Role` | Conjunto de permissões dentro de um namespace |
| `ClusterRole` | Conjunto de permissões em todo o cluster |
| `RoleBinding` | Vincula uma Role a um ServiceAccount dentro de um namespace |
| `ClusterRoleBinding` | Vincula uma ClusterRole a um ServiceAccount em todo o cluster |

### Como funciona

```
Pod → ServiceAccount → RoleBinding → Role → permissões na API
```

Todo pod tem uma ServiceAccount. Se nenhuma for especificada, o Kubernetes usa a ServiceAccount `default` do namespace — que por padrão não tem permissões além de autenticação básica.

---

## 1. Inspecionar a ServiceAccount default

```bash
# Ver a ServiceAccount default do namespace default
kubectl get serviceaccount default

# Ver detalhes
kubectl describe serviceaccount default
```

Crie um pod sem especificar ServiceAccount e confirme que a `default` é atribuída automaticamente:

```bash
kubectl run pod-default --image=alpine:3.19 -- sh -c "apk add --no-cache curl -q && sleep 3600"

kubectl get pod pod-default \
  -o jsonpath='{.spec.serviceAccountName}'
# default
```

Veja o token montado automaticamente dentro do pod:

```bash
kubectl exec pod-default -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

```
ca.crt    namespace    token
```

| Arquivo | Conteúdo |
|---------|----------|
| `token` | JWT usado para autenticar na API do Kubernetes |
| `ca.crt` | Certificado da CA do cluster para validar o servidor |
| `namespace` | Namespace do pod |

---

## 2. Testar acesso à API com a ServiceAccount default

Entre no pod e tente listar os pods do namespace via API:

```bash
kubectl exec -it pod-default -- sh
```

Dentro do container:

```sh
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
NAMESPACE=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)

curl -s --cacert $CA \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/$NAMESPACE/pods
```

Resposta esperada — acesso negado pois a `default` não tem permissões:

```json
{
  "kind": "Status",
  "status": "Failure",
  "message": "pods is forbidden: User \"system:serviceaccount:default:default\" cannot list resource \"pods\"",
  "reason": "Forbidden",
  "code": 403
}
```

```bash
exit
```

---

## 3. Criar uma ServiceAccount com permissões

### 3.1. Criar a ServiceAccount

```yaml
# serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: leitor-pods
  namespace: default
```

```bash
kubectl apply -f serviceaccount.yaml
kubectl get serviceaccount leitor-pods
```

### 3.2. Criar a Role com permissões de leitura

```yaml
# role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: role-leitor-pods
  namespace: default
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f role.yaml
kubectl describe role role-leitor-pods
```

### 3.3. Criar o RoleBinding

```yaml
# rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: binding-leitor-pods
  namespace: default
subjects:
- kind: ServiceAccount
  name: leitor-pods
  namespace: default
roleRef:
  kind: Role
  name: role-leitor-pods
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rolebinding.yaml
kubectl describe rolebinding binding-leitor-pods
```

---

## 4. Usar a ServiceAccount em um Pod

```yaml
# pod-leitor.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-leitor
spec:
  serviceAccountName: leitor-pods
  containers:
  - name: app
    image: alpine:3.19
    command: ["sh", "-c", "apk add --no-cache curl -q && sleep 3600"]
```

```bash
kubectl apply -f pod-leitor.yaml
kubectl get pod pod-leitor -o jsonpath='{.spec.serviceAccountName}'
# leitor-pods
```

### 4.1. Testar o acesso à API com a nova ServiceAccount

```bash
kubectl exec -it pod-leitor -- sh
```

Dentro do container:

```sh
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
NAMESPACE=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)

curl -s --cacert $CA \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/$NAMESPACE/pods
```

Agora a resposta deve listar os pods do namespace:

```json
{
  "kind": "PodList",
  "apiVersion": "v1",
  "items": [...]
}
```

Tente uma operação não permitida — deletar um pod:

```sh
curl -s --cacert $CA \
  -H "Authorization: Bearer $TOKEN" \
  -X DELETE \
  https://kubernetes.default.svc/api/v1/namespaces/$NAMESPACE/pods/pod-default
```

```json
{
  "reason": "Forbidden",
  "code": 403
}
```

```bash
exit
```

---

## 5. Desabilitar o automount do token

Por segurança, pods que não precisam acessar a API do Kubernetes devem ter o automount do token desabilitado.

### Na ServiceAccount (afeta todos os pods que a usam):

```yaml
# serviceaccount-no-token.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sem-token
  namespace: default
automountServiceAccountToken: false
```

### No Pod (sobrescreve a configuração da ServiceAccount):

```yaml
# pod-sem-token.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-sem-token
spec:
  serviceAccountName: sem-token
  automountServiceAccountToken: false
  containers:
  - name: app
    image: alpine:3.19
    command: ["sleep", "3600"]
```

```bash
kubectl apply -f serviceaccount-no-token.yaml
kubectl apply -f pod-sem-token.yaml

# Confirmar que o diretório do token não foi montado
kubectl exec pod-sem-token -- ls /var/run/secrets/
# (vazio ou diretório inexistente)
```

---

## 6. ClusterRole — permissões em todo o cluster

Quando o pod precisa acessar recursos de múltiplos namespaces, use `ClusterRole` + `ClusterRoleBinding`.

```yaml
# clusterrole.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: leitor-global
rules:
- apiGroups: [""]
  resources: ["pods", "namespaces", "nodes"]
  verbs: ["get", "list", "watch"]
```

```yaml
# clusterrolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: binding-leitor-global
subjects:
- kind: ServiceAccount
  name: leitor-pods
  namespace: default
roleRef:
  kind: ClusterRole
  name: leitor-global
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f clusterrole.yaml
kubectl apply -f clusterrolebinding.yaml
```

Teste listando pods de outro namespace:

```bash
kubectl exec -it pod-leitor -- sh
```

```sh
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

# Listar pods do namespace kube-system
curl -s --cacert $CA \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/kube-system/pods
```

```bash
exit
```

---

## 7. Verificar permissões com auth can-i

O `kubectl auth can-i` permite verificar rapidamente se uma ServiceAccount tem uma determinada permissão sem precisar entrar no pod:

```bash
# Verificar se leitor-pods pode listar pods no namespace default
kubectl auth can-i list pods \
  --as=system:serviceaccount:default:leitor-pods

# Verificar se leitor-pods pode deletar pods
kubectl auth can-i delete pods \
  --as=system:serviceaccount:default:leitor-pods

# Verificar se leitor-pods pode listar pods no kube-system
kubectl auth can-i list pods \
  --as=system:serviceaccount:default:leitor-pods \
  -n kube-system

# Listar todas as permissões da ServiceAccount
kubectl auth can-i --list \
  --as=system:serviceaccount:default:leitor-pods
```

---

## Limpeza

```bash
kubectl delete pod pod-default pod-leitor pod-sem-token
kubectl delete serviceaccount leitor-pods sem-token
kubectl delete role role-leitor-pods
kubectl delete rolebinding binding-leitor-pods
kubectl delete clusterrole leitor-global
kubectl delete clusterrolebinding binding-leitor-global
```

---

## Resumo

| Objeto | Escopo | Função |
|--------|--------|--------|
| `ServiceAccount` | Namespace | Identidade do pod na API do Kubernetes |
| `Role` | Namespace | Define permissões dentro de um namespace |
| `ClusterRole` | Cluster | Define permissões em todo o cluster |
| `RoleBinding` | Namespace | Vincula Role a uma ServiceAccount |
| `ClusterRoleBinding` | Cluster | Vincula ClusterRole a uma ServiceAccount |
| `automountServiceAccountToken: false` | Pod/SA | Desabilita montagem do token em pods que não precisam da API |
