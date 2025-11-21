
## Questions and Answers

### Question 1: How would you rollback to a previous version of the deployment?

To rollback a deployment to its previous version, you can use the `kubectl rollout undo` command. 
This command will revert the deployment to the last known stable configuration automatically. 
Kubernetes maintains a revision history of deployments, allowing you to rollback to any previous version. 
You can also specify a particular revision number if you need to rollback to a specific version.

**Command:**
```bash
kubectl rollout undo deployment/notes-deployment -n notes-app
```

**To rollback to a specific revision:**
```bash
# View revision history
kubectl rollout history deployment/notes-deployment -n notes-app

# Rollback to specific revision (example: revision 2)
kubectl rollout undo deployment/notes-deployment -n notes-app --to-revision=2
```

---

### Question 2: How would you scale the deployment to 3 replicas?

Scaling a deployment allows you to increase or decrease the number of pod replicas running your application.
The `kubectl scale` command provides a simple way to adjust the number of replicas dynamically.
This is useful for handling increased traffic or reducing resources during low-demand periods.
Kubernetes will automatically create or terminate pods to match the desired replica count you specify.

**Command:**
```bash
kubectl scale deployment/notes-deployment -n notes-app --replicas=3
```

**Verify the scaling:**
```bash
kubectl get pods -n notes-app
kubectl get deployment notes-deployment -n notes-app
```

---

### Question 3: How would you apply a Resource Quota to the namespace?

A Resource Quota is a Kubernetes object that limits the aggregate resource consumption in a namespace.
It helps prevent a single namespace from consuming all available cluster resources and ensures fair distribution.
Resource Quotas can limit compute resources like CPU and memory, as well as object counts like pods and services.
Once applied, any new resources created in the namespace must comply with the defined quota limits.

**YAML file (7-resource-quota.yaml):**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: notes-quota
  namespace: notes-app
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    limits.cpu: "4"
    requests.memory: 2Gi
    limits.memory: 4Gi
    services: "5"
    configmaps: "5"
    secrets: "5"
```

**Command to apply:**
```bash
kubectl apply -f 7-resource-quota.yaml
```

**Verify the Resource Quota:**
```bash
kubectl get resourcequota -n notes-app
kubectl describe resourcequota notes-quota -n notes-app
```

