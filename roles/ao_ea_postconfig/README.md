# ao_ea_postconfig

Make script nodes effective on the early-access Automation Orchestrator
worker. Job Template: `ea-postconfig`.

## Chosen method

When Execution Plane is enabled, the operator updates `{ao_name}-worker`
(sets `APP_EP_API_URL`, and on newer builds also
`APP_SCRIPT_NODES_ENABLED`). That opt-in is not a public
`AutomationOrchestrator` CR field. The reconciler reads
`{ao_name}-admin-settings` (`ENABLE_EXECUTION_PLANE=true`) and
SSA-applies worker env.

Syntara still requires `APP_SCRIPT_NODES_ENABLED=true` for Script node
activities. Early-access operator CSVs often omit that env, so this role
also writes `APP_SCRIPT_NODES_ENABLED=true` into the same admin-settings
ConfigMap (backend/worker `envFrom`) and restarts those Deployments so
pods pick it up. It does **not** patch worker container env directly
(operator SSA would revert that).

Success requires both:

- EP wired: `APP_EP_API_URL` set on the worker (or operator-set
  `APP_SCRIPT_NODES_ENABLED` on the Deploy env)
- App gate on: `APP_SCRIPT_NODES_ENABLED=true` on the worker Deploy env
  **or** on `{ao_name}-admin-settings`

With `script_nodes_enabled=true` (default), earlier playbooks prepare EP:

- `ea-ensure-db` — PG role/database `execution_plane`
- `ea-ensure-secrets` — Secret `{ao_name}-execution-plane-database`

This role then:

1. Detects whether EP is already wired and whether the script gate is on.
2. If a live CR field `spec.executionPlane` exists, sets `enabled: true`
   (forward-compatible; current CRD has no such field).
3. Ensures `{ao_name}-admin-settings` has `ENABLE_EXECUTION_PLANE=true`
   and `APP_SCRIPT_NODES_ENABLED=true` when Secret
   `{ao_name}-execution-plane-database` is present with
   `database` / `username` / `password`.
4. Restarts backend + worker when the script gate was missing so
   `envFrom` is loaded.
5. Waits for the reconciler to set `APP_EP_API_URL` when needed.
6. Otherwise **fails** with a clear message.

## Skip

`script_nodes_enabled=false` is a no-op: `script_nodes_effective=false`,
no cluster mutation. Pass the same flag on ensure_db / ensure_secrets to
skip creating the EP role and Secret.

## Verification

```bash
oc get cm "$ao_name"-admin-settings -n "$app_ns" -o yaml
oc exec -n "$app_ns" deploy/"$ao_name"-worker -- printenv APP_SCRIPT_NODES_ENABLED APP_EP_API_URL
oc get deploy -n "$app_ns" | grep execution-plane
```
