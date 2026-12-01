# Feature-branch OpenShift deploys

Deploy **fully isolated** Automation Orchestrator stacks for Syntara /
operator feature work on the **same OpenShift cluster** as early-access and
stable installs. This is the **most isolated** of the three modes.

| Concern | Policy |
|---|---|
| OLM channel | Usually `candidate` (personal catalog) |
| Catalog | Per-feature CatalogSource from a **locally built** index image |
| Operator scope | **Namespace-scoped** OperatorGroup → feature `app_ns` only |
| DB | Dedicated `ao-feat-<slug>-db` (no sharing with EA/stable) |
| Isolation | Own operator NS, CatalogSource, Subscription, app NS, DB NS |

**All images are built and pushed locally.** This workflow does **not** use
Konflux, CI image tags, or `make build-deploy-all-remote`’s shared
CatalogSource (that path is not multi-feature safe).

Sibling runbooks: [early-access-deploy.md](early-access-deploy.md),
[stable-deploy.md](stable-deploy.md).

## Mental model

```text
Laptop                          OpenShift (one cluster)
──────                          ──────────────────────
Syntara checkout  ──podman──►   quay.io/YOU/...-backend:...
                  ──podman──►   quay.io/YOU/...-ui:...
Operator checkout ──make────►   quay.io/YOU/...-index:TAG
ansible-playbook deploy_feature.yml
        │
        ├─ CatalogSource  ao-feat-<slug>-catalog   (in feature operator NS)
        ├─ Operator       ao-feat-<slug>-operator  (OwnNamespace → app NS)
        ├─ App            ao-feat-<slug>
        └─ DB             ao-feat-<slug>-db
```

EA weekly path (`clean_install` / `update_release` against
`redhat-operators`) stays unchanged. Feature Subscriptions are labeled
`ao.ea.provision/mode=feature` so EA uniqueness checks ignore them.

**CRDs are cluster-scoped.** Feature catalogs must stay API-compatible with
each other and with the EA operator on the cluster.

## Prerequisites

| Tool / access | Why |
|---|---|
| `podman` | Local image builds and pushes |
| Writable registry (e.g. `quay.io/<you>`) | Hold operator index + app images |
| Operator repo checkout | Build operator, bundle, catalog |
| Syntara repo checkout (feature branch) | Build backend + UI images |
| `ao-ea-provision` + secrets file | Cluster deploy |
| OpenShift `cluster-admin` (or equivalent) | OLM + namespaces |
| Pull credentials for private registries | Catalog + pod pulls |

## 1. Build Syntara backend + UI locally

From the **Syntara** checkout on your feature branch
(`https://github.com/syntara-orchestration/syntara`):

```bash
cd /path/to/syntara
podman login quay.io

export REG=quay.io/<you>
export TAG=<slug-or-sha>   # e.g. my-feature

# Backend (API + workers share this image)
podman build -f backend/containers/syntara/Containerfile \
  -t "$REG/automation-orchestrator-backend-rhel9:$TAG" \
  backend/
podman push "$REG/automation-orchestrator-backend-rhel9:$TAG"

# UI
podman build -f frontend/packages/syntara-ui/Containerfile \
  -t "$REG/automation-orchestrator-ui-rhel9:$TAG" \
  frontend/
podman push "$REG/automation-orchestrator-ui-rhel9:$TAG"

export RELATED_IMAGE_BACKEND="$REG/automation-orchestrator-backend-rhel9:$TAG"
export RELATED_IMAGE_UI="$REG/automation-orchestrator-ui-rhel9:$TAG"
```

Temporal / execution-plane / script step images: leave at published product
or `:devel` refs unless you also build those locally. Script images still
come from `ao_script_*_image_reference` in inventory / extra-vars.

## 2. Build operator + bundle + catalog locally

From the **automation-orchestrator-operator** checkout. Mirror the build
half of `hack/build-deploy-all-remote.sh` (steps that push images). **Do
not** run `deploy-olm.sh` / `build-deploy-all-remote` against a shared
cluster CatalogSource when you need parallel features.

