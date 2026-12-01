
# Kubernetes Architecture

## Introduction

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

It helps manage applications across multiple machines by providing features such as self-healing, load balancing, scalability, and high availability.

A Kubernetes environment consists of a group of machines called a **Cluster**. A cluster is mainly divided into two major components:

1. **Control Plane**
2. **Worker Nodes**

## Table of Contents

- [Kubernetes Architecture](#kubernetes-architecture)
- [1. Control Plane](#1-control-plane)
- [2. Worker Nodes](#2-worker-nodes)
- [3. How Kubernetes Works](#3-how-kubernetes-works)
- [4. Key Features of Kubernetes](#4-key-features-of-kubernetes)
- [5. Key Takeaways](#5-key-takeaways)
- [Conclusion](#conclusion)
- [Learning References](#learning-references)

## Kubernetes Architecture

The following diagram illustrates the overall architecture of a Kubernetes cluster and the relationship between its major components.

![Kubernetes_Architecture](images/Kubernetes%20Cluster%20Architecture.png)


## 1. Control Plane

The Control Plane is responsible for managing the Kubernetes cluster. It makes decisions, monitors the cluster, and ensures that applications run according to the desired state.

### Components of the Control Plane

#### 1. API Server

- Acts as the entry point for communication with the Kubernetes cluster.
- Receives and processes API requests.
- Validates requests and communicates with other components.

#### 2. Scheduler

- Assigns newly created Pods to suitable Worker Nodes.
- Considers available CPU, memory, and other scheduling requirements.
- Decides where Pods should run.

#### 3. etcd

- A distributed key-value store.
- Stores Kubernetes cluster data and configuration.
- Maintains the state of the cluster.

#### 4. Controller Manager

- Runs different controllers that monitor the cluster.
- Ensures that the actual state matches the desired state.
- Helps maintain the required number of Pods.

#### 5. Cloud Controller Manager

- Integrates Kubernetes with cloud platforms.
- Helps manage cloud-specific resources such as load balancers and storage.
- Supports cloud environments such as AWS, Azure, and Google Cloud.

## 2. Worker Nodes

Worker Nodes are the machines where containerized applications actually run.

Each Worker Node contains the following components:

#### 1. Kubelet

- An agent that runs on every Worker Node.
- Communicates with the API Server.
- Ensures that the Pods assigned to the node are running correctly.

#### 2. Kube Proxy

- Handles networking rules for Kubernetes Services.
- Helps forward network traffic to the appropriate Pods.
- Supports communication between applications.

#### 3. Container Runtime

- Responsible for running containers inside Pods.
- Provides the environment required to execute containers.
- Examples include containerd and CRI-O.

#### 4. Pods

- Pods are the smallest deployable units in Kubernetes.
- A Pod contains one or more containers.
- Each Pod receives its own IP address.

## 3. How Kubernetes Works

Consider a scenario where a user wants to deploy an application in a Kubernetes cluster.

The following steps explain the basic workflow:

1. The user submits a deployment request using `kubectl`.
2. The API Server receives and validates the request.
3. The desired cluster state is stored in etcd.
4. The Scheduler selects a suitable Worker Node for the Pod.
5. The Kubelet on the selected Worker Node receives the instructions.
6. The Container Runtime starts the required containers.
7. The Pod starts running on the Worker Node.
8. The Controllers continuously monitor the cluster and help maintain the desired state.

Kubernetes continuously works to ensure that the actual state of the cluster matches the desired state.

## 4. Key Features of Kubernetes

- **Container Orchestration:** Manages containers across multiple machines.
- **Self-Healing:** Recreates or replaces failed Pods when required.
- **Auto Scaling:** Adjusts application capacity based on defined scaling policies.
- **Load Balancing:** Distributes network traffic across application instances.
- **High Availability:** Helps maintain application availability.
- **Rolling Updates:** Supports updating applications with minimal disruption.

## 5. Key Takeaways

- The Control Plane manages and controls the Kubernetes cluster.
- Worker Nodes execute containerized applications.
- The API Server acts as the communication interface.
- The Scheduler decides where Pods should run.
- etcd stores cluster data.
- Kubelet manages Pods on Worker Nodes.
- Container Runtime executes containers.

## Conclusion

Understanding Kubernetes architecture is an important step towards learning container orchestration and cloud-native technologies.

The Control Plane and Worker Nodes work together to manage applications efficiently. Understanding the responsibilities of each component helps build a strong foundation for working with Kubernetes in real-world DevOps environments.

## Learning References

- [Kubernetes Official Documentation](https://kubernetes.io/docs/concepts/architecture/)
- [Video Tutorial – Kubernetes Architecture](https://youtu.be/gywke3XiNC0)

---

**Note:** This repository is part of my continuous learning journey in Kubernetes and DevOps. The objective is to understand the architecture, components, and working principles of Kubernetes.
