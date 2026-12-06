Banking Application – Helm, Prometheus & Grafana
Deployment Guide
Simple end-to-end guide for the Flask banking application deployed on AWS EKS. This document covers Helm
deployment, Prometheus + Grafana monitoring, and Jenkins metrics integration.
1. Project Architecture
GitHub
   |
Jenkins CI/CD
   |
Docker image -> Docker Hub
   |
Terraform -> AWS VPC + EKS
   |
aws eks update-kubeconfig
   |
kubectl
   |
Helm
   |
Kubernetes Deployment + LoadBalancer Service
   |
Flask Banking App
Monitoring:
EKS/Kubernetes -> Prometheus -> Grafana
Jenkins --------> Prometheus -> Grafana
2. Prerequisites
The deployment/monitor EC2 should have AWS CLI, kubectl and Helm installed. The EC2 also needs AWS
permissions that allow it to access the EKS cluster.
aws --version
kubectl version --client
helm version
3. Connect kubectl to the EKS Cluster
After Terraform creates the cluster, update kubeconfig so kubectl knows which EKS cluster to use.
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name banking-eks
kubectl get nodes
kubectl get pods -A
Expected result: the EKS worker node should be Ready. If the node is NotReady, fix the EKS networking/add-ons before
deploying the application.
4. Helm Chart for the Banking Application
Create the chart directory:
mkdir -p ~/HELM/templates
cd ~/HELM
Chart structure:
HELM/
nnn Chart.yaml
nnn values.yaml
nnn templates/
nnn deployment.yaml
nnn service.yaml
5. Chart.yaml
apiVersion: v2
name: banking-app
description: Banking application Helm chart
type: application
version: 0.1.0
appVersion: "1.0" 
6. values.yaml
image:
  repository: majithas/banking-app
  tag: "latest"
replicaCount: 2
service:
  type: LoadBalancer
  port: 80
  targetPort: 5000
7. templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: banking-app
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: banking-app
  template:
    metadata:
      labels:
        app: banking-app
    spec:
      containers:
        - name: banking-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 5000
8. templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: banking-service
spec:
  type: {{ .Values.service.type }}
  selector:
    app: banking-app
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
9. Validate the Helm Chart
cd ~/HELM
helm lint .
helm template banking-app .
A successful helm lint means the chart syntax is valid. The icon warning from Chart.yaml is optional and can be ignored for
this trial project.
10. Deploy the Banking Application
cd ~/HELM
helm upgrade --install banking-app . \
  --set image.repository=majithas/banking-app \
  --set image.tag=latest
Check the deployment:
helm list
kubectl get deployment
kubectl get pods
kubectl get svc
The LoadBalancer service gets an AWS load balancer hostname. Open that hostname in a browser. The root page should
return: Banking Account Service is running
11. Test the Banking Application
# Replace <LOAD-BALANCER> with the AWS Load Balancer hostname
curl http://<LOAD-BALANCER>/
curl http://<LOAD-BALANCER>/health
curl http://<LOAD-BALANCER>/accounts
curl http://<LOAD-BALANCER>/accounts/101
For the current trial setup, the service uses HTTP. The browser may display 'Not secure'. HTTPS requires a certificate and
HTTPS listener configuration.
12. Install Prometheus + Grafana
The simplest approach for this EKS project is the Prometheus Community kube-prometheus-stack Helm chart. It
installs Prometheus, Grafana, kube-state-metrics, node exporter, dashboards and monitoring rules.
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.service.type=LoadBalancer \
  --set prometheus.service.type=LoadBalancer
The kube-prometheus-stack chart officially supports Helm 3+ and installs Grafana and Prometheus-related components. The
chart also provides Kubernetes dashboards and monitoring rules. ncitenturn0search0n
13. Check Monitoring Pods
kubectl get pods -n monitoring
kubectl get svc -n monitoring
Wait until the Prometheus, Grafana and supporting pods show Running/Ready.
14. Get the Grafana Password
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
echo
The default Grafana username is normally:
admin
15. Get the Grafana LoadBalancer URL
kubectl get svc -n monitoring
Find the service named monitoring-grafana and copy its EXTERNAL-IP/hostname. Open it in a browser using HTTP.
16. Get the Prometheus URL
kubectl get svc -n monitoring
Find the Prometheus service, commonly named something similar to monitoring-kube-prometheus-prometheus. Its external
hostname can be used to open the Prometheus web interface.
17. Check Prometheus Targets
In Prometheus open Status fi Targets. Kubernetes monitoring targets should appear and report UP when they
are healthy.
You can also check from kubectl:
kubectl get servicemonitors -n monitoring
kubectl get podmonitors -n monitoring
18. Open Grafana and Verify Prometheus Data Source
Login to Grafana with admin and the password obtained above. Go to Connections/Data Sources and verify that
the Prometheus data source is present. The kube-prometheus-stack chart provisions the monitoring stack and
dashboards through Helm. ncitenturn0search0n
19. Kubernetes Dashboards in Grafana
The installed stack includes curated Kubernetes dashboards. These can show node CPU, node memory, pod
CPU, pod memory, workload status, network information and other Kubernetes metrics.
Grafana
  -> Dashboards
  -> Kubernetes / Compute Resources / Nodes
  -> Kubernetes / Compute Resources / Pods