```bash
cd /path/to/automation-orchestrator-operator
podman login quay.io
podman login registry.redhat.io   # ubi base pulls

export IMAGE_BASE=quay.io/<you>/automation-orchestrator-operator
export IMG="$IMAGE_BASE:$TAG"
export BUNDLE_IMG="$IMAGE_BASE-bundle:$TAG"
export CATALOG_IMG="$IMAGE_BASE-index:$TAG"
# RELATED_IMAGE_BACKEND / RELATED_IMAGE_UI already exported

# Ephemeral bundle config with your RELATED pins (same idea as
# hack/build-deploy-all-remote.sh). Do not commit bundle-config-dev.yaml.
python3 - <<'PY'
import os, yaml
from pathlib import Path
cfg = yaml.safe_load(Path("bundle-config.yaml").read_text())
cfg.pop("registryReplacement", None)
redis = next(e["image"] for e in cfg["replaces"] if e["name"] == "redis")
cfg["replaces"] = [
    {"name": "automation-orchestrator-operator", "image": os.environ["IMG"]},
    {"name": "backend", "image": os.environ["RELATED_IMAGE_BACKEND"]},
    {"name": "ui", "image": os.environ["RELATED_IMAGE_UI"]},
    {"name": "temporal", "image": os.environ.get(
        "RELATED_IMAGE_TEMPORAL",
        "quay.io/aap/ansible-automation-platform/automation-orchestrator-temporal-rhel9:devel",
    )},
    {"name": "redis", "image": redis},
]
Path("bundle-config-dev.yaml").write_text(yaml.dump(cfg, sort_keys=False))
print("wrote bundle-config-dev.yaml")
PY

make podman-build IMG="$IMG"
podman push "$IMG"

make bundle-build IMG="$IMG" BUNDLE_IMG="$BUNDLE_IMG" BUNDLE_CONFIG=bundle-config-dev.yaml
podman push "$BUNDLE_IMG"

make catalog-update BUNDLE_IMG="$BUNDLE_IMG"
make catalog-build CATALOG_IMG="$CATALOG_IMG"
podman push "$CATALOG_IMG"

# Restore catalog/catalog.yaml if the update dirtied the tree:
git checkout -- catalog/catalog.yaml
rm -f bundle-config-dev.yaml
```

Personal catalogs usually advertise channel **`candidate`** (see operator
`bundle-config.yaml`). Pass that as `ao_channel` below.

## 3. Deploy with ao-ea-provision

```bash
cd /path/to/ao-ea-provision
source .venv/bin/activate   # see docs/local-run.md

EX="-e @secrets/local.extra_vars.yml"

ansible-playbook playbooks/deploy_feature.yml $EX \
  -e feature_slug=my-feature \
  -e catalog_image="$CATALOG_IMG" \
  -e ao_channel=candidate \
  -e ao_related_image_backend="$RELATED_IMAGE_BACKEND" \
  -e ao_related_image_ui="$RELATED_IMAGE_UI" \
  -e feature_route_host=ao-feat-my-feature.apps.your.cluster \
  -e registry_pull_secret_enabled=true \
  -e registry_host=quay.io \
  -e registry_username='YOUR_USER_OR_ROBOT' \
  -e registry_password='YOUR_TOKEN'
```

### What gets created

| Object | Default name |
|---|---|
| App namespace | `ao-feat-<slug>` |
| DB namespace | `ao-feat-<slug>-db` |
| Operator namespace | `ao-feat-<slug>-operator` |
| CatalogSource | `ao-feat-<slug>-catalog` (in the operator NS) |
| Subscription | `ao-feat-<slug>-sub` |
| OperatorGroup | OwnNamespace → app NS only |
| Labels | `ao.ea.provision/mode=feature`, `ao.ea.provision/feature=<slug>` |

Override derived names with `feature_app_ns`, `feature_db_ns`,
`feature_operator_ns`, `feature_catalog_source`, `feature_catalog_ns`,
`feature_route_host` if needed.

