# Apache Web Server Deployment using Kubernetes

## Objective
Deploy Apache web server using Kubernetes and expose it using a NodePort service.

## Steps Performed
1. Created Kubernetes deployment using httpd:2.4 image
2. Exposed deployment using NodePort service
3. Modified default Apache webpage using ConfigMap
4. Mounted ConfigMap using volume and subPath
5. Scaled deployment to multiple replicas

## Output
Custom webpage successfully displayed using Kubernetes.

## Commands Used
- kubectl apply -f deployment.yaml
- kubectl expose deployment hello-web --type=NodePort --port=80
- kubectl scale deployment hello-web --replicas=3

## Result
Apache web server deployed and running successfully on Kubernetes cluster.

