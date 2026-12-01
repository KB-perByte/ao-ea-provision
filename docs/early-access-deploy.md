# Early-access deploy

Dedicated runbook for the **early-access** Automation Orchestrator stack on
OpenShift.

| Concern | Policy |
|---|---|
| OLM channel | `early-access` (`-e ao_channel=early-access`) |
| Catalog | Marketplace `redhat-operators` (default) |
| Operator scope | **Namespace-scoped** OperatorGroup → `app_ns` only |
| DB | **Optional persistence** — keeping the PVC is fine; full wipe is allowed when you intentionally destroy |
| Isolation | Separate from `stable` and every `feature` stack via labels + namespaces |

## Isolation model

```text
operator_ns  (Subscription + OperatorGroup targetNamespaces=[app_ns])
app_ns       (AutomationOrchestrator CR + workloads)
db_ns        (BYO PostgreSQL StatefulSet + PVC)
```

Labels applied to operator NS / OperatorGroup / Subscription / CR:

```yaml
ao.ea.provision/mode: early-access
```

Do **not** reuse the same `operator_ns` / `app_ns` / `db_ns` as a stable or
feature install if you want them side-by-side.

### Recommended namespaces (coexist with stable + features)

| Var | Example |
|---|---|
| `app_ns` | `ao-early-access` (or keep existing `syntarogation-ao`) |
| `db_ns` | `ao-early-access-db` |
| `operator_ns` | `ao-early-access-operator` (or legacy `automation-orchestrator-operator-system`) |
| `operator_subscription_name` | `ao-early-access-sub` (or legacy name) |
| `route_host` | your EA Route host |

Inventory may still use the historical OpenShift-instance names; override with
`-e` when co-locating modes on one cluster.

## Database policy

Early-access does **not** require a long-lived DB:

- Default playbooks **never delete** the PVC on weekly paths (`teardown_app`,
  `update_release`, `clean_install`).
- Keeping `db_ns` + PVC across weekly app wipes is **supported and fine**.
- When you want a throwaway EA environment, use full destroy:

```bash
ansible-playbook playbooks/teardown_full.yml \
  -e @secrets/local.extra_vars.yml \
  -e destroy_confirm=DESTROY-AO-AND-DB
```

## Deploy

```bash
EX="-e @secrets/local.extra_vars.yml"

# Fresh / empty target
ansible-playbook playbooks/clean_install.yml $EX -e ao_channel=early-access

# In-place channel / CSV refresh (keeps DB PVC + CR)
ansible-playbook playbooks/update_release.yml $EX -e ao_channel=early-access

# Optional weekly app wipe, keep DB
ansible-playbook playbooks/teardown_app.yml $EX
ansible-playbook playbooks/update_release.yml $EX -e ao_channel=early-access
```

Granular JT order: see [aap-setup.md](aap-setup.md) and
[ao-workflow.md](ao-workflow.md).

## Verify

```bash
oc get subscription,csv,operatorgroup -n "$operator_ns"
oc get operatorgroup -n "$operator_ns" -o yaml | grep -A2 targetNamespaces
# expect only app_ns — never an empty AllNamespaces spec

oc get automationorchestrator -n "$app_ns"
oc get pvc -n "$db_ns"
```

## Related

- [stable-deploy.md](stable-deploy.md) — persistent DB required
- [feature-branch-deploy.md](feature-branch-deploy.md) — fully isolated local builds
- [local-run.md](local-run.md) — laptop secrets / offline tests
