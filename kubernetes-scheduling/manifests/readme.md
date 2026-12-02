# Kubernetes Scheduling Lab

A practical Kubernetes project demonstrating **Node Affinity, Pod Anti-Affinity, Taints, and Tolerations** using an NGINX Deployment.

## Project Overview

This project demonstrates how Kubernetes controls Pod placement across worker nodes using scheduling rules.

The Deployment combines three scheduling mechanisms:

- **Node Affinity:** Restricts Pods to nodes with a specific label.
- **Pod Anti-Affinity:** Prefers distributing replicas across different nodes.
- **Taints and Tolerations:** Restricts access to dedicated nodes and allows selected Pods to tolerate those restrictions.

## Project Structure

```text
kubernetes-scheduling-lab/
├── manifests/
│   ├── 00-namespace.yaml
│   └── 01-nginx-deployment.yaml
└── README.md
```

## Architecture

The lab uses two dedicated worker nodes.

| Node | Label | Taint |
|---|---|---|
| server-dev1 | workload=apps | dedicated=apps:NoSchedule |
| server-dev2 | workload=apps | dedicated=apps:NoSchedule |

The NGINX Deployment runs three replicas.

### Scheduling Flow

1. The Scheduler identifies nodes labeled with `workload=apps`.
2. Tolerations allow the NGINX Pods to run on nodes with the `dedicated=apps:NoSchedule` taint.
3. Pod Anti-Affinity encourages the Scheduler to distribute replicas across different nodes.
4. The Scheduler selects an eligible node based on resource availability and scheduling constraints.

## 1. Node Affinity

Node Affinity controls Pod placement based on node labels.

This project uses:

```yaml
nodeAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    nodeSelectorTerms:
      - matchExpressions:
          - key: workload
            operator: In
            values:
              - apps
```

**Explanation:**

- `requiredDuringSchedulingIgnoredDuringExecution` defines a hard scheduling requirement.
- `matchExpressions` specifies the node label condition.
- `operator: In` requires the label value to match one of the specified values.
- Pods can only be scheduled on nodes labeled `workload=apps`.

If no eligible node exists, the Pods remain Pending.

## 2. Pod Anti-Affinity

Pod Anti-Affinity helps distribute application replicas across different nodes.

This project uses:

```yaml
podAntiAffinity:
  preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values:
                - nginx-scheduling-demo
        topologyKey: kubernetes.io/hostname
```

**Explanation:**

- `preferredDuringSchedulingIgnoredDuringExecution` defines a scheduling preference.
- `weight: 100` gives this preference the maximum weight.
- `labelSelector` identifies Pods belonging to this application.
- `topologyKey: kubernetes.io/hostname` uses the node hostname as the scheduling boundary.

The Scheduler tries to place replicas on different nodes, but this is not guaranteed.

## 3. Taints and Tolerations

Taints prevent Pods without matching tolerations from being scheduled on specific nodes.

This project applies the following taint:

```bash
kubectl taint nodes server-dev1 dedicated=apps:NoSchedule
kubectl taint nodes server-dev2 dedicated=apps:NoSchedule
```

The Deployment includes this toleration:

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "apps"
    effect: "NoSchedule"
```

**Explanation:**

- `key` identifies the taint key.
- `operator: Equal` requires an exact key and value match.
- `value` specifies the expected taint value.
- `effect: NoSchedule` matches the taint effect.

A toleration allows a Pod to be scheduled on a matching tainted node. It does not force the Pod to run there.

## 4. Deployment

The project deploys three NGINX replicas.

```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-nginx-deployment.yaml
```

Check the Deployment:

```bash
kubectl get deployments -n scheduling-lab
```

Check Pod placement:

```bash
kubectl get pods -n scheduling-lab -o wide
```

Inspect scheduling events:

```bash
kubectl describe pods -n scheduling-lab
```

Inspect node labels:

```bash
kubectl get nodes --show-labels
```

Inspect node taints:

```bash
kubectl describe node server-dev1
kubectl describe node server-dev2
```

## 5. Expected Behavior

- Pods are restricted to nodes labeled `workload=apps`.
- Pods tolerate the `dedicated=apps:NoSchedule` taint.
- The Scheduler prefers distributing replicas across different nodes.
- Nodes without the required label are not eligible.
- Nodes with the taint reject Pods that do not have a matching toleration.

**Note:** Pod Anti-Affinity is configured as a preference. Therefore, all three replicas may still run on fewer nodes if scheduling conditions require it.

## 6. Cleanup

Delete the Kubernetes resources:

```bash
kubectl delete -f manifests/01-nginx-deployment.yaml
kubectl delete -f manifests/00-namespace.yaml
```

Remove the node taints:

```bash
kubectl taint nodes server-dev1 dedicated=apps:NoSchedule-
kubectl taint nodes server-dev2 dedicated=apps:NoSchedule-
```

Remove the node labels:

```bash
kubectl label nodes server-dev1 workload-
kubectl label nodes server-dev2 workload-
```

## Key Takeaways

| Feature | Purpose |
|---|---|
| Node Affinity | Select nodes based on labels |
| Pod Affinity | Place related Pods together |
| Pod Anti-Affinity | Prefer separating Pods |
| Taint | Restrict Pod scheduling on nodes |
| Toleration | Allow Pods to tolerate matching taints |

## Technologies

- Kubernetes
- YAML
- NGINX
- kubectl

---

**Author:** Yashar Rezvani

**Repository:** kubernetes-scheduling-lab
