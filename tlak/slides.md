---
transition: none
hideInToc: true

---

# Thinking like a Kubernetes

<div class="abs-br m-6 text-xl">
  <a href="https://github.com/ndrpnt/slides" target="_blank" class="slidev-icon-btn">
    <carbon-logo-github />
  </a>
  <a href="https://www.linkedin.com/in/ndrpnt" target="_blank" class="slidev-icon-btn">
    <carbon-logo-linkedin />
  </a>
</div>

---
hideInToc: true

---

# Goals

* Demystify Kubernetes and containers
* Build foundational mental models

<svg width="500" viewBox="0 0 640 360" v-click class="absolute right-100px bottom-35px">
  <rect height="300" width="100" x="60" y="0" fill="LightCoral" opacity="0.5"/>
  <path d="M 60 300 Q 200 300, 350 150, 500 2, 640 2"
        stroke="currentColor" stroke-width="4" fill="none"/>
  <text x="350" y="350" text-anchor="middle" font-size="12" fill="currentColor">Time</text>
  <text x="-150" y="40" text-anchor="middle" transform="rotate(-90)" font-size="12" fill="currentColor">Grasp</text>
</svg>

<!--
* Expect to tackle Kubernetes "from underneath",
  with a lower-level approach than usual
* Effort vs. grasp when learning a new subject
  * First, we struggle to grasp new information we encounter
    because we lack the vocabulary and mental models
    to connect the dots
  * Once we overcome this initial phase,
    we still encounter a lot of new information,
    but we now have the capacity to deeply understand it.
    This is when the real joy of learning kicks in,
    it’s the most rewarding period
  * Towards the end, there’s little left for us to learn,
    except the more technical/specialized/esoteric subfields
-->

---
hideInToc: true

---

# Non-Goals

* Actionable insights
* Passive learning
* A laid-back introduction

<!--
* We talk concepts, not CLI flags nor YAML schema
* Meant for those planning to work with Kubernetes soon, to adopt the right mindset for deeply understanding it
  * There's no magic, if you don’t apply it, you’ll forget it
* It’s okay if not everything clicks immediately
  * The concepts are mostly orthogonal, you can keep going even if some parts are unclear
  * As long as you understand the boundaries, you’ll be able to dig deeper a specific part as needed
-->

---
hideInToc: true

---

# Agenda

<Toc maxDepth="1" />

---
layout: section

---

# Introduction

---
level: 2

---

# Introduction – What’s Kubernetes?

<v-click>

