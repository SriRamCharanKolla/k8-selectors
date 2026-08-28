# Kubernetes Advanced Scheduling & Node Selectors (`k8-selectors`)

This repository contains practical Kubernetes manifests, architecture diagrams, and commands demonstrating **Node Selectors**, **Taints & Tolerations**, **Node Affinity/Anti-Affinity**, **Pod Affinity/Anti-Affinity**, and **Production Workload Co-Location & Spreading**.

---

## 🏗️ Scheduling Concepts Architecture Overview

```mermaid
graph TD
    subgraph "1. Node Assignment"
        NS["nodeSelector<br/>(Exact Key=Value)"]
        NA["nodeAffinity<br/>(Set-based: In, NotIn, Gt, Lt)"]
    end

    subgraph "2. Node Repulsion & Pass"
        TNT["Node Taint<br/>(key=val:NoSchedule / NoExecute)"]
        TOL["Pod Toleration<br/>(Pass permitting execution)"]
    end

    subgraph "3. Inter-Pod Placement"
        PA["podAffinity<br/>(Co-locate related pods in same zone/node)"]
        PAA["podAntiAffinity<br/>(Spread identical pods across different nodes for HA)"]
    end

    NS -->|Directs to| Node["EC2 Worker Node"]
    NA -->|Directs to| Node
    TNT -.->|Repels Pods without| TOL
    TOL -->|Allows Pod on| Node
    PA -->|Pulls Pod near| TargetPod["Target Pod (e.g. Redis Cache)"]
    PAA -->|Pushes Pod away from| TargetPod
```

---

## 📁 Repository Structure & Manifest Matrix

