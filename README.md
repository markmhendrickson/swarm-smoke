# swarm-smoke

Ateles agent swarm smoke tests. Issues here are test harness inputs — not real product work.

## Tiers

- **Tier 1** — Single-agent artifact gate: one issue per product-panel agent
- **Tier 2** — Phase ordering and parallelism
- **Tier 3** — Multi-repo identity correctness
- **Tier 4** — Real product work quality
- **Tier 5** — Anthus autonomous dispatch

## Usage

When you receive an issue assignment from Lanius, you should:

1. Verify all pre-implementation gates are signed off
2. Clone the repository if needed
3. Create a feature branch
4. Implement the requested changes
5. Commit and push your changes
6. Open a pull request that references the issue
7. Sign off the implementation gate

## Workflow

Issues receive routing through the swarm's gate system. Each agent signs off their gate before passing to the next agent. The implementation gate is handled by Gryllus, who opens PRs using the ateles-agent identity.

## Architecture

The smoke test repository uses GitHub issues as test inputs. Each issue exercises a specific swarm capability:

- Single-gate tests verify individual agent behavior
- Multi-gate tests verify handoff protocols
- Multi-repo tests verify identity and authentication
- Quality tests verify production-ready output