20. Jenkins Monitoring with Prometheus
To show Jenkins build/pipeline information in Grafana, Jenkins must expose Prometheus-format metrics. The
Jenkins Prometheus Metrics Plugin exposes a default /prometheus/ endpoint that a Prometheus server can
scrape. The endpoint should include the trailing slash when configured for scraping. ncitenturn0search1n
21. Install the Jenkins Prometheus Plugin
Jenkins UI
  -> Manage Jenkins
  -> Plugins
  -> Available plugins
  -> Search: Prometheus metrics
  -> Install
  -> Restart Jenkins if requested
22. Test the Jenkins Metrics Endpoint
From the monitoring/EC2 machine, test the Jenkins endpoint. Replace the host with your Jenkins private IP or
DNS name.
curl http://<JENKINS-PRIVATE-IP>:8080/prometheus/
If metrics are returned as text such as metric names and numeric values, Jenkins is exposing metrics correctly.
23. Configure Prometheus to Scrape Jenkins
Because Jenkins is running on an EC2 instance rather than as a Kubernetes Service, Prometheus needs an
additional scrape configuration. Use the Jenkins EC2 private IP/DNS name so the EKS monitoring components
can reach Jenkins through the VPC.
Create a values file:
cd ~/HELM
nano monitoring-values.yaml
prometheus:
  prometheusSpec:
    additionalScrapeConfigs:
      - job_name: jenkins
        metrics_path: /prometheus/
        static_configs:
          - targets:
              - "<JENKINS-PRIVATE-IP>:8080"
grafana:
  service:
    type: LoadBalancer
prometheus:
  service:
    type: LoadBalancer
Important: if the installed chart version expects additional scrape configurations through a Secret/reference instead of an
inline list, use the chart's current values documentation for that version. Do not expose Jenkins unnecessarily to the public
internet; a private VPC route and security-group rule are preferable.
24. Apply the Prometheus Configuration
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f monitoring-values.yaml
Then check Prometheus Targets. The Jenkins target should show UP.
25. Jenkins + Grafana Dashboard
After Jenkins metrics are visible in Prometheus, Grafana can use the Prometheus data source to display Jenkins
build and infrastructure metrics. A Jenkins dashboard can be imported from the Grafana dashboard catalog, then
configured to use the Prometheus data source.
Useful dashboard examples:
Jenkins Overview
Grafana dashboard ID: 21628
Jenkins Monitoring
Grafana dashboard ID: 14550
Use Grafana's dashboard Import function and enter the dashboard ID. Verify the dashboard's Prometheus data source after
import.
26. What You Can Monitor
Area
Examples
Jenkins
EKS nodes
Kubernetes pods
Banking deployment
Prometheus
Builds, build status, queue, executors, Jenkins/JVM metrics
CPU, memory, node health
CPU, memory, restarts, workload status
Replica count, pod availability, restarts
Scrape targets and monitoring health
Grafana
Dashboards, panels and alerts
27. Optional: Flask Application Metrics
The current Flask application has /health but does not automatically expose application-level Prometheus metrics.
If you later want request count, request latency and HTTP error metrics, add the prometheus-client library and
expose a /metrics endpoint, then configure Prometheus to scrape the application.
28. Useful Daily Commands
# EKS
kubectl get nodes
kubectl get pods -A
# Banking application
kubectl get pods
kubectl get svc
helm list
# Helm
helm lint ~/HELM
helm upgrade --install banking-app ~/HELM
# Monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get servicemonitors -n monitoring
# Jenkins metrics
curl http://<JENKINS-PRIVATE-IP>:8080/prometheus/
29. Troubleshooting
Problem
Check
Pods Pending
LoadBalancer has no hostname
Application CrashLoopBackOff
Prometheus target DOWN
kubectl describe pod <pod> and kubectl get nodes
kubectl get svc; check AWS load balancer provisioning and subnet/network configuration
kubectl logs <pod>
Check target address, port, path and network/security-group access
Jenkins target DOWN
Grafana has no data
Helm upgrade error
curl Jenkins /prometheus/ from a reachable machine; verify private-IP routing and port 8080 access
Check Grafana Prometheus data source and Prometheus targets
helm lint . and helm template banking-app .
30. Final Deployment Checklist
[ ] Terraform EKS cluster created
[ ] kubectl connected with aws eks update-kubeconfig
[ ] EKS node is Ready
[ ] Helm chart created
[ ] helm lint passes
[ ] Banking Helm release deployed
[ ] Banking LoadBalancer works
[ ] /health endpoint works
[ ] Prometheus + Grafana installed
[ ] Monitoring pods are Ready
[ ] Grafana login works
[ ] Kubernetes dashboards show data
[ ] Jenkins Prometheus plugin installed
[ ] Jenkins /prometheus/ endpoint works
[ ] Prometheus scrapes Jenkins
[ ] Jenkins dashboard imported into Grafana
[ ] Jenkins + EKS monitoring visible in Grafana
Reference: Prometheus Community kube-prometheus-stack documentation and Jenkins Prometheus Metrics Plugin
documentation. The Helm chart includes Prometheus/Grafana monitoring components and Kubernetes dashboards; the
Jenkins plugin exposes /prometheus/ for scraping. ncitenturn0search0n ncitenturn0search1n
