---
name: local-tooling-maintenance
description: Maintain installed tools, plugins, macOS peripheral drivers and local configuration, or prepare a verified Mac migration backup within explicit scope.
version: 1.2.0
category: execution
sources:
  - Supplied task evidence and applicable project conventions
use_when:
  - The user requests local tooling maintenance, Mac migration preparation, or macOS printer or scanner setup.
avoid_when:
  - The requested outcome belongs to another owner or exceeds the authorized scope.
artifacts:
  - SKILL.md
  - agents/openai.yaml
  - agents/
  - references/
quality_gates:
  - Evidence supports the stated outcome and limitations.
  - Selected mode, references and actions remain within authorization.
---

# Local Tooling Maintenance

Map exact installations, registration layers, ownership, shared data and applicable host/project rules before mutation. Preserve user configuration, credentials and unrelated tools. Back up affected settings recoverably and redact secrets from output. Do not assume a missing configuration-guard skill exists; follow any applicable host guard when available. Synthetic configuration for an isolated authorized build may be created within permitted paths without overwriting real configuration, using no live credentials or production connections. Respect additional permission requirements. For removal, validate exact targets and prefer recoverable operations; do not recursively delete broad roots. Verify executable resolution, registrations, startup behavior and preserved shared state. Report precisely what changed, recovery path and unverified layers.

## Working evidence

Reuse existing repository identity, relevant changes, acceptance criteria, canonical examples, required checks and blockers. Refresh only invalidated facts. Stay within the requested scope and applicable permissions; report observed evidence and remaining gaps separately.

## Selected detail

Read only what the current task needs; supporting references do not mandate extra workflow stages.

- [Inventory And Ownership](references/inventory-and-ownership.md): for inventory and ownership.
- [Verification](references/verification.md): for verification.
- [Mac migration](references/mac-migration.md) covers local data and credential transfer, backup gaps and restore checks before erasing the old Mac.
- [Mac printer and scanner setup](references/mac-print-scan.md) covers third-party drivers, local diagnosis and physical print/scan acceptance.

Use mac-network-storage-recovery when the requested outcome is working Finder access or a network Time Machine destination.
