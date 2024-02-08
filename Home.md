Welcome to the kubernetes wiki!

Docker vs ContainerD
Docker is the very first CLI tool. And Kubernetes was developed to orchestrate Docker.
But as new CLI tools like Rocket were released, Kubernetes needs to support them. So Kubernetes released new Interface **Container Runtime Interface**. Any tool that follows OCI (Open Containter Initiative) standards would be supported by Kubernetes.
Docker was the first tool which was not supporting OCI standards so Kubernetes introduced **dockershim** to support these standards. From kubernetes version 1.24, dockershim support was removed. Still Docker images were following Imagespec standard so images were supported and containerd was used as runtime. Other CLIs used in place of docker are ctr, nerdctl, crictl
Docker consists of multiple tools. One of them is containerd which is CRI compatible.

![image](https://github.com/vidhita/kubernetes/assets/11271089/64a091b5-ddc2-475a-8a60-1ff395e5567f)
