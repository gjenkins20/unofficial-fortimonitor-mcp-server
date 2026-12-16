# TODO

Project tasks and planned work for FortiMonitor MCP Server.

---

## v2.0 — Knowledge Layer (Current)

- [x] Set up multi-agent infrastructure (agents/, permissions, .gitignore) <!-- PLANE:FMN-331 -->
- [x] Create knowledge layer module structure (`src/knowledge/`) <!-- PLANE:FMN-332 -->
- [x] Implement PDF ingestion pipeline (pdf_parser, chunker, embedder, pipeline) <!-- PLANE:FMN-333 -->
- [x] Implement vector store (LanceDB abstraction + Pydantic models) <!-- PLANE:FMN-334 -->
- [x] Implement web crawler (crawl4ai + BeautifulSoup) <!-- PLANE:FMN-335 -->
- [x] Implement knowledge tools (search, retrieval, management) — 8 tools <!-- PLANE:FMN-336 -->
- [x] Update config, server.py, and dependencies <!-- PLANE:FMN-337 -->
- [x] Update Docker and deployment files <!-- PLANE:FMN-338 -->
- [x] Create knowledge layer tests (44 new tests) <!-- PLANE:FMN-339 -->
- [x] Run full test suite and verify implementation (209 passed) <!-- PLANE:FMN-340 -->

- [x] Implement WebGUI static knowledge layer (`src/webgui/`) — 7 tools, 52 tests <!-- PLANE:FMN-341 -->
  - SchemaStore with lazy JSON loading and in-memory word-level indexes
  - Tools: ui_list_pages, ui_get_page, ui_search, ui_get_screenshot, ui_get_navigation, ui_describe_page, ui_get_form
  - Covers 196 crawled pages, 34,867 elements, 737 forms, 1,366 modals
  - Total tool count: 241 → 248

- [x] Add WebGUI walkthrough tools & screenshot cropping — 3 tools, 40 tests <!-- PLANE:FMN-342 -->
  - WorkflowStore with YAML-defined step-by-step task guides enriched from SchemaStore
  - Tools: ui_list_walkthroughs, ui_get_walkthrough, ui_crop_screenshot
  - 3 walkthroughs: schedule maintenance, investigate incident, configure alert timelines
  - All steps enriched with real page titles, URLs, screenshots, and highlight_element positions
  - Validated against real crawl data (scripts/validate_walkthroughs.py) — all checks pass
  - Total tool count: 248 → 251, total WebGUI tests: 92

- [x] Extract WebGUI tools into standalone MCP server <!-- PLANE:FMN-343 -->
  - New `fortimonitor-webgui` entry point (`src/webgui/server.py`) with all 10 WebGUI tools
  - Config via env vars (`WEBGUI_SCHEMA_FILE`, `WEBGUI_SCREENSHOTS_DIR`, `WEBGUI_WORKFLOWS_FILE`)
  - Removed WebGUI imports, registry entry, and config fields from main server
  - Main server: 249 tools (no WebGUI), WebGUI server: 10 tools
  - 7 new smoke tests, 99 total WebGUI tests passing

---

## Go Public — Community Edition Release

- [x] **Rotate FortiMonitor API key** <!-- PLANE:FMN-344 -->
  - Key `798413e3-ac02-...` was in git history (deleted `debug_api.py`, `verify_server_status.py`)
  - **User must rotate in FortiMonitor dashboard** — consider it compromised

- [x] **Scrub git history of secrets** <!-- PLANE:FMN-345 -->
  - Used `git-filter-repo` to remove `debug_api.py` and `verify_server_status.py` from all history
  - Force-pushed all branches (`main`, `master`, `v2.0-knowledge-layer`) and tags (`v2.0.0`)
  - Verified: `git log --all -p -S "798413e3"` returns nothing

- [x] **Remove/exclude internal files from tracking** <!-- PLANE:FMN-346 -->
  - Removed `CLAUDE.md`, `.claude/settings.local.json`, `REMAINING_WORK_INSTRUCTIONS.md` from git tracking
  - Added `.claude/`, `CLAUDE.md`, `data/crawl-*/`, `data/schemas/` to `.gitignore`

- [x] **Rename repo to `unofficial-fortimonitor-mcp-server`** <!-- PLANE:FMN-347 -->
  - Renamed on GitHub via `gh repo rename`
  - Updated all references in README, docs, Docker configs, pyproject.toml, setup.py
  - Added disclaimer to README

