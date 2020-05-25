Welcome to the k8s wiki!
One node ->  to host/run application we will run deploy command. deploy command will create pods. Pod is group of one or more application containers. Pod -> atomic unit in k8s and and it is logical host.
Incase of node failure, identical pods are scheduled in other nodes.
A Pod is a group of one or more application containers (such as Docker or rkt) and includes shared storage (volumes), IP address and information about how to run them.

Every Kubernetes Node runs at least:
Kubelet, a process responsible for communication between the Kubernetes Master and the Node; it manages the Pods and the containers running on a machine.
A container runtime (like Docker, rkt) responsible for pulling the container image from a registry, unpacking the container, and running the application.
Containers should only be scheduled together in a single Pod if they are tightly coupled and need to share resources such as disk.
