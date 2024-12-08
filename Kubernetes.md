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

### Using Health Checks in Go

To use health checks in a Go application, you can create HTTP handlers for the liveness and readiness endpoints. Here is an example:

```go
package main

import (
    "net/http"
    "log"
)

func main() {
    http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
        // Perform health check logic here
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("ok"))
    })

    http.HandleFunc("/ready", func(w http.ResponseWriter, r *http.Request) {
        // Perform readiness check logic here
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("ready"))
    })

    log.Println("Starting server on :8080")
    if err := http.ListenAndServe(":8080", nil); err != nil {
        log.Fatalf("Server failed to start: %v", err)
    }
}
```

In this example, the `/healthz` endpoint is used for the liveness probe, and the `/ready` endpoint is used for the readiness probe. The server listens on port 8080 and responds with "ok" and "ready" for the respective endpoints.

By implementing these endpoints in your Go application, you can integrate with Kubernetes health checks to ensure your application is running and ready to serve traffic.