- [x] **Add open-source license** <!-- PLANE:FMN-348 -->
  - MIT License added as `LICENSE` file

- [x] **Update README for public audience** <!-- PLANE:FMN-349 -->
  - Added "Unofficial" branding and Fortinet disclaimer
  - Added "About the Developer" section
  - Updated repo path references throughout

- [x] **Make GitHub repo public** <!-- PLANE:FMN-350 -->
  - Git history scrubbed, internal files removed, repo made public

- [x] **Publish to Docker Hub as community edition** <!-- PLANE:FMN-351 -->
  - Docker Hub repo: `gjenkins20/unofficial-fortimonitor-mcp` (public)
  - CI/CD pushes to both Docker Hub and GHCR
  - Docker Quickstart and docs updated to use Docker Hub as primary source

---

## Marketing — Launch Content

- [x] **Review Reddit draft posts** <!-- PLANE:FMN-352 -->
  - `marketing/content/reddit-r-fortinet.md` - r/fortinet launch post
  - `marketing/content/reddit-r-claudeai.md` - r/ClaudeAI launch post
  - Approved 2026-03-05

- [ ] **Submit to MCP directories** <!-- PLANE:FMN-2 -->
  - Entries drafted in `marketing/content/mcp-directory-submissions.md`
  - punkpeye/awesome-mcp-servers: PR #2782 open, blocked on Glama listing
  - MCP.so: submitted, pending review
  - mcpservers.org: ready to submit

- [x] **Follow up on Glama listing** <!-- PLANE:FMN-353 -->
  - Listed at https://glama.ai/mcp/servers/@gjenkins20/unofficial-forti-monitor-mcp-server
  - PR #2782 updated with Glama link

- [ ] **Post to Fortinet Discord** <!-- PLANE:FMN-6 -->
  - Draft and post to an appropriate sub-channel after the three launch posts (directories, r/fortinet, r/ClaudeAI) are published
- [x] **LinkedIn post published (2026-03-05)** <!-- PLANE:FMN-354 -->
- [ ] **Draft dev.to article** <!-- PLANE:FMN-3 -->

---

## Next Version — New Features (implemented 2026-04-07)

### MCP Prompts — 7 Workflow Templates

Pre-built prompt templates that appear in Claude Desktop's prompt selector UI.

- [ ] **Try: Morning Situation Report** <!-- PLANE:FMN-355 -->
  - In Claude Desktop, open the prompt selector (attach icon or `/` menu) and choose "morning-situation-report"
  - Optional argument: `limit` (default 10) to control items per section
  - The prompt instructs Claude to call `get_servers_with_active_outages`, `list_active_or_pending_maintenance`, `get_system_health_summary`, `get_top_alerting_servers`, and `get_outage_statistics`, then synthesize a prioritized briefing

- [ ] **Try: Investigate Outage** <!-- PLANE:FMN-356 -->
  - Select "investigate-outage" from the prompt selector
  - Required argument: `server_id` — the server to investigate
  - Triggers a deep investigation: server details, health, outage history, metrics, maintenance, network services

- [ ] **Try: Capacity Planning Review** <!-- PLANE:FMN-357 -->
  - Select "capacity-planning-review"
  - Optional argument: `server_group_id` to scope to a specific group
  - Reviews resource utilization trends and threshold proximity across your fleet

- [ ] **Try: Change Impact Assessment** <!-- PLANE:FMN-358 -->
  - Select "change-impact-assessment"
  - Required argument: `server_id` — the server planned for maintenance
  - Assesses dependencies, compound services, notification groups, and active outages

- [ ] **Try: Weekly Executive Summary** <!-- PLANE:FMN-359 -->
  - Select "weekly-executive-summary"
  - Optional argument: `days` (default 7)
  - Generates outage count, MTTR, availability %, top offenders, and trend analysis

- [ ] **Try: Alert Noise Audit** <!-- PLANE:FMN-360 -->
  - Select "alert-noise-audit"
  - Optional argument: `days` (default 7)
  - Identifies flapping servers, high-volume alerts, and suggests tuning

- [ ] **Try: Monitoring Coverage Check** <!-- PLANE:FMN-361 -->
  - Select "monitoring-coverage-check"
  - Optional argument: `server_group_id` to scope
  - Finds servers with missing checks, no notification schedules, or no templates

### Composite Operations — 5 Smart Tools

