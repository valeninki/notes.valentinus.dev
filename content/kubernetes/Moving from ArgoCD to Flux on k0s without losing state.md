---
date: 2026-12-19
aliases: [notes/kubernetes/Moving from ArgoCD to Flux on k0s without losing state, notes/Moving from ArgoCD to Flux on k0s without losing state]
---
Hi, in this note I'll go through how I moved my k0s cluster from ArgoCD to Flux without deleting any stateful resource. It's written like a post-mortem, so the parts that didn't go as planned are in here too. Have a good read.

> **Short version**
>
> - Nothing stateful was deleted. No PVC was rebound, no database cluster was recreated, no data was lost.
> - Flux v2.9.3 owns everything now: 14 HelmReleases, 12 static Kustomizations and one root Git-backed Kustomization.
> - ArgoCD is completely gone: namespace, controllers, cluster RBAC and CRDs.
> - Two things I assumed were wrong. The control plane is **not** HA, and Nextcloud and Forgejo each got one new app pod.
> - The Traefik + MetalLB change is **not finished**, and Flux can't fetch from my Forgejo on port 2222 right now.

So the data survived, but "zero restart" didn't happen. More on that below.

The whole migration in one picture. Solid arrows are done, the dotted one is still open:

```mermaid
flowchart LR
    A["Capture live state<br/>ArgoCD still active"] --> B["Install Flux<br/>everything suspended"]
    B --> C["Per workload:<br/>orphan in ArgoCD, adopt in Flux"]
    C --> D["Remove ArgoCD"]
    D -.-> E["Still open:<br/>Traefik and MetalLB cutover,<br/>Git source on port 2222"]
```

## The cluster

Three nodes, all Fedora Linux 43, all running k0s v1.36.2+k0s. All of them report `Ready=True`.

| Node | Role | Capacity |
| --- | --- | --- |
| m1 | Control plane | 4 vCPU, 8 GiB |
| w1 | Worker | 4 vCPU, 8 GiB |
| w2 | Worker | 4 vCPU, 8 GiB |

> I can't show you my original `k0sctl.yaml`. It's not in the repo or in any Git history I can reach anymore, and the same goes for the bootstrap script, the SSH addresses, the API endpoint and the exact `k0sctl apply` command. So this is the pattern, not a verified artifact.

```yaml
apiVersion: k0sctl.k0sproject.io/v1beta1
kind: Cluster
metadata:
  name: production
spec:
  hosts:
    - role: controller
      hostname: m1
      ssh:
        address: <m1-address>
        user: <administrative-user>
        keyPath: ~/.ssh/<cluster-key>

    - role: worker
      hostname: w1
      ssh:
        address: <w1-address>
        user: <administrative-user>
        keyPath: ~/.ssh/<cluster-key>

    - role: worker
      hostname: w2
      ssh:
        address: <w2-address>
        user: <administrative-user>
        keyPath: ~/.ssh/<cluster-key>

  k0s:
    version: <pinned-k0s-version>
    config:
      apiVersion: k0s.k0sproject.io/v1beta1
      kind: ClusterConfig
      metadata:
        name: production

  options:
    wait:
      enabled: true
    drain:
      enabled: true
    concurrency:
      workerDisruptionPercent: 10
```

Run it like this:

```bash
k0sctl apply --config k0sctl.yaml --dry-run
k0sctl apply --config k0sctl.yaml
k0sctl kubeconfig --config k0sctl.yaml > kubeconfig
KUBECONFIG=./kubeconfig kubectl get nodes -o wide
```

`k0sctl apply` does host discovery, OS validation, binary installation, controller init, worker token generation, worker enrollment and the readiness waits.

### This is not HA

I had assumed the control plane was highly available. It isn't. There is one controller (m1) and two workers. If m1 goes down, the control plane is gone.

Real HA needs at least three controllers and a stable API address in front of them:

