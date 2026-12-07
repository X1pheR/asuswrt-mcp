# Changelog

All notable downstream changes are recorded here.

## Unreleased

No unreleased downstream changes.

## [0.3.1] - 2026-12-08

### Fixed
- Encode same-port forwarding ranges without an invalid internal DNAT range, including when editing unrelated rules.
- Reject unsupported distinct internal port sets before dispatch, including dry-run.
- Check generated and active NAT before staging port-forwarding changes and before persistence; restore the prior runtime on a rejected candidate, or report unverified recovery without attempting persistence.
- Require the observed stock-firmware NAT validation capabilities for port-forward mutations; other firmware must be validated before use.

## [0.3.0] - 2026-09-12

### Added

- Add bounded private IPv4 remote-syslog management with explicit mutation guards, dry-run, idempotent updates and independent configuration readback. The tool changes only the remote destination/port and restarts the native logger; local logging remains unchanged.
- Cover invalid/public destinations, invalid ports, authorization failures, disable behavior and failed readback with safety tests.

### Fixed

- Bound SSH command completion and drain output before waiting for exit; a timeout requires observation before retry.
- Use wide BusyBox process output so logger arguments are not silently truncated.
- Report active remote forwarding separately from stored remote-syslog configuration, and reconcile a stopped forwarder without rewriting unchanged NVRAM.
- Align the runtime version with package and MCP release metadata.

## [0.2.1] - 2026-09-05

### Security

- Require SSH host-key verification for every router connection. Unknown host keys are rejected against the local trusted SSH host-key store; the previous insecure automatic host-key acceptance path has been removed.
- `v0.2.0` was a pre-publication candidate and was never published to PyPI or as a GitHub Release.

## [0.2.0] - 2026-09-05

### Added

- Expanded the MCP surface from the pinned upstream baseline of 47 tools to 67 tools: 55 read tools and 12 management tools.
- Added 19 sanitized read tools covering firewall posture, Wi-Fi radio configuration/scheduling, DNS Filter/Privacy, QoS, AiProtection, AiMesh, VLAN/guest segmentation, Dual-WAN, WPS, Smart Connect/roaming, firmware-update status, VPN-client health, WAN watchdog, logging, traffic-monitoring posture and auxiliary-service posture.
- Added bounded connect/disconnect/restart management for already-configured WireGuard client slots.
- Added a complete public tool reference and repository-owned local release verifier.

### Fixed

- Treat ASUS `sshd_enable=2` as SSH enabled.
- Detect configured/enabled WireGuard clients when legacy VPN-client profile data is absent.
- Delimit bulk NVRAM reads explicitly so empty values cannot corrupt the following key/value record.

### Security

- Keep sensitive VPN, DNS, Wi-Fi and policy data outside model-visible responses where sanitized state/count metadata is sufficient.
- Refreshed the dependency lock to remove known HIGH/CRITICAL findings in the release candidate and raised the direct MCP SDK floor to `>=1.29.1`.
- Moved to the official Paramiko 5.x release line, which contains the SHA-1 removal previously consumed through a pinned pre-release Git commit.
