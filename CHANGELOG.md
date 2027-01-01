# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Host egress firewall (`firewall/configure`): nftables `inet mem_egress`, logs only until enforced
- `TRAEFIK_HOSTS` in `memory/.env.example` lists only the reverse proxies' DMZ VLAN addresses
- `TRAEFIK_HOSTS` in `memory/.env.example` adds the proxies' DMZ VLAN addresses to the Servers ones
### Added
- `Repo: Update egress ranges` workflow refreshes GitHub and Cloudflare egress ranges daily
- `./update` and memory-update.timer pull the repo and images hourly at UPDATE_MINUTE (#24)
### Fixed
- git-backup: retry a failed backup round once after BACKUP_RETRY_SECONDS (default 30)
- Set persist-credentials on checkout steps and fix zizmor findings
- ./install reindexes full-text only with a 300 s cap, so a blocked embedding download cannot hang it
### Changed
- All containers use `restart: always` instead of `unless-stopped`, so they come back after a reboot
- git-backup image is published to ghcr.io/credfeto/memory-git-backup so watchtower can update it
- Use the shared commit action, not git-auto-commit-action, in the update egress ranges workflow
- Egress ranges workflow also runs when .github/actions/commit changes - issue #13
- git-backup image pins its git and openssh-client package versions
### Deprecated
### Removed
- Removed unused .NET global.json and template solution - issue #4
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.3] - 2026-11-04
### Changed
- SDK - Updated DotNet SDK to 11.0.100-rc.3.26522.148

## [0.0.2] - 2026-10-31
### Security
- Memory stack uses host networking with firewalld rules so only Traefik hosts reach its ports
- Traefik example authenticates each memory space with its own bearer token instead of basic auth
### Fixed
- Wiki serves the notes repo at /wiki; a relative `dir` path resolved to the non-existent /wiki/dir
### Changed
- Memory stack publishes ports for Traefik on separate hosts instead of using Docker labels
- SDK - Updated DotNet SDK to 10.0.403

## [0.0.1] - 2026-10-31
### Added
- Shared agent memory stack: per-space Basic Memory MCP servers, Gollum wiki and git backup sidecar
### Changed
- SDK - Updated DotNet SDK to 10.0.403

## [0.0.0] - Project created