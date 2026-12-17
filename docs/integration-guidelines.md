# Integration Guidelines for rbac-config

## Repository Architecture

This repository defines RBAC (Role-Based Access Control) permissions and roles for Red Hat Hybrid Cloud Console services. It feeds two downstream systems: the **RBAC service** (insights-rbac) for V1 permission enforcement, and **Kessel/SpiceDB** for V2 relationship-based authorization.

**Key directories:**
- `configs/(stage|prod)/permissions/` -- permission definitions per application
- `configs/(stage|prod)/roles/` -- role definitions per application (including external roles)
- `configs/(stage|prod)/schemas/`: KSL sources, generated KSIL JSON modules, and generated SpiceDB ZED
- `_private/configmaps/(stage|prod|fedramp-stage|fedramp-prod)/` -- auto-generated ConfigMaps (never edit manually)
- `schemas/` -- JSON Schema files for validating permissions and roles

## Deployment Pipeline and Promotion Schedule

- **Stage**: Changes promoted every Tuesday
- **Prod**: Changes promoted every Thursday
- Reviews happen the same day as promotions

### Merge-to-Deploy Flow

1. A contributor opens a PR against `master` with changes to `configs/`
2. The **PR workflow** (`.github/workflows/pr.yml`) validates JSON schemas and SpiceDB schemas
3. After merge to `master`, the **master workflow** (`.github/workflows/master.yml`) automatically:
   - Generates V1-only permissions data from KSL schemas
   - Converts configs into Kubernetes ConfigMap templates via `project-kessel/rbac-config-actions/convert-config`
   - Validates generated SpiceDB schemas with `authzed/action-spicedb-validate`
   - Creates an automated PR on the `configmaps-schema` branch with the title `[GitHub] - Automated ConfigMap & Schema Generation`
4. Once the ConfigMap PR is merged, a separate MR must be created in the **app-interface** GitLab repo to bump the `ref` in the `resourceTemplate` for the target namespace, which triggers actual deployment

### Critical Rule: Never Edit Generated Files

The files under `_private/configmaps/` are generated artifacts, not source of truth. The `convert-config` action converts the stage and prod source directories into ConfigMap templates. The repository also contains empty FedRAMP templates with `qontract.recycle: "true"` annotations. Make edits in `configs/`, not in these artifacts.

### RBAC Service Consumption Contract

For each of stage and prod, conversion packages the files in `configs/<env>/roles/` into the `rbac-config` ConfigMap template at `_private/configmaps/<env>/rbac-config.yml`. It packages `configs/<env>/permissions/` into `model-access-permissions.configmap.yml`. Each JSON filename becomes a ConfigMap data key. After the automated generation PR and app-interface deployment described above, the service's [ClowdApp template](https://github.com/project-kessel/insights-rbac/blob/master/deploy/rbac-clowdapp.yml) mounts these ConfigMaps in the service, worker, and separately invoked seed job:

| Default ConfigMap (parameter) | Mount directory | Input |
| --- | --- | --- |
| `rbac-config` (`CONFIG_MAP_NAME`) | `/opt/rbac/rbac/management/role/definitions` | Role JSON files and their `roles` lists |
| `model-access-permissions` (`MODEL_ACCESS_PERMISSIONS`) | `/opt/rbac/rbac/management/role/permissions` | Permission JSON files, with each basename used as its application namespace |

