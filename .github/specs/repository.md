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

The inventory is broader than the configured submodules. `.gitmodules`
currently links `aos-infra`, `aos-kernel`, `aos-intelligence`, and
`aos-client-sdk`; the other listed repositories are named here without being
submodules.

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

| Requirement | Current state | Finding and evidence |
|---|---|---|
| AOS5-1 | PASS | Removed the root Function App, `blueprints/`, `host.json`, Python package/dependency manifests, deployment workflow, and its Azure helper scripts. CI checks the absence of runtime and Azure/Foundry deployment artifacts. |
| AOS5-2 | PASS locally; external names not fully verifiable | The inventory names each generic member and role as stated by the Possibility, and CI checks the local inventory. The inventory is distinct from the smaller configured-submodule list. GitHub search/API did not resolve every member for this caller; inaccessible and nonexistent repositories are indistinguishable, so this is not evidence that the Possibility is stale. |
| AOS5-3 | PASS | Removed the retired dispatcher submodule and old-name members. `.gitmodules` and tracked gitlinks use `aos-infra`, `aos-kernel`, `aos-intelligence`, and `aos-client-sdk`. Old names remain only in the Possibility's retired-name notice, this audit history, and archived records—not as members. CI checks current submodule names and the member inventory. |
| AOS5-4 | PASS | Removed active dispatcher API/configuration/deployment guides and BusinessInfinity workflow specs/guides. Historical migration and proposal records are explicitly archived. Current repository docs direct readers to member-owned specifications for contracts and behavior. |

No evidence was found that the Possibility is stale, so no proposal issue was needed. No member repository's behavior or contract changed: `aos-infra` retains the prior infrastructure gitlink commit under its current path; `aos-kernel`, `aos-intelligence`, and `aos-client-sdk` gitlinks are unchanged; `purpose-driven-agent`, `realm-of-agents`, and `mcp` are inventory entries only. The retired `aos-dispatcher` reference was removed without changing its upstream repository.
