# Runbook — GitOps-First Operations

The repo now has exactly three owners, visible from any file's path:
`infrastructure/` = OpenTofu (human-run), `bootstrap/` = Ansible (runs ~once
per cluster life), everything under `platform/` and `services/` = Argo CD
(continuous). There is no `deploy` command anymore: **merged == deployed**.

## 0. One-time setup before first bootstrap

### Repo pointer
The repo of record is **GitHub**
(`https://github.com/salishseawolf/k3s-service-cluster.git`). Changes land
there by PR, and Argo pulls from it. In-cluster Gitea is not in the GitOps
path, which keeps Gitea an ordinary app and lets a dead cluster rebuild
without its own Gitea existing first. The URL appears in the root apps, the
appset, and `bootstrap/ansible/mise.toml` (`ARGOCD_REPO_URL`); keep them in
sync if the repo ever moves.

### The single domain file
`platform/argocd/root/cluster-values.yaml` is the only file in the repo that
names the domain. Set `domain:` and the gitea `autoDiscoverUrl` host there.
Rebrand or domain cutover = a one-file PR.

### Vault items (1Password) — create/verify before bootstrap
| Item | Fields | Notes |
|---|---|---|
| ArgoCD Github Token | `username`, `password` | read-only PAT for the GitHub repo Argo tracks |
| Gitea Secrets | `password`, `db_password`, `internal_token`, `secret_key`, `jwt_secret`, `oidc_key`, `oidc_secret`, `actions_token`, `admin_user`, `admin_password` | **oidc_key=** OIDC client ID (use `gitea`), **oidc_secret=** OIDC client secret, **actions_token=** runner registration token, **admin_user/admin_password=** Gitea admin login (no longer the db password) |
| Homarr Secrets | `password`, `oidc_client`, `oidc_secret` | `password` doubles as its db password (basic-auth) |
| Paperless Secrets | `secret_key`, `db_password`, `oidc_client`, `oidc_secret` | |
| Outline Secrets | `db_password`, `secret_key`, `utils_secret`, `oidc_client`, `oidc_secret`, `redis_password` | `db_password` and `redis_password` alphanumeric (spliced into URLs); `db_password` is also consumed by bootstrap secret_zero for `outline-db-user-auth`. Agent users and API keys: docs/OUTLINE-WIKI.md step 10 |
| Kimai Secrets | `app-secret`, `admin-password`, `mailer-url`, `mariadb-password`, `mariadb-root-password` | **mariadb-password** must be alphanumeric (spliced into `DATABASE_URL` unescaped); it is Kimai's user in the shared MariaDB. **mariadb-root-password** is unused since 2026-10-19. **admin-password** = break-glass `admin` login. **mailer-url** = `smtps://resend:<api-key>@smtp.resend.com:2465` |
| Kimai SAML Signing | `certificate`, `private_key` | SAML signing pair (10y self-signed). identity builds Authentik's `kimai-saml` key pair from both; kimai reads only `certificate` and pins it. Rotate = new pair in 1P, then restart authentik + kimai |
| MariaDB Secrets | `root_password`, `dump_password` | shared MariaDB (`services/mariadb/app`); `[A-Za-z0-9_]` only (the provisioning Job splices them into SQL). MariaDB reads `root_password` only on first start |
| Resend.com SMTP | `password`, `username`, `host`, `port number` | shared SMTP login: Authentik email (2465, implicit TLS) and Alertmanager alert email (reads `password` only; its config sets `smtp.resend.com:2587`, STARTTLS, because prometheus-operator v0.89 rejects `force_implicit_tls`). Never 465 or 25: Hetzner blocks them outbound |
| VolSync B2 &lt;pvc&gt; (×8: gitea-data, paperless-data, paperless-media, kimai-data, outline-data, loki-data, mariadb-dump, ferry-demo-backups; copyparty-data is history only, removed 2026-12-07; kimai-db-dump is history only, pre-2026-10-19) | `RESTIC_REPOSITORY`, `RESTIC_PASSWORD`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | restic env verbatim, one item **per PVC** (repos must not be shared).<br>`RESTIC_REPOSITORY` = `s3:https://s3.us-west-004.backblazeb2.com/k3s-service-cluster/volsync/<ns>/<pvc>` |
| Authentik Deployment Secrets | `secret_key`, `db_password`, `bootstrap_email`, `bootstrap_password` | verify |
| SeaweedFS Secrets | `db_password`, `backup_access_key`, `backup_secret_key` | verify |
| CNPG B2 ferry-demo | `s3_key_id`, `s3_application_key` | B2 key limited to `cnpg/ferry-demo/`: ferry-demo-db's WAL archive and base backups (Barman Cloud plugin, `services/ferry-demo/app/templates/barman.yaml`) |
| WSDOT Traveler API | `access_code` | WSDOT Traveler API access code; ferry-demo's server polls WSF with it (`ferry-demo-wsdot` Secret) |
| Gatus Secrets | `password` | doubles as its db password |
| Umami Secrets | `db_password`, `app_secret` | `app_secret` is Umami's `APP_SECRET` hashing key; `db_password` is also consumed by bootstrap secret_zero for `umami-db-user-auth` |
| StepCA Secrets | `ca_password`, `provisioner_password`, `root_ca_crt`, `intermediate_ca_crt`, `intermediate_ca_key`, `ca_json`, `defaults_json`, `ssh_host_ca_key`, `ssh_user_ca_key` | consumed by bootstrap secret_zero |
| Cloudflare DNS Challenge | `password` (API token), `domain`, `zone_id`, `email` | issuer reads key `password` |
| Redis Password | `password` | alphanumeric only (embeds in redis:// URLs) |

## 1. Fresh deployment (also the disaster-recovery procedure)

```
tofu -chdir=infrastructure/tofu apply     # or step 1 of:
mise run bootstrap                        # tofu + K3s + 1P Connect +
                                          #   secret zero + Argo CD
kubectl -n argocd get applications -w     # watch the cascade
```

Bootstrap Ansible does exactly four things beyond K3s itself: installs
1Password Connect+Operator (the helm values carry the Connect credential —
this IS secret-zero delivery), creates the typed secrets the operator cannot
emit (CNPG `kubernetes.io/basic-auth` ×7, step-ca `smallstep.com/*` ×5 —
see `bootstrap/ansible/roles/secret_zero/`), installs Argo CD, and applies
`platform/argocd/root/`. Everything after that is the reconciler:

| Wave | Apps | Gate |
|---|---|---|
| 0 | argocd (self), cert-manager-crd, cnpg-operator | operator health |
| 10 | cert-manager-config, step-ca, database, redis | CNPG cluster healthy |
| 20 | seaweedfs, identity | filer + authentik up |
| 30 | seaweedfs-csi, volsync | **PVC canary Job must bind+mount a real volume** |
| 40 | services ApplicationSet (everything else) | — |

If wave 30's canary fails, wave 40 never starts: no consumer ever deploys
against broken storage.

## 2. Cutover from the live cluster (one-time)

The live cluster keeps running from its current state throughout; Argo
*adopts* rather than recreates wherever possible.

1. Complete §0 (vault items, repo pointer, cluster-values).
2. Run `mise run //bootstrap/ansible:deploy` against the LIVE cluster —
   idempotent for K3s/1P; adds secret_zero + Argo CD.
3. kubectl-applied services (redis, copyparty, paperless, homarr,
   gitea-actions, seaweedfs, seaweedfs-csi, gatus, database CRs):
   ServerSideApply adoption is automatic — Argo takes ownership on first
   sync. Watch for immaterial diffs (field-manager churn) on first pass.
4. Helm-deployed services (identity, gitea, cert-manager, step-ca):
   `helm uninstall <release> --keep-history` per service, then let the wave
   sync. **PVCs and CNPG volumes survive** (Prune=false everywhere, and helm
   uninstall does not delete PVCs). Do identity in a quiet window — sessions
   drop while authentik restarts.
5. Outpost switch: copyparty + seaweedfs-filer move from manual outpost
   Deployments to authentik-managed (`ak-outpost-*` services). The blueprint
   creates the new outposts; delete the old Deployments/Secrets after the
   IngressRoutes go green.
6. Gitea OAuth: the auth source now registers via chart values
   (cluster-values.yaml). Delete the old CLI-registered source in Gitea
   admin if it duplicates.

## 3. Day-2 operations

- **Change anything**: PR → CI validates (helm template + kubeconform +
  kube-linter + gitleaks) → merge → Argo converges. The Argo diff is the
  review surface.
- **Add a service**: `mkdir services/<name>/app` with the standard anatomy
  (namespace w/ PSA labels, networkpolicy, onepassworditems, workload,
  ingressroute). The ApplicationSet discovers it. See docs/MIGRATION.md.
- **Rotate a secret**: rotate in 1Password; the operator re-syncs; restart
  consumers if they don't hot-reload. Nothing in git changes.
- **Upgrade Argo**: PR against `platform/argocd/self/Chart.yaml`.
- **Never** move CNPG storage onto `seaweedfs-storage`: the filer's metadata
  lives in CNPG. That cycle makes fresh deploys unbootstrappable — the
  two-StorageClass split is the acyclicity of the storage graph.

### Backup key for a new PVC (VolSync to B2)

Every backed-up PVC gets its own B2 application key, limited to its own
prefix in the `k3s-service-cluster` bucket, and its own `VolSync B2 <pvc>`
item. No key is shared, so a leaked key exposes one service's backups only.
Write the `ReplicationSource` first (copy
`services/kimai/app/templates/volsync.yaml`).

```bash
# 1. Authorize as the account admin key (op://Personal/Backblaze: app_key_id + its key)
b2 account authorize

# 2. (Optional) see the existing VolSync keys, their prefixes and capabilities
b2 key list

# 3. Create the scoped key. Prints keyId + applicationKey ONCE: copy both now.
b2 key create --bucket k3s-service-cluster --name-prefix volsync/<ns> \
  VolSync-<pvc> deleteFiles,listBuckets,listFiles,readFiles,writeFiles

# 4. Don't leave the admin key cached in ~/.config/b2
b2 account clear
```

Restic reads, lists and writes its repository, and needs `deleteFiles` for
the weekly prune. `--name-prefix` is a plain string match, so `volsync/<ns>/`
(trailing slash) is the tighter form if another namespace could share the
prefix.

Then create `VolSync B2 <pvc>` in the `K3s Service Cluster` vault, with field
labels exactly as below (the operator turns labels into the Secret keys
restic reads):

| Field | Value |
|---|---|
| `RESTIC_REPOSITORY` | `s3:https://s3.us-west-004.backblazeb2.com/k3s-service-cluster/volsync/<ns>/<pvc>` |
| `RESTIC_PASSWORD` | new random value (`openssl rand -hex 32`); encrypts the repo, so losing it loses the backups |
| `AWS_ACCESS_KEY_ID` | the new `keyId` |
| `AWS_SECRET_ACCESS_KEY` | the new `applicationKey` |

## 4. Known residue (deliberate)

- `bootstrap/ansible/roles/secret_zero/` exists because the 1P Operator
  emits only Opaque secrets. Adopting External Secrets Operator (1Password
  provider, typed secrets + templating) would shrink it to just the Connect
  credential — worth it if the residue ever grows.
- CNPG barman-cloud plugin enabled via ObjectStore CRD; daily backups to B2
  with 30d retention; instances at 3 for HA.
- Forward-auth on Gatus/Homarr blocks non-browser API clients; join the
  `internal` group before edge auth locks you out.
