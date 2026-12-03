# Fidelity to the `3-node.xlarge-vqueues` profile

`resources/04-restate-cluster.yaml` is a translation of the Restate Cloud
profile `3-node.xlarge-vqueues` (`restate-cloud/config/profiles.json`, rendered
by `restate-clusters.ts`). This doc records what was kept, moved, and dropped —
read it before "fixing" anything in the cluster manifest that looks unusual.

This is a maintenance record, not an installation guide. The
[Architecture](00-architecture.md) explains the resulting system; this file
preserves the relationship to the source profile so later changes remain
intentional. A customer performing a standard installation can skip it.

## Kept 1:1

- **Restate release** 1.8.1, the release the profile runs.
- **Sizing**: 3 replicas × requests 24 CPU / 50 Gi. Limits are **memory-only on
  purpose** (the profile expresses "no CPU limit"): Restate may burst above 24
  cores when the node has headroom. Leave the CPU limit unset.
- **All tuning env vars**: rocksdb memory/log/perf/write-rate-cap,
  deletion-triggered partition-store compaction, bifrost record cache and read
  path, node-to-node stream window, ingress stream limit, invoker fan-out
  (20k concurrent invocations × 1 MiB initial buffer), query engine, journal
  retention, snapshot cadence (100k records / 5m / 2 retained). Memory budget
  inside the 50 Gi limit: 20 GiB rocksdb (≤60% of it memtables) + 3 GiB
  bifrost cache + 6 GiB invoker + 4 GiB query engine = 33 GiB accounted, rest
  is unaccounted-overhead headroom.
- **Scheduling**: required hostname anti-affinity; the
  `cloud.restate.dev/interruptible` toleration (inert unless you taint nodes
  with it).

## Moved, same effect

- `default-num-partitions = 48` is set in the config TOML instead of an env
  var — cloud computes it at render time; folding it into the TOML reads
  better. Same effective config.

## Changed

- **Zone-aware placement and replication**: a hard zone spread
  (`topologySpreadConstraints`, `maxSkew: 1`, `minDomains: 3`), each node's
  `RESTATE_LOCATION` set from its pod's region and zone, and
  `default-replication = { zone = 2 }` instead of the profile's `{ node = 2 }`.
  The cluster survives losing one Availability Zone.

## Dropped (cloud-control-plane machinery)

- node-state-control readiness-gate sidecar (`nodeStateManagement`)
- request-signing private key via the AWS Secrets Store CSI provider
- restate-cloud-ingress network peers, `AWS_EXTERNAL_ID`, storage accounting
- `NODE_IP` env (part of cloud's shared rendering; nothing in this manifest
  consumes it)
- the `RESTATE_EXPERIMENTAL_ENABLE_*` settings for vqueues, scoped virtual
  objects, service protocol v7 and unique random seeds. The profile still sets
  them, but Restate 1.8 turns these features on by default and ignores the
  settings.

## Adapted

- Image tag: Restate Cloud pins a date-suffixed security rebuild, such as
  `1.8.1-20261130`. This reference uses the plain `1.8.1` tag, which moves to
  each rebuild; see
  [Restate image updates](05-operations.md#restate-image-updates).

- Bootstrap: cloud's startup wrapper lets pod 0 self-provision on first boot;
  here the container command keeps only the address-list / node-id derivation
  and the **operator** provisions the cluster
  (`spec.cluster.autoProvision: true` + `auto-provision = false` in the
  TOML) — see [Architecture](00-architecture.md#cluster-bootstrap-sequence).
- IAM: cloud uses operator-managed EKS Pod Identity; this repo implements IRSA.
  The adaptation requirements for Pod Identity are documented, but the supplied
  IAM and Terraform paths do not automate them.
- StorageClass: cloud's gp3 class is `encrypted` + `xfs` at baseline gp3
  performance (3000 IOPS / 125 MiB/s) with `reclaimPolicy: Delete`; this repo
  keeps encryption and xfs but provisions 6000 IOPS / 500 MiB/s up front and
  uses `reclaimPolicy: Retain` — deleting the RestateCluster deletes its
  namespace and PVCs, and without Retain the EBS data volumes would go with
  them (cloud accepts Delete because its control plane owns cluster
  decommissioning end to end). The class is also named `restate-gp3` rather
  than cloud's `gp3`: on a shared cluster a generic `gp3` class often already
  exists, StorageClass parameters are immutable (applying over it fails), and
  a scoped name keeps other workloads off a class this stack owns.
- gp3 performance tiers: Restate Cloud uses the same set of
  VolumeAttributesClass tiers (6000 to 80,000 IOPS) under names such as
  `gp3-20k-600`. This repo prefixes them `restate-gp3-*` for the same reason
  as the StorageClass. The lowest tier here matches the StorageClass's
  6000 IOPS / 500 MiB/s, so a volume can return to the default.
- Storage capacity: the source profile uses 1 TiB per node; this reference
  starts with 256 GiB per node. The lower initial allocation avoids
  provisioning unused EBS storage while preserving a path to expand capacity
  as local log and partition-store utilization grows.
- NetworkPolicy: cloud exposes ingress **and admin** only to its own
  authenticating gateway namespace; this repo opens ingress to `restate-apps`
  and keeps the unauthenticated admin API closed to workloads entirely
  (port-forward is the ops path). Cloud has no equivalent of our
  `restate-apps` inbound lockdown — its SDK services live outside the cell.
- Service-CIDR egress (`resources/06-restate-service-cidr-egress.yaml`) has no
  counterpart in the profile: it is an EKS artifact, not a Restate setting.
  Where the VPC CNI enforces NetworkPolicy it evaluates egress before Service
  DNAT, so the operator's pod-label rule does not cover the ClusterIP it
  registers each service revision under. Cloud does not hit this because its
  SDK services live outside the cell entirely.
- `AWS_REGION` is set explicitly here; cloud leaves region resolution to the
  node's IMDS (its nodes allow pod IMDS access, hop limit 2 — yours might
  not).
- Provenance label on the CR: `based-on-profile: 3-node.xlarge-vqueues`.

The profile's RocksDB write-rate cap remains `1200 MiB/s`. It is an upper bound
on RocksDB's internal pacing, not a cap below the configured EBS throughput;
the 500 MiB/s volume is the effective ceiling in this reference deployment.

## Cloud tuning this reference does not adopt

Restate Cloud's throughput-tuned profiles also change the settings below.
Cloud measured them only together, so this reference does not adopt them. If
you try them, change one at a time and run a load test of at least an hour for
each:

- turning off compression of the log server's WAL and of its L0/L1 files
  (`RESTATE_LOG_SERVER__ROCKSDB_DISABLE_WAL_COMPRESSION`,
  `RESTATE_LOG_SERVER__ROCKSDB_DISABLE_L0_L1_COMPRESSION`), and of the
  partition store's L0/L1 files
  (`RESTATE_WORKER__STORAGE__ROCKSDB_DISABLE_L0_L1_COMPRESSION`);
- setting `RESTATE_ROCKSDB_MAX_WRITE_RATE_PER_SECOND` equal to the volume's
  provisioned throughput (this reference keeps 1200 MiB/s);
- running on the newest instance generation available, such as AWS Graviton
  `m8g` instances, and pinning it with a node selector so that Karpenter or
  Cluster Autoscaler does not pick an older, cheaper family.

## Coupled settings

Review these values together rather than editing one in isolation:

| Change | Also review |
|---|---|
| Restate image | Release notes, every `RESTATE_*` setting and its meaning, and `restatectl` commands |
| Replica count | `REPLICAS`, generated peer list, scheduling capacity, and failure tolerance |
| Memory limit | RocksDB, Bifrost, invoker, query-engine budgets, and runtime overhead |
| Storage performance | RocksDB pacing, compaction behavior, EBS limits, and cost |
| Cluster name/namespace | Stable DNS, IAM trust subject, network-peer label, and snapshot prefix |
| Snapshot bucket/prefix | Restate destination, IAM resources, and one-cluster repository invariant |

## Change procedure

For a profile-derived change:

1. classify it as kept, moved, dropped, or adapted;
2. verify it against the intended source profile and target Restate version;
3. update the canonical file under `resources/` without stripping its comments;
4. update this record when the relationship to the source profile changes;
5. validate both deployment paths;
6. test the change outside production and verify snapshots and cluster health.

For a live version change, also follow the
[upgrade checklist](05-operations.md#upgrade-restate-or-the-operator).