Higher-level tools that chain multiple API calls. Usable via Claude Desktop or Claude Code like any other tool.

- [ ] **Try: `investigate_server`** <!-- PLANE:FMN-362 -->
  - Call with `server_id` — returns health, outages, metrics, maintenance, and network services in one report
  - Example in Claude: "Investigate server 12345"

- [ ] **Try: `compare_servers`** <!-- PLANE:FMN-363 -->
  - Call with `server_id_1` and `server_id_2` — side-by-side comparison of config, health, services, outages
  - Example: "Compare servers 100 and 200"

- [ ] **Try: `audit_monitoring_coverage`** <!-- PLANE:FMN-364 -->
  - Call with optional `server_group_id` and `limit` — scans for servers missing network services
  - Example: "Audit monitoring coverage for all servers"

- [ ] **Try: `generate_incident_timeline`** <!-- PLANE:FMN-365 -->
  - Call with `outage_id` — builds chronological narrative from outage events, notes, and server details
  - Example: "Generate a timeline for outage 5678"

- [ ] **Try: `find_flapping_servers`** <!-- PLANE:FMN-366 -->
  - Call with optional `min_outage_count` (default 3) and `limit` (default 20)
  - Example: "Find flapping servers with more than 5 outages"

### MCP Resources — 4 Live Data Feeds

Resources are read-only data endpoints. In Claude Desktop they may appear under the resources panel (client support varies).

- [ ] **Try: Read `fortimonitor://outages/active`** <!-- PLANE:FMN-367 -->
  - Returns current active outages as JSON, refreshed on each read

- [ ] **Try: Read `fortimonitor://health/summary`** <!-- PLANE:FMN-368 -->
  - Returns aggregate health: total servers, active outage count, servers up

- [ ] **Try: Read `fortimonitor://maintenance/upcoming`** <!-- PLANE:FMN-369 -->
  - Returns active and pending maintenance windows

- [ ] **Try: Read `fortimonitor://alerts/recent`** <!-- PLANE:FMN-370 -->
  - Returns the latest 25 outages across all servers

### Webhook Receiver — Event-Driven Alerts

An embedded HTTP listener that receives FortiMonitor outbound webhooks. Disabled by default.

- [ ] **Enable the webhook receiver** <!-- PLANE:FMN-371 -->
  - Set `WEBHOOK_PORT=8765` in your `.env` file (or environment)
  - Optionally set `WEBHOOK_SECRET=your-secret` for validation
  - Restart the MCP server — the receiver starts automatically on the configured port
  - Health check: `curl http://localhost:8765/health`

- [ ] **Configure FortiMonitor to send webhooks** <!-- PLANE:FMN-372 -->
  - In FortiMonitor, set up a webhook notification pointing to `http://your-host:8765/`
  - If using `WEBHOOK_SECRET`, configure FortiMonitor to send it as the `X-Webhook-Secret` header

- [ ] **Query webhook events** <!-- PLANE:FMN-373 -->
  - Use `list_webhook_events` tool to see recent events (optional filter by `event_type`)
  - Use `get_webhook_status` to check receiver status and event count
  - Use `clear_webhook_events` to clear stored events
  - Event types: `outage_started`, `outage_cleared`, `outage_update`, `escalation`, `maintenance`

### Versioning & Release Process

- [x] **Review CHANGELOG.md** <!-- PLANE:FMN-374 -->
  - Located at project root — retroactive v0.1.0 entry plus [Unreleased] section
  - Follows Keep a Changelog format

- [x] **Decide version number for this release** <!-- PLANE:FMN-375 -->
  - Current: 0.1.0. Options: v0.2.0 (iterating) or v1.0.0 (production-ready signal)
  - Update `pyproject.toml` line 7 and `src/config.py` line 30 when decided
  - Tag with `git tag vX.Y.Z` and push (no Docker images are built since FMN-327)
  - Released v2.1.0 on 2026-12-16 (v2.0.0 was already published on 2026-03-05, so 0.2.0 and 1.0.0 were ruled out)

---

## Up Next — Knowledge Layer Quality (v2.2)

