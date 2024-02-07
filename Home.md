Welcome to the kubernetes wiki!

Docker vs ContainerD
Docker is the very first CLI tool. And Kubernetes was developed to orchestrate Docker.
But as new CLI tools like Rocket were released, Kubernetes needs to support them. So Kubernetes released new Interface **Container Runtime Interface**. Any tool that follows OCI (Open Containter Initiative) standards would be supported by Kubernetes.
Docker was the first tool which was not supporting OCI standards so Kubernetes introduced **dockershim** to support these standards.
Docker consists of multiple tools. One of them is containerd which is CRI compatible.