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

## Working Explanation

In this experiment, an Apache web server was deployed using Kubernetes. 
A Deployment was created using the httpd:2.4 image, which ensures that the desired number of pods are always running. 
This provides reliability and automatic recovery in case of failures.

The application was exposed using a NodePort Service, which allows external access to the web server through a 
specific port. Using Minikube, the service was accessed in the browser, confirming that the Apache server was 
running successfully.

To customize the web page, a ConfigMap was created containing a custom index.html file. This ConfigMap was mounted 
inside the container using a volume. The subPath feature was used to mount only the specific file instead of replacing 
the entire directory, ensuring that the Apache server continues to function correctly.

After applying the configuration, the deployment was restarted so that the changes could take effect. The browser then 
displayed the updated custom webpage, confirming successful integration of the ConfigMap.

Finally, the deployment was scaled to multiple replicas using the kubectl scale command. This demonstrated 
Kubernetes' ability to handle load balancing and ensure high availability of the application.

Thus, the Apache web server was successfully deployed, customized, exposed, and scaled using Kubernetes.
