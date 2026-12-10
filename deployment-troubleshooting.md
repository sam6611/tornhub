
<table>
<tr>
<td width="50%" align="center">
<strong>Architecture</strong>
<br><br>
<img src="https://github.com/user-attachments/assets/bd4a7cda-a5de-4fd0-9622-75f94259adf3" width="100%" />
</td>
<td width="50%" align="center">
<strong>Practical Demonstration</strong>
<br><br>
<video src="https://github.com/user-attachments/assets/6fa12875-2d9b-433c-a3d0-e63611e8eee7" controls>
<a href="https://github.com/user-attachments/assets/71881868-c796-4088-8396-0d78c8791292">Watch the practical demonstration</a>
</video>
</td>
</tr>
</table>

# Deployment Successful ≠ Application Accessible

## Problem Statement

An application is deployed to **Amazon EKS** through a CI/CD pipeline. Jenkins reports a successful deployment, but end users cannot access the application through the browser.

A green pipeline confirms that the deployment stages completed. It does **not** prove that the application is healthy or that the complete network path from the user to the application is working.

The key is to troubleshoot the two flows shown in the architecture separately.

## 1. Understand the Architecture

### A. CI/CD deployment flow

This flow builds the application image and deploys it to Amazon EKS.

`Git Repository → Jenkins → Build & Push Docker Image → Amazon ECR → kubectl → Amazon EKS → Application Pods`

| Component | Responsibility |
|---|---|
| Git Repository | Stores application source code and pipeline configuration. |
| Jenkins | Runs the CI/CD pipeline. |
| Docker | Builds the application container image. |
| Amazon ECR | Stores the Docker image. |
| kubectl | Sends deployment instructions to the Kubernetes cluster. |
| Amazon EKS | Runs and manages the Kubernetes workloads. |
| Application Pods | Run the application containers. |

### B. User request flow

This flow carries an end user's request to the running application.

`End User → Route 53 (DNS) → Application Load Balancer (ALB) → Ingress → Service (ClusterIP) → Application Pods`

| Component | Responsibility |
|---|---|
| End User | Opens the application in a browser. |
| Route 53 | Resolves the application domain name. |
| Application Load Balancer | Receives external traffic and forwards it towards the application routing layer. |
| Ingress | Defines HTTP/HTTPS host and path routing rules to Kubernetes Services. |
| Service (ClusterIP) | Provides a stable internal endpoint and selects application Pods. |
| Application Pods | Process the application requests and return responses. |

**Important:** The deployment flow and user request flow are different. Jenkins can deploy successfully while the user request flow is broken.

---

## 2. Step-by-Step Troubleshooting Process

Follow the deployment flow first to confirm that the expected application version reached EKS. Then trace the user request flow towards the Pods.

### Step 1: Verify the Jenkins CI/CD pipeline

Start by checking the deployment process.

1. Open the Jenkins job and inspect the console output.
2. Confirm that the source code was checked out from the correct Git repository and branch.
3. Verify that the Docker image was built successfully.
4. Confirm that the image was pushed to the correct Amazon ECR repository.
5. Verify that the deployment stage used the expected image tag, EKS cluster and namespace.

**Commands:**

```bash
# Check the current Kubernetes context
kubectl config current-context

# Check deployments across namespaces
kubectl get deployments -A

# Check the Pods across namespaces
kubectl get pods -A
```

**What to verify:** Jenkins must deploy the intended image to the intended EKS cluster and namespace. A successful pipeline does not guarantee that the application itself is healthy.

### Step 2: Verify the Kubernetes Deployment

Check whether Kubernetes successfully updated the application Deployment.

```bash
# List deployments
kubectl get deployments -n <namespace>

# Check rollout status
kubectl rollout status deployment/<deployment-name> -n <namespace>

# Inspect deployment details and events
kubectl describe deployment <deployment-name> -n <namespace>

# View deployment YAML
kubectl get deployment <deployment-name> -n <namespace> -o yaml
```

Check:

1. Desired replicas versus available replicas.
2. Whether the expected image and tag are configured.
3. Whether the rollout completed successfully.
4. Whether Kubernetes reports any scheduling or image-pull errors.

**What to verify:** The Deployment should have the expected number of available replicas and should be running the intended application image.

### Step 3: Check Application Pods

Pods are where the application actually runs. Even if the Deployment is successful, the Pods may have application or configuration problems.

