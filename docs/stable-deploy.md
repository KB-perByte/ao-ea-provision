# Stable deploy

Dedicated runbook for the **stable** Automation Orchestrator stack on
OpenShift.

| Concern | Policy |
|---|---|
| OLM channel | `stable` (`-e ao_channel=stable`) |
| Catalog | Marketplace `redhat-operators` (default) |
| Operator scope | **Namespace-scoped** OperatorGroup → `app_ns` only |
| DB | **Persistent required** — never wipe `db_ns` / PVC for this mode |
| Isolation | Separate from `early-access` and every `feature` stack via labels + namespaces |

## Isolation model

```text
operator_ns  (Subscription + OperatorGroup targetNamespaces=[app_ns])
app_ns       (AutomationOrchestrator CR + workloads)
db_ns        (persistent BYO PostgreSQL — keep forever for this mode)
```

Labels:

```yaml
ao.ea.provision/mode: stable
```

### Recommended namespaces (coexist with early-access + features)

Use **different** namespaces from early-access — do not flip the same
Subscription between `early-access` and `stable` if you need both live.

| Var | Example |
|---|---|
| `app_ns` | `ao-stable` |
| `db_ns` | `ao-stable-db` |
| `operator_ns` | `ao-stable-operator` |
| `operator_subscription_name` | `ao-stable-sub` |
| `route_host` | your stable Route host |
| `pg_service_host` | `ao-postgres.ao-stable-db.svc` |

Example extra-vars fragment:

```yaml
ao_channel: stable
app_ns: ao-stable
db_ns: ao-stable-db
operator_ns: ao-stable-operator
operator_subscription_name: ao-stable-sub
pg_service_host: ao-postgres.ao-stable-db.svc
route_host: ao-stable.apps.your.cluster
```

## Database policy (persistent)

Stable assumes the orchestrator / temporal / execution_plane databases and
PVC outlive app teardowns and channel reconciles.

| Action | Allowed? |
|---|---|
| `teardown_app.yml` (delete CR, keep DB) | Yes |
| `update_release.yml` / `clean_install.yml` (never delete PVC) | Yes |
| `teardown_full.yml` / destroy DB PVC | **No for normal operations** — only break-glass with explicit confirm, and understand you are destroying the stable datastore |

Weekly / release flow should always keep `db_ns` Bound.

## Deploy

```bash
EX="-e @secrets/local.extra_vars.yml"

# Prefer dedicated stable namespaces via -e or a stable-specific secrets file
ansible-playbook playbooks/clean_install.yml $EX \
  -e ao_channel=stable \
  -e app_ns=ao-stable \
  -e db_ns=ao-stable-db \
  -e operator_ns=ao-stable-operator \
  -e operator_subscription_name=ao-stable-sub \
  -e pg_service_host=ao-postgres.ao-stable-db.svc \
  -e route_host=ao-stable.apps.your.cluster

# Later releases (keep persistent DB + CR)
ansible-playbook playbooks/update_release.yml $EX \
  -e ao_channel=stable \
  -e app_ns=ao-stable \
  -e db_ns=ao-stable-db \
  -e operator_ns=ao-stable-operator \
  -e operator_subscription_name=ao-stable-sub \
  -e pg_service_host=ao-postgres.ao-stable-db.svc \
  -e route_host=ao-stable.apps.your.cluster
```

Optional app-only wipe (DB stays):

```bash
ansible-playbook playbooks/teardown_app.yml $EX -e app_ns=ao-stable
ansible-playbook playbooks/update_release.yml $EX -e ao_channel=stable # …same NS overrides
```

## Verify

```bash
oc get subscription,csv,operatorgroup -n ao-stable-operator
oc get operatorgroup -n ao-stable-operator -o yaml | grep -A2 targetNamespaces
# expect targetNamespaces: [ao-stable]

oc get pvc -n ao-stable-db
# expect Bound — this is the durable store for stable
```

## Related

- [early-access-deploy.md](early-access-deploy.md) — EA; DB persistence optional
- [feature-branch-deploy.md](feature-branch-deploy.md) — most isolated (local images)
- [aap-setup.md](aap-setup.md) — Job Templates