| File | Technique | Scope | Scheduling Behavior / Purpose |
| :--- | :--- | :--- | :--- |
| [`01-pod.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/01-pod.yaml) | `nodeSelector` | Node Level | Hard requirement: Pod only runs on nodes labeled `project=roboshop` |
| [`02-toleration.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/02-toleration.yaml) | `nodeSelector` + `tolerations` | Node Level | Overcomes `NoExecute` taints to run on dedicated project nodes |
| [`03-node-affinity.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/03-node-affinity.yaml) | `nodeAffinity` (Hard & Soft) | Zone / Node | Hard AZ placement (`us-east-1d`/`us-east-1c`) with weighted soft preference (`project=roboshop` weight 100) |
| [`04-anti-affinity.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/04-anti-affinity.yaml) | `nodeAffinity` (`NotIn`) | Zone / Node | Rejects nodes in `us-east-1c` and `project=amazon`, tolerates GPU nodes |
| [`05-pod-affinity.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/05-pod-affinity.yaml) | `podAffinity` | Pod Level | Co-locates Backend API pod into the same Availability Zone as Database pod |
| [`06-pod-anti-affinit.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/06-pod-anti-affinit.yaml) | `podAntiAffinity` | Pod Level | Spreads backend pods across different nodes from database pods (`hostname` topology) |
| [`07-use-case.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-selectors/07-use-case.yaml) | `podAffinity` + `podAntiAffinity` | Pod & Node | Production Pattern: 3 Redis caches spread on 3 nodes, each paired with 1 Web Server |

---

## 🔑 Core Concepts & Deep-Dive

### 1. `nodeSelector` vs `nodeAffinity`
* **`nodeSelector`**: Simple, exact string matching (`key: value`). Only supports logical AND.
* **`nodeAffinity`**: Advanced set-based matching. Supports:
  - `In` / `NotIn` (list matching).
  - `Exists` / `DoesNotExist` (presence of label key).
  - `Gt` / `Lt` (numerical comparison).
  - **Hard Rules (`requiredDuringSchedulingIgnoredDuringExecution`)**: Pod stays in `Pending` if condition is not satisfied.
  - **Soft Rules (`preferredDuringSchedulingIgnoredDuringExecution`)**: Best-effort with weights (1–100).

### 2. Taints & Tolerations (The VIP Room Analogy)
* **Taint (on Node):** Repels all pods unless they have a matching toleration.
  - `NoSchedule`: New pods without toleration cannot be scheduled.
  - `PreferNoSchedule`: Scheduler avoids placing pods without toleration if possible.
  - `NoExecute`: Evicts existing running pods without toleration and rejects new ones.
* **Toleration (on Pod):** A "pass" allowing the pod to run on the tainted node.

### 3. Inter-Pod Affinity vs Anti-Affinity
* **`podAffinity`:** Places dependent pods (e.g. Web App + Redis) on the same host or AZ (`topologyKey`) to minimize latency.
* **`podAntiAffinity`:** Spreads identical replicas across different nodes (`topologyKey: kubernetes.io/hostname`) to ensure high availability during node failure.

---

## 🚀 Practical Step-by-Step Execution Guide

### 1. Node Labeling & `nodeSelector` (`01-pod.yaml`)
```bash
# 1. Inspect existing node labels
kubectl get nodes --show-labels

# 2. Apply Pod (Will stay in Pending if no node is labeled)
kubectl apply -f 01-pod.yaml
kubectl get pod nginx -o wide

# 3. Label a worker node
kubectl label nodes <node-name> project=roboshop

# 4. Check pod again (Now scheduled and Running on that node!)
kubectl get pod nginx -o wide

# 5. Remove label from node
kubectl label nodes <node-name> project-
```

---

### 2. Taints & Tolerations (`02-toleration.yaml`)
```bash
# 1. Taint a worker node with NoExecute
kubectl taint nodes <node-name> project=roboshop:NoExecute

# 2. Apply pod with matching toleration and nodeSelector
kubectl apply -f 02-toleration.yaml
kubectl get pod nginx-tolerated -o wide

# 3. Remove taint from the worker node (Note the '-' at the end)
kubectl taint nodes <node-name> project=roboshop:NoExecute-
```

---

### 3. Node Affinity & Anti-Affinity (`03-node-affinity.yaml`, `04-anti-affinity.yaml`)
```bash
# Apply Node Affinity (Hard AZ + Soft Weighted Label)
kubectl apply -f 03-node-affinity.yaml
kubectl get pod nginx-affinity -o wide

# Apply Node Anti-Affinity (Avoids us-east-1c and amazon nodes)
kubectl apply -f 04-anti-affinity.yaml
kubectl get pod nginx-anti-affinity -o wide
```

---

### 4. Inter-Pod Affinity & Anti-Affinity (`05-pod-affinity.yaml`, `06-pod-anti-affinit.yaml`)
```bash
# Apply Pod Affinity (pod-2 follows pod-1's zone)
kubectl apply -f 05-pod-affinity.yaml
kubectl get pods -o wide

# Apply Pod Anti-Affinity (pod-2 avoids pod-1's hostname)
kubectl apply -f 06-pod-anti-affinit.yaml
kubectl get pods -o wide
```

---

### 5. Production Co-location & Spreading (`07-use-case.yaml`)
```bash
# Deploy Redis cache and Web Server deployments
kubectl apply -f 07-use-case.yaml

# Verify that exactly 1 Redis + 1 Web Server are running on each node:
kubectl get pods -o wide -l app=store
kubectl get pods -o wide -l app=web-store
```

---

## 🛠️ Troubleshooting & Debugging Guide

### 1. Pod Stuck in `Pending` State
* **Symptom:** `kubectl get pods` shows `Pending`.
* **Investigation:**
  ```bash
  kubectl describe pod <pod-name>
  ```
* **Common Root Causes & Fixes:**
  - `0/X nodes are available: X node(s) didn't match Pod's node selector.`
    $\rightarrow$ **Fix:** Label a worker node with `kubectl label nodes <node> <key>=<value>`.
  - `0/X nodes are available: X node(s) had untolerated taint.`
    $\rightarrow$ **Fix:** Add matching tolerations to the Pod or remove the taint from the node.
  - `0/X nodes are available: X node(s) didn't match pod anti-affinity rules.`
    $\rightarrow$ **Fix:** Scale down replicas or add more worker nodes so pods can spread across unique hostnames.

### 2. Accidental Pod Eviction
* **Cause:** Applying a taint with `effect: NoExecute` immediately terminates and evicts all pods on that node that lack a matching toleration.
* **Fix:** Ensure critical pods have tolerations defined before applying `NoExecute` taints.

---

## 🧹 Safe Teardown & Resource Cleanup

> [!IMPORTANT]
> Always clean up node labels, taints, and workloads after testing to prevent unexpected scheduling issues for future pods.

```bash
# Step 1: Delete all test workloads created in this repository:
kubectl delete -f 07-use-case.yaml
kubectl delete -f 06-pod-anti-affinit.yaml
kubectl delete -f 05-pod-affinity.yaml
kubectl delete -f 04-anti-affinity.yaml
kubectl delete -f 03-node-affinity.yaml
kubectl delete -f 02-toleration.yaml
kubectl delete -f 01-pod.yaml

# Step 2: Remove any custom labels added to worker nodes:
kubectl label nodes <node-name> project-

# Step 3: Remove any custom taints added to worker nodes:
kubectl taint nodes <node-name> project=roboshop:NoExecute-
kubectl taint nodes <node-name> hardware=gpu:NoExecute-

# Step 4: Verify cluster is clean
kubectl get pods
```
