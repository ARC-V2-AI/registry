# ARC-V2 Registry

The official catalog of installable ARC V2 services, maintained by the `ARC-V2-AI` organization. ARC Core Forge reads this catalog at install and update time; the installer and Core CLI do not maintain separate lists of official service IDs.

## Published endpoint and branch

The canonical catalog is published from the repository's `main` branch:

```text
https://raw.githubusercontent.com/ARC-V2-AI/registry/main/registry.json
```

The repository currently has both `main` and `master` branches, which point at the same tree. **Use `main` for all consumer URLs and future development.** Keep `master` only as a temporary compatibility branch until it can be retired deliberately.

## Repository layout

```text
registry/
├── registry.json
└── schemas/
    ├── registry.schema.json
    ├── service-entry.schema.json
    └── service.schema.json
```

## Registry contract

The document has `schema_version` and a `services` map. Each key is the unique service ID declared by the referenced repository in `[tool.arc.service].id`.

A service entry contains:
- `repository`: HTTPS URL to an ARC-V2-AI-owned GitHub repository.
- `ref`: a branch, tag or valid Git reference used by Forge to resolve the source. Prefer immutable version tags for stable release services; use a branch only when the catalog explicitly intends a development channel.
- `metadata`: a registry copy of the service's ARC contract.

Forge validates repository ownership and URL shape, checks the registry metadata against the checked-out `pyproject.toml`, and rejects ID or metadata drift. It resolves missing service dependencies recursively in dependency-first order, asks for approval before installing additional services, and records the resolved source commit in `~/arc/arc.lock`.

## Current services

| ID | Repository | Published ref | Role |
|---|---|---|---|
| `inference-runtime` | [inference-runtime](https://github.com/ARC-V2-AI/inference-runtime) | `v0.5.2` | Local inference HTTP service; NVIDIA/CUDA build requirements are declared by its package metadata. |
| `memory` | [memory](https://github.com/ARC-V2-AI/memory) | `main` | Persistent identity, directives, knowledge and experience with a local HTTP API. |

The Runtime's ref is pinned to the current published release to avoid silently tracking moving branch code. Memory is currently published as a repository service without a separate version tag in this catalog; change it to a release tag after its tagged release exists. The Runtime's CUDA system dependencies are intentionally preserved as currently declared.

## Adding or updating a service

1. Confirm the service repository is owned by `ARC-V2-AI` and its package builds.
2. Check `[tool.arc.service]` in the service's `pyproject.toml`.
3. Select a published release tag for a stable install or a branch for an explicitly development-tracking entry.
4. Add or update the registry entry and mirror all required service metadata.
5. Validate `registry.json` against `schemas/registry.schema.json` and validate the service metadata against `schemas/service.schema.json`.
6. Check dependency IDs and dependency cycles against the complete catalog.
7. Test a fresh Forge install and an update in a disposable ARC runtime.
8. Open a PR; do not publish mismatched metadata or an unavailable ref.

Example:

```json
{
  "services": {
    "some-service": {
      "repository": "https://github.com/ARC-V2-AI/some-service.git",
      "ref": "v1.2.3",
      "metadata": {
        "module": "some_service.service",
        "name": "Some ARC Service",
        "description": "What the service provides",
        "restart": "on-failure",
        "health": "restart",
        "depends": [],
        "system_dependencies": []
      }
    }
  }
}
```

## Release coordination

For a tagged service release:
1. Merge the service implementation and tests.
2. Bump the package version and publish the matching `vX.Y.Z` release/tag.
3. Verify that the tag resolves to the intended commit and that the package metadata at that ref matches the catalog.
4. Update this Registry entry's `ref` to the tag.
5. Test `arc update` against an existing lock and `arc install <service-id>` on a clean environment.

Forge records the resolved commit SHA in the lock file. The registry tag is the intended release selector; the lock commit is the actual source revision resolved for that installation.

## Validation

The schemas use JSON Schema Draft 2020-12. The service ID pattern is lowercase and stable; repository URLs must use HTTPS and point to the ARC-V2-AI organization. Registry metadata is strict: undeclared fields and metadata drift should be rejected.

## Related projects

- [ARC V2 Core / Forge](https://github.com/ARC-V2-AI/core) — registry consumer and dependency installer.
- [ARCI Installer](https://github.com/ARC-V2-AI/installer) — bootstrap and catalog selection through Core.
- [Inference Runtime](https://github.com/ARC-V2-AI/inference-runtime) — inference service contract.
- [ARC Memory](https://github.com/ARC-V2-AI/memory) — memory service contract.
- [ARC V2 Docs](https://arc-v2-ai.github.io/ARC-V2-Docs/) — ecosystem documentation.

## Maintenance

Keep entries accurate and reviewed. Registry changes affect new installs and updates, so avoid moving refs without release notes and test coverage. Use pull requests for catalog changes and review source ownership, service IDs, dependency edges, system requirements, and ref availability before merging.