```bash
# List Pods
kubectl get pods -n <namespace> -o wide

# Inspect a Pod
kubectl describe pod <pod-name> -n <namespace>

# Check application logs
kubectl logs <pod-name> -n <namespace>

# Check logs from the previous container instance
kubectl logs <pod-name> -n <namespace> --previous
```

Check for:

- `Pending`: Pod cannot be scheduled.
- `CrashLoopBackOff`: Container repeatedly crashes.
- `ImagePullBackOff`: Kubernetes cannot pull the image.
- `Running` but not `Ready`: Container is running, but its readiness check has not passed.
- Restart count: Container may be repeatedly failing.

**What to verify:** Pods should be `Running` and `Ready`. Check application logs, events and readiness probes before moving to the networking layer.

### Step 4: Verify Pod Labels and Service Selectors

This is an important Kubernetes networking step.

A Service uses **selectors** to identify Pods through their **labels**. If the selector does not match the Pod labels, the Service will not discover those Pods as endpoints.

**Key concepts:**

- **Label:** A key-value pair attached to a Kubernetes object, such as `app: user-service`.
- **Selector:** A matching rule used by a Service or Deployment to identify Pods.
- **Service:** Uses its selector to discover matching Pods and route traffic to their endpoints.

#### 4.1 Check Pod labels

```bash
kubectl get pods -n <namespace> --show-labels
```

Example:

```text
NAME                          READY   STATUS    LABELS
user-service-7d8f9c6b-x2abc   1/1     Running   app=user-service
user-service-7d8f9c6b-y3def   1/1     Running   app=user-service
```

The Pods have this label:

```yaml
labels:
  app: user-service
```

#### 4.2 Check the Service selector

```bash
kubectl get service <service-name> -n <namespace> -o yaml
```

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
    - port: 80
      targetPort: 5000
```

The Service selector is:

```yaml
selector:
  app: user-service
```

It selects Pods carrying the matching label `app: user-service`.

#### 4.3 Understand how labels and selectors match

```text
                 Service
                    |
          selector: app=user-service
                    |
          +---------+---------+
          |         |         |
        Pod 1     Pod 2     Pod 3
          |         |         |
       app=user  app=user  app=payment
          |         |         |
         MATCH     MATCH    NO MATCH
```

Only matching, Ready Pods become usable Service endpoints.

#### 4.4 Understand Deployment labels and selectors

A Deployment also uses a selector to manage its Pods.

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

Understand the difference:

| Configuration | Purpose |
|---|---|
| `spec.selector.matchLabels` | Identifies the Pods managed by the Deployment. |
| `spec.template.metadata.labels` | Applies labels to the Pods created by the Deployment. |
| Service `spec.selector` | Identifies the Pods that should receive Service traffic. |

The Deployment's Pod template labels must satisfy its Deployment selector. The Service selector must match the intended Pod labels.

#### 4.5 Check Service endpoints

```bash
kubectl get endpoints <service-name> -n <namespace>
kubectl get endpointslices -n <namespace>
```

If no endpoints appear, check:

1. Does the Service selector match the Pod labels?
2. Are the Service and Pods in the same namespace?
3. Are the Pods Ready?
4. Does the Deployment create Pods with the expected labels?

**What to verify:** The Service should discover the intended Ready Pods. An empty endpoint list is a strong indication to investigate labels, selectors and Pod readiness.

### Step 5: Verify Kubernetes Service Networking

After confirming labels and selectors, verify that the Service forwards traffic to the correct application port.

```bash
# List Services
kubectl get svc -n <namespace>

# Inspect a particular Service
kubectl describe svc <service-name> -n <namespace>

# Inspect its endpoints
kubectl get endpoints <service-name> -n <namespace>
```

Understand these Service fields:

| Field | Meaning |
|---|---|
| `type: ClusterIP` | Exposes the Service internally within the cluster. |
| `port` | Port exposed by the Service. |
| `targetPort` | Port on which the application container receives traffic. |
| `selector` | Selects the Pods that receive traffic. |

Example:

```yaml
ports:
  - port: 80
    targetPort: 5000
```

Here, clients connect to Service port `80`, and the Service forwards traffic to container port `5000`.

**What to verify:** The Service must have endpoints, and its `targetPort` must match the port on which the application listens.

### Step 6: Check Ingress Configuration

Ingress defines how external HTTP/HTTPS requests are routed to Kubernetes Services.

```bash
# List Ingress resources
kubectl get ingress -A

# Inspect a specific Ingress
kubectl describe ingress <ingress-name> -n <namespace>

