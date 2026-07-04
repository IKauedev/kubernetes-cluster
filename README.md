# one-cluster — Documentação do Projeto

## Visão Geral

Cluster Kubernetes local criado com **Kind (Kubernetes in Docker)** para executar uma aplicação nginx com alta disponibilidade, exposta via `localhost:8080`.

---

## Arquitetura

```
┌──────────────────────────────────────────────────────┐
│                   Host (localhost)                   │
│                                                      │
│   localhost:8080 ──────────────────────────────┐     │
└────────────────────────────────────────────────│─────┘
                                                 │
┌────────────────────────────────────────────────▼─────┐
│                  Kind Cluster                        │
│                                                      │
│  ┌─────────────────┐      ┌──────────────────────┐  │
│  │  control-plane  │      │       worker         │  │
│  │  hostPort:8080  │      │                      │  │
│  │  → node:30080   │      │                      │  │
│  └────────┬────────┘      └──────────────────────┘  │
│           │                                          │
│  ┌────────▼──────────────────────────────────────┐  │
│  │           namespace: application-one          │  │
│  │                                               │  │
│  │  Service (NodePort)                           │  │
│  │  port 80 → nodePort 30080                     │  │
│  │       │                                       │  │
│  │  ┌────▼──────────────────────────────────┐   │  │
│  │  │  Deployment (nginx)                   │   │  │
│  │  │  strategy: RollingUpdate              │   │  │
│  │  │       │                               │   │  │
│  │  │  ┌────▼────────────────────────────┐  │   │  │
│  │  │  │  ReplicaSet                     │  │   │  │
│  │  │  │  replicas: 3                    │  │   │  │
│  │  │  │  ┌──────┐ ┌──────┐ ┌──────┐   │  │   │  │
│  │  │  │  │ Pod  │ │ Pod  │ │ Pod  │   │  │   │  │
│  │  │  │  │nginx │ │nginx │ │nginx │   │  │   │  │
│  │  │  │  └──────┘ └──────┘ └──────┘   │  │   │  │
│  │  │  └─────────────────────────────────┘  │   │  │
│  │  └───────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

---

## Estrutura de Arquivos

```
one-cluster/
├── kind.yml          # Definição do cluster Kind
├── deployment.yml    # Deployment principal (gerencia ReplicaSet + Pods)
├── service.yml       # Service NodePort (expõe a aplicação)
├── pod.yml           # Pod avulso (referência / testes)
├── replicaset.yml    # ReplicaSet avulso (referência)
└── secrets.yml       # Secrets da aplicação
```

---

## Manifests

### `kind.yml` — Cluster

Define a topologia do cluster local com dois nós e mapeamento de porta do host.

| Campo | Valor | Descrição |
|---|---|---|
| `nodes` | control-plane + worker | 1 nó de controle e 1 nó de trabalho |
| `extraPortMappings.hostPort` | `8080` | Porta acessível no host |
| `extraPortMappings.containerPort` | `30080` | NodePort mapeado no nó |

---

### `deployment.yml` — Deployment

Recurso principal da aplicação. Gerencia o ciclo de vida dos pods via ReplicaSet.

| Campo | Valor | Descrição |
|---|---|---|
| `namespace` | `application-one` | Namespace isolado da aplicação |
| `replicas` | `3` | 3 instâncias simultâneas do nginx |
| `strategy` | `RollingUpdate` | Atualizações sem downtime |
| `maxSurge` | `1` | Máximo de pods extras durante update |
| `maxUnavailable` | `1` | Máximo de pods indisponíveis durante update |
| `image` | `nginx:alpine3.20-slim` | Imagem leve baseada em Alpine |
| `containerPort` | `80` | Porta interna do nginx |

**Recursos do container:**

| | CPU | Memória |
|---|---|---|
| `requests` (mínimo garantido) | 250m | 64Mi |
| `limits` (máximo permitido) | 500m | 128Mi |

**Health Checks:**

| Probe | Tipo | Path | Porta | Delay inicial | Intervalo |
|---|---|---|---|---|---|
| `readinessProbe` | HTTP GET | `/` | 80 | 5s | 10s |
| `livenessProbe` | HTTP GET | `/` | 80 | 10s | 20s |

- **readinessProbe**: Garante que o pod só recebe tráfego quando estiver pronto
- **livenessProbe**: Reinicia automaticamente o pod caso ele trave

---

### `service.yml` — Service

Expõe os pods do Deployment para acesso externo via NodePort.

| Campo | Valor | Descrição |
|---|---|---|
| `type` | `NodePort` | Expõe via porta do nó |
| `port` | `80` | Porta interna do Service |
| `targetPort` | `80` | Porta do container nginx |
| `nodePort` | `30080` | Porta exposta no nó (mapeada para localhost:8080 via Kind) |
| `selector` | `app: nginx` | Seleciona pods com este label |

**Fluxo de rede:**
```
localhost:8080 → Kind extraPortMappings → nodePort:30080 → Service:80 → Pod:80
```

---

### `pod.yml` — Pod Avulso

Pod de referência. **Não deve ser aplicado junto com o Deployment**, pois ambos possuem o label `app: nginx` e o Deployment pode adotar o pod.

---

### `replicaset.yml` — ReplicaSet Avulso

ReplicaSet de referência com 3 réplicas. **Não deve ser aplicado junto com o Deployment**, pois o Deployment já gerencia seu próprio ReplicaSet.

---

## Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## Como Executar

### 1. Criar o cluster

```powershell
kind create cluster --config kind.yml
```

### 2. Criar o namespace

```powershell
kubectl create namespace application-one
```

### 3. Aplicar os manifests

```powershell
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

### 4. Acompanhar o rollout

```powershell
kubectl rollout status deployment/nginx -n application-one
```

### 5. Acessar a aplicação

Abra o navegador em: **http://localhost:8080**

---

## Comandos Úteis

```powershell
# Listar pods
kubectl get pods -n application-one

# Listar todos os recursos do namespace
kubectl get all -n application-one

# Detalhes do deployment
kubectl describe deployment nginx -n application-one

# Ver logs de um pod
kubectl logs <nome-do-pod> -n application-one

# Escalar réplicas manualmente
kubectl scale deployment nginx --replicas=5 -n application-one

# Atualizar a imagem (dispara RollingUpdate)
kubectl set image deployment/nginx nginx=nginx:latest -n application-one

# Histórico de rollouts
kubectl rollout history deployment/nginx -n application-one

# Reverter para versão anterior
kubectl rollout undo deployment/nginx -n application-one

# Deletar todos os recursos
kubectl delete -f deployment.yml -f service.yml

# Destruir o cluster
kind delete cluster
```

---

## Estratégia de Atualização (RollingUpdate)

Durante uma atualização de imagem, o Kubernetes segue este fluxo:

```
Estado inicial:   [Pod v1] [Pod v1] [Pod v1]   (3 rodando)

Passo 1:          [Pod v1] [Pod v1] [Pod v2]   (sobe 1 novo — maxSurge: 1)
Passo 2:          [Pod v1] [Pod v2] [Pod v2]   (remove 1 antigo — maxUnavailable: 1)
Passo 3:          [Pod v2] [Pod v2] [Pod v2]   (finalizado)
```

Zero downtime: o Service sempre roteia para pods saudáveis (`readinessProbe`).
