# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.0] - 2026-12-16

### Added
- **MCP Prompts**: 7 pre-built workflow templates (Morning Situation Report, Investigate Outage, Capacity Planning Review, Change Impact Assessment, Weekly Executive Summary, Alert Noise Audit, Monitoring Coverage Check)
- **Composite Operations**: 5 smart tools that chain multiple API calls (`investigate_server`, `compare_servers`, `audit_monitoring_coverage`, `generate_incident_timeline`, `find_flapping_servers`)
- **MCP Resources**: 4 live data feeds (`fortimonitor://outages/active`, `fortimonitor://health/summary`, `fortimonitor://maintenance/upcoming`, `fortimonitor://alerts/recent`)
- **Webhook Receiver**: Embedded HTTP listener for FortiMonitor outbound webhooks with event storage and query tools
- **Versioning**: CHANGELOG.md and semantic versioning
- **License Utilization**: Tool for tracking addon usage vs. entitlements

### Changed
- CI runs the test suite on every push and pull request (`.github/workflows/tests.yml`), replacing the Docker build workflow.
- Install instructions use `pip install -e .` and state the supported Python versions (3.10, 3.11 and 3.12; the pinned PyTorch release has no 3.13 wheels).
- The server version reported to MCP clients and the API `User-Agent` now default to the package version. `.env.example` no longer sets `MCP_SERVER_VERSION`.

### Removed
- **Docker distribution retired.** The Docker Hub (`gjenkins20/unofficial-fortimonitor-mcp`) and GHCR images are no longer built or published, and the Docker Hub repositories have been removed. Removed the Dockerfile, Docker Compose files, Docker guides and the container build, push, release and test scripts.

### Fixed
- `get_onsight_servers` always reported "No servers found": it read `server_list`, but the API returns `discovered_servers_list` with server URLs. It now reads that list, looks up each server's name, FQDN and status, keeps `server_list` as a fallback, and reports an unrecognised response as an error instead of an empty list.
- `get_server_details` dropped `primary_monitoring_node` and `secondary_monitoring_nodes`. Both are now shown with the node type (OnSight or monitoring node), along with the server group ID. Undeclared API fields are kept on the `Server` model and listed with `full=true`.
- `delete_onsight` refused for active servers now lists the IDs of the servers still attached.
- `update_server` now sends the required `fqdn` and `server_group` fields on every PUT.
- `pip install -e .` failed with current setuptools because `classifiers` and `dependencies` sat under `[project.urls]` in `pyproject.toml`.
- Fresh installs resolved mcp 2.x (incompatible Tool, Server and Resource API) and pyarrow 26 (requires NumPy 2, which the torch pin excludes). Dependencies are now bounded: `mcp<2`, `pyarrow<24`, `sentence-transformers<6`.

### Security
- Pinned `pyjwt>=2.12.0` to fix CVE-2026-32597 (HIGH, CVSS 7.5)

## [0.1.0] - 2026-02-06

### Added
- **249 MCP tools** covering 100% of the FortiMonitor/Panopta v2 API
  - Servers, outages, metrics, templates, maintenance, server groups
  - Cloud providers, DEM, compound services, dashboards, status pages
  - Contacts, notifications, rotating contacts, network services
  - SNMP, OnSight, fabric connections, countermeasures, thresholds
  - Users, reference data, monitoring nodes, network service types
  - Bulk operations, reporting, agent resources
- **Knowledge Layer**: PDF ingestion, chunking, embeddings, LanceDB vector store, semantic search
- **WebGUI Server**: 10 standalone tools for querying crawled FortiMonitor UI data (pages, forms, screenshots, walkthroughs)
- Docker multi-stage build with CI/CD pipeline (GitHub Actions)
- Multi-arch Docker images (amd64, arm64) on Docker Hub and GHCR
- Documentation: User Guide, Developer Guide, Windows Deployment Guide
- MIT License

[Unreleased]: https://github.com/gjenkins20/unofficial-fortimonitor-mcp-server/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/gjenkins20/unofficial-fortimonitor-mcp-server/compare/v2.0.0...v2.1.0
[0.1.0]: https://github.com/gjenkins20/unofficial-fortimonitor-mcp-server/releases/tag/v0.1.0