```yaml
spec:
  hosts:
    - role: controller
      hostname: m1
      ssh:
        address: <controller-1>
    - role: controller
      hostname: m2
      ssh:
        address: <controller-2>
    - role: controller
      hostname: m3
      ssh:
        address: <controller-3>
    - role: worker
      hostname: w1
      ssh:
        address: <worker-1>
    - role: worker
      hostname: w2
      ssh:
        address: <worker-2>

  k0s:
    config:
      spec:
        api:
          externalAddress: <stable-api-address>
```

That address has to be backed by a TCP load balancer or a highly available virtual IP. Until then, m1 is a single point of failure and I shouldn't call this cluster HA.

The difference in one picture:

```mermaid
flowchart LR
    subgraph today["Today: one controller"]
        K1["API clients"] --> M1["m1<br/>only controller<br/>single point of failure"]
    end
    subgraph target["HA target: three controllers"]
        K2["API clients"] --> LB["Stable API address<br/>TCP load balancer or virtual IP"]
        LB --> C1["m1"]
        LB --> C2["m2"]
        LB --> C3["m3"]
    end
```

## The one rule: one owner at a time

ArgoCD and Flux must never reconcile the same resource at the same time. Everything else in this migration comes from that rule.

I used four states:

| State | ArgoCD | Flux | Purpose |
| --- | --- | --- | --- |
| Preparation | Active | Not installed | Capture live state |
| Staging | Active | Suspended | Validate desired state |
| Handoff | Detached | Suspended | Create an ownership gap |
| Adoption | Absent | Active | Flux becomes sole owner |

I added every migration HelmRelease and static Kustomization to Git already suspended:

```yaml
spec:
  suspend: true
```

Static objects also got this, so Flux couldn't delete things that exist in a namespace but weren't perfectly represented in Git yet:

```yaml
spec:
  prune: false
```

Every Helm release spelled out its original identity:

```yaml
spec:
  releaseName: longhorn
  targetNamespace: longhorn-system
  install:
    disableTakeOwnership: false
    remediation:
      retries: 0
```

What matters here:

- `releaseName` matches the identity the release already had.
- `targetNamespace` matches the live workload namespace.
- Chart versions are pinned.
- Values were rebuilt from the live ArgoCD Application.
- `disableTakeOwnership: false` lets Helm adopt matching resources.
- Retries are off, so nothing loops during the sensitive handoff.
- Static resources and Helm-owned resources have clear boundaries.

> HelmRelease objects live in `flux-system`, so the Helm release records are stored there. The rendered resources still go into each `targetNamespace`.

## Capture identities before touching anything

"Ready" isn't proof of anything, so before detaching an app I saved immutable identities.

Pod UIDs:

```bash
kubectl get pods -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,UID:.metadata.uid,START:.status.startTime,RESTARTS:.status.containerStatuses[*].restartCount'
```

A Pod UID never changes. If it's different, Kubernetes made another Pod, even when the Deployment looks the same.

Controller UIDs:

```bash
kubectl get deployments,statefulsets,daemonsets -A \
  -o custom-columns='KIND:.kind,NAMESPACE:.metadata.namespace,NAME:.metadata.name,UID:.metadata.uid,GENERATION:.metadata.generation'
```

Keeping a Deployment UID doesn't prove the Pods stayed. A changed pod-template hash keeps the Deployment and replaces every Pod. Remember this one, it comes back later.

PVC and PV bindings:

```bash
kubectl get pvc -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,CLAIM:.metadata.name,UID:.metadata.uid,STATUS:.status.phase,VOLUME:.spec.volumeName'

kubectl get pv \
  -o custom-columns='PV:.metadata.name,UID:.metadata.uid,CLAIM_NAMESPACE:.spec.claimRef.namespace,CLAIM:.spec.claimRef.name,CLAIM_UID:.spec.claimRef.uid'
```

The acceptance condition was simple:

```text
PVC UID before == PVC UID after
PVC.spec.volumeName before == PVC.spec.volumeName after
PV.spec.claimRef.uid before == PV.spec.claimRef.uid after
PVC status == Bound
```

### Server-side dry run

I also checked every prospective static manifest against the API server:

```bash
kubectl apply \
  --server-side \
  --dry-run=server \
  --field-manager=flux-migration-preflight \
  -k flux-system/apps/<application>/static
```

Same for rendered Helm output:

```bash
helm template <release> <chart> \
  --namespace <namespace> \
  --version <version> \
  --values <values-file> |
kubectl apply \
  --server-side \
  --dry-run=server \
  --field-manager=flux-migration-preflight \
  -f -
```

This checks CRD schemas, admission webhooks, immutable fields, namespace references and server defaults. A client-side YAML parse can't tell you any of that.

## Orphaning the ArgoCD Applications

Each Application was detached one by one. First, remove automated sync:

```bash
kubectl patch application <application> \
  -n argocd \
  --type=json \
  -p='[{"op":"remove","path":"/spec/syncPolicy/automated"}]'
```

Then clear any Argo finalizers:

```bash
kubectl patch application <application> \
  -n argocd \
  --type=merge \
  -p='{"metadata":{"finalizers":[]}}'
```

Then delete the Application with orphan propagation:

```bash
kubectl delete application <application> \
  -n argocd \
  --cascade=orphan \
  --wait=true
```

> `--cascade=orphan` alone is not enough when the Application has Argo's resource deletion finalizers. Longhorn and VictoriaMetrics both had pre-delete finalizers, so removing them was mandatory.

Right after that, check that everything is still there:

```bash
kubectl get all -n <namespace>
kubectl get pvc -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get all -n <namespace> \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.metadata.deletionTimestamp}{"\n"}{end}'
```

No resource is allowed to have a `deletionTimestamp` before Flux starts adopting.

## Adopting with Flux

Flux went in as an observer first, before it owned anything. The root sync is in `flux-system/gotk-sync.yaml`:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: flux-system
  namespace: flux-system
spec:
  interval: 1m
  ref:
    branch: k0s
  secretRef:
    name: forgejo-flux-runtime
  url: ssh://git@ssh.git.valentinus.dev:2222/valeninki/k8s.git
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: flux-system
  namespace: flux-system
spec:
  interval: 10m
  path: ./flux-system
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
```

Then, for each workload:

```mermaid
flowchart TD
    S["Flux installed as observer<br/>everything suspended"] --> A
    A["1. Capture UIDs, bindings,<br/>values, Secrets, routes"] --> B["2. helm template and<br/>server-side dry run"]
    B --> C["3-4. Remove Argo auto sync<br/>and deletion finalizers"]
    C --> D["5. Delete the Application<br/>with --cascade=orphan"]
    D --> E{"6. All live resources<br/>still there?"}
    E -->|no| X["Stop and investigate"]
    E -->|yes| F["7. Flip this app's Flux resources<br/>from suspend: true to false"]
    F --> G["8-9. Reconcile source and static resources,<br/>then the HelmRelease"]
    G --> H{"10-11. Ready=True and<br/>identities match?"}
    H -->|no| X
    H -->|yes| I{"12. More workloads left?"}
    I -->|yes| A
    I -->|no| Z["Remove ArgoCD"]
```

The commands I used to activate an app:

```bash
flux reconcile source git flux-system -n flux-system
flux reconcile kustomization <application>-static \
  -n flux-system \
  --with-source

flux reconcile helmrelease <application> \
  -n flux-system

flux get helmrelease <application> -n flux-system
```

Each `feat: adopt ...` commit changed almost nothing except flipping one app from suspended to active. Small blast radius, easy to review, easy to revert.

## How each stateful workload went

| Workload | Adoption result | Persistent state |
| --- | --- | --- |
| Longhorn | No control-plane pod replacement detected | 12 PVC/PV bindings and 12 Longhorn volume identities preserved |
| CloudNativePG | Operator and Forgejo DB pod UIDs preserved | CNPG Cluster UID and database storage preserved |
| VictoriaMetrics | Hook execution suppressed | Grafana and VMSingle PVC/PV identities preserved |
| AdGuard Home | Deployment and Pod UID preserved | Existing PVC/PV and unmanaged NetworkPolicy preserved |
| Vaultwarden | Application and PostgreSQL Pod UIDs preserved | DB and data PVC/PV identities preserved |
| Nextcloud | Deployment kept, app Pod replaced once | DB Pod, Secrets, PVCs, PVs, routes and shared media preserved |
| Forgejo | Deployment kept, app Pod replaced once | CNPG database, app PVC, DB PVC, routes and Services preserved |

### Longhorn

This was the riskiest one, because every other stateful workload sits on top of it. The adopted release uses chart 1.12.0 and keeps the Garage backup target:

```yaml
defaultBackupStore:
  backupTarget: s3://cluster-backup@garage/
  backupTargetCredentialSecret: cluster-key
```

After adoption: all 12 PVCs were still bound to the same PVs, all 12 Longhorn volumes kept their UIDs, volumes stayed attached and healthy, the CSI driver, StorageClass, webhook and engine identities didn't change, and the default backup target was still available.

### CloudNativePG

I adopted the operator separately from the `Cluster` resources that applications own. The Forgejo database stays a static Flux-owned object:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: forgejo-db
  namespace: forgejo-k8s
```

Preserved: the operator Deployment and Pod UIDs, the CNPG CRDs and webhooks, the Forgejo Cluster UID and the Forgejo database Pod UID.

### VictoriaMetrics and hooks

```yaml
install:
  disableHooks: true
```

The chart has post-install and post-upgrade sync jobs and pre-delete cleanup resources. Running them on a stack that's already running could rewrite rules, recreate resources or fire cleanup logic. With hooks off, adoption is a metadata and desired-state operation, not a replay of the chart lifecycle. I did the same for cert-manager's install hooks.

### Shared namespaces and shared PVCs

Nextcloud and Jellyfin both live in `nextcloud-k8s`. Only one static Kustomization owns the namespace, and Jellyfin's static resources deliberately don't declare it again. Jellyfin also uses Nextcloud's PVC without owning it:

```yaml
persistence:
  media:
    enabled: true
    existingClaim: nextcloud-nextcloud
    subPath: data/valentinus/files/Music
    readOnly: true
```

The rule: one Kubernetes object, one declarative owner, even if many workloads use it. Static Kustomizations also stayed `prune: false` during the whole migration, so an incomplete inventory couldn't delete shared middleware, namespaces, routes, Secrets or policies.

## Helm 3 vs Helm 4: the pod I lost

Nextcloud was where it got interesting. The Deployment rendered by Argo had this annotation:

```text
hooks-hash=9525c2748a6c7cd0e28ec740623d0b3fa5a75c83b51ccfd136bc89c76737b204
```

A Helm 3.17.3 dry run reproduced exactly that value. Helm 4 rendered this instead:

```text
44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a
```

Flux's helm-controller ended up applying the Helm 4 value. The annotation sits inside the Pod template, so Kubernetes saw a rollout-triggering change. What happened:

- Deployment UID stayed the same, generation went up.
- The original Nextcloud Pod was replaced.
- The database Pod UID stayed the same.
- All PVC/PV relationships stayed the same.
- Existing application Secrets stayed, and no replacement Secret was generated.

The chain in one picture. The dotted branch is what stayed untouched:

```mermaid
flowchart TD
    A["Live Deployment<br/>hooks-hash 9525c274...<br/>Helm 3.17.3 reproduces it"] --> B["Flux helm-controller renders with Helm 4<br/>hooks-hash 44136fa3..."]
    B --> C["The annotation sits inside the Pod template"]
    C --> D["Kubernetes sees a rollout-triggering change"]
    D --> E["Deployment generation goes up<br/>Nextcloud Pod replaced"]
    D -.-> F["Unchanged: Deployment UID, database Pod,<br/>PVC and PV bindings, Secrets"]
```

So no data loss, but a restart. If you want strict zero-restart adoption, the preflight has to use the exact Helm library and controller version Flux uses, not just whatever Helm CLI you have locally.

What I'd do next time is a post-renderer that forces the live annotation value during adoption:

```yaml
spec:
  postRenderers:
    - kustomize:
        patches:
          - target:
              kind: Deployment
              name: nextcloud
            patch: |
              - op: replace
                path: /spec/template/metadata/annotations/hooks-hash
                value: 9525c2748a6c7cd0e28ec740623d0b3fa5a75c83b51ccfd136bc89c76737b204
```

Then remove that patch later, in a planned rollout window. There are also controller-wide Helm compatibility feature gates, but I'd be careful with them since they change rendering for every release.

Forgejo also got a new app Pod, even though my local Helm 3 and Helm 4 dry-run comparisons were clean. So a zero-diff render is necessary, but it's not enough. Admission mutation, Helm metadata adoption, controller defaults and live managed fields all matter too.

## Traefik and MetalLB (unfinished)

This part is **not done**. Here is what's live and what's only in my working tree.

### What runs now

Traefik is pinned to m1 and uses physical node ports:

```yaml
ports:
  ssh:
    port: 2222
    exposedPort: 2222
    hostPort: 2222
  websecure:
    hostPort: 443

service:
  enabled: false
```

Forgejo SSH goes to its normal port inside the cluster:

```yaml
kind: IngressRouteTCP
spec:
  entryPoints:
    - ssh
  routes:
    - match: HostSNI(`*`)
      services:
        - name: forgejo-ssh
          port: 22
```

### What I want

The uncommitted change makes Traefik a LoadBalancer behind a stable MetalLB address:

```yaml
ports:
  ssh:
    port: 2222
    exposedPort: 22
  web:
    port: 8000
    exposedPort: 80
  websecure:
    port: 8443
    exposedPort: 443

service:
  enabled: true
  annotations:
    metallb.io/loadBalancerIPs: "172.16.20.50"
  spec:
    type: LoadBalancer
```

Forgejo would then advertise port 22:

```yaml
gitea:
  config:
    server:
      SSH_PORT: 22
```

```text
172.16.20.50:22  -> Traefik ssh entrypoint -> forgejo-ssh:22
172.16.20.50:80  -> Traefik web entrypoint
172.16.20.50:443 -> Traefik websecure entrypoint
```

No more `hostPort` coupling, and the standard ports on a stable IP.

Solid arrows are what runs today. Dotted arrows are the proposal that only exists in my working tree:

```mermaid
flowchart LR
    subgraph now["Live now"]
        C1["Client"] -->|"2222 and 443 as hostPort"| M1["m1 node"]
        M1 --> T1["Traefik, pinned to m1"]
        T1 --> F1["forgejo-ssh:22"]
    end
    subgraph plan["Proposed, not committed"]
        C2["Client"] -.->|"22, 80, 443"| L["MetalLB<br/>172.16.20.50"]
        L -.-> S["Traefik LoadBalancer Service"]
        S -.-> T2["Traefik entrypoints<br/>ssh 2222, web 8000, websecure 8443"]
        T2 -.-> F2["forgejo-ssh:22"]
    end
```

### The safe order

Both paths stay open until Flux has fetched a new revision through port 22. Only then do the `hostPort` bindings go:

```mermaid
flowchart TD
    A["1. Add a MetalLB advertisement resource"] --> B["2-3. Keep the hostPort listener,<br/>create the LoadBalancer Service next to it"]
    B --> C{"4. MetalLB announces<br/>172.16.20.50?"}
    C -->|no| X["Stop and fix it first"]
    C -->|yes| D{"5. Forgejo SSH works<br/>on port 22?"}
    D -->|no| X
    D -->|yes| E["6. Point Flux's Git URL<br/>at the port 22 endpoint"]
    E --> F{"7. GitRepository Ready=True<br/>on a new revision?"}
    F -->|no| X
    F -->|yes| G["8. Remove the hostPort bindings"]
    G --> H["9. Reconcile Traefik, check that<br/>source-controller is not interrupted"]
```

### Two problems I still have

MetalLB: the repo only defines an `IPAddressPool`:

```yaml
spec:
  addresses:
    - 172.16.20.0/24
```

There is no `L2Advertisement`, `BGPAdvertisement` or `BGPPeer`. A pool alone doesn't prove the address will be announced.

Flux: it still points at the old URL.

```text
ssh://git@ssh.git.valentinus.dev:2222/valeninki/k8s.git
```

Right now that endpoint times out, so the Git source is `Ready=False`. Flux keeps running from its cached artifact at commit `782e075`, but it can't fetch anything new until the path is repaired.

So the MetalLB switch is a plan for now, not a success.

## Removing ArgoCD

I only removed ArgoCD after every workload HelmRelease and static Kustomization was healthy.

In Git, I removed the suspended Flux definitions for ArgoCD itself: the suspended HelmRelease and the `argocd-static` Kustomization, plus the Argo namespace and ingress manifests. Flux never adopted ArgoCD, since it was being retired anyway.

On the cluster side the order matters, and the CRDs go last:

```mermaid
flowchart TD
    A["All workload HelmReleases and<br/>static Kustomizations healthy"] --> B["Recovery copies: namespace,<br/>custom resources, RBAC, CRDs"]
    B --> C["Delete the argocd namespace"]
    C --> D["Delete ClusterRoles and ClusterRoleBindings"]
    D --> E{"Any Argo custom resources left?"}
    E -->|yes| X["Stop, leave the CRDs alone"]
    E -->|no| F["Delete the three CRDs"]
    F --> G["Final check: nothing Argo is left"]
```

In the cluster, I made recovery copies of the Argo namespace, custom resources, RBAC and CRDs first. Then:

```bash
kubectl delete namespace argocd \
  --wait=true \
  --timeout=5m
```

Cluster-scoped RBAC:

```bash
kubectl delete clusterrole \
  argocd-application-controller \
  argocd-notifications-controller \
  argocd-server

kubectl delete clusterrolebinding \
  argocd-application-controller \
  argocd-notifications-controller \
  argocd-server
```

CRDs go last, and only after I confirmed no Argo custom resources were left:

```bash
kubectl delete crd \
  applications.argoproj.io \
  applicationsets.argoproj.io \
  appprojects.argoproj.io \
  --wait=true \
  --timeout=2m
```

Final check: no `argocd` namespace, no ArgoCD Deployments or Pods, no Argo-labelled workloads, no Argo ClusterRoles or ClusterRoleBindings, and no Application, ApplicationSet or AppProject CRDs.

The old Argo manifests are still in the repo, outside Flux's `./flux-system` path. They're inert, but I should archive or delete them so nobody reinstalls them by accident.

## What worked

- Suspended Flux resources prevented any controller overlap.
- Orphaning the Argo Applications instead of cascade-deleting.
- `prune: false` on static adoption.
- Explicit Helm release names and target namespaces.
- `disableHooks: true` on hook-heavy charts, only where needed.
- Longhorn and CNPG identities stayed intact.
- One declarative owner for shared namespaces and PVCs.
- Argo's cluster-scoped resources deleted only after the custom resource count hit zero.

## What's left

1. The control plane is a single node, not HA.
2. Nextcloud and Forgejo Pod UIDs changed once during adoption.
3. The MetalLB Traefik cutover is uncommitted and not live.
4. MetalLB has no declared L2 or BGP advertisement.
5. Flux's Forgejo Git source is unreachable on port 2222.
6. The critical migration commits are ahead of my locally configured remote-tracking branch.
7. Legacy Argo manifests are still in the repo.

So my verdict: a successful, state-preserving GitOps controller migration with no persistent data loss. It's not a universal zero-restart migration, and the ingress modernization isn't finished yet.

## Resources

- [Flux documentation](https://fluxcd.io/flux/)
- [k0s documentation](https://docs.k0sproject.io/)
- [k0sctl on GitHub](https://github.com/k0sproject/k0sctl)
- [MetalLB](https://metallb.io/)
