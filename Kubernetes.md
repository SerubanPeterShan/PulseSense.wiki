# Kubernetes

This document is currently under development as I am still learning Kubernetes. That is why only the health check sense is made.

## Health Check Sense

Health Check Sense is a mechanism used to determine the health and readiness of pods and nodes in a Kubernetes cluster. It involves configuring liveness and readiness probes that Kubernetes uses to monitor the state of the application.

### Pod Health Checks

Pod health checks are used to ensure that the containers within a pod are running and ready to serve traffic. There are two types of probes used for this purpose:

- **Liveness Probe**: This probe checks if the application inside the container is running. If the liveness probe fails, Kubernetes will restart the container.
- **Readiness Probe**: This probe checks if the application inside the container is ready to serve traffic. If the readiness probe fails, Kubernetes will temporarily remove the pod from the service endpoints.

### Node Health Checks

Node health checks are used to ensure that the nodes in the Kubernetes cluster are healthy and ready to run pods. Similar to pod health checks, node health checks also use liveness and readiness probes:

- **Liveness Probe**: This probe checks if the node is healthy. If the liveness probe fails, Kubernetes may take actions such as cordoning the node or evicting the pods running on it.
- **Readiness Probe**: This probe checks if the node is ready to accept new pods. If the readiness probe fails, Kubernetes will not schedule new pods on the node.

### Example

Here is an example of how to configure health checks for a pod in Kubernetes:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: example-pod
spec:
    containers:
    - name: example-container
        image: example-image
        livenessProbe:
            httpGet:
                path: /healthz
                port: 8080
            initialDelaySeconds: 3
            periodSeconds: 3
        readinessProbe:
            httpGet:
                path: /ready
                port: 8080
            initialDelaySeconds: 3
            periodSeconds: 3
```

In this example, the liveness and readiness probes are configured to check the `/healthz` and `/ready` endpoints of the application running on port 8080.

By using health checks, you can ensure that your applications are running smoothly and are ready to serve traffic, improving the reliability and availability of your services in the Kubernetes cluster.