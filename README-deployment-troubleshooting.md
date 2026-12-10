# Deployment Successful ≠ Application Accessible

## Problem Statement

An application is deployed to **Amazon EKS** through a CI/CD pipeline. The Jenkins pipeline is green and the deployment completes successfully, but end users cannot access the application through the browser.

A successful deployment confirms that the deployment process ran. It does **not** automatically confirm that the complete application traffic path is working.

This guide follows the architecture in the video and explains the troubleshooting process step by step.

## Architecture Flow

### CI/CD flow

`Git Repository → Jenkins → Build & Push Docker Image → Amazon ECR → kubectl → Amazon EKS`

### User request flow

`End User → Route 53 (DNS) → Application Load Balancer (ALB) → Ingress → Kubernetes Service (ClusterIP) → Application Pods`

The CI/CD flow deploys the application. The user request flow carries traffic to the running application. Troubleshoot both flows separately.

---

## Step-by-Step Troubleshooting Process

### Step 1: Confirm what the successful pipeline actually completed

Start with Jenkins rather than assuming that a green pipeline means the application is reachable.

1. Open the Jenkins build and inspect the console output.
2. Confirm that the Docker image was built successfully.
3. Confirm that the image was pushed to the expected Amazon ECR repository.
4. Confirm that the deployment command targeted the correct EKS cluster and namespace.
5. Check that the Kubernetes Deployment was updated with the intended image tag.

Useful commands:

```bash
kubectl get deployments -A
kubectl get pods -A
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
```

**What to verify:** The deployment is updated and Kubernetes is creating or running the expected application version. A successful `kubectl apply` alone does not prove that the application is healthy.

### Step 2: Check the application Pods

Pods run the actual application. If the Pods are not healthy, traffic cannot be served correctly.

1. Check whether the Pods are `Running` and `Ready`.
2. Look for states such as `Pending`, `CrashLoopBackOff`, `ImagePullBackOff` or repeated restarts.
3. Inspect Pod events and application logs.
4. Verify that the application process is listening on the expected container port.

Commands:

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

**What to verify:** Pods should be Ready, not merely Running. If a readiness probe fails, Kubernetes will not treat that Pod as ready to receive Service traffic.

### Step 3: Verify Kubernetes Pod Labels and Service Selectors

This is a critical step because a Kubernetes Service uses **labels and selectors** to identify the Pods that should receive traffic.

- **Label:** A key-value pair attached to a Kubernetes object. For example, `app: user-service`.
- **Selector:** A matching rule in the Service that identifies Pods by their labels.
- **Service:** Uses the selector to find matching Pods and forwards traffic to their Pod IPs and target ports.

#### 3.1 Check the labels on the Pods

```bash
kubectl get pods -n <namespace> --show-labels
```

Example output:

```text
NAME                          READY   STATUS    LABELS
user-service-7d8f9c6b-x2abc   1/1     Running   app=user-service
user-service-7d8f9c6b-y3def   1/1     Running   app=user-service
```

The Pods have the label:

```yaml
app: user-service
```

#### 3.2 Check the Service selector

```bash
kubectl get service <service-name> -n <namespace> -o yaml
```

Example Service configuration:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
    - port: 80
      targetPort: 5000
  type: ClusterIP
```

The Service selector is:

```yaml
selector:
  app: user-service
```

#### 3.3 Understand how labels and selectors match

The Service selector `app: user-service` matches Pods carrying the same label `app: user-service`.

```text
Service
  |
  | selector: app=user-service
  |
  +---- Pod 1: app=user-service  ✓ MATCH
  |
  +---- Pod 2: app=user-service  ✓ MATCH
  |
  +---- Pod 3: app=payment       ✗ NO MATCH
```

Only matching, Ready Pods become usable Service endpoints.

#### 3.4 Verify the Service endpoints

```bash
kubectl get endpoints <service-name> -n <namespace>
kubectl get endpointslices -n <namespace>
```

If the Service has no endpoints, investigate:

1. Does the Service selector exactly match the Pod labels?
2. Are the Pods in the same namespace as the Service?
3. Are the Pods Ready?
4. Is the Deployment creating Pods with the expected labels?

#### 3.5 Check the Deployment's Pod template

The Deployment defines the labels that will be applied to the Pods it creates.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: user-service:latest
          ports:
            - containerPort: 5000
```

Important distinction:

- `spec.selector.matchLabels` in a Deployment identifies the Pods managed by that Deployment.
- `spec.template.metadata.labels` defines the labels applied to the Pods it creates.
- `spec.selector` in a Service identifies the Pods that receive traffic from that Service.

**What to verify:** The Deployment's Pod template labels must satisfy its Deployment selector, and the Service selector must match the intended Pod labels. A mismatch between the Service selector and Pod labels can result in an empty endpoint list and failed application access.

### Step 4: Verify the Kubernetes Service

After confirming labels and selectors, verify the Service networking configuration.

1. Inspect the Service type, port and targetPort.
2. Confirm that the Service selector points to the intended Pods.
3. Confirm that the Service has endpoints.
4. Ensure that `targetPort` matches the port on which the application listens inside the container.

Commands:

```bash
kubectl get svc -n <namespace>
kubectl describe svc <service-name> -n <namespace>
kubectl get endpoints <service-name> -n <namespace>
kubectl get endpointslices -n <namespace>
```

**What to verify:** The Service must have endpoints for the intended Ready Pods. Also verify that the Service port and targetPort are configured correctly.

### Step 5: Check the Ingress configuration

Ingress defines how external HTTP/HTTPS requests are routed to Kubernetes Services.

1. Confirm that the Ingress resource exists in the correct namespace.
2. Verify the hostname and path rules.
3. Confirm that the backend Service name and Service port are correct.
4. Check that the required Ingress controller is installed and running.
5. Inspect Ingress events and controller logs for configuration or routing errors.

Commands:

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
kubectl get pods -A | grep -i ingress
kubectl get svc -A | grep -i ingress
```

**What to verify:** The Ingress rule must route the requested host/path to the correct Service. Creating an Ingress resource does not, by itself, guarantee that an Ingress controller is present and processing it.

### Step 6: Verify the Application Load Balancer (ALB)

The ALB is the external entry point in this architecture. It receives requests and forwards them towards the EKS Ingress routing layer.

1. Check that the ALB was provisioned and is active.
2. Verify that its DNS name is the one referenced by the DNS record.
3. Inspect its listeners and listener rules.
4. Check the target group health status.
5. Review health-check path, port, protocol and success-code settings.
6. Check security-group rules so that the intended traffic is allowed between the ALB and its targets.

**What to verify:** The ALB must be able to reach healthy targets. Unhealthy targets can cause gateway errors even when the Pods themselves are running.

### Step 7: Verify Route 53 DNS

Route 53 maps the application's domain name to the load balancer.

1. Find the hosted zone for the application domain.
2. Check the relevant A/AAAA Alias or CNAME record.
3. Confirm that the record points to the correct ALB DNS name.
4. Check that the domain resolves as expected.

Commands:

```bash
nslookup <application-domain>
dig <application-domain>
```

**What to verify:** DNS should resolve to the intended load balancer. If the ALB works through its DNS name but the custom domain does not, investigate the Route 53 record and DNS configuration.

### Step 8: Test the complete request path

Test from the inside out first, then move towards the public entry point. This helps identify the exact layer where connectivity breaks.

1. Test the application from inside its Pod or a temporary diagnostic Pod.
2. Test the Kubernetes Service from inside the cluster.
3. Test the Ingress endpoint and its host/path routing.
4. Test the ALB DNS name.
5. Test the public application domain.

Example commands (adapt the ports, paths and hostnames to the application):

```bash
# Test the application from inside a Pod
kubectl exec -it <pod-name> -n <namespace> -- sh

# Test the Service from a diagnostic Pod
kubectl run curl-test -n <namespace> --rm -it \
  --image=curlimages/curl -- sh

# From the diagnostic shell
curl -v http://<service-name>:<service-port>
```

Then test the external endpoints:

```bash
curl -v http://<alb-dns-name>
curl -v https://<application-domain>
```

If the application uses a specific route, include that path in the request. If it relies on host-based routing, test with the expected Host header.

---

## Troubleshooting Checklist

| Layer | What to check | Typical issue |
|---|---|---|
| Jenkins / CI/CD | Build, image push and deployment output | Wrong image tag or wrong cluster/namespace |
| ECR | Expected image and tag exist | Image not pushed or incorrect repository |
| EKS Deployment | Rollout status and desired/available replicas | Deployment not progressing |
| Pods | Ready status, events and logs | Crash, image pull failure or failed readiness probe |
| Pod labels / Service selector | Pod labels, Service selector and endpoints | Selector mismatch or Pods not Ready |\n| Service networking | Service type, port and targetPort | Incorrect port mapping |
| Ingress | Host/path rules and controller | Incorrect backend or controller issue |
| ALB | Listeners, target health and security groups | Unhealthy targets or blocked traffic |
| Route 53 | DNS record and resolution | Domain points to the wrong destination |

## Key Takeaway

A green CI/CD pipeline tells us that the automation and deployment stages completed. Application accessibility depends on the entire runtime traffic path:

**Route 53 → ALB → Ingress → Service → Ready Pods**

Troubleshoot one layer at a time, starting with the application Pods and Kubernetes Service, then moving outward through Ingress, ALB and DNS. This narrows the failure to the component that is actually preventing users from reaching the application.

> **Remember:** `Running` is not the same as `Ready`, and a successful deployment is not the same as a successful end-to-end request.