# Check Ingress-related Pods and Services
kubectl get pods -A | grep -i ingress
kubectl get svc -A | grep -i ingress
```

Check:

1. Does the Ingress resource exist in the correct namespace?
2. Is the hostname configured correctly?
3. Are the path rules correct?
4. Does the backend reference the correct Service name and Service port?
5. Is the required Ingress controller installed and running?
6. Are there any Ingress events or controller errors?

**What to verify:** The Ingress rules must route the requested hostname and path to the correct Kubernetes Service. An Ingress resource alone does not guarantee that a controller is processing it.

### Step 7: Verify the Application Load Balancer (ALB)

The ALB is the external load-balancing entry point in the architecture.

Check the AWS console:

1. Open **EC2 → Load Balancers**.
2. Confirm that the expected ALB exists and is active.
3. Check its DNS name.
4. Verify listeners, such as HTTP port `80` or HTTPS port `443`.
5. Inspect listener rules.
6. Open the associated Target Groups.
7. Check whether the registered targets are healthy.
8. Inspect health-check path, port, protocol and success codes.
9. Verify the relevant security-group rules.

**What to verify:** The ALB must be able to forward traffic to healthy targets. Unhealthy targets can cause gateway errors even when the application Pods are running.

### Step 8: Verify Route 53 DNS

Route 53 resolves the application's domain name to the load balancer.

Check the AWS console:

1. Open **Route 53 → Hosted Zones**.
2. Select the application's domain.
3. Inspect the relevant A/AAAA Alias or CNAME record.
4. Confirm that it points to the correct ALB DNS name.
5. Verify that the domain resolves correctly.

**Commands:**

```bash
nslookup <application-domain>
dig <application-domain>
```

**What to verify:** The domain should resolve to the intended load balancer. If the ALB DNS name works but the custom domain does not, investigate the Route 53 record and DNS configuration.

### Step 9: Test the Complete Application Request Path

Test the application from the inside out. This helps identify the layer where connectivity breaks.

#### 9.1 Test the application inside the cluster

```bash
# Start a temporary diagnostic Pod
kubectl run curl-test \
  -n <namespace> \
  --rm -it \
  --image=curlimages/curl \
  -- sh
```

From the diagnostic shell, test the Service:

```bash
curl -v http://<service-name>:<service-port>
```

#### 9.2 Test the external endpoints

```bash
# Test the ALB
curl -v http://<alb-dns-name>

# Test the application domain
curl -v https://<application-domain>
```

If the application uses a specific path or hostname, include those in the test request.

**How to interpret the results:**

| Test result | Where to investigate |
|---|---|
| Application does not respond inside the Pod | Application process, container port or application configuration. |
| Pod works, but Service does not | Pod labels, Service selector, endpoints or port mapping. |
| Service works, but Ingress does not | Ingress rules, backend Service or Ingress controller. |
| Ingress works internally, but ALB does not | ALB listeners, target health, security groups or controller integration. |
| ALB DNS works, but custom domain does not | Route 53 record or DNS resolution. |

---

## 3. Final Troubleshooting Checklist

| Layer | What to check | Common issue |
|---|---|---|
| Jenkins | Build, image push and deployment stages | Wrong image tag or deployment target |
| Amazon ECR | Expected image and tag | Image missing from repository |
| EKS Deployment | Rollout and available replicas | Deployment not progressing |
| Application Pods | Status, readiness, events and logs | Crash or failed readiness probe |
| Labels and Selectors | Pod labels versus Service selector | No matching Pods |
| Service | Endpoints, port and targetPort | Empty endpoints or incorrect port |
| Ingress | Host, path, backend and controller | Incorrect routing rules |
| ALB | Listeners, target health and security groups | Unhealthy targets or blocked traffic |
| Route 53 | Domain record and DNS resolution | Incorrect DNS destination |

## 4. Key Takeaway

A successful CI/CD pipeline does not guarantee application accessibility.

There are two flows to verify:

**Deployment flow:**

`Git → Jenkins → Docker → ECR → kubectl → EKS → Pods`

**User request flow:**

`End User → Route 53 → ALB → Ingress → Service → Pods`

The application Pods are the common destination of both flows. First confirm that the correct application version is deployed and that the Pods are healthy. Then trace the request path through the Service, Ingress, ALB and DNS to find where traffic stops.

> **Remember:** A successful deployment is not the same as a successful application request. Check the entire path, one component at a time.