Updating the mounted files alone does not seed the database. When `MIGRATE_AND_SEED_ON_INIT` is true, the [init script](https://github.com/project-kessel/insights-rbac/blob/master/deploy/init-container-setup.sh) runs migrations and plain `manage.py seeds`, which seeds permissions, roles, then groups. The service init defaults to true and worker init to false; deployments can override these values. Separate application-startup seeding flags are disabled in the ClowdApp service and worker. Inspect seed logs to confirm success: the wrapper logs exceptions per seed type.

Roles are matched by immutable `name` in the public tenant. For an existing V1 role, a changed `version` triggers an update of its attributes and access; an unchanged version normally leaves them unchanged, even if the JSON differs. V2 role seeding still runs. Increment the version for every role change in each affected environment, and use `display_name` for a visible rename. Removing a role or permission from input does not by itself guarantee deletion; destructive seeding must be allowed.

Relationship repair is an explicit operator action, not part of normal init or application startup. The separately invoked `seed-roles-perms-groups` job uses `--roles --force-create-relationships`; it is not run automatically by normal init. The command also supports `--force-update-relationships`. These options are mutually exclusive: force-create emits current relationships for unchanged existing roles, while force-update also rebuilds their V1 access. Both require relationship replication to be enabled to emit events, and an event alone does not prove downstream replication succeeded. Check replication health before and after repair.

For the full contract, operational commands, deletion safeguards, and replication details, see [insights-rbac configuration consumption and seeding](https://github.com/project-kessel/insights-rbac/blob/master/docs/configuration-consumption.md).

### Selecting Config Locally

For the insights-rbac full local stack, run `make docker-local-full-up rbac=local rbac-config=<source>` from the service checkout. `upstream` selects the upstream master stage ConfigMap and schema; `local` selects a checkout (default `../rbac-config`) and builds its stage schema; a commit SHA or project-kessel/rbac-config PR URL selects that revision. A local checkout must already contain `_private/configmaps/stage/rbac-config.yml`; editing source JSON alone does not regenerate it. Local preparation extracts its `objects[0].data` entries as role files; the local stack runs migrations and plain seeds. It does not deploy ConfigMaps or automatically apply repair flags. See [source selection](https://github.com/project-kessel/insights-rbac/blob/master/README.md#source-selection) and the service contract for setup details.

## Permission Configuration

### File Naming and Structure

Each application gets one JSON file in `configs/<env>/permissions/` named `<application>.json`. The filename determines the application name in the `<application>:<resource>:<action>` permission triple.

### Permission Schema Rules

- Each top-level key is a **resource type** name
- Each resource contains an array of verb objects
- Allowed verbs: `*`, `read`, `write`, `create`, `update`, `upload`, `delete`, `list`, `link`, `unlink`, `order`, `execute`, `view`, `grant`, `revoke`
- Every permission file must have at least one resource with at least one verb
- Include a wildcard resource `"*"` with verb `"*"` to allow full-access roles to reference `<app>:*:*`

### Permission Dependencies

Use the `requires` field to enforce that one verb requires another for the same resource:
```json
{ "verb": "create", "requires": ["read"] }
```
This causes the RBAC API to reject custom role creation with `app:resource:create` unless `app:resource:read` is also included. The `requires` array may only reference verbs that exist for the same app/resource.

### Permission Descriptions

Add optional `description` fields to verbs for UI display purposes. Rarely used in practice, but when present this documents what a permission means to end users.

## Role Configuration

### Role Schema Rules

Every role requires: `name`, `description`, `system` (boolean), and `version` (integer). A role must have either `access` (with permissions) or `external` (for external tenant mapping), but not both -- enforced by the JSON Schema's `oneOf` constraint.

### Version Bumping

**Always increment the `version` number** when modifying a role. The RBAC service uses the version to detect changes and trigger re-seeding. New roles should start at version 2 (version 1 may not trigger seeding in some edge cases per convention).

### Role Flags

- `platform_default: true` -- role is automatically assigned to the platform default group (all users get these permissions)
- `admin_default: true` -- role is automatically assigned to org admins only
- Both flags default to false if omitted
- `display_name` -- the UI-visible name; if omitted, `name` is used. Use `display_name` when renaming a role to avoid breaking the database key

### Deleting Roles

Removing a role from config does **not** delete it from the database. Contact the RBAC team for actual deletion.

## External Role Integration (OCM Pattern)

External roles bridge RBAC with external tenant systems. They are defined in role files without `access` and instead use the `external` object:
```json
{
  "external": { "id": "ClusterEditor", "tenant": "ocm" }
}
```

- The `tenant` field identifies the external system (currently only `ocm` is used)
- The `id` field is the identifier the external tenant uses to map back to this RBAC role
- External roles can still use `platform_default` and `display_name`
- The OCM roles in `configs/<env>/roles/ocm.json` define seven roles covering cluster editing, provisioning, viewing, org admin, IDP editing, machine pool editing, and autoscaler editing

## Kessel Schema (KSL) Integration

### Schema Source Files

KSL (Kessel Schema Language) source files live in `configs/<env>/schemas/src/*.ksl`. They define relationship-based authorization schemas that compile into SpiceDB-compatible `.zed` files.

The same directories contain generated KSIL (Kessel Schema Intermediate Language) JSON modules compiled alongside the KSL sources. Edit their Starlark sources in [starlark-unified-schema](https://github.com/project-kessel/starlark-unified-schema/tree/main/schema), not the generated JSON directly. `rbac_v1_permissions.json` is a separate gitignored build artifact.

### App Migration Lists

- `migrated_apps.lst` -- apps fully migrated to Kessel V2 authorization (notifications, integrations, rbac, inventory, etc.)
- `hostsonly_apps.lst` -- apps migrated only for host-level permissions (currently empty in both stage and prod)

These lists are consumed by the `generate-v1-only-permissions` tool to determine which app permissions need V1 compatibility shims.

### Permission Mapping Patterns in KSL

Three extension macros from `rbac.ksl` control how permissions are exposed:

1. **`add_v1_based_permission`** -- Maps a V1 permission (`app:resource:verb`) to a V2 permission name. Used when the V2 name differs from V1 naming.
2. **`add_unified_permission`** -- Used when V1 and V2 share the same `app_resource_verb` name. Avoids template conflicts.
3. **`add_contingent_permission`** -- Creates a permission that requires two other permissions to both be granted (intersection). Used for host-scoped permissions that require both inventory access and the specific app permission.

### Stage vs. Prod Schema Parity

Schema inventories can differ between environments. For example, [lightwell.json](../configs/stage/schemas/src/lightwell.json) is a stage-only KSIL module, while `subscriptions.json` is present in [stage](../configs/stage/schemas/src/subscriptions.json) and [prod](../configs/prod/schemas/src/subscriptions.json). Lightwell's permission and role configs are also currently stage-only. The `migrated_apps.lst` may differ between environments. Check both inventories when adding or promoting an app's schema.

## GitHub Action Integrations

### PR Validation Pipeline (`.github/workflows/pr.yml`)

Runs on every PR to `master` with these sequential checks:
1. **JSON Schema validation** via `walbo/validate-json` -- validates all `configs/*/permissions/*.json` against `schemas/permissions.schema` and all `configs/*/roles/*.json` against `schemas/roles.schema` (roles use `strict: false`)
2. **Permission dependency validation** via `project-kessel/rbac-config-actions/validate-permission-dependencies` -- checks `requires` field integrity
3. **V1-only permissions generation** via `project-kessel/rbac-config-actions/generate-v1-only-permissions` -- for both stage and prod
4. **Schema generation and validation** via `project-kessel/rbac-config-actions/validate-schema`
5. **SpiceDB schema validation** via `authzed/action-spicedb-validate` -- validates the generated `.zed` files for both environments

### Master Merge Pipeline (`.github/workflows/master.yml`)

Runs on push to `master`:
1. Generates V1-only permissions for both environments
2. Converts configs to ConfigMaps and generates schemas via `project-kessel/rbac-config-actions/convert-config` (pushes to `configmaps-schema` branch)
3. Validates generated SpiceDB schemas
4. Creates a PR from `configmaps-schema` to `master` using `gh pr create` if changes exist

### Schema Sync Pipeline (`.github/workflows/schema-sync.yml`)

Detects new [starlark-unified-schema](https://github.com/project-kessel/starlark-unified-schema) GitHub Releases and opens a PR that pins `KSIL_SCHEMA_VERSION` and overlays KSIL JSON into `configs/stage/schemas/src/` only. Runs daily and via `workflow_dispatch` (optional `tag` input for a specific release or rollback). Uses `make update-schemas`. Does not regenerate `schema.zed` — that remains the master workflow's job after merge. Prod KSIL is a later copy of named JSON (e.g. `features.json`) when an SP is ready; live clusters still follow Tuesday/Thursday app-interface `ref` bumps.

### Prod Schema Promotion Pipeline (`.github/workflows/promote-schemas-prod.yml`)

Run this workflow manually after a schema has been tested in stage. Provide the exact upstream `starlark-unified-schema` release tag and the required comma-separated `files` input containing the named root-level JSON files to promote (for example, `features.json`). Every requested file must pass the filename checks and be in the reviewed allowlist in the workflow; adding a future provider file requires an explicit workflow review and change.

The workflow downloads the fixed trusted release asset and passes only the requested canonical names to GNU tar for extraction into `configs/prod/schemas/src/`; a missing requested member fails the extraction. It preserves `.ksl` sources and unselected JSON. It creates or updates a bot-created review PR on `master` with the selected files, tag, asset SHA256, and selection validation notes. Reruns use a selection-specific branch and refresh the existing PR rather than leaving stale metadata. The workflow does not auto-merge, deploy, or update `app-interface`; the normal prod schema CI and deployment process remain required.

**Access boundary:** Dispatching this workflow requires repository **Write** access or higher. The YAML `GITHUB_TOKEN` `contents` and `pull-requests` permissions apply only to the workflow job; they do not determine who is allowed to dispatch it.

### External Actions Used

| Action | Purpose |
|--------|---------|
| `project-kessel/rbac-config-actions/validate-permission-dependencies@main` | Validates `requires` field references |
| `project-kessel/rbac-config-actions/generate-v1-only-permissions@main` | Generates V1 compatibility data from KSL |
| `project-kessel/rbac-config-actions/validate-schema@main` | Generates and validates KSL schemas |
| `project-kessel/rbac-config-actions/convert-config@main` | Converts JSON configs to K8s ConfigMaps |
| `authzed/action-spicedb-validate@v1` | Validates SpiceDB `.zed` schema files |
| `walbo/validate-json@v1.1.0` | Validates JSON against JSON Schema |

## Integrations and Notifications as Application Configs

The `integrations` and `notifications` applications are tightly coupled but separately configured:

- `integrations.json` (permissions) defines `endpoints` resource with `read`/`write` verbs
- `notifications.json` (permissions) defines `notifications` (read/write) and `events` (read-only) resources
- The `notifications.json` (roles) bundles both apps: the Notifications administrator gets `notifications:*:*` and `integrations:*:*`, while the viewer gets `notifications:notifications:read` and `integrations:endpoints:read`
- Both apps share the `notifications` namespace in the generated KSIL module `notifications.json` in [stage](../configs/stage/schemas/src/notifications.json) and [prod](../configs/prod/schemas/src/notifications.json)

## Local Development with Makefile

Run `make init` to install Go-based tools (`ksl` and `generate-v1-only-permissions`). Use `make ksl-test-schema-stage` or `make ksl-test-schema-prod` to build test schemas locally before pushing. The generated `rbac_v1_permissions.json` files are gitignored.

To pull a starlark-unified-schema KSIL release into stage (requires the `gh` CLI):

```sh
make update-schemas KSIL_SCHEMA_VERSION=vYYYYMMDD.N
# Optional: SCHEMA_REPO=owner/repo to download from a fork
```

This overlays `*.json` into `configs/stage/schemas/src/` without modifying `.ksl` files or `configs/prod`. When soak/purge is ready, trigger `promote-schemas-prod.yml` with the tested release tag and selected allowlisted `files` to open or update the separate prod PR. After the schema-sync PR is merged, `master.yml` regenerates `schema.zed`; clusters go live on the existing Tuesday/Thursday deploy cadence.

For the controlled prod promotion, use `promote-schemas-prod.yml` with the upstream release tag rather than copying arbitrary contents from stage. After its PR is merged, `master.yml` regenerates the prod `schema.zed`; deployment still requires the normal app-interface `ref` bump.

## Environment Consistency Rules

1. Permission and role files should generally be kept in sync between `stage` and `prod` unless intentionally staging a change
2. Stage serves as the testing ground -- deploy to stage first, then promote to prod
3. FedRAMP environments (`fedramp-stage`, `fedramp-prod`) use separate ConfigMap templates but derive from the same `stage`/`prod` source configs
4. When adding a new application: create both the permissions file and roles file in the same environment, update `migrated_apps.lst` if the app uses Kessel V2, and add a `.ksl` file if schema-level authorization is needed
