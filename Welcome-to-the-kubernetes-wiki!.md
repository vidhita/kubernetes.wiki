Kubernetes documentation - https://kubernetes.io/docs/concepts/
Kubernetes is a portable, extensible, open source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation.

Kubernetes Components -
 1. When you deploy Kubernetes, you get a <u>cluster</u>.
 2. A Kubernetes cluster consists of a set of worker machines, called [nodes](https://kubernetes.io/docs/concepts/architecture/nodes/), that run <u>containerized applications</u>.
 3. The worker node(s) host the [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) that are the components of the application workload
 4. The [control plane](https://kubernetes.io/docs/reference/glossary/?all=true#term-control-plane) manages the worker nodes and the Pods in the cluster.
![image](https://github.com/vidhita/kubernetes/assets/11271089/44fbc01c-b392-41a2-9a25-8126db761cbf)

> 4.1 The core of Kubernetes' [control plane](https://kubernetes.io/docs/reference/glossary/?all=true#term-control-plane) is the [API server](https://kubernetes.io/docs/concepts/overview/components/#kube-apiserver).
> The Kubernetes API lets you query and manipulate the state of API objects in Kubernetes (for example: Pods, Namespaces, ConfigMaps, and Events).

<b>Why Kubernetes?</b> - Containers are a good way to bundle and run your applications.  In a production environment, you need to manage the containers that run the applications and ensure that there is no downtime. For example, if a container goes down, another container needs to start. Wouldn't it be easier if this behavior was handled by a system?

That's how Kubernetes comes to the rescue! Kubernetes provides you with a framework to run distributed systems resiliently. It takes care of scaling and failover for your application, provides deployment patterns, and more. 

Create Objects in Kubernetes -

Deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
   name: myapp
   labels:
     type: dev
spec:
   replicas: 3
   selectors:
     matchLabels:
         type: dev
   template:
     metadata:
         containers:
             - name: myapp-pod
               image: nginx
      
Create Service -
1. NodePort - to connect to Pod from external machine.
Template to create NodePort (Port is linked to pod via selector

Client ->nodeport (in the range of 30000 to 32767) -> Service Port -> Pod TargetPort
Selector section is taken from Pod to which this service connects to.

apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  Ports:
  - nodePort: 30009
    port: 80
    targetPort: 80
  Selector: 
    app: myapp-pod
    type: front-end

2.ClusterIP - This service is used by pods to connect with each other
front-end Pod -> ClusterIP Service (Port) -> back-end Pod (TargetPort)
Selector section is taken from the TargetPort Pod to which front-end pod connects to.

apiVersion: v1
kind: Service
metadata:
   name: front-end
spec:
   type: ClusterIP
   ports:
     - targetPort:80
       port: 80
   selector:
       type: back-end

3. LoadBalancer - This service is used to connect to pods in different clusters from client machine
As NodPort will expose the IP but to manage multiple pods on multiple clusters, native Loadbalancer can be used as a service instead of NodePort
All cloud platforms such as GCP, Azure, Amazon supports local LoadBalancer. But if this service is defined for local VM, it will behave like NodePort

Client Machine -> url -> Native Load Balance -> Pod on cluster

apiVersion: v1
kind: Service
metadata:
   name: myapp-service
spec:
   type: LoadBalancer
   ports:
     - port: 80
       targetPort: 80
       nodePort: 30004
   