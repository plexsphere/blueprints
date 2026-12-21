<!--
SPDX-FileCopyrightText: Copyright 2026 plexsphere contributors
SPDX-License-Identifier: BUSL-1.1
-->

# plexsphere blueprints

A catalog of [Crossplane](https://www.crossplane.io/) blueprints used by
the plexsphere broker to provision infrastructure across multiple cloud
substrates. Each blueprint is a self-contained bundle of a
`CompositeResourceDefinition` (XRD), a `Composition`, and a metadata
descriptor that the broker consumes to render provider resources.

## What is a blueprint?

A blueprint is one directory under [`catalog/`](catalog/) containing three
files:

| File               | Purpose                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| `metadata.json`    | Broker-facing descriptor: slug, display name, supported providers, injection strategy, request schema.   |
| `xrd.yaml`         | The `CompositeResourceDefinition` — the composite API (`blueprints.plexsphere.com`) the blueprint serves. |
| `composition.yaml` | The `Composition` — a single `Pipeline` step that renders the provider managed resource.                 |

When the broker fulfils a request it resolves the request parameters,
stamps cloud tags, and renders the composite defined by the XRD through
its composition.

## Catalog

| Slug                                                              | Display name                 | Provider(s)                  | Injection strategy     | Composite kind            |
| ----------------------------------------------------------------- | ---------------------------- | ---------------------------- | ---------------------- | ------------------------- |
| [`aws-ec2-instance`](catalog/aws-ec2-instance/)                   | AWS EC2 Instance             | aws                          | `provider-secret`      | `XAWSEC2Instance`         |
| [`aws-eks-cluster-daemonset`](catalog/aws-eks-cluster-daemonset/) | AWS EKS Cluster w/ DaemonSet | aws                          | `helm-values`          | `XAWSEKSClusterDaemonSet` |
| [`aws-s3-bucket`](catalog/aws-s3-bucket/)                         | AWS S3 Bucket                | aws                          | `provider-secret`      | `XAWSS3Bucket`            |
| [`hetzner-server`](catalog/hetzner-server/)                       | Hetzner Cloud Server         | hetzner                      | `cloud-init-user-data` | `XHetznerServer`          |
| [`openstack-instance`](catalog/openstack-instance/)               | OpenStack Instance           | openstack                    | `cloud-init-user-data` | `XOpenStackInstance`      |
| [`openstack-desktop-instance`](catalog/openstack-desktop-instance/) | OpenStack Desktop Instance | openstack                    | `cloud-init-user-data` | `XOpenStackDesktopInstance` |
| [`openstack-landing-zone`](catalog/openstack-landing-zone/)       | OpenStack Landing Zone       | openstack                    | `provider-secret`      | `XOpenStackLandingZone`   |
| [`generic-vm`](catalog/generic-vm/)                               | Generic VM                   | aws, gcp, hetzner, openstack | `cloud-init-user-data` | `XGenericVM`              |
| [`kubernetes-cloudless-node`](catalog/kubernetes-cloudless-node/) | Cloudless Kubernetes Node    | aws                          | `helm-values`          | `XKubernetesCloudlessNode` |

Every blueprint is at version `v1alpha1` except `openstack-instance`, which is at `v1alpha4`, and `openstack-landing-zone`, which is at `v1alpha2`.

### Blueprint details

**`aws-ec2-instance`** — A single AWS EC2 instance. Request parameters are
threaded in through a provider `Secret`. Renders an Upbound
`ec2.aws.upbound.io/v1beta1` `Instance`.
Request parameters: `region` (required), `instanceType` (required),
`monitoring` (default `false`).

**`aws-eks-cluster-daemonset`** — An AWS EKS cluster with a bundled
DaemonSet. Request parameters are delivered as Helm chart values. Renders
an Upbound `eks.aws.upbound.io/v1beta1` `Cluster`.
Request parameters: `region` (required), `kubernetesVersion` (required),
`nodeCount` (default `3`).

**`aws-s3-bucket`** — A single AWS S3 bucket whose request parameters are
threaded in through a provider `Secret`. It carries no AMI/VPC/subnet
dependency graph, so it is the lowest-risk AWS resource to drive to `Ready`
against a local AWS emulator. The XRD is `Namespaced` (the broker renders
it into the per-Project management-fleet namespace), so the composition
renders a namespaced `s3.aws.m.upbound.io/v1beta1` `Bucket`. Declares
`meshRole: standalone` (see [Mesh role](#mesh-role)) — there is no node to
enrol, so the broker reaches `Ready` the moment the bucket composes.
Request parameters: `region` (required).

**`hetzner-server`** — A single Hetzner Cloud server bootstrapped through
cloud-init user-data. Renders an `hcloud.crossplane.io/v1alpha1` `Server`.
Request parameters: `location` (required), `serverType` (required),
`enableIpv6` (default `true`).

**`openstack-instance`** — A single OpenStack Nova server that boots the
plexsphere broker's cloud-init document and registers as a plexsphere
node. The XRD is `Namespaced` (the broker renders it into the per-Project
management-fleet namespace), so the composition renders namespaced
resources of `provider-openstack` v0.11.0, each bound to the
`ProviderConfig` named `openstack` that the broker writes into the same
namespace. The server is a `compute.openstack.m.crossplane.io/v1alpha1`
`InstanceV2` that takes its name from the composite, its image and flavor
from the ids in the request, the broker's cloud-init document as user
data, and the propagated cloud tags as server metadata. It attaches
through a `networking.openstack.m.crossplane.io/v1alpha1` `PortV2` on the
requested network. The port carries the server's own `SecgroupV2`, named
after the composite, whose two `SecgroupRuleV2` admit plexd's WireGuard
port, UDP 51820, from `0.0.0.0/0` and `::/0`; the two egress rules
Neutron puts into every new group keep egress open. The port carries no
other group, so the project's `default` group no longer applies to the
server, and its neighbours reach it on UDP 51820 only. With a
`floatingIpNetworkId`, the composition also observes that external
network through an Observe-only `NetworkV2` to learn its name, allocates
a `FloatingipV2` from it and associates it with the port through a
`FloatingipAssociateV2`; a `function-cel-filter` step drops those three
resources when the parameter is absent or empty. The provider finds the
pool by that name and takes the first network carrying it, so the
external network's name must be unique among the networks the project
sees. A management cluster installs `function-cel-filter` (pinned in
[`examples/functions.yaml`](examples/functions.yaml)) before it imports
`v1alpha4`; without the Function every new composite fails at the
pipeline step `filter-floating-ip`. A `function-auto-ready` step marks
the composite `Ready` once its resources are. Each resource takes the id
it needs from the observed resource it depends on in the same reconcile.
The composite's status reports `securityGroupId`, and with a floating IP
`floatingIpPool` and `floatingIpAddress`. Declares `meshRole: node`
explicitly.

Each server adds one security group and four rules to its OpenStack
project. At Neutron's default quotas of 10 security groups and 100 rules
per project, a project holds nine such servers beside its `default`
group.

A failure leaves the composite unready and names its cause on the
composed resource's condition. A `floatingIpNetworkId` naming no network
the project sees leaves the `NetworkV2` at
`external resource does not exist`, and no floating IP is composed. The
id of a network that is not external fails the `FloatingipV2` with
Neutron's `Network <id> is not a valid external network`. When another
network shares the external network's name, the floating IP fails the
same way or comes from that other network, depending on which of the two
Neutron lists first. An exhausted floating IP quota or pool fails it with
`OverQuota` or `IpAddressGenerationFailure`. An exhausted security group
quota fails the `SecgroupV2` with `OverQuota`, and the port and the
server are never created. On teardown Neutron refuses to delete a group
that a port still carries (`SecurityGroupInUse`), and the provider
retries until the port is gone.

Version `v1alpha1` of this entry was `Cluster`-scoped; a CRD's
scope and a Composition's `compositeTypeRef` are immutable, so a
management cluster that still holds the `v1alpha1` entry must delete
both the XRD `xopenstackinstances.blueprints.plexsphere.com` and the
Composition `openstack-instance` before applying this one. Deleting the
XRD deletes every `XOpenStackInstance` on that cluster and, under the
default `deletionPolicy: Delete`, its OpenStack server. Version
`v1alpha2` took `imageName`, `flavorName` and `networkName`; `v1alpha3`
takes the ids the console submits for a parameter that declares a
`source`; `v1alpha4` adds the security group, the port and the optional
floating IP. A CRD cannot drop a version its `status.storedVersions`
lists, and a Composition's `compositeTypeRef` is immutable, so a
management cluster that holds the `v1alpha2` or `v1alpha3` entry deletes
the XRD and the Composition before applying `v1alpha4`, with the same
consequence for its composites and servers.
Request parameters: `imageId` (required, source `openstack.image`),
`flavorId` (required, source `openstack.flavor`), `networkId` (required,
source `openstack.network`, the network the port attaches to),
`availabilityZone` (optional, no default, source
`openstack.availability-zone`), `floatingIpNetworkId` (optional, no
default, source `openstack.external-network`; without it the server gets
no floating IP).

**`openstack-desktop-instance`** — An `openstack-instance` server that
installs a GNOME desktop at first boot, so that plexd on it offers
desktop sessions in the mode `new_desktop`. It composes the eight
resources of `openstack-instance` `v1alpha4`, takes its five request
parameters and reports its three status fields; a catalog test in
[`scripts/test_validate.py`](scripts/test_validate.py) holds the two
compositions, schemas and parameter lists in step. The one difference is
the server's user data: a multipart document whose first part is the
broker's cloud-init document, unchanged, and whose second part is the
shell script `00-plexsphere-desktop.sh`. The script runs `apt-get
install --no-install-recommends` for `gnome-shell`, `pipewire`,
`wireplumber`, `dbus-user-session` and `libpam-systemd`, the packages of
plexd's desktop E2E image, and for `ptyxis` (terminal), `nautilus` (file
manager) and `epiphany-browser` (GNOME Web). Recommended packages would
add 373 packages, among them a display manager (`gdm3`) and
`gnome-session`, and plexd starts GNOME Shell without them. No `xvfb` is
installed: with `Xvfb` on `PATH`, plexd's default `auto` looks for an X
session before GNOME Shell. Firefox and Chromium are snaps on Ubuntu
26.04, so the browser is GNOME Web from the archive.

cloud-init runs the script before its file `runcmd`, whose entries
install, join and start plexd, so the server reaches `Ready` only once
the desktop is installed. The install was not measured on a server; the
same `apt-get` line installs 574 packages in an `ubuntu:26.04`
container. A deployment whose `PLEXSPHERE_PROVISIONING_BROKER_TOKEN_TTL`
(default `1h`, floor 5 minutes) is shorter than the install cannot enrol
these servers. The server must reach the package mirror of its image.
The smallest flavor that runs GNOME Shell was not measured. Ubuntu 26.04
is the only supported image, as the `imageId` hint in the console says;
nothing checks the image, and a server booted from another one runs the
script and may come up without a desktop. The desktop is for the image's
user `ubuntu`: once the console shows the server `Ready`, open one from
the console or with
`plexctl desktop --resource-id <id> --mode new_desktop --user ubuntu`.

When the install fails (no mirror, a package that no longer exists,
dpkg's lock still held after 300 seconds), `apt-get` exits 100 and the
script ends. `/var/log/cloud-init-output.log` shows
`plexsphere desktop: installing GNOME Shell` without
`plexsphere desktop: GNOME Shell is installed`, and cloud-init logs
`Runparts: 1 failures (00-plexsphere-desktop.sh) in 2 attempted commands`.
It runs `runcmd` all the same, so plexd joins and the server reaches
`Ready` without a desktop. plexd then declines a `new_desktop` attach
with `new_desktop_unavailable` and
`this Node has no desktop to start: it needs Xvfb and an X session, or GNOME Shell`.
Running `/var/lib/cloud/instance/scripts/00-plexsphere-desktop.sh` again
as root is safe, because `apt-get install` skips what is installed. A
management cluster needs `function-cel-filter`, which it already has
when it imported `openstack-instance` `v1alpha4`. Declares
`meshRole: node` explicitly.
Request parameters: those of `openstack-instance`; the description of
`imageId` adds that Ubuntu 26.04 is the only supported image.

**`openstack-landing-zone`** — A private network, a subnet and a router
whose gateway sits on the cloud's external network, plus the router
interface, for `openstack-instance` servers to attach to by network
id. The XRD is `Namespaced` (the broker renders it into the
per-Project management-fleet namespace), so the composition renders
four namespaced `networking.openstack.m.crossplane.io/v1alpha1`
resources of `provider-openstack` v0.11.0 (`NetworkV2`, `SubnetV2`,
`RouterV2`, `RouterInterfaceV2`), bound to the `ProviderConfig` named
`openstack` that the broker writes into the same namespace. The subnet,
the router and the interface find each other through
`matchControllerRef` selectors, and a `function-auto-ready` step marks
the composite `Ready` once all four are. The network, the subnet and
the router take the `networkName` parameter as their name and, without
it, the composite's namespace (`plexsphere-project-<project-id>`), so
an operator recognises the Project's network in the console's list when
creating an `openstack-instance`. The composite's status carries
`networkName`, `networkId`, `subnetId` and `routerId`. Version `v1alpha1`
declared the same parameters without descriptions or sources; a
management cluster that holds the `v1alpha1` entry deletes the XRD and
the Composition before applying `v1alpha2`, which deletes its composites
and their Neutron objects. Declares `meshRole: standalone`
(see [Mesh role](#mesh-role)); `injectionStrategy` is
`provider-secret` because the descriptor requires one, and a
standalone entry never injects. No security group is composed, and
`spec.cloudTags` is not patched (see [Cloud tags](#cloud-tags)). The
Composition's comment that servers land in the project's `default`
group predates `openstack-instance` `v1alpha4`, whose servers carry
their own group.
Request parameters: `externalNetworkId` (required, source
`openstack.external-network`, the Neutron UUID of the external network),
`networkName` (optional, defaults to the namespace), `cidr` (default
`192.168.42.0/24`), `dnsNameserver` (optional, one resolver; without it
the subnet hands out the cloud's DHCP default).

**`generic-vm`** — A provider-agnostic single VM bootstrapped through
cloud-init user-data, targetable at any supported substrate. The base is a
neutral `vm.generic.plexsphere.com/v1alpha1` `VirtualMachine`; the
provider-specific composition is selected at provision time.
Request parameters: `region` (required), `instanceType` (default
`standard-2`), `diskSizeGb` (default `40`).

**`kubernetes-cloudless-node`** — A node materialised entirely in-cluster
through provider-kubernetes with no cloud account. The composition renders
a substrate `ConfigMap` (so the composite reaches `Ready=True`) plus an
enrolment `Job` that POSTs `/v1/register` to register the node against the
control plane, and a `function-auto-ready` step that propagates the
Objects' readiness up to the composite. The XRD is `Namespaced` (the
broker renders it into the per-Project management-fleet namespace), and
the enrolment token arrives through the broker's `helm-values` injection at
`spec.parameters.helmValues.bootstrapToken`. It declares `meshRole: node`
(the default; see [Mesh role](#mesh-role)) — the broker mints a bootstrap
token and waits through `Enrolling` for the node to register. Intended for
the local dev stack and the provisioning tutorial.
Request parameters: none.

## Concepts

### Injection strategies

Each blueprint declares how request parameters reach the rendered
resource:

- **`provider-secret`** — parameters are delivered through a provider
  `Secret`.
- **`helm-values`** — parameters are threaded into the rendered resources
  as Helm chart values.
- **`cloud-init-user-data`** — parameters are injected at first boot via
  cloud-init user-data (the XRD exposes a `userData` field).

Regardless of strategy, every XRD carries a free-form `spec.parameters`
object (`x-kubernetes-preserve-unknown-fields`) that preserves the broker's
request parameters verbatim for the composition to consume. Blueprints that
boot through cloud-init additionally expose a `userData` string, which the
composition copies onto the provider's native user-data field.
`openstack-desktop-instance` sends the `userData` string as the first
part of a multipart document whose second part installs its desktop.

### Mesh role

A blueprint may declare an optional `meshRole` in its `metadata.json`,
which the broker reads to decide the resource lifecycle:

- **`node`** (the default when omitted) — the resource provisions a
  mesh-enrolling plexd node. The broker mints a bootstrap token and waits
  through an `Enrolling` phase for the node to register before `Ready`
  (and a `Deregistering` phase on teardown).
- **`standalone`** — the resource is a nodeless cloud object (an S3
  bucket, a managed database) with no node to enrol. The broker mints no
  token and reaches `Ready` the moment the substrate composes, skipping
  `Enrolling` (and `Deregistering`).

`kubernetes-cloudless-node` is a `node` (it renders an enrolment Job that
registers against the control plane); `aws-s3-bucket` and
`openstack-landing-zone` are `standalone`: the broker drives the bucket
`Pending → Provisioning → Ready` against a local AWS emulator with no
node to wait on, and the landing zone the same way against OpenStack.
`openstack-instance` and `openstack-desktop-instance` declare `node`
explicitly. The remaining four
blueprints omit the field and inherit the `node` default.

### Cloud tags

Every XRD exposes a `cloudTags` map. These are propagation-resolved
cloud-provider tags stamped by the broker at render time (with a
`plexsphere:` prefix). Each provider-backed composition copies
`spec.cloudTags` onto the provider's native tagging field, which differs
per provider:

| Provider  | Provider tag field          |
| --------- | --------------------------- |
| AWS       | `spec.forProvider.tags`     |
| Hetzner   | `spec.forProvider.labels`   |
| OpenStack | `spec.forProvider.metadata` |
| Generic   | `spec.forProvider.tags` \*  |

\* The generic blueprint targets the conservative `spec.forProvider.tags`
field, which the provider-specific composition rewrites to its own
dialect.

Two blueprints are the exception. `kubernetes-cloudless-node` renders
entirely in-cluster through provider-kubernetes and has no cloud tagging
field to map onto. `openstack-landing-zone` composes Neutron objects
whose `tags` field is a list of strings, which
`function-patch-and-transform` cannot build from the tag map. Neither
composition patches `spec.cloudTags`.

## Conventions

- **API group:** all composite resources live under
  `blueprints.plexsphere.com`.
- **XRD API version:** `apiextensions.crossplane.io/v2`.
- **Composition API version:** `apiextensions.crossplane.io/v1`, run in
  `Pipeline` mode with one `function-patch-and-transform` step that
  renders the composed resources. `openstack-instance` and
  `openstack-desktop-instance` follow it with a `function-cel-filter`
  step that drops the floating-IP resources a composite does not
  request.
- **Composition name** matches the blueprint slug.
- Every YAML file carries an SPDX header. The compositions document their
  base-resource choices inline as `DECISION:` notes.

## Bundle contract

The catalog is published as a single **plain OCI artifact** (built with
[`oras`](https://oras.land)) that the plexsphere `BlueprintSource` pulls
and reconciles at runtime. The bundle carries one layer per catalog
file — including `metadata.json`, so the consumer reads the catalog
attributes from the bundle, not just the raw Crossplane documents.

- **Artifact type:** `application/vnd.plexsphere.blueprints.catalog.v1`
- **One layer per file**, each tagged with its repo-relative path in the
  `org.opencontainers.image.title` annotation
  (`catalog/<slug>/<file>`) and a per-kind media type:

  | File               | Layer media type                                          |
  | ------------------ | --------------------------------------------------------- |
  | `xrd.yaml`         | `application/vnd.plexsphere.blueprint.xrd.v1+yaml`         |
  | `composition.yaml` | `application/vnd.plexsphere.blueprint.composition.v1+yaml` |
  | `metadata.json`    | `application/vnd.plexsphere.blueprint.metadata.v1+json`    |

The consumer walks the layers, groups them by slug directory from the
title annotation, and ingests the three files per blueprint through its
existing publish path. The build is implemented in
[`scripts/build-bundle.sh`](scripts/build-bundle.sh).

## Versioning & releases

Bundles are published to `ghcr.io/plexsphere/blueprints:<tag>`, one OCI
tag per git tag. The `v1` tag is the one plexsphere deployments import
(the plexsphere lab registers it as a catalog source with pinned
tracking), and it moves: each release re-points `v1` at the merged
`main` and publishes and signs the bundle under it again.

The `metadata.json` `version` field is the per-blueprint version label
and is independent of the bundle tag. A deployment's import compares
every entry against what it imported before: a new label is imported as
a new immutable version, identical content under the same label is
`unchanged`, and changed content under the same label is reported as
`drift` and never replaces the imported version. A change to an entry
therefore moves its `version`, and the XRD's served version that
`scripts/validate.py` holds equal to it, to a new label, as
`openstack-instance` moved from `v1alpha1` to `v1alpha2`. A deployment
picks the new label up on its next import of `v1`.

Pushing a `v*` git tag triggers [`.github/workflows/release.yml`](.github/workflows/release.yml),
which validates, builds, pushes the bundle to
`ghcr.io/plexsphere/blueprints:<tag>`, and signs it. To release the
catalog, move `v1` to the merged commit:

```sh
git fetch origin
git tag -f v1 origin/main
git push --force origin refs/tags/v1
```

Release runs on the same tag queue one at a time, and a run refuses to
publish once the tag no longer points at its commit. A re-run of an
older run takes the queue's pending slot, which cancels a pending run of
a newer move. The re-run then fails with `refusing a stale publish`, and
`ghcr.io/plexsphere/blueprints:v1` keeps the previous bundle. The failed
run's summary names the commit `v1` points at; if the run for that
commit shows as cancelled, re-run it so the bundle under `v1` matches
the tag.

## Verifying the bundle

Each published bundle is signed keyless with
[cosign](https://github.com/sigstore/cosign) (Sigstore: a Fulcio
code-signing certificate plus a Rekor inclusion proof), mirroring the
verification path the plexsphere Artifact Registry context uses. The
signature is attached in the self-contained Sigstore bundle format
(`application/vnd.dev.sigstore.bundle.v0.3+json`), so verification needs
`--new-bundle-format` and cosign `>= 2.6`. Verify a pulled bundle against
the release workflow's signing identity:

```sh
cosign verify ghcr.io/plexsphere/blueprints:v0.1.0 \
  --new-bundle-format \
  --certificate-identity-regexp '^https://github.com/plexsphere/blueprints/.github/workflows/release.yml@.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Local development

All checks the CI gate runs are reproducible locally:

```sh
python3 scripts/validate.py                  # structural + parameter-schema checks (mirrors manifest.ValidatePair and ParseParameterSchema)
python3 -m unittest discover -s scripts -p 'test_*.py'  # validator unit tests
yamllint -c .yamllint.yml catalog/ examples/ # lint
scripts/build-bundle.sh --dry-run ghcr.io/plexsphere/blueprints:dev  # assemble into ./_bundle, no push
crossplane render examples/<slug>/xr<case>.yaml catalog/<slug>/composition.yaml examples/functions.yaml [--observed-resources examples/<slug>/observed<case>.yaml]  # <case> is empty or -<name>; pass the observed file when the example ships one
```

## Adding a blueprint

1. Create `catalog/<slug>/` with `xrd.yaml`, `composition.yaml`, and
   `metadata.json`, following the [Conventions](#conventions) above and
   carrying the SPDX header on each YAML file.
2. Add an `examples/<slug>/xr.yaml` composite so CI can `crossplane
   render` it, and an `examples/<slug>/xr-<case>.yaml` for each further
   shape the composition renders; CI renders every `xr*.yaml`. When the
   composition reads observed composed resources, add
   `examples/<slug>/observed.yaml` (and `observed-<case>.yaml`), which CI
   passes to the matching render.
3. Run `python3 scripts/validate.py` and the lint/render steps above
   until green. The validator refuses a `parameterSchema` that a
   plexsphere import would refuse: an unknown key, a type other than
   `string`, `integer` or `boolean`, a default or allowed value of the
   wrong type, a required parameter with a default, or a `source`
   outside the closed set or whose provider kind the entry does not
   list. It also refuses a key repeated within one JSON object, which
   the import accepts but reads occurrence by occurrence. plexsphere's
   [author-a-blueprint guide](https://github.com/plexsphere/plexsphere/blob/main/docs/how-to/provisioning/author-a-blueprint.md)
   lists every rule. Name a `string` parameter that takes the id of a
   cloud object after that id (`imageId`, not `imageName`) and declare
   its `source`: the console lists the objects the Cloud Credential sees
   and submits the chosen id. Give every parameter a `description`; the
   form shows it as the field's hint.
4. Open a PR. The `validate` workflow gates lint, structural validation,
   the build dry-run, and render. Once merged, cut a new `v*` tag to
   publish a signed bundle.

## License

Licensed under the Business Source License 1.1 (`BUSL-1.1`).
Copyright 2026 plexsphere contributors.
