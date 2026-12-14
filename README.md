# Interstorm PRO Plugin Marketplace Catalog

This repository is the public plugin marketplace catalog for **Interstorm PRO**.

The Interstorm PRO API reads `catalog/plugins.json` and shows the entries in the
admin marketplace UI. Plugin developers publish by opening pull requests that
add or update a plugin entry.

## Catalog file

- Path: `catalog/plugins.json`
- Format: JSON, `schema_version: 1`
- Per-plugin artifact URLs:
  - `manifest_tar_gz_url` — required.
  - `backend_tar_gz_url`, `frontend_tar_gz_url`, `migrations_tar_gz_url` — optional,
    include when your plugin ships that surface.
  - `mcp_tar_gz_url`, `skills_tar_gz_url` — optional, include when your plugin's
    manifest declares an `mcp` / `skills` section.

## Publishing (PR-based)

1. Build your plugin and publish a GitHub Release in its repository
   (`InterstormPRO/interstorm-plugin-*`) with the artifact `.tar.gz` assets.
2. Keep artifact URLs immutable (release assets, not moving branches).
3. Add or update the plugin entry in `catalog/plugins.json`.
4. Open a pull request to this repository.
5. After merge, the plugin appears in the Interstorm PRO marketplace UI automatically.

## Catalog

The catalog lists the Interstorm PRO plugin suite: checklist, bdd, github,
gitlab, webhook, time-logging, smtp, dashboard. Their artifact URLs point to the
`InterstormPRO/interstorm-plugin-*` repositories; release assets must be published
there for install to succeed.

## License

Apache License 2.0 — see `LICENSE`.
