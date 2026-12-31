# Agent System Specifications

This directory contains specifications and frameworks for the agent intelligence system.

## Files

### Agent Intelligence System Specifications

- **`agents.md`** - Specification for GitHub Copilot Custom Agent files (`.github/agents/*.agent.md`)
  - YAML frontmatter requirements and required fields
  - Naming conventions and prompt content structure
  - Relationship between agent, prompt, and skill files

- **`prompts.md`** - Specification for GitHub Copilot prompt files (`.github/prompts/*.prompt.md`)
  - YAML frontmatter requirements and required fields
  - Body structure and tool integration patterns
  - Naming conventions and lean content guidelines

- **`skills.md`** - Specification for GitHub Copilot skill files (`.github/skills/*/SKILL.md`)
  - YAML frontmatter requirements following agentskills.io
  - Directory structure, categories, and roles
  - Validation script patterns

- **`instructions.md`** - Specification for path-specific instruction files (`.github/instructions/*.instructions.md`)
  - YAML frontmatter with `applyTo` glob patterns
  - Content guidelines and the lean principle
  - Naming conventions

- **`agent-intelligence-framework.md`** - Complete reusable framework for establishing Copilot agent ecosystems
  - Five-pillar structure (agents, instructions, prompts, skills, copilot-instructions.md)
  - Tool leverage patterns (reference, don't duplicate)
  - Validation workflows
  - Context window optimization

- **`spec-driven-development.md`** - Specification-Driven Development (SDD) principles and agent workflows
  - Three SDD workflows via Spec Manager Agent (Specify → Plan → Tasks)
  - Feature directory structure (`specs/NNN-slug/`)
  - Constitutional principles (Nine Articles) and gate definitions
  - Validation scripts and quality standards

### Repository Possibility

- **`ecosystem.md`** - Binding Possibility for this repository's 5.0 role and constraints
  - Standalone specification; no external whitepaper is required
  - Changes are raised as a `proposal` issue in ASISaga/architect-agent

### Repository What's So

- **`repository.md`** - Repository-specific spec (one per repository, same standard name)
  - This repository's current role and structure
  - Generic ecosystem repository names and roles
  - Structural validation workflow

## Purpose

Specifications define agent-intelligence patterns and describe the current repository. The ecosystem Possibility is in `ecosystem.md`; member repositories own their contracts and behavior.

New feature specs are created using the Spec Manager Agent and its three SDD workflows.

→ **Create a spec**: `.github/agents/spec-manager.agent.md`
→ **SDD workflow**: `.github/specs/spec-driven-development.md`

## Usage

Reference these specs when:
- Creating new agents, prompts, or skills
- Understanding repository scope and ecosystem membership
- Implementing validation workflows
- Adapting system to new repositories
- Creating or updating feature specifications

→ **Agent philosophy**: `.github/docs/agent-philosophy.md`
→ **Documentation**: `.github/docs/`
→ **Instructions**: `.github/instructions/`