- [ ] **Develop a plan to improve knowledge layer answer quality** <!-- PLANE:FMN-4 -->
  - Current knowledge tools return results, but answers lack the depth and polish expected of a knowledge worker
  - Audit the full retrieval pipeline: chunking strategy, embedding model, search/ranking, and response synthesis
  - Evaluate whether chunk sizes, overlap, and metadata are optimized for FortiMonitor content
  - Assess embedding model quality (sentence-transformers) vs. alternatives (Ollama, API-based)
  - Investigate adding re-ranking (cross-encoder or LLM-based) to improve result relevance
  - Consider prompt engineering or response formatting improvements in tool handlers
  - Benchmark current retrieval quality with sample queries and establish a baseline
  - Produce a concrete implementation plan with prioritized improvements

---

## Future Considerations (v2.x+)

These are planned enhancements beyond the initial v2.0 release, from Section 13 of the Implementation Plan.

- [ ] **Cross-product docs** <!-- PLANE:FMN-7 -->
  - Expand to FortiGate, FortiManager, and other integrated Fortinet products

- [ ] ~~**Knowledge graph**~~ <!-- PLANE:FMN-8 -->
  - REPLACED by MCP Resources (live data feeds) — achieves connected-data goal more practically

- [ ] ~~**Conversational memory**~~ <!-- PLANE:FMN-9 -->
  - DROPPED — LLM clients handle conversation context natively

- [ ] **Multi-version support** <!-- PLANE:FMN-10 -->
  - Query docs for specific versions (e.g., "What changed in 25.3?" vs "How does this work in 26.1?")

- [ ] **MCP Elicitation support** <!-- PLANE:FMN-376 -->
  - The MCP spec includes `elicitation/create` for server-initiated user input during tool execution
  - Would enable true interactive forms (dropdowns, confirmations) driven by the server
  - Depends on Claude Desktop client support maturing
  - Evaluate when protocol support is stable; would replace or augment the guided sessions pattern

- [ ] **Ollama integration** <!-- PLANE:FMN-11 -->
  - Leverage local Ollama setup for higher-quality embeddings and re-ranking

- [ ] **Auto version detection** <!-- PLANE:FMN-12 -->
  - Monitor docs.fortinet.com for new releases and auto-trigger ingestion

---

## Scheduled

- [x] **Push PyJWT security fix and rebuild Docker image (2026-03-19)** <!-- PLANE:FMN-377 -->
  - Commit f4c9c7a pins pyjwt>=2.12.0 to fix CVE-2026-32597 (HIGH, CVSS 7.5)
  - Push to origin, rebuild and push Docker image to Docker Hub
  - Re-scan with `docker scout cves` to confirm 0 critical/high in published image
  - Pushed 2026-03-25. Rebuild and scan dropped: the Docker image was retired 2026-12-16 (FMN-327)

---

## Completed

- [x] P1-P4 API tools implementation (241 tools) <!-- PLANE:FMN-378 -->
- [x] Docker multi-stage build and CI/CD pipeline <!-- PLANE:FMN-379 -->
- [x] Documentation (User Guide, Developer Guide, Docker Quickstart) <!-- PLANE:FMN-380 -->
- [x] Security fixes (CVE-2025-8869, CVE-2026-24049, CVE-2026-23949, CVE-2026-32597) <!-- PLANE:FMN-381 -->
- [x] WebGUI static knowledge layer — 7 MCP tools (248 total) <!-- PLANE:FMN-382 -->
- [x] WebGUI walkthrough tools & screenshot cropping — 3 MCP tools (251 total) <!-- PLANE:FMN-383 -->
- [x] Extract WebGUI into standalone MCP server (249 + 10 tools) <!-- PLANE:FMN-384 -->
- [x] MCP Prompts — 7 workflow templates (morning report, investigate, capacity, impact, summary, noise, coverage) <!-- PLANE:FMN-385 -->
- [x] Composite Operations — 5 smart tools (investigate_server, compare_servers, audit_monitoring_coverage, generate_incident_timeline, find_flapping_servers) <!-- PLANE:FMN-386 -->
- [x] MCP Resources — 4 live data feeds (active outages, health summary, upcoming maintenance, recent alerts) <!-- PLANE:FMN-387 -->
- [x] Webhook Receiver — embedded HTTP listener with event store and 3 query tools <!-- PLANE:FMN-388 -->
- [x] CHANGELOG.md — retroactive v0.1.0 + unreleased section <!-- PLANE:FMN-389 -->
- [x] Tests: 446 passing (was ~310) <!-- PLANE:FMN-390 -->
- [x] Retire the Docker image; CI runs the test suite instead <!-- PLANE:FMN-327 -->

---

*Last updated: 2026-12-16*
