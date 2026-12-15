# warden

warden is a project for an agdev installation (a WFE workflow system with
agents, an Observer and executors on one or more worker hosts). It fills two **core roles**:

| Role | Workflow | What it does |
| --- | --- | --- |
| `recovery` | `recover` | Observer submits an incident (a run whose attempt was interrupted, whose work nothing continues, or whose publication failed). `recovery-agent` investigates it, then continues the run (`agdev core run recover`), repairs what stopped it, or hands the question to a person, and records why. |
| `coordination` | `coordinate` | WFE opens a run whenever queued work awaits a decision (a job with none, a deferral that came due, a request to reconsider). `coordination-agent` reads the queue and workers (`agdev core coordinate view`), decides what starts, moves, waits or is noted (`agdev core coordinate start\|defer\|assign\|note`), and ends. |

Principles kept in the agents' guides: Observer detects, warden decides; a recovery or coordination run is
never itself sent to recovery; a person's hold, answer or placement is not overridden; observations are
dated and unverifiable external effects are said to be unverifiable.

## Summoning it

In a summonplan for `agdev core summon apply` (see `docs/summon.md` of agdev's `core`), add an entry:

```yaml
- project: warden
  source: https://github.com/iwaag/pj-warden.git
  commit: <exact commit of this repository>
  roles: {recovery: recover, coordination: coordinate}
```

Apply fetches that commit, pushes its history unchanged into your installation's Gitea, registers the
project from `project.yaml` (`id: warden`), obtains a workspace and wires the two roles.

## What is here

- `project.yaml` — the project definition (`id: warden`).
- `devdocs/workflows/recover.yaml`, `coordinate.yaml` — the two role workflows. Each says what it serves (`serves`), runs without a working copy (`execution.copy: none`) and commits nothing (`record.repository: none`).
- `agent/warden.md` (shared), `agent/recover.md`, `agent/coordinate.md` — the agents' guides the workflows name.
- `agent/incidents.md` — what has been seen per incident cause and what resolved it; the recovery agent reads the section for its incident's cause first.

## Conditions and limits

- Treat warden as required on a site that runs agents around the clock: recovery and coordination run many times a day on the installation they were developed on. Without the roles wired, no agent looks at an interrupted run and no agent decides which queued work starts where; what happens then is the core's default, which this repository does not describe.
- Runs of other workflows added to this project commit their run documents only (`record.repository: documents` in `project.yaml`); `recover` and `coordinate` commit nothing.
- `coordinate` is not pinned to a node: it runs on your installation's default worker. It uses `lane: coordination`,
  so your installation must admit that lane. Both workflows use agent profile `sonnet`; change `execution.profile` if
  your hosts offer other profiles.
- The agents rely on `agdev core` commands of the agdev version they were written for (`agdev core coordinate …`, `agdev core run recover`,
  `agdev core exec …`, `agdev core observe`). Read agdev's `core/docs/coordination.md` and the Observer workflow
  documentation of your installation for the contracts.
- These workflows were developed and run on one installation. Nobody has run them on another; treat them as a
  starting point, not a verified product. The counts in `agent/incidents.md` are that installation's, over 244 recoveries (2026-10 to 12), not rates for yours.
- The agents were written for the agdev core at revision `f46fcf7` or later (`copy: none`, `record.repository`, `agdev core run handoff`); with an older core the workflow definitions will not validate.
- Not covered: the Observer itself, WFE, executors, or the cluster/host knowledge of any installation; the
  workflows' history of runs (none included); workflows the source installation takes from its owner's catalog (a free-form
  workflow, a publication-edit workflow, a discussion about moving a judgment to a rule) and its agreement records; a
  publication workflow for warden itself.

See [PROVENANCE.md](PROVENANCE.md) for how this repository was made. Licence: CC0 1.0 ([LICENSE](LICENSE)).
