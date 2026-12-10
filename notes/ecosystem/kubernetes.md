## Docker

- **Docker** = Used to containerize applications.
- **Why containerize?** = To avoid breaking changes on device transfer.
- If WSL/Docker isn't working on Windows, go to BIOS and enable virtualization; if there's VT-x/AMD-V, enable that too.
- The `FROM` command sets the base image for your Docker build.
- It pulls the image from a registry (like Docker Hub) if not cached locally, acting similarly to `npm install` fetching a dependency.
- `RUN` is to run a command (like we use `!` in Colab and AI CLIs),
- But for running a project (e.g. `run dev`) we use `CMD` and turn the entire command into an array of strings—each space becomes a comma and each part becomes a string element of an array.


# Virtualization vs Containerization

## Virtualization (Virtual Machines)

**Analogy:** a separate fridge in every room, each stocked for a full event — most of it goes to waste.

- A **hypervisor** partitions physical hardware into multiple virtual machines.
- Every VM ships a **full guest OS** (kernel + userland) on top of virtualized hardware.
- **Heavyweight:** pre-allocated RAM/CPU, disk images in GBs, boot times in minutes.
- **Pros:** strong hardware-level isolation; heterogeneous guests (Linux VM on a Windows host).
- **Cons:** OS licensing costs; guest-OS overhead often exceeds the application it hosts.

## Containerization (Docker)

**Analogy:** one home kitchen — you take only what you actually consume.

- A **container engine** runs on the host OS; no hypervisor, no guest kernel.
- Containers **share the host kernel** but keep an isolated user space (libs, binaries), enforced by **namespaces** (visibility) and **cgroups** (resource limits).
- A **base image** is OS *userland without the kernel* (e.g. `ubuntu`, `alpine`) — a filesystem plus dependencies, not an operating system.
- **Lightweight:** images in MBs, startup in milliseconds to seconds.
- **Pros:** portable, high density, immutable artifacts, identical behavior across dev → CI → prod.
- **Cons:** shared kernel means weaker isolation; Linux containers still require a Linux kernel (Docker Desktop runs a hidden VM on Windows/macOS).
---

## Kubernetes & CNCF

- CNCF maintains and certifies cloud tools and provides certifications.
- CNCF is a part of the Linux Foundation.
- Kubernetes was initially by Google, but later they open-sourced it, and then it was managed by CNCF (Cloud Native Computing Foundation).
- The Certified **Kubernetes** Application Developer (**CKAD**) exam certifies that candidates can design, build, and deploy cloud-native applications for **Kubernetes**.
- Microsoft introduced Dapr in 2019, and CNCF graduated it in 2024; now it's a standard.
- We aren't managing clusters here; we are deploying them.
- **Kubernetes (k8s)** = To automate management of multiple servers 🛳; it is used to manage clusters.
- **Cluster** = a group of multiple nodes (multiple devices/machines/servers connected together).
- Agent is deployed on any cloud -> on cloud inside a container -> container is a Linux kernel/shell$$ -> install deps in that -> create container via Dockerfile -> deploy container in a serverless environment; for scalability (autoscale up and down, etc.) we need someone to manage containers someone who can control the steering on its own ⎈, that manager is Kubernetes. Now Kubernetes says: "I don't work this way, I don't manage containers directly. I need pods, I'll manage pods—you will add your containers in those pods and let me handle the rest."
- Now we got a picture like:

```text
+-------------------------------------------------------------------+
| Cloud                                                             |
|  +-------------------------------------------------------------+  |
|  | Pod                                                         |  |
|  |  +---------------------------+   +-----------------------+  |  |
|  |  | Container                 |   | Dapr Sidecar          |  |  |
|  |  | AI without network access |<->| for network and       |  |  |
|  |  |                           |   | other stuffs.         |  |  |
|  |  +---------------------------+   +-----------------------+  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

> Kubernetes has been recorded to handle up to 5,000 nodes (150,000 pods / 300,000 containers).

- `kubectl` = called kubecontrol = command-line tool provided by Kubernetes to control Kubernetes.
- Kubernetes manages the pod via its master node (control plane); it reads node info (e.g. RAM, CPU, SSD) from kubelet and cluster state from etcd (organized in namespaces).

### 2 Important Terms

1. Control Plane
2. Worker Nodes

#### Control Plane

It has 4 components:

1. API Server
2. `etcd` — distributed key-value store for cluster state, configuration, and metadata
3. Scheduler
4. Controller Manager

#### Worker Nodes

- **Worker Node** = Machine

---

<!-- ## Draft / Unsorted

- It connects every incoming request into a pod. *(Service / Ingress)*
- Here we create a config file which tells k8s how to create a pod, like we did in Docker, which tells Docker how to create an image. *(YAML manifest)*

- you don't need to manually `npm install -g pnpm`. By using **Corepack**, you use the package manager built into Node.js, making your Docker images smaller and builds faster.

**Docker Lifecycle Management**
*   **`up --build`**: to force Docker to re-read your changes and rebuild images.
*   **`down`**: to cleanly stop services and remove internal networks.
*   **`image prune -a`**: to recover GBs of disk space by deleting "dangling" and old images.

**Reverse Proxying (Nginx)**
use Nginx as a **Receptionist**. It solves the **CORS** problem by making the Frontend and Backend appear to be on the same "site" (`localhost:8080`), even though they are separate containers.

**Docker Networking & Service Discovery**
inside a Docker network, containers don't use IP addresses. They talk to each other using their **Service Names** (e.g., `http://backend:7000`).

**Volume Shadowing (The Conflict Fix)**
Ycritical lesson: **Mounting a local folder over a container folder hides the files inside the image.** We fixed the `ERR_EMPTY_RESPONSE` by removing the volume that was accidentally deleting your Nginx config. -->
