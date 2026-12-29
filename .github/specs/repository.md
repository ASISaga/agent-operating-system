# Agent Operating System — Repository What's So

**Version**: 2.0.0
**Status**: Active
**Last Updated**: 2026-12-29

## Role

This repository is the logical home for the ASISaga ecosystem's generic
repositories. It coordinates their repository-level documentation and
structural validation; it is not a functional component.

The repository runs and deploys nothing of its own. It defines no member
repository contract, interface, or behavior. Each member's own specifications
are authoritative.

→ **Binding Possibility**: [ecosystem.md](ecosystem.md)

## Generic ecosystem repositories

These are the current GitHub repository names and their roles:

| Repository | Role |
|---|---|
| [aos-infra](https://github.com/ASISaga/aos-infra) | Shared infrastructure definitions and provisioning tools |
| [aos-kernel](https://github.com/ASISaga/aos-kernel) | Reusable agent operating-system kernel |
| [aos-intelligence](https://github.com/ASISaga/aos-intelligence) | Reusable AI and intelligence capabilities |
| [purpose-driven-agent](https://github.com/ASISaga/purpose-driven-agent) | Foundational reusable agent base |
| [aos-client-sdk](https://github.com/ASISaga/aos-client-sdk) | Reusable client application framework and SDK |
| [realm-of-agents](https://github.com/ASISaga/realm-of-agents) | Agent catalog and registry |
| [mcp](https://github.com/ASISaga/mcp) | MCP server deployment and management |

Repository names and roles are an inventory only; member repositories own
their specifications and implementation details.

## Repository contents

- `.github/specs/ecosystem.md` states the binding role and requirements.
- `.github/specs/` contains the reusable Copilot agent-intelligence
  specifications and this repository's What's So.
- `.gitmodules` links the generic ecosystem repositories currently included
  as submodules.
- `.github/workflows/ci.yml` validates repository files, submodule entries,
  and the absence of application runtime and deployment artifacts.
- `docs/archive/implementations/` preserves completed migration history; it
  does not describe current architecture or contracts.

There is no application source, runtime manifest, function host configuration,
or Azure/Foundry deployment workflow in this repository.

## Validation

CI checks required repository specifications and README files, checks that
registered submodules match tracked gitlinks, and verifies that no application
runtime or Azure/Foundry deployment artifacts are present. No application
build, deployment, or runtime test suite belongs to this repository.

## AOS5 audit

| Requirement | Finding | Disposition |
|---|---|---|
| AOS5-1 | The repository contained a Function App, runtime configuration, packaging files, and an Azure deployment workflow. | Removed those artifacts; retained structural GitHub CI. Fixed in PR #90. |
| AOS5-2 | The previous repository map listed company- and seat-specific repositories alongside generic members and described obsolete roles. | Replaced it with the current generic repository names and one-line roles above. Fixed in PR #90. |
| AOS5-3 | The submodule inventory included retired `aos-dispatcher` and repositories listed under old names. | Removed the retired member and updated the submodule inventory to current generic names. Historical mentions remain in archived records and audit context, not in the member inventory. Fixed in PR #90. |
| AOS5-4 | Active documentation and specifications described dispatcher APIs, runtime configuration, and BusinessInfinity behavior. | Removed those active contracts and behavior descriptions; member repositories own them. The completed migration plan is archived as historical context. Fixed in PR #90. |

No proposal issues were needed; each finding was resolved within this repository.