### Deploy stages

1. Resolve names from `feature_slug`
2. Ensure namespaces
3. Pull secrets (when enabled) in operator / catalog / app / db NSs
4. Create CatalogSource from `catalog_image`; wait READY
5. Preflight (API + that catalog + channel)
6. Operator Subscription with script + RELATED_IMAGE_* env
7. PostgreSQL in feature DB NS
8. Secrets → AO CR → postconfig → health → admin password sync

## 4. Verify

```bash
SLUG=my-feature
APP=ao-feat-$SLUG
OP=ao-feat-$SLUG-operator

oc get catalogsource -n "$OP"
oc get subscription,csv,operatorgroup -n "$OP"
oc get automationorchestrator -n "$APP"
oc get pods -n "$APP"
oc get route -n "$APP"
```

Green: CatalogSource `READY`, CSV `Succeeded`, AO Ready, Route serves
HTTPS `/health`.

## 5. Tear down

Keep the feature DB (default):

```bash
ansible-playbook playbooks/teardown_feature.yml $EX \
  -e feature_slug=my-feature
```

Wipe DB + namespaces too:

```bash
ansible-playbook playbooks/teardown_feature.yml $EX \
  -e feature_slug=my-feature \
  -e feature_destroy_db=true \
  -e destroy_confirm=DESTROY-FEATURE-DB
```

Teardown **refuses** to delete EA/platform targets (`redhat-operators`,
`openshift-marketplace`, `automation-orchestrator-operator-system`, etc.).

## Coexistence with early-access and stable

| | Early-access | Stable | Feature |
|---|---|---|---|
| Docs | [early-access-deploy.md](early-access-deploy.md) | [stable-deploy.md](stable-deploy.md) | this file |
| Playbooks | `clean_install` / `update_release` | same + dedicated NS overrides | `deploy_feature` / `teardown_feature` |
| Catalog | `redhat-operators` | `redhat-operators` | Per-feature CatalogSource |
| OperatorGroup | `targetNamespaces: [app_ns]` | `targetNamespaces: [app_ns]` | `targetNamespaces: [ao-feat-<slug>]` |
| Mode label | `ao.ea.provision/mode=early-access` | `…=stable` | `…=feature` (+ feature slug) |
| DB | Optional persistence | **Persistent required** | Dedicated feature DB NS |

Do **not** point EA/stable playbooks at a feature CatalogSource, and do not
run `make build-deploy-all-remote` on a shared CatalogSource name if you
rely on parallel features.

## AAP Job Template sketch

1. Project: this repo.
2. Credentials: OpenShift API + (optional) vault for registry + PG passwords.
3. JT **AO Feature Deploy**: playbook `playbooks/deploy_feature.yml`; prompt
   or survey for `feature_slug`, `catalog_image`, `ao_channel`,
   `ao_related_image_backend`, `ao_related_image_ui`, `feature_route_host`,
   registry fields.
4. JT **AO Feature Teardown**: playbook `playbooks/teardown_feature.yml`;
   survey `feature_slug` (+ optional DB wipe confirm).

Keep EA JTs on the existing granular / wrapper playbooks unchanged.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| CatalogSource never READY | Missing pull secret in catalog NS; bad `catalog_image`; registry auth |
| `ImagePullBackOff` on operator/app | `registry_pull_secret_enabled` false or wrong credentials; secret not in that NS |
| CSV Pending | Channel mismatch (`ao_channel` vs catalog); InstallPlan Manual |
| Preflight PackageManifest missing | Catalog not READY yet; wrong `catalog_source` / `catalog_ns` |
| EA ensure_operator fails with many Subs | Only **non-feature** duplicates fail; check for unlabeled duplicate EA Subs |
| Two features fight on CRDs | Incompatible operator API versions in personal catalogs |

## Related docs

- [local-run.md](local-run.md) — venv, secrets file, offline tests
- [aap-setup.md](aap-setup.md) — AAP JT wiring for EA path
- Operator `docs/DEVELOPMENT.md` — personal registry / OLM background
