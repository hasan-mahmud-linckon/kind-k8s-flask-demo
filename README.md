# Kind Cluster Setup with Flask Application

This repository contains manifests and configuration for setting up a Kubernetes cluster using Kind (Kubernetes in Docker) and deploying a Flask application.

## Prerequisites

Before you begin, ensure you have the following tools installed:

- [Docker](https://docs.docker.com/get-docker/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Table of Contents

1. [Cluster Creation](#cluster-creation)
2. [Deploying the Application](#deploying-the-application)
3. [Accessing the Application](#accessing-the-application)
4. [Cluster Management](#cluster-management)
5. [Troubleshooting](#troubleshooting)
6. [Cleanup](#cleanup)

## Cluster Creation

### 1. Create the Kind Cluster

Use the provided configuration file to create a Kind cluster with a control plane and 2 worker nodes:

```bash
kind create cluster --config kind-cluster-config.yaml --name kind-cluster
```

The cluster configuration includes:
- 1 Control plane node
- 2 Worker nodes
- Port mapping: Host port 30080 mapped to container port 30080 for NodePort service access

### 2. Verify Cluster Creation

Check that the cluster is running and all nodes are ready:

```bash
kubectl cluster-info
kubectl get nodes
```

You should see 3 nodes (1 control-plane and 2 workers) with a status of `Ready`.

### 3. Configure kubectl Context

The Kind cluster automatically configures your kubectl context. Verify this with:

```bash
kubectl config current-context
```

## Deploying the Application

### 1. Create the Development Namespace

The application will be deployed in a dedicated `dev` namespace:

```bash
kubectl apply -f k8s-manifests/namespace.yaml
```

Alternatively, you can create the namespace directly:

```bash
kubectl create namespace dev
```

Verify the namespace was created:

```bash
kubectl get namespaces
```

### 2. Apply Resource Quota

To limit resources in the dev namespace:

```bash
kubectl apply -f k8s-manifests/resource-quota.yaml
```

This sets limits on:
- Maximum of 10 pods
- Requested CPU: 2 cores
- Requested memory: 1 GiB
- Limited CPU: 4 cores
- Limited memory: 2 GiB

### 3. Deploy the Application

You have multiple options for deploying the application:

#### Option A: Single Pod (for testing)

```bash
kubectl apply -f k8s-manifests/pod.yaml
```

Check the pod status:

```bash
kubectl get pods -n dev
```

#### Option B: ReplicaSet (maintains specific number of pods)

```bash
kubectl apply -f k8s-manifests/replicaset.yaml
```

Check the ReplicaSet:

```bash
kubectl get replicasets -n dev
kubectl get pods -n dev
```

#### Option C: Deployment (recommended for production-like setup)

```bash
kubectl apply -f k8s-manifests/deployment.yaml
```

Check the deployment:

```bash
kubectl get deployments -n dev
kubectl get pods -n dev
```

The deployment manifest includes resource requests and limits:
- CPU requests: 250m, limits: 500m
- Memory requests: 256Mi, limits: 512Mi

### 4. Expose the Application

Create a NodePort service to expose the application:

```bash
kubectl apply -f k8s-manifests/service.yaml
```

This service:
- Exposes the application on NodePort 30080
- Maps to port 80 internally
- Targets container port 5000
- Selects pods with the label `app: flask-todo`

Verify the service:

```bash
kubectl get services -n dev
```

You should see the `flask-todo-service` with a NodePort assigned.

## Accessing the Application

### 1. Get Cluster Information

To access the application, you need the Kind cluster's IP address:

```bash
# Get the Kind node IP
docker inspect kind-cluster-control-plane | grep IPAddress
```


### 2. Access the Application

Access the application using the node IP and NodePort:

```bash
http://<KIND_NODE_IP>:30080
```

For local access, you can also use:

```bash
http://localhost:30080
```

This works because the kind-cluster-config.yaml maps container port 30080 to host port 30080.


### 3. Port Forwarding Alternative (for debugging)

If you prefer to use port forwarding instead of NodePort:

```bash
kubectl port-forward -n dev service/flask-todo-service 8080:80
```

Then access the application at `http://localhost:8080`

## Cluster Management

### 1. Check Application Status

View all deployed resources:

```bash
# Check pods
kubectl get pods -n dev

# Check services
kubectl get services -n dev

# Check deployments
kubectl get deployments -n dev

# Check ReplicaSets
kubectl get replicasets -n dev

# Check resource quotas
kubectl get resourcequotas -n dev
```

### 2. Monitor Application Logs

View logs from the application pods:

```bash
# Get pod names
kubectl get pods -n dev

# View logs for a specific pod
kubectl logs -n dev <POD_NAME>

# Follow logs in real-time
kubectl logs -f -n dev <POD_NAME>
```

### 3. Scale the Application

If using the deployment, you can scale the application:

```bash
# Scale to 5 replicas
kubectl scale deployment flask-todo-deployment -n dev --replicas=5

# Check the current replica count
kubectl get deployment flask-todo-deployment -n dev
```

### 4. Update the Application

To update the application image:

```bash
# Set new image
kubectl set image deployment/flask-todo-deployment -n dev flask-todo-container=<NEW_IMAGE> --record

# Or edit the deployment directly
kubectl edit deployment flask-todo-deployment -n dev
```

## Troubleshooting

### 1. Common Issues

#### Pods in Pending Status
- Check resource quotas: `kubectl describe resourcequota dev-quota -n dev`
- Verify node resources are available

#### Service Not Accessible
- Verify the service is running: `kubectl get svc -n dev`
- Check that the NodePort is correctly exposed: `kubectl describe svc flask-todo-service -n dev`
- Ensure the pod labels match the service selector

#### Image Pull Issues
- Verify the image name and tag in the manifests
- Check if the image exists in the registry
- If using local images, load them into Kind: `kind load docker-image <IMAGE_NAME>[:TAG]`

### 2. Useful Commands for Debugging

```bash
# Describe a pod for detailed information
kubectl describe pod <POD_NAME> -n dev

# Describe a service
kubectl describe service flask-todo-service -n dev

# Check events for the namespace
kubectl get events -n dev --sort-by='.lastTimestamp'

# Check if pods can reach the service
kubectl exec -it -n dev <POD_NAME> -- nslookup flask-todo-service.dev.svc.cluster.local
or you can often verify DNS resolution without nslookup by using cat /etc/resolv.conf and trying to connect:
kubectl exec -it -n dev <POD_NAME> -- cat /etc/resolv.conf
```

### 3. Verify Port Mapping

Check that the port mapping is working:

```bash
# Check if port 30080 is accessible on the host
netstat -tuln | grep 30080

# Test the connection
curl http://localhost:30080
```

## Cleanup

### 1. Remove Application Resources

Remove all application resources in the correct order:

```bash
# Delete the service
kubectl delete -f k8s-manifests/service.yaml

# Delete the deployment
kubectl delete -f k8s-manifests/deployment.yaml

# Or if using ReplicaSet instead of deployment
kubectl delete -f k8s-manifests/replicaset.yaml

# Or if using single pod
kubectl delete -f k8s-manifests/pod.yaml

# Delete the resource quota
kubectl delete -f k8s-manifests/resource-quota.yaml

# Delete the namespace (this will delete all resources in the namespace)
kubectl delete -f k8s-manifests/namespace.yaml
```

### 2. Delete the Kind Cluster

Delete the entire Kind cluster:

```bash
kind delete cluster --name kind-cluster
```

### 3. Verify Cleanup

Verify that resources are removed:

```bash
kubectl get nodes  # Should show no nodes if cluster deleted
kubectl config get-contexts  # Should not show kind-cluster context
```

## Additional Information

### Kind Configuration Details

The provided `kind-cluster-config.yaml` sets up:
- 1 control plane node running Kubernetes v1.31.4
- 2 worker nodes running Kubernetes v1.31.4
- Port mapping for accessing NodePort services from the host
- Uses the kindest/node:v1.31.4 image

### Application Architecture

The Flask TODO application is deployed with:
- Deployment controlling replica management
- Service providing network access via NodePort
- Resource quotas limiting resource consumption
- Proper labeling for service discovery

### Security Considerations

- The application runs in a dedicated namespace
- Resource quotas prevent resource exhaustion
- Network access is controlled through the service
- Container resources are limited with requests and limits

---
