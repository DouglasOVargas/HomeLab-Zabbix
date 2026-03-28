# 🚀 Kubernetes Full Observability — Zabbix 7.0.8

> Template de monitoramento completo para clusters Kubernetes via Prometheus HTTP API.  
> Desenvolvido e validado para **Zabbix 7.0.8** com cluster **K8S**.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Como Funciona](#como-funciona)
- [O que é Monitorado](#o-que-é-monitorado)
- [Master Items](#master-items)
- [Discovery Rules (LLD)](#discovery-rules-lld)
- [Triggers](#triggers)
- [Macros](#macros)
- [Instalação](#instalação)
- [Conectividade entre Namespaces](#conectividade-entre-namespaces)
- [Otimização de Performance](#otimização-de-performance)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Visão Geral

Este template foi construído para extrair o **máximo de observabilidade** de um cluster Kubernetes utilizando o Prometheus como fonte de dados e o Zabbix como plataforma de alertas, histórico e correlação de eventos.

A principal característica deste template é a arquitetura de **Master Items + Dependent Items**, que reduz drasticamente o número de chamadas HTTP ao Prometheus — independentemente de quantos pods, nodes ou namespaces existam no cluster, o número de requisições ao Prometheus é fixo e previsível.

### Números do template

| Categoria | Quantidade |
|---|---|
| Master Items (HTTP calls ao Prometheus) | 34 |
| Discovery Rules (LLD) | 10 |
| Item Prototypes | 45 |
| Trigger Prototypes | 20 |
| Macros configuráveis | 9 |

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                        Cluster AKS                              │
│                                                                 │
│  ┌─────────────┐    ┌──────────────────┐    ┌───────────────┐  │
│  │  kube-state │    │     cAdvisor     │    │    kubelet    │  │
│  │   metrics   │    │  (CPU/Mem/Net)   │    │  (PVC stats)  │  │
│  └──────┬──────┘    └────────┬─────────┘    └───────┬───────┘  │
│         └───────────────┬────┘                      │          │
│                         ▼                           │          │
│              ┌─────────────────────┐                │          │
│              │      Prometheus     │◄───────────────┘          │
│              │   (grafana-tempo    │                           │
│              │    namespace)       │                           │
│              └──────────┬──────────┘                           │
│                         │                                      │
│              DNS interno K8s                                   │
│   prometheus-service.monitor.svc.cluster.local:9090       │
└─────────────────────────┼───────────────────────────────────────┘
                          │ HTTP Basic Auth
                          │ 34 chamadas fixas
                          ▼
            ┌─────────────────────────┐
            │      Zabbix Server      │
            │        7.0.8            │
            │                        │
            │  34 Master Items        │
            │  (HTTP_AGENT)          │
            │        │               │
            │        ▼               │
            │  N Dependent Items     │
            │  (sem chamada HTTP)    │
            │        │               │
            │        ▼               │
            │  Triggers / Alertas    │
            └─────────────────────────┘
```

---

## ✅ Pré-requisitos

### No cluster Kubernetes
- Prometheus instalado e acessível via Service
- **kube-state-metrics** habilitado no Prometheus (fornece métricas `kube_*`)
- **cAdvisor** habilitado (fornece métricas `container_*`)
- Autenticação **Basic Auth** configurada no Prometheus

### No Zabbix
- Zabbix Server **7.0.8** ou superior
- Host configurado com acesso de rede ao Prometheus (via DNS interno do cluster ou ingress)
- Sem necessidade de Zabbix Agent no cluster

### Conectividade
O Zabbix Server precisa conseguir resolver e acessar o endpoint do Prometheus. Caso o Zabbix esteja dentro do mesmo cluster AKS (em namespace diferente), a comunicação é feita via DNS interno:

```
http://prometheus-service.{namespace}.svc.cluster.local:9090
```

---

## ⚙️ Como Funciona

### Arquitetura Master + Dependent Items

A grande sacada deste template é separar a **coleta de dados** do **processamento**:

```
Master Item (1 chamada HTTP) ──► retorna JSON completo do Prometheus
        │
        ├── Dependent Item 1 ──► extrai valor via JSONPath/JavaScript
        ├── Dependent Item 2 ──► extrai valor via JSONPath/JavaScript
        └── Dependent Item N ──► extrai valor via JSONPath/JavaScript
```

**Exemplo prático:**

O master item `RAW: Pod Phase` faz **1 única chamada** ao Prometheus com a query `kube_pod_status_phase` e retorna o JSON com status de todos os pods do cluster. A partir desse único JSON, os dependent items extraem:
- Quantos pods estão Running (cluster inteiro)
- Quantos pods estão Failed
- Quantos pods estão Pending
- Status de cada pod individualmente (via LLD)
- Status por namespace

Sem esta arquitetura, um cluster com 86 pods precisaria de **430 chamadas HTTP** só para status de pods. Com ela, são **1 chamada**.

### Por que isso importa?

| Abordagem | Cluster com 86 pods | Chamadas/minuto |
|---|---|---|
| HTTP por item | 1 chamada por item | 430+ |
| **Master + Dependent** | 34 chamadas fixas | **34** |

---

## 📊 O que é Monitorado

### Cluster (visão geral)

| Item | Descrição |
|---|---|
| Nodes Total | Total de nodes no cluster |
| Nodes Ready | Nodes com status Ready |
| Nodes Not Ready | Nodes com problemas |
| Pods Running | Total de pods em execução |
| Pods Failed | Total de pods com falha |
| Pods Pending | Total de pods aguardando schedule |
| Deployments Unavailable | Deployments com réplicas indisponíveis |
| Container Restarts (1h) | Total de restarts na última hora |
| Namespaces Total | Total de namespaces ativos |
| Jobs Failed Total | Total de jobs com falha |
| StatefulSets Total | Total de StatefulSets |

---

### 🖥️ LLD — Nodes

Descoberta automática de todos os nodes do cluster.

| Prototype | Unidade | Descrição |
|---|---|---|
| CPU Usage | cores | Uso de CPU em cores |
| Memory Usage | bytes | Uso de memória RAM |
| Status Ready | 0/1 | Node está pronto |
| Disk Pressure | 0/1 | Pressão de disco detectada |
| Memory Pressure | 0/1 | Pressão de memória detectada |
| Pod Count | pods | Quantidade de pods no node |

**Tags:** `node: {#NODE}`

---

### 🐳 LLD — Pods

Descoberta automática de todos os pods com filtro por namespace via macro `{$KUBE.NAMESPACE.FILTER}`.

| Prototype | Unidade | Descrição |
|---|---|---|
| Running | 0/1 | Pod está em execução |
| Restarts Total | count | Total de restarts do pod |
| Containers Ready | count | Containers prontos |
| CPU Usage | cores | Uso de CPU |
| Memory Usage | bytes | Uso de memória |
| Network Receive | Bps | Tráfego de entrada |
| Network Transmit | Bps | Tráfego de saída |
| CPU Limit | cores | Limite de CPU definido |
| Memory Limit | bytes | Limite de memória definido |
| CPU Request | cores | Request de CPU definido |
| Memory Request | bytes | Request de memória definido |
| Last Terminated Reason | text | Motivo do último encerramento (OOMKilled, Error, etc) |

**Tags:** `namespace: {#NAMESPACE}`, `pod: {#POD}`

---

### 🗂️ LLD — Namespaces

Visão agregada por namespace — ideal para times que gerenciam ambientes separados.

| Prototype | Descrição |
|---|---|
| Pods Running | Pods em execução no namespace |
| Pods Failed | Pods com falha no namespace |
| Pods Pending | Pods pendentes no namespace |
| CPU Usage | CPU total consumida no namespace |
| Memory Usage | Memória total consumida no namespace |
| Deployments Unavailable | Deployments com problema no namespace |
| Network Receive | Tráfego de entrada agregado do namespace |
| Network Transmit | Tráfego de saída agregado do namespace |

**Tags:** `namespace: {#NAMESPACE}`

---

### 🚀 LLD — Deployments

| Prototype | Descrição |
|---|---|
| Replicas Desired | Réplicas configuradas |
| Replicas Available | Réplicas disponíveis |
| Replicas Unavailable | Réplicas indisponíveis |

**Tags:** `namespace: {#NAMESPACE}`, `deployment: {#DEPLOYMENT}`

---

### 💾 LLD — PersistentVolumeClaims (PVC)

| Prototype | Unidade | Descrição |
|---|---|---|
| Used Bytes | bytes | Espaço utilizado |
| Capacity Bytes | bytes | Capacidade total |
| Usage % | % | Percentual de uso |

**Tags:** `namespace: {#NAMESPACE}`, `pvc: {#PVC}`

---

### ⚖️ LLD — HPA (Horizontal Pod Autoscaler)

| Prototype | Descrição |
|---|---|
| Current Replicas | Réplicas atuais |
| Desired Replicas | Réplicas desejadas pelo HPA |
| Max Replicas | Limite máximo configurado |

**Tags:** `namespace: {#NAMESPACE}`, `hpa: {#HPA}`

---

### 🔧 LLD — DaemonSets

| Prototype | Descrição |
|---|---|
| Desired | Pods desejados (1 por node) |
| Ready | Pods prontos |
| Unavailable | Pods indisponíveis |

**Tags:** `namespace: {#NAMESPACE}`, `daemonset: {#DAEMONSET}`

---

### 🗃️ LLD — StatefulSets

| Prototype | Descrição |
|---|---|
| Replicas Desired | Réplicas configuradas |
| Replicas Ready | Réplicas prontas |
| Replicas Current | Réplicas na versão atual |

**Tags:** `namespace: {#NAMESPACE}`, `statefulset: {#STATEFULSET}`

---

### ⚡ LLD — Jobs

| Prototype | Descrição |
|---|---|
| Failed | Jobs com falha |
| Active | Jobs em execução |
| Succeeded | Jobs concluídos com sucesso |

**Tags:** `namespace: {#NAMESPACE}`, `job: {#JOB}`

---

### ⏰ LLD — CronJobs

| Prototype | Descrição |
|---|---|
| Active Jobs | Jobs ativos gerados pelo CronJob |

**Tags:** `namespace: {#NAMESPACE}`, `cronjob: {#CRONJOB}`

---

## 🔔 Triggers

### Nodes
| Nome | Severidade | Condição |
|---|---|---|
| Node Not Ready | High | `ready = 0` |
| Disk Pressure | High | `diskpressure = 1` |
| Memory Pressure | High | `memorypressure = 1` |

### Pods
| Nome | Severidade | Condição |
|---|---|---|
| Not Running | Average | `running = 0` |
| Restarts HIGH | High | `restarts > {$KUBE.POD.RESTART.HIGH}` |
| Restarts WARN | Warning | `restarts > {$KUBE.POD.RESTART.WARN}` |
| OOMKilled detectado | High | `terminated_reason = OOMKilled` |

### Namespaces
| Nome | Severidade | Condição |
|---|---|---|
| Pod(s) em Failed | Average | `pods_failed > 0` |
| Muitos Pods Pending | Warning | `pods_pending > 5` |
| Deployments indisponíveis | Average | `deployments_unavailable > 0` |

### Deployments
| Nome | Severidade | Condição |
|---|---|---|
| Réplicas indisponíveis | Average | `unavailable > 0` |
| Zero réplicas disponíveis | High | `available = 0` |

### PVC
| Nome | Severidade | Condição |
|---|---|---|
| Uso acima do warning | Warning | `usage% > {$KUBE.PVC.USAGE.WARN}` |
| Uso crítico | High | `usage% > {$KUBE.PVC.USAGE.HIGH}` |

### HPA
| Nome | Severidade | Condição |
|---|---|---|
| Atingiu máximo de réplicas | Warning | `current >= max` |

### DaemonSets
| Nome | Severidade | Condição |
|---|---|---|
| Pods indisponíveis | Average | `unavailable > 0` |
| Ready < Desired | High | `ready < desired` |

### StatefulSets
| Nome | Severidade | Condição |
|---|---|---|
| Ready < Desired | High | `ready < desired` |

### Jobs
| Nome | Severidade | Condição |
|---|---|---|
| Job com falha | Average | `failed > 0` |

### CronJobs
| Nome | Severidade | Condição |
|---|---|---|
| Possível travamento | Warning | `active >= {$KUBE.CRONJOB.ACTIVE.MAX}` |

---

## 🔧 Macros

| Macro | Valor padrão | Descrição |
|---|---|---|
| `{$PROMETHEUS.URL}` | `http://prometheus-service...` | URL base do Prometheus |
| `{$PROMETHEUS.USERNAME}` | `user_prometheus` | Usuário Basic Auth |
| `{$PROMETHEUS.PASSWORD}` | *(secret)* | Senha Basic Auth |
| `{$KUBE.NAMESPACE.FILTER}` | `.*` | Regex para filtrar namespaces no LLD |
| `{$KUBE.POD.RESTART.WARN}` | `5` | Threshold de restarts para Warning |
| `{$KUBE.POD.RESTART.HIGH}` | `10` | Threshold de restarts para High |
| `{$KUBE.PVC.USAGE.WARN}` | `80` | % de uso do PVC para Warning |
| `{$KUBE.PVC.USAGE.HIGH}` | `90` | % de uso do PVC para High |
| `{$KUBE.CRONJOB.ACTIVE.MAX}` | `3` | Máximo de jobs ativos por CronJob |

---

## 📦 Instalação

### 1. Importar o template

```
Zabbix Frontend → Configuration → Templates → Import
```

Selecione o arquivo `zbx_k8s_prometheus_template.yaml` e marque todas as opções de import.

### 2. Criar o Host no Zabbix

```
Configuration → Hosts → Create Host
```

| Campo | Valor |
|---|---|
| Host name | `AKS-Cluster` (ou o nome do seu cluster) |
| Groups | `Kubernetes` (crie se não existir) |
| Interfaces | **Remova todas** — não precisa de agent |

### 3. Linkar o Template ao Host

Na aba **Templates** do host:
- Adicione `Kubernetes by Prometheus HTTP Douglas`

### 4. Configurar as Macros do Host

Na aba **Macros** do host, sobrescreva conforme seu ambiente:

| Macro | Valor |
|---|---|
| `{$PROMETHEUS.URL}` | URL do seu Prometheus |
| `{$PROMETHEUS.USERNAME}` | Seu usuário |
| `{$PROMETHEUS.PASSWORD}` | Sua senha |
| `{$KUBE.NAMESPACE.FILTER}` | `.*` para todos ou `^(prod\|staging)$` para filtrar |

### 5. Forçar a descoberta imediata

```
Configuration → Hosts → AKS-Cluster → Discovery Rules
```

Clique em **Check now** em cada regra para não aguardar o intervalo padrão.

### 6. Verificar coleta

```
Monitoring → Latest data → filtrar por Host: AKS-Cluster
```

---

## 🔌 Conectividade entre Namespaces

Caso o Zabbix Server esteja rodando dentro do mesmo cluster AKS em um namespace diferente do Prometheus, a comunicação é feita via DNS interno do Kubernetes:

```
http://{service-name}.{namespace}.svc.cluster.local:{port}/prometheus
```

Para validar a conectividade de dentro do pod do Zabbix:

```bash
# Entrar no pod do Zabbix Server
kubectl exec -it {zabbix-server-pod} -n {namespace} -- /bin/bash

# Testar resolução DNS
nslookup prometheus-service.monitor.svc.cluster.local

# Testar autenticação e conectividade
curl -s -u 'usuario:senha' \
  'http://prometheus-service.monitor.svc.cluster.local:9090/prometheus/-/healthy'
# Esperado: "Prometheus Server is Healthy."

# Testar uma query real
curl -s -u 'usuario:senha' \
  --get \
  --data-urlencode 'query=kube_node_info' \
  'http://prometheus-service.monitor.svc.cluster.local:9090/prometheus/api/v1/query'
```

> ⚠️ Se houver **NetworkPolicy** no cluster, é necessário liberar o tráfego entre os namespaces na porta 9090.

---

## ⚡ Otimização de Performance

### Por que usar Master + Dependent Items?

O Zabbix por padrão cria um item HTTP separado para cada métrica de cada recurso descoberto. Em um cluster real isso escala muito rápido:

```
86 pods × 12 métricas = 1.032 chamadas HTTP por ciclo
5 nodes  ×  6 métricas =    30 chamadas HTTP por ciclo
─────────────────────────────────────────────────────
Total sem otimização  = 1.062+ chamadas HTTP/minuto
Total COM otimização  =    34 chamadas HTTP/minuto  ✅
```

### Como o Zabbix processa os Dependent Items

```
Master Item executa a cada 60s
  └─► Retorna JSON (ex: status de todos os pods)
        └─► Dependent Items processam o JSON em memória
              └─► Sem chamada HTTP adicional
              └─► Preprocessing via JSONPath ou JavaScript
              └─► Resultado armazenado no banco
```

### Filtro de namespaces

Para clusters grandes, reduzir o escopo do LLD de pods é fundamental. Ajuste a macro `{$KUBE.NAMESPACE.FILTER}` no host:

```
# Apenas production e staging
^(production|staging)$

# Excluir namespaces de sistema
^(?!kube-system|kube-public|kube-node-lease).*$

# Todos os namespaces (padrão)
.*
```

---

## 🔍 Troubleshooting

### Item com erro "no data matches the specified path"

O JSONPath com filtro `[?(...)]` retorna um array. Certifique-se de que o preprocessing tem **dois steps**:
1. `JSONPath: $.data.result[?(@.metric.pod=="{#POD}"...)].value[1]`
2. `JSONPath: $[0]`

### Prometheus retorna `result: []`

A query não encontrou dados. Verifique se a métrica existe no seu Prometheus:

```bash
curl -s -u 'usuario:senha' \
  --get \
  --data-urlencode 'query=kube_node_info' \
  'http://SEU_PROMETHEUS/api/v1/query'
```

### Erro 401 Unauthorized

Verifique as macros `{$PROMETHEUS.USERNAME}` e `{$PROMETHEUS.PASSWORD}`. Senhas com caracteres especiais devem ser configuradas diretamente nas macros do host, nunca via linha de comando com aspas duplas (use aspas simples no curl para testar).

### LLD não descobre recursos

1. Verifique se o master item está coletando dados em **Monitoring → Latest data**
2. Force a execução em **Discovery Rules → Check now**
3. Verifique o filtro `{$KUBE.NAMESPACE.FILTER}` — pode estar excluindo namespaces

### Label `node` vs `instance` nas métricas

Métricas do **cAdvisor** (`container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`) usam o label `instance` para identificar o node, enquanto métricas do **kube-state-metrics** (`kube_node_status_condition`, `kube_pod_info`) usam o label `node`. O template já trata essa diferença corretamente.

---

## 🛠️ Fontes de dados utilizadas

| Componente | Métricas fornecidas |
|---|---|
| **kube-state-metrics** | `kube_node_*`, `kube_pod_*`, `kube_deployment_*`, `kube_daemonset_*`, `kube_statefulset_*`, `kube_job_*`, `kube_cronjob_*`, `kube_hpa_*`, `kube_pvc_*`, `kube_namespace_*` |
| **cAdvisor** | `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`, `container_network_*` |
| **kubelet** | `kubelet_volume_stats_*` |

---

## 📝 Notas de versão

| Versão | Data | Descrição |
|---|---|---|
| 1.0.0 | 2026-03-28 | Release inicial — 10 LLDs, 34 master items, 45 prototypes |

---

## 👤 Autor

**Douglas Vargas**  
Desenvolvido e validado em ambiente Home Lab K8S com Zabbix 7.0.8
