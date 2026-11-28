---
title: "Kinho's Homelab Series - PostgreSQL Database and Linkding"
pubDate: 2026-11-28
description: "Let's build a mini homelab! In this entry, we explore the cloud-native PostgreSQL operator for managing PostgreSQL clusters, discuss the StatefulSet vs Operator pattern, and run the Linkding application!"
Categories: ["DevOps", "Networking", "Platform Engineering", "Databases"]
Tags: ["Homelab Series", "DevOps", "GitOps", "Databases", "PostgreSQL"]
cover: "gallery/homelabs_cover4.png"
images:
  - "gallery/homelab_in4.png"
mermaid: true
---

Welcome to another entry in **Kinho's Homelab Series**! In the last [entry]({{<relref "hs_3_argocd_secrets_firstapp/index.md">}}), we created the foundation for all our Kubernetes
infrastructure deployments by adopting the GitOps workflow with Argo CD. So far, I have deployed the blog which belongs in the category of [stateless applications](https://kubernetes.io/docs/tutorials/stateless-application/).
It is time to kick it up a notch by running [stateful applications](https://kubernetes.io/docs/tutorials/stateful-application/).

In this entry, I'll go over running **PostgreSQL in Kubernetes**, and set up **the Linkding bookmark manager** application to use it. Along the way, I'll discuss why you want
to avoid the usual _recommended_ way of running stateful applications in the form of the **StatefulSet**, and opt for a more reliable and proven management with the use of an **operator**.

---

# 4. PostgreSQL Databases and Linkding

![Homelab Series 4](gallery/homelab_in4.png)

---

## Kubernetes and Databases: a Debate for the Ages

Just like [**editor or language wars**](https://en.wikipedia.org/wiki/Editor_war), storage has always been a topic of debate in Kubernetes. By default, the [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) explains that using the **StatefulSet** workload is useful for managing applications
that need persistent storage:

> A StatefulSet runs a group of Pods, and maintains a sticky identity for each of those Pods. This is useful for managing applications that need persistent storage or a stable, unique network identity.

The more I use Kubernetes, the more I appreciate Georgi Arnaudov’s definition of it as a [**runtime for declarative infrastructure with a type system**](https://garnaudov.substack.com/p/how-i-think-about-kubernetes), even though its most widespread definition is that of a **container orchestrator**. That framing is useful here because containers are ephemeral by nature, while storage, critically for most databases, is meant to be persistent. The challenge has sparked the debate since the birth of Kubernetes of whether or
not databases should even be run on Kubernetes in the first place. This conundrum has resulted in people usually looking for alternatives such as migrating the database service to a dedicated server outside of the k8s cluster, or opting out for a cloud-managed service for a specific database.

The conclusion should simply be to avoid databases in Kubernetes at all costs, right? Recently, while watching the talk [Why are we still talking about containers?](https://www.youtube.com/watch?v=x1t2GPChhX8) by the distinguished Google engineer Kelsey Hightower,
a question comes up:

> Should we run databases in Kubernetes?

Kelsey's answer goes something like this:

> It used to be no, because I watched people lose their data. My guess is people are still losing their data! but the tools are just so much better: **volume snapshotting, restoring, and replication**.

Yes, containers are ephemeral, yes, data can be easily lost if you run StatefulSets blindly. So, is it even possible to have **a tool**
that combines the knowledge of Kubernetes patterns, and deep expertise of database management. Fortunately, with Kubernetes adoption across multiple cloud providers and on-premise, many
have set out the task to do just that by using the powerful: **operator pattern**.

---

### The Operator Pattern

One of the most powerful, if not the most critical, pattern in Kubernetes is [the operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), but what is it? From Kubernetes official docs:

> The operator pattern aims to capture the key aim of a human operator who is managing a service or set of services. Human operators who look after specific applications and services have deep knowledge of how the system ought to behave, how to deploy it, and how to react if there are problems.

Wow, isn't that just what we would like to have for our databases! **Human operators with deep knowledge of how a system ought to behave**, except there is no human and it is automated
to handle the scenarios where things eventually can go wrong. To that end, the operator pattern has emerged as the best way to manage databases in Kubernetes.

### StatefulSet vs Operator

We discussed the operator pattern, but why would you choose it over the StatefulSet primitive? For starters, running databases is not a one and done job, it requires careful **failover logic**. Whenever your primary fails, it must detect failure, promote a replica, and update services; this is non-trivial and can be easy to get wrong. Moreover, **replication is manual**: you must account for replication slots, WAL streaming configuration, to name a few. Lastly, and perhaps most
importantly, there is **not an automated way to do backups or recovery**.

Consider that even simple cases like **role-aware services**, the StatefulSet does not account for. **Choosing the StatefulSet makes you the operator in charge
of all of these critical operations to keep a database running**. If we add to that the fact of running it in an ephemeral by nature environment like Kubernetes, difficulty compounds quickly.

---

## PostgreSQL Databases in Kubernetes (CloudNativePG Operator)

![CloudNativePG Logo](gallery/CNPG.png)

Today, I'll take a look at the [CloudNativePG](https://cloudnative-pg.io/) project for my homelab to start running PostgreSQL databases. The **CloudNativePG** operator
is an extremely powerful operator that encompasses the full operational lifecycle of a highly available PostgreSQL cluster. Initially, it was built by experts over at [EnterpriseDB](https://www.enterprisedb.com/products/edb-postgres-ai-for-cloudnativepg),
and eventually became a [sandbox project](https://landscape.cncf.io/?item=app-definition-and-development--database--cloudnativepg) under the CNCF.

---

### The CNPG Operator

As usual, we'll create our Argo `Application` custom resource to install the CNPG operator via GitOps.

<details>
<summary>What is an Argo Application?</summary>

If you missed the previous entry where we go over ArgoCD you can check it [here]({{< relref "hs_3_argocd_secrets_firstapp/index.md">}})!

</details>

```yaml {filename="argo/cnpg.yaml"}
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "0"
  name: cnpg-homelab
  namespace: argocd
spec:
  project: default
  sources:
    # Kustomize
    - repoURL: https://github.com/k1nho/homelab.git
      targetRevision: HEAD
      path: apps/cnpg

    - repoURL: https://cloudnative-pg.github.io/charts
      chart: cloudnative-pg
      targetRevision: 0.27.1
      helm:
        valueFiles:
          - $values/apps/cnpg/cnpg-operator-values.yaml

    - repoURL: https://github.com/k1nho/homelab.git
      targetRevision: HEAD
      ref: values

  destination:
    namespace: cnpg-system
    server: https://kubernetes.default.svc

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

---

### The CNPG kubectl plugin

![Kubectl CNPG Plugin Web](gallery/cnpgplugin_web.png)

The CNPG project provides a very nice plugin for kubectl to analyze the state of our deployed cluster and its associated databases. We will install it and work with it
in the next section. Using debian packages, we can install it as follows:

```bash
wget https://github.com/cloudnative-pg/cloudnative-pg/releases/download/v1.28.2/kubectl-cnpg_1.28.2_linux_x86_64.deb \
 --output-document kube-plugin.deb
```

```bash
sudo dpkg -i kube-plugin.deb
```

Check the appropriate installation from all the possible [installation options for the plugin](https://cloudnative-pg.io/docs/1.28/kubectl-plugin#install).

---

### Automated Backups with CNPG

![Barman Logo](gallery/barman.png)

A key feature of a human operator is to be able to perform automated backups of our database. In CNPG land, we can add the [backup](https://cloudnative-pg.io/docs/1.28/cloudnative-pg.v1#backupconfiguration) field to do just that. The configuration for backup allows us to define how the backups of the cluster are taken including `volumeSnapshots` and with [barman](https://pgbarman.org/) `barmanObjectStorage`.
A simple backup configuration can be as follows:

```yaml
backup:
  barmanObjectStore:
    destinationPath: s3://BUCKET_NAME/path/to/folder
    endpointURL: http://custom-endpoint:1234
    s3Credentials:
      accessKeyId:
        name: backup-creds
        key: ACCESS_KEY_ID
      secretAccessKey:
        name: backup-creds
        key: ACCESS_SECRET_KEY
    wal:
      compression: gzip
    data:
      compression: gzip
      encryption: AES256
      immediateCheckpoint: false
      jobs: 2
  retentionPolicy: "30d"
```

In this case we define the destination path where the backups will be in our bucket and the backend endpoint url. Next, we provide our credentials to connect to it along with the
WAL (Write-Ahead Log) and data compression formats, and the number of days to retain the data. Lastly, I went ahead and set up [**Garage**](https://garagehq.deuxfleurs.fr/) as the s3 object store via its helm chart.

```yaml {filename="argo/garage.yaml"}
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "0"
  name: garage-homelab
  namespace: argocd
spec:
  project: default
  sources:
    # Kustomize
    - repoURL: https://github.com/k1nho/homelab.git
      targetRevision: HEAD
      path: apps/garage

    - repoURL: https://git.deuxfleurs.fr/Deuxfleurs/garage.git
      path: script/helm/garage
      targetRevision: v2.3.0
      helm:
        valueFiles:
          - $values/apps/garage/values.yaml

    - repoURL: https://github.com/k1nho/homelab.git
      targetRevision: HEAD
      ref: values

  destination:
    namespace: garage
    server: https://kubernetes.default.svc

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

After setting up the backup, we can check that the `Continuous Backup status` block now shows:

```term
Continuous Backup status
First Point of Recoverability:  2026-07-25T20:25:35Z
Working WAL archiving:          OK
WALs waiting to be archived:    0
Last Archived WAL:              00000001000000000000001B   @   2026-11-08T23:56:31.566618Z
Last Failed WAL:                -
```

---

## Linkding Bookmark Manager

![Linkding Webpage](gallery/linkding_web.png "linkding webpage (https://linkding.link)")

Recently, I've been doing a lot of research for the series and that includes reading documentation for the different technologies, and also blogs across the internet.
I have been bookmarking a lot, however, when it comes to retrieving a specific link it becomes buried and not easy to find. Moreover, I cannot maintain a consistent list when switching from one device to another. Let's fix that, I'll install the [**Linkding bookmark manager**](https://linkding.link), a fantastic
application service to keep track and organize my different links by topics that I can then retrieve easily. This app uses SQLite by default, but we can provide a PostgreSQL database
now that we have our CNPG operator up and running!

### Preparing the Linkding Resources

Linkding is shipped as a container image, so for this installation we will organize our different manifests and complete the install with Kustomize.

First, we'll start with the deployment. This is a simple one that uses the container image of linkding.

```yaml {filename="apps/linkding/deployment.yaml"}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: linkding
  labels:
    app: linkding
spec:
  replicas: 1
  selector:
    matchLabels:
      app: linkding
  template:
    metadata:
      labels:
        app: linkding
    spec:
      containers:
        - name: linkding
          image: ghcr.io/sissbruecker/linkding:1.45.0-alpine
          ports:
            - containerPort: 9090
          envFrom:
            - secretRef:
                name: linkding-env-vars
          resources:
            requests:
              cpu: "50m"
              memory: "128Mi"
            limits:
              memory: "256Mi"
```

Next, we can setup a service.

```yaml {filename="apps/linkding/service.yaml"}
apiVersion: v1
kind: Service
metadata:
  name: linkding-svc
  labels:
    app: linkding
spec:
  type: ClusterIP
  selector:
    app: linkding
  ports:
    - port: 80
      targetPort: 9090
```

We'll setup the ingress as usual with the `tailscale` class.

```yaml {filename="apps/linkding/ingress.yaml"}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: linkding-ingress
spec:
  defaultBackend:
    service:
      name: linkding-svc
      port:
        number: 80
  ingressClassName: tailscale
  tls:
    - hosts:
        - linkding
```

Lastly, we create the Argo `Application`.

```yaml {filename="argo/linkding.yaml"}
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"
  name: linkding-homelab
  namespace: argocd
spec:
  project: default
  source:
    path: apps/linkding
    repoURL: https://github.com/k1nho/homelab.git
    targetRevision: HEAD
  destination:
    namespace: linkding
    server: https://kubernetes.default.svc
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Adding Secrets

<details>
<summary>How to add secrets?</summary>

For a full rundown on how to add secrets, check the last [entry]({{< relref "hs_3_argocd_secrets_firstapp/index.md">}})!

</details>

We also need to add the necessary secrets which will be picked by our deployment via `linkding-env-vars`. Namely, we provide:

- **LD_DB_DATABASE**: the name of the database
- **LD_DB_HOST**: the host of the database
- **LD_DB_PASSWORD**: the password of the database
- **LD_DB_PORT**: the port where the database is served. For postgres, usually 5432
- **LD_DB_USER**: the name of the database user
- **LD_SUPERUSER_NAME**: the name to use for the superuser of the linkding app
- **LD_SUPERUSER_PASSWORD**: the password to use for the superuser of the linkding app
- **LD_DB_ENGINE**: defines the database engine to use, in our case postgres

For a full list, check the [linkding options](https://linkding.link/options/#list-of-options) page.

### Creating a PostgreSQL Cluster

We are now ready to create our PostgreSQL cluster declaratively using CNPG. For this, we create the `Cluster` custom resource provided by CNPG to serve as the database for our [linkding](https://linkding.link/) application in the next section.

```yaml {filename="apps/linkding/db.yaml", lineNos=true}
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: linkding-db
spec:
  instances: 3
  storage:
    # storageClass: "" # empty will use default
    size: 1Gi

  imageName: ghcr.io/cloudnative-pg/postgresql:18.3

  # Monitoring
  monitoring:
    enablePodMonitor: true

  # Bootstrap
  bootstrap:
    initdb:
      database: linkding
      owner: linkding
      secret:
        name: linkding-db-user-credentials
```

In this resource, we define the following:

- `instances: 3`: 3 databases should be up, one primary and two replicas.
- `size: 1Gi`: each database will have 1 Gibibyte of storage.
- `enablePodMonitor: true`: we will enable pod monitoring (useful for prometheus).
- Lastly, the bootstrap section instructs the operator to create the database with name `linkding` and owner `linkding` while also picking up the credentials for the database from a pre-created secret.

For a more comprehensive guide on all the knobs of the Cluster custom resource, check out the [examples](https://cloudnative-pg.io/docs/1.28/samples) and the official [specification](https://cloudnative-pg.io/docs/1.28/cloudnative-pg.v1#clusterspec).

After, ArgoCD will sync the resources in Git into the cluster. Otherwise, you can apply directly using kustomize.

```bash
kubectl apply -k apps/linkding
```

### Checking the Cluster Resource

To check if our cluster resource has installed correctly, we can run the following:

```bash
kubectl get cluster linkding-db -n linkding
```

With enough time to allow all the instances to spin up in the cluster, we'll eventually see the following:

```term
NAME         AGE  INSTANCES  READY  STATUS                    PRIMARY
linkding-db  1d   3          3      Cluster in healthy state  linkding-db-1
```

Great! just like that we have a fully ready PostgreSQL cluster with a primary and two replicas. Further inspecting our services we see the following:

```bash
kubectl get svc linkding-db -n linkding
```

```term
NAME            TYPE       CLUSTER-IP    EXTERNAL-IP  PORT(S)   AGE
linkding-db-r   ClusterIP  10.43.182.45  <none>       5432/TCP  1d
linkding-db-ro  ClusterIP  10.43.67.138  <none>       5432/TCP  1d
linkding-db-rw  ClusterIP  10.43.209.91  <none>       5432/TCP  1d
```

In this case 3 services are created:

- **linkding-db-rw**: the `rw` refers to **read-and-write** which is the primary.
- **linkding-db-ro**: the `ro` refers to **read-only** which are the replicas.
- **linkding-db-r**: the `r` refers to **read** which can be either the primary or the replicas.

This give us great flexibility out of the box to use a particular service depending on what our workload does with it.

### Checking the Status of the Cluster

Early on we installed the cnpg kubectl plugin; we will take advantage of it to get a high-level overview of our cluster with the `status` command:

```bash
kubectl cnpg status linkding-db -n linkding
```

```terminal
Name                    linkding/linkding-db
System ID:              4839201756618043927
PostgreSQL Image:       ghcr.io/cloudnative-pg/postgresql:18.3
Primary instance:       linkding-db-1
Primary promotion time: 2026-06-16 17:46:53 +0000 UTC (3935h25m8s)
Status:                 Cluster in healthy state
Instances:              3
Ready instances:        3
Size:                   529M
Current Write LSN:      0/20000000 (Timeline: 1 - WAL File: 000000010000000000000020)

Continuous Backup status
First Point of Recoverability:  2026-07-25T20:25:35Z
Working WAL archiving:          OK
WALs waiting to be archived:    0
Last Archived WAL:              00000001000000000000001B   @   2026-11-08T23:56:31.566618Z
Last Failed WAL:                -

Streaming Replication status
Replication Slots Enabled
Name           Sent LSN    Write LSN   Flush LSN   Replay LSN  Write Lag  Flush Lag  Replay Lag  State      Sync State  Sync Priority  Replication Slot
----           --------    ---------   ---------   ----------  ---------  ---------  ----------  -----      ----------  -------------  ----------------
linkding-db-2  0/1C000000  0/1C000000  0/1C000000  0/1C000000  00:00:00   00:00:00   00:00:00    streaming  async       0              active
linkding-db-3  0/1C000000  0/1C000000  0/1C000000  0/1C000000  00:00:00   00:00:00   00:00:00    streaming  async       0              active

Instances status
Name           Current LSN  Replication role  Status  QoS         Manager Version  Node
----           -----------  ----------------  ------  ---         ---------------  ----
linkding-db-1  0/1C000000   Primary           OK      BestEffort  1.28.1           obelisk
linkding-db-2  0/1C000000   Standby (async)   OK      BestEffort  1.28.1           obelisk
linkding-db-3  0/1C000000   Standby (async)   OK      BestEffort  1.28.1           obelisk

```

Interestingly enough if we check for `StatefulSet` resources:

```bash
kubectl get sts -n linkding
```

```terminal
No resources found in linkding namespace.
```

We notice that the operator itself does not create any of them. This is because CNPG manages the Kubernetes storage primitive, that is `PersistentVolumes` and `PersistentVolumeClaim`, directly.

```bash
kubectl get pvc -n linkding
```

```terminal
NAME           STATUS VOLUME                                    CAPACITY  ACCESS MODES  STORAGECLASS  VOLUMEATTRIBUTESCLASS  AGE
linkding-db-1  Bound  pvc-a4f93d8e-2c71-4b9f-8e6a-1d7c3f5a9b42  1Gi       RWO           local-path    <unset>                1d
linkding-db-2  Bound  pvc-7b2e6c91-3f84-45da-9c21-6e8d4a7f2c10  1Gi       RWO           local-path    <unset>                1d
linkding-db-3  Bound  pvc-5c8d1a2f-6e73-4f0b-b9a4-3d2f7c6e8b95  1Gi       RWO           local-path    <unset>                1d
```

Indeed, we see three `PersistentVolumeClaim` created associated with our three databases (primary, and two replicas). Notice here that the storage class picked is simply Rancher's [local-path](https://github.com/rancher/local-path-provisioner) that comes as part of the k3s installation,
but the same will happen with whatever `StorageClass` you select like [NFS](https://kubernetes.io/docs/concepts/storage/storage-classes/#nfs), [Longhorn](https://longhorn.io/) or [Proxmox CSI](https://github.com/sergelogvinov/proxmox-csi-plugin)

### Login into Linkding

Let's go ahead and use Linkding. If you have installed with Tailscale ingress you can simply go to the FQDN. Otherwise, you can port-forward the service as follows:

```bash
kubectl port-forward -n linkding svc/linkding-svc --address 127.0.0.1 9090:9090
```

![Linkding Login Page](gallery/linkding_login.png "Linkding Login Page")

We now see the linkding login page, and we can enter the previously stored **LD_SUPERUSER_NAME**, and **LD_SUPERUSER_PASSWORD**.

### The Linkding Application

Now that I have linkding, I'll start adding some bookmarks along with their tags. After a few of those are added the homepage should look something like this.

![Linkding Home Page](gallery/linkding.png "Linkding Home Page")

### Connecting to the PostgreSQL Primary

We can use the plugin as well to connect to our PostgreSQL primary instance with the following:

```bash
kubectl cnpg psql linkding-db -n linkding
```

We can run a simple select to count the records inserted on the bookmark table:

```psql
SELECT count(*) FROM bookmarks_bookmark;
```

```terminal
93
```

### Testing Database Recovery

Let's finish off by testing our database recovery, and see how easy it is with CNPG. When we added the `backup` field to the `Cluster` spec, the `Backup` custom resource was created automatically, we can check it with the following command:

```bash
kubectl get backups.postgresql.cnpg.io -n linkding
```

```term
NAME                         AGE    CLUSTER       METHOD              PHASE       ERROR
linkding-db-20260725162532   1d     linkding-db   barmanObjectStore   completed
```

The `bootstrap` field provides multiple ways to start up the database including the [recovery option](https://cloudnative-pg.io/docs/1.28/bootstrap#bootstrap-from-a-backup-recovery)
which allows us to set up [bootstrap from an object storage with the barman plugin](https://cloudnative-pg.io/docs/1.28/recovery#recovery-from-an-object-store-with-the-barman-cloud-plugin). This feature allows us to recover our PostgreSQL
database from an external object storage.

```yaml {filename="apps/linkding/test-recovery-db.yaml"}
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: linkding-recovery-test-db
spec:
  instances: 3
  storage:
    size: 1Gi

  imageName: ghcr.io/cloudnative-pg/postgresql:18.3

  # Bootstrap DB via Backup
  bootstrap:
    database: linkding
    owner: linkding
    recovery:
      backup:
        name: linkding-db-20260725162532
```

Running again the select query to count the records inserted on the bookmark table:

```psql
SELECT count(*) FROM bookmarks_bookmark;
```

```terminal
93
```

There are many other things that can be configured such as [Point in time recovery (PITR)](https://cloudnative-pg.io/docs/1.28/recovery/#point-in-time-recovery-pitr), for the full information on
all the options and setups check the [recovery documentation](https://cloudnative-pg.io/docs/1.28/recovery).

## Wrapping up

That’s it for this entry! I started by discussing a bit of background about running stateful applications in Kubernetes, talking about how the `StatefulSet` primitive has its drawbacks and why the `Operator` pattern solves those.
Then, I moved into a practical implementation by setting up the CNPG operator, and the resources for the Linkding application. Lastly, I ran a few commands that build up
more intuition for managing the PostgreSQL cluster, ended up seeing our application at work, and even ran a simple disaster recovery test!

The cluster is now running a stateful application and we can tackle other applications that use relational databases as it is the case with Postgres! Most importantly there are already quite a few workloads running, but we are in the dark as far
as resource consumption goes, wouldn't it be nice to monitor all of it? there is also Argo and Linkding now that happen to need user and password to login, it would be nice to do a one time login for all the services!

- **Previous:** [Kinho's Homelab Series - GitOps, Secrets, and First Applications]({{< relref "hs_3_argocd_secrets_firstapp/index.md">}})
- **Next:** TBD

---

## Resources

- [CloudNativePG Documentation](https://cloudnative-pg.io/docs/1.28/)
- [Fantastic Article by Gabriele Bartolini (CNPG Maintainer) on the essential commands for DBA on Kubernetes](https://www.gabrielebartolini.it/articles/2025/10/postgres-in-kubernetes-the-commands-every-dba-should-know/)
- [Garage](https://garagehq.deuxfleurs.fr/)
- [The Operator Pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
