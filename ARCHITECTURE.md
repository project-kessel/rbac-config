# RBAC configuration architecture

This repository supplies two related authorization paths: tenant role and
permission seeding in [insights-rbac](https://github.com/project-kessel/insights-rbac),
and Kessel V2 relationship-based authorization in SpiceDB. The editable inputs
are environment-specific; generated artifacts are not the source of truth.

## Configuration and schema pipelines

```mermaid
flowchart TD
    P[Permission JSON per environment] --> V[PR validation]
    R[Role JSON per environment] --> V
    V --> M[Merge source PR to master]
    M --> C[Master workflow: kubectl ConfigMap templates]
    C --> A[Automated ConfigMap and schema PR]
    A --> AM[Merge automated PR]
    AM --> I[app-interface ref bump MR and deployment]
    I --> S[insights-rbac reads ConfigMaps]
    S --> DB[Seed roles and permissions in tenant databases]

    U[Upstream Starlark sources and release] --> SYNC[Stage schema sync PR]
    SYNC --> STAGE[Stage KSIL JSON modules]
    STAGE --> SOAK[Stage validation]
    SOAK --> PROMOTE[Manual prod promotion review PR]
    U --> PROMOTE
    PROMOTE --> PROD[Selected prod KSIL JSON modules]
    K[Hand-authored KSL per environment] --> COMP[ksl compiler]
    STAGE --> COMP
    PROD --> COMP
    P --> GEN[generate-v1-only-permissions]
    L[Migration lists per environment] --> GEN
    GEN --> VP[Generated V1-only permissions JSON]
    VP --> COMP
    COMP --> Z[Generated schema.zed]
    Z --> CHECK[SpiceDB schema validation in CI]
    CHECK --> A
    AM --> CONSUME[Downstream schema deployment]
    CONSUME --> SPICE[SpiceDB authorization schema]
```

The diagram combines PR validation and post-merge generation; it does not mean a
source PR deploys either path. The [PR workflow](.github/workflows/pr.yml)
validates permission and role JSON, role name uniqueness, permission
dependencies, and both generated SpiceDB schemas. The
[master workflow](.github/workflows/master.yml) uses `kubectl` to generate
stage and prod ConfigMap templates and compiles and validates both schemas.
It opens the `configmaps-schema` automated PR when generated changes exist.
That PR must be merged before the separate
[app-interface ref bump](docs/integration-guidelines.md#merge-to-deploy-flow)
deploys the ConfigMaps. The generated schema is made available for downstream
schema deployment; the ConfigMap ref bump is not itself a SpiceDB schema write.

The RBAC service seeds tenant databases from the deployed role and permission
configs. For role edits, increment `version` to trigger re-seeding; new roles
start at version 2 or higher. Keep `name` stable and use `display_name` for a
rename. Removing a role from config does not delete its database record. See
the [database guidance](docs/database-guidelines.md) for seeding details.

## Schema inputs and tools

- [`configs/<env>/schemas/src/*.ksl`](configs/stage/schemas/src/) contains
  hand-authored KSL. `rbac.ksl` supplies core types and permission macros;
  other modules add resource types and permissions.
- KSIL JSON modules in the same directories are generated from
  [starlark-unified-schema](https://github.com/project-kessel/starlark-unified-schema/tree/main/schema).
  Edit the upstream Starlark, not the generated JSON here.
- `generate-v1-only-permissions` reads each environment's permissions and
  `migrated_apps.lst` and `hostsonly_apps.lst`, producing the gitignored
  `src/rbac_v1_permissions.json` compatibility input. These lists describe app
  migration for generation, not a count of source modules.
- `ksl` compiles the KSL files, KSIL modules, and generated V1 input into
  SpiceDB `schema.zed`. CI validates that output with
  `authzed/action-spicedb-validate`. Never edit `schema.zed` or the generated
  V1 input manually.

The [Makefile](Makefile) pins the Go tools installed by `make init`. For local
validation use `make ksl-test-schema-stage` and `make ksl-test-schema-prod`;
they compile to `_private/test-schema/`. Do not run the non-test schema targets
locally because they overwrite committed `schema.zed` files. See the
[testing guidance](docs/testing-guidelines.md) for validation and prerequisites.

## Migration inventory

Snapshot of tracked files at this revision; inspect both
[stage](configs/stage/schemas/src/) and [prod](configs/prod/schemas/src/)
before making changes because migration proceeds independently by environment.

| Source | Stage | Prod |
|--------|-------|------|
| Hand-authored KSL | `export.ksl`, `hbi.ksl`, `kessel.ksl`, `rbac.ksl` | Same four files |
| Generated KSIL JSON | `advisor.json`, `automation_analytics.json`, `compliance.json`, `config_manager.json`, `content_sources.json`, `features.json`, `lightwell.json`, `malware.json`, `notifications.json`, `patch.json`, `playbook_dispatcher.json`, `remediations.json`, `ros.json`, `subscriptions.json`, `vulnerability.json` | Same, except `features.json` and `lightwell.json` are absent |

`export.ksl` defines an export permission, `hbi.ksl` defines host-related
relations, `kessel.ksl` defines lock types, and `rbac.ksl` provides core RBAC
types and macros. Both `hostsonly_apps.lst` files are currently empty;
`lightwell` appears only in the stage `migrated_apps.lst`, while `export` is
listed in both. Presence of a KSIL module alone does not establish an app's
migration status. The gitignored V1 permissions artifact is not a KSIL module
in this inventory.

## Promotion and deployment

Changes are stage-first. Stage reviews and deployments are normally Tuesday,
prod Thursday. Environments may intentionally diverge. The
[schema sync workflow](.github/workflows/schema-sync.yml) overlays an upstream
KSIL release into stage and opens a PR. After stage validation, the manual
[prod promotion workflow](.github/workflows/promote-schemas-prod.yml) opens or
updates a separate review PR for selected allowlisted files from the tested
release. It does not merge, deploy, or update app-interface. Normal CI, the
generated-artifact PR, and deployment steps still apply. See
[integration guidance](docs/integration-guidelines.md)
for release selection, access requirements, and the complete promotion flow.