* > Production-Grade Container Scheduling and Management
  > — [github](https://github.com/kubernetes/kubernetes)
* > Kubernetes,
  > also known as K8s,
  > is an open source system for automating deployment,
  > scaling,
  > and management
  > of containerized applications
  > — [docs](https://kubernetes.io/)
</v-click>

---
level: 2

---

# Introduction – What’s really Kubernetes?

* > Kubernetes is a declarative API for building declarative APIs
* > Kubernetes is a platform for building platforms
* > Kubernetes is a datacenter OS
* > Kubernetes is the standardized, low level, Cloud API
* [kcp](https://www.kcp.io/):
  Kubernetes-like control planes for form-factors and use-cases
  beyond Kubernetes and container workloads.
  That is, Kubernetes without the container management part

---
title: Introduction – Covered Topics
level: 2
hide: true

---

```mermaid {scale: 0.68}
block-beta
  columns 6

  applications["<b>Applications</b></br><em>Backends, IDPs,</br>infrastructure automation</em>"]:6

  space
  kind["<b>Kinds</b></br><em>Pod, Service, CRD</em>"]:2
  kubectl["<b>kubectl</b></br><em>get, apply, logs</em>"]:2
  space

  docker["<b>Docker</b></br><em>pull, build, run, exec</em>"]:2
  resources["<b>API Resources</b></br><em>/pods, /services</em>"]:2
  components["<b>Components</b></br><em>controller-manager,</br>scheduler, api-server</em>"]:2

  oci["<b>OCI Containers</b></br><em>& images</em>"]:2
  concepts["<b>Concepts</b></br><em>controllers, API,</br>key-value store</em>"]:2
  architecture["<b>Architecture principles</b></br><em>loose coupling, control</br>loop, level-driven, APIs</em>"]:2

  space
  linux["<b>Linux Features</b></br><em>cgroup, namespace</em>"]:2
  network["<b>Networking</b></br><em>VXLAN, VPN, TCP/IP, eBPF</br>encapsulation, routing</em>"]:2
  space

  void["…"]:6

  isa["<b>ISA</b></br><em>mov, add, jmp, xor</em>"]:6

  hardware["<b>Hardware & Virtualization</b></br><em>Servers, Data Centers,</br>Routers, Switches</em>"]:6

  classDef void fill:none,stroke-width:0,font-size:40px
  class void void
  classDef base
  class applications,docker,kind,kubectl,oci,concepts,components,resources,linux,network,architecture,isa,hardware base
  classDef covered stroke:#f00,stroke-width:4px
  class oci,concepts,components covered
  classDef mentioned stroke:#f00,stroke-width:2px,stroke-dasharray: 5
  class kind,kubectl,resources,linux,architecture mentioned
```

<!--
* Concepts are built upon each other
* We'll only cover/mention highlighed topics
-->

---
layout: section

---

# OCI Containers

<!--
* You can't talk about Kubernetes
  without first talking about containers
-->

---
level: 2

---

# OCI Containers – What’s Docker?

* Docker Inc., a company (split up, sold, in trouble?)
* Many open source projects
  * Engine, Compose, Moby (containerd, runc, BuildKit, SwarmKit)
* Some proprietary products
  * Desktop, Hub, multiple cloud offerings
* > Some kind of lightweight VM
* A catch-all term to mean OCI

<!--
* And you can't talk about containers
  without first demystifying Docker
* The _lightweight VM_ analogy helped with adoption by developers,
  but it quickly shows its limits
  when we need to precisely understand what's going on,
  e.g. to debug a distroless container
-->

---
level: 2

---

# OCI Containers – What is it, then?

* An OCI image is an artifact that packages an application
  together with all its dependencies.
  It defined by the [OCI image spec](https://github.com/opencontainers/image-spec)
* An OCI container is an environment for executing processes
  in an isolated, restricted, and consistent maner.
  It defined by the [OCI runtime spec](https://github.com/opencontainers/runtime-spec)
* The OCI specification defines containers for the following platforms:
  Linux, Solaris, Windows, Virtual-Machines, and z/OS.

Practically,

* An image is a filesystem archive
  plus some JSON metadata.
* A (Linux) container is a regular Linux process
  with some Linux features sprinkled on top:
  `chroot`, namespaces, and cgroups

<!--
* These are simplified definitions,
  with some shortcuts and little nuance
-->

---
layout: two-cols-header
layoutClass: OkyjSYcr
level: 2
hide: true

---

<style scoped>
.OkyjSYcr {
  grid-template-columns: 1fr max-content;
}
</style>

# OCI Containers – Daemon and Runtime and Manager, oh my!

::left::

* High-level runtimes, aka container managers:
  [containerd](https://containerd.io/),
  [CRI-O](https://cri-o.io/),
  dockerd,
  [Podman](https://podman.io/)
* (Low-level) runtimes:
  [runc](https://github.com/opencontainers/runc),
  [crun](https://github.com/containers/crun),
  [youki](https://youki-dev.github.io/youki/),
  [runsc (gVisor)](https://gvisor.dev/),
  [Kata Containers](https://katacontainers.io/)
* For each daemon, a client: `docker`, `ctr`, `nerdctl`, `crictl`
* Most managers have abstracted away their relationship with runtimes
* _Spoiler: Kubernetes also abstracted away its relationship with runtimes/managers,
  with the [Container Runtime Interface (CRI)](https://kubernetes.io/docs/concepts/architecture/cri/)_

::right::

```mermaid {scale: 0.65}
flowchart LR
    desktop(Docker Desktop)
    subgraph engine[Docker Engine]
      direction TB
      client("docker (Client)")
      daemon("dockerd (Daemon)")
      containerd(containerd)
      runc(runc)
    end

    desktop --Launches--> engine
    client --Communicates with--> daemon
    daemon --Manages--> containerd
    containerd --Executes--> runc
```

<!--
* **This slide is slightly off-topic,
  feel free to skip it**
* Docker "layers"
  * runc:
    manage container lifecycle (create, start, exec, kill, delete),
    CLI (not a daemon)
  * containerd:
    pull, push, and store images,
    supervise containers,
    low-level network and volume management,
    integration points (high-level APIs and plugins)
  * Docker:
    build images,
    provide orchestration features (Compose and Swarm),
    high-level network and volume management,
    higher-level CLI and API
  * Desktop:
    better packaging,
    lightweight VM to run Linux containers on Windows/macOS,
    one-click Kubernetes cluster,
    GUI
-->

---
level: 2
hide: true

---

# OCI containers – Resources

* [Build containers the hard way](https://containers.gitbook.io/build-containers-the-hard-way/),
  like Kubernetes the Hard Way but for containers
* [Gocker](https://github.com/shuveb/containers-the-hard-way) (Go)
* [Bocker](https://github.com/p8952/bocker) (Bash)
* [Jérôme Petazzoni](https://www.youtube.com/watch?v=sK5i-N34im8) (Bash)
* Liz Rice ([1](https://www.youtube.com/watch?v=8fi7uSYlOdc) and [2](https://www.youtube.com/watch?v=_TsSmSu57Zo)) (Go)
* [Kévin Sztern's](https://octo.ubicast.tv/videos/sous-le-capot-dun-conteneur-implementons-notre-propre-docker-run/),
  and Thomas Pepiot’s ([1](https://octo.ubicast.tv/videos/under-the-hood-of-docker-containers-16-03-2017-152440-partie-1_73877/) and [2](https://octo.ubicast.tv/videos/under-the-hood-of-docker-containers-16-03-2017-152440-partie-2_73250/)) BoFs (private)
* [Dockerless](https://www.youtube.com/watch?v=Li3iWRRHgX8&list=PLozcbFx8FoPH30kYPbPuPsvxASWoLo9XB) playlist
* [Debunking Container Myths](https://iximiuz.com/en/series/debunking-container-myths/), and Ivan Velichko’s blog in general

---
layout: section

---

# Kubernetes

---
level: 2

---

# Kubernetes – History

* Born at Google in 2014
* Built at the crossroads of
  * A decade of experience running containers at scale (Borg, Omega, cgroups, lmctfy)
  * Docker gaining traction, popularizing container usage
  * A strategic oportunity to catch up in the cloud race by leveraging OSS

<!--
* Reasonning at the application granularity,
  instead of the individual servers
  is self-evident for Googlers
-->

---
layout: two-cols-header
level: 2

---

# Kubernetes – Purpose

::left::

* Abstracts away the infrastructure
* Enable _properly_ managing many containerized workloads

::right::

<div v-click class="overflow-y-auto max-h-47/100">

* Workload variety
  (stateful, Windows, ML, batches, sidecars)
* Configuration management
  (environment variables, configuration files, flags, secrets)
* Service discovery
* Network communication and isolation
* Public exposition
  (routing, load balancing, rate limiting, TLS termination, DNS)
* Security
  (least privilege, multi-tenancy, isolation)
* Resource management
  (CPU/GPU cores, RAM/VRAM, storage, network, devices, …)
* Health and readiness management
* Telemetry collection and annotation
* Progressive deployment and rollback
* Vertical and horizontal (auto)scaling
* Scheduling constraints and priority
  (spread, affinity, contention, overprovisioning, QoS, cronjobs)
* Developpement and debug tooling
* Graceful startup and termination
* Infrastructure and own lifecycle management
  (installation, upgrades, observability, flexibility)
* Extensibility
* Consistent, high-quality APIs and configuration format
* Debugging facilities
* Authentication, authorization, audit
* Certificate management
* Backups and disaster recovery

</div>

<!--
* Expose heterogeneous infrastructure through a unified API
* Once we establish a standard
  for distributing and running applications
  in a portable and isolated manner (containers),
  the appeal of a layer
  for homogenization and orchestration becomes clear
* The original purpose closely matches the "official" descriptions
  * Container Scheduling and Management
  * System for automating deployment, scaling, and management of containerized applications
  * And also that "Datacenter OS" idea
* To _properly_ manage workloads,
  Kubernetes put lot of thought into…
-->

---
level: 2

---

# Kubernetes – Purpose (updated)

* These definitions held for a few years
* Kubernetes has since evolved into a lower-level,
  more general-purpose tool.
  It often serves as a building block
  to create higher-level platforms
* To fully grasp this new use,
  one needs to understand Kubernetes' design principles and components,
  and how they can be applied and combined
  to address a wide range of problems

<v-click>

Some examples include:

* Operators: leverage Kubernetes concepts
  to encode operational knowledge of complex, usually stateful, applications
  (deployment, upgrade, scaling, remediation, backups, …)
* OpenFaaS / Knative: serverless platforms
* Kubeflow: ML plateform
* Crossplane: map Kubernetes resources to external resources
* Cluster API: manage Kubernetes clusters
</v-click>

<!--
* Kubernetes' well-thought architecture attracted varied use cases,
  naturally pushing workload-specific logic into plugins
  while keeping the core generic.
* As plugin ecosystem expands,
  container orchestration becomes just one use case.
* That's were these definitions come in
  * Kubernetes is a declarative API for building declarative APIs
  * Kubernetes is a platform for building platforms
  * Kubernetes is the standardized, low level, Cloud API
  * kcp: Kubernetes-like control planes for form-factors and use-cases
    beyond Kubernetes and container workloads.
* Crossplane: like Terraform,
  except with Kubernetes resources instead of HCL.
* An operator exist for most database technology.
-->

---
layout: section

---

# Components

---
level: 2

---

# Components – Boundaries and Responsibilities

<!--
* https://kubernetes.io/docs/concepts/overview/components/
* https://kubernetes.io/docs/concepts/architecture/
* https://kubernetes.io/images/docs/components-of-kubernetes.svg
* voir DKADM pour faire une slide par composant et une slide récap
-->

---
level: 2

---

# Pod > Container sequence diagram

<v-switch>
  <template #1>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)

    user->>api: kubectl apply -f pod.yaml
```

  </template>
  <template #2>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)

    user->>+api: kubectl apply -f pod.yaml
    rect rgba(0, 255, 0, .1)
      api-->>api: authn, authz, validate, …
      api-->>+etcd: write
      etcd-->>-api: ok
      api-->>-user: ok
    end
```

  </template>
  <template #3>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)

    user->>api: kubectl apply -f pod.yaml
```

  </template>
  <template #4>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)

    rect rgba(0, 255, 0, .1)
      scheduler-->>api: "watch" unassigned pods
    end
    user->>api: kubectl apply -f pod.yaml
    rect rgba(0, 255, 0, .1)
      api->>scheduler: notify about unassigned pod
    end
```

  </template>
  <template #5>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
```

  </template>
  <template #6>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)

    user->>api: kubectl apply -f pod.yaml
    api->>+scheduler: notify about unassigned pod
    rect rgba(0, 255, 0, .1)
      scheduler->>+api: assign pod to node
      api-->>api: authn, authz, validate, …
      api-->>+etcd: write
      etcd-->>-api: ok
      api-->>-scheduler: ok
    end
    deactivate scheduler
```

  </template>
  <template #7>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
```

  </template>
  <template #8>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)

    rect rgba(0, 255, 0, .1)
      kubelet-->>api: "watch" pods bound to itself
    end
    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    rect rgba(0, 255, 0, .1)
      api->>kubelet: notify about bound pod
    end
```

  </template>
  <template #9>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    api->>kubelet: notify about bound pod
```

  </template>
  <template #10>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)
    participant runtime as Container Runtime<br><br>(worker node)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    api->>+kubelet: notify about bound pod
    rect rgba(0, 255, 0, .1)
      kubelet->>+runtime: start container
      runtime-->>-kubelet: ok
    end
    deactivate kubelet
```

  </template>
  <template #11>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)
    participant runtime as Container Runtime<br><br>(worker node)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    api->>kubelet: notify about bound pod
    kubelet->>runtime: start container
```

  </template>
  <template #12>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)
    participant runtime as Container Runtime<br><br>(worker node)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    api->>+kubelet: notify about bound pod
    kubelet->>runtime: start container
    rect rgba(0, 255, 0, .1)
      kubelet->>+api: update pod status
      api-->>api: authn, authz, validate, …
      api-->>+etcd: write
      etcd-->>-api: ok
      api-->>-kubelet: ok
    end
    deactivate kubelet
```

  </template>
  <template #13>

```mermaid {scale: 0.62}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server<br><br>(control plane)
    participant etcd as etcd<br><br>(control plane)
    participant scheduler as Scheduler<br><br>(control plane)
    participant kubelet as Kubelet<br><br>(worker node)
    participant runtime as Container Runtime<br><br>(worker node)

    user->>api: kubectl apply -f pod.yaml
    api->>scheduler: notify about unassigned pod
    scheduler->>api: assign pod to node
    api->>kubelet: notify about bound pod
    kubelet->>runtime: start container
    kubelet->>api: update pod status
```

  </template>
</v-switch>

---
level: 2

---

# Deployment > ReplicaSet > Pod sequence diagram

<v-switch>
  <template #1>

```mermaid {scale: 0.72}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server

    user->>api: kubectl apply -f deployment.yaml
```

  </template>
  <template #2>

```mermaid {scale: 0.72}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server
    participant dep as Deployment controller

    user->>api: kubectl apply -f deployment.yaml
    rect rgba(0, 255, 0, .1)
      dep->>api: create corresponding ReplicaSet
    end
```

  </template>
  <template #3>

```mermaid {scale: 0.72}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server
    participant dep as Deployment controller
    participant rs as ReplicaSet controller

    user->>api: kubectl apply -f deployment.yaml
    dep->>api: create corresponding ReplicaSet
    rect rgba(0, 255, 0, .1)
      rs->>api: create corresponding Pods
    end
```

  </template>
  <template #4>

```mermaid {scale: 0.72}
%%{init:{"mirrorActors": false, "showSequenceNumbers": true}}%%
sequenceDiagram
    actor user
    participant api as API Server
    box Controller Manager
      participant dep as Deployment controller
      participant rs as ReplicaSet controller
    end

    user->>api: kubectl apply -f deployment.yaml
    dep->>api: create corresponding ReplicaSet
    rs->>api: create corresponding Pods
```

  </template>
</v-switch>

---
layout: section

---

# Concepts

---
level: 2

---

# Concepts – Database

<!--
* Une base de données qui privilégie la cohérence: etcd
* seule source de vérité de l'état désiré de l'infra. _pas un seul autre composant n'est autoritaire sur quoi que ce soit_
* Only stateful component in the system
-->

---
level: 2

---

# Concepts – API

<!--
* Single unified entrypoint
* Stateless
* API Server
https://cdn.prod.website-files.com/681e366f54a6e3ce87159ca4/6877c6811ce49cb60be1184a_Kubernetes-Admission-controllers-01-flow-diagram.jpeg
* https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/
-->

---
level: 2

---

# Concepts – Control Loops

<!--
* Controllers
* https://kubernetes.io/docs/concepts/architecture/controller/
* Level-driven and edge triggered
* Mécanisme de watch
* Des responsabilités limitées, du code plutôt simple. montrer un exemple de code une boucle de réconciliation d'un controller core
* Une définition "finie" de l'univers pour être capable de le lister/watcher dans son ensemble
-->

---
layout: section

---

# API resources

---
level: 2

---

# API resources – Disambiguation

<!--
resources, manifests, objects, kind
https://iximiuz.com/en/posts/kubernetes-api-structure-and-terminology/
-->

---
level: 2

---

# API resources – Standardized

<!--
* kind create cluster
* kubectl api-resources

* apiVersion (Group, Version), kind
* kubectl explain pods
* metadatas
* kubectl explain replicasets.metadata
* Namespaces
* spec & status
* Schema (OpenAPI v3)

* Tooling is generic and does not know about the actual resources beforehand
-->

---
level: 2

---

# API resources – Common Resources: Workloads

<!--
* Pod
  * The actual workload, immutables (on supprime et recréer pour modifier)
  * Premier diagramme séquence
  * Toucher un mot du conteneur pause, et des namespaces réseau/pid
* We don’t want to manage each workload individually (pet) > RS
  * Thus pods become ephemeral and dynamic (cattle)
  * Second diagramme séquence
* How do we progressively deploy/update/rollback > deployment
  * Third diagramme séquence
* Hence we need stable access point > Services
  * Les pods ont tous une IP fixe et peuvent communiquer dans un réseau à plat
  * Kubernetes handles service discovery (pods can be added and removed) transparently
  * Il y en a différents types
* At some point we want to expose things outside of Kubernetes > LB/Ingress
  * Ingress is an higher level abstraction almost a CR
  * LB interacts with external APIs (usually the underlying cloud provider)

* Responsabilités
* Hiérarchie
* Types des services
-->

---
level: 2

---

# API resources – Common Resources: Network Exposition

<!--
Schema Ingress > Load Balancer > Nodeport > Service
-->

---
level: 2

---

# API resources – Other resources

<!--
* A standard cluster exposes ~70 resources
  * RBAC, NetPol, Volumes, …
* Common extension
  * `servicemonitors.monitoring.coreos.com`
  * `certificates.cert-manager.io`
-->

---
layout: section

---

# Extension mechanisms

---
level: 2

---

# Extension mechanisms – Decoupling & Extension

<!--
APIs: stable decoupling/extension points
  CRI to integrate with container managers, CSI to integrate with storage providers, CNI to integrate with network providers, Ingress and Gateway API to delegate north/south traffic management
Custom controller and CRDs

https://kubernetes.io/docs/concepts/extend-kubernetes/
https://blog.octo.com/extensions-kubernetes
Un cluster Kube "moyen" c'est plus d’une dizaine de plugins
Ingress controller, external-dns, cert-manager
Collect logs, metrics, define alerts, dashboards as part of your application deployment
-->

---
layout: section

---

# Tooling

---
level: 2

---

# Tooling – Configuration Management

<!--
kubectl, Helm, Argo CD
`kubectl apply` / `helm install` (interractif -> CI -> GitOps)
https://github.com/ndrpnt/awesome-kubernetes-configuration-management
Peut être rester conceptuel et dire “configurer Kubernetes ~= configurer une API déclarative”
Ou bien un DLC sur la config management schéma génération > mutation > validation > déploiement
-->
