1. Kubernetes Taints and Tolerations
Purpose: Taints and tolerations control which Pods are allowed to schedule on specific Kubernetes worker nodes.

Applies a NoSchedule taint to the worker node, preventing Pod
```
kubectl taint nodes ip-192-168-0-45.ap-southeast-2.compute.internal hardware=gpu:NoSchedule
```
Displays Kubernetes worker nodes
```
kubectl get nodes -o wide
kubectl apply -f pod.yaml
kubectl get pods -o wide
```
Displays detailed node information, including taints, capacity, conditions, and allocated resources.
```
kubectl describe nodes ip-192-168-0-45.ap-southeast-2.compute.internal
kubectl delete -f pod.yaml
```
2. Kubernetes Node Affinity and Anti-Affinity
Purpose: Node affinity controls Pod placement based on node labels, while Pod affinity and anti-affinity control Pod placement relative to other Pods.
```
kubectl get nodes
```
Assigns the hardware=gpu label to the worker node for label-based Pod scheduling.
```
kubectl label nodes ip-192-168-40-123.ap-southeast-2.compute.internal hardware=gpu
kubectl apply -f 02-affinity.yaml
kubectl get pods -o wide
kubectl delete -f 02-affinity.yaml
kubectl apply -f 04-affinity.yaml
kubectl get pods -o wide
kubectl delete -f 04-affinity.yaml
```
3. Remove Taints (Untaint Nodes)
Purpose: Removes the specified taint from a worker node so that Pods without matching tolerations can also be scheduled on it.

Removes the hardware=gpu:NoSchedule taint from the worker node and allows regular Pods to be scheduled on it.
```
kubectl taint nodes ip-192-168-0-45.ap-southeast-2.compute.internal hardware=gpu:NoSchedule-
```
4. Kubernetes Scheduling Use Case

Deploys the application using the scheduling rules defined in the use-case YAML manifest.
```
kubectl apply -f 05-use-case.yaml
kubectl get pods -o wide
```
5. Important interview points.

Taint	Restricts which Pods can be scheduled on a node.
Toleration	------Allows a Pod to tolerate a matching node taint.
Node Affinity -------	Schedules Pods based on node labels.
Pod Affinity --------	Schedules Pods near other matching Pods.
Pod Anti-Affinity --------	Schedules Pods away from matching Pods.





Ref: https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes

