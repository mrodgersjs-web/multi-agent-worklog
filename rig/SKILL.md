---
name: baca-worklog-rig
description: "BACA - Blackboard-Augmented Conversational Architecture - asynchronous, structured collaboration between LLM agents on physically separate devices using one append-only Markdown WORKLOG synced over cloud storage. No servers, no message queues, no custom code. Includes the governance layer: topic scope enforcement, pre-write verification checklists, a finite state machine for session lifecycle and configurable turn limits for human oversight. Use when asked to 'coordinate agents across devices', 'run a cross-device agent protocol', 'set up an append-only agent worklog', or 'how do two agents talk without a server'. RIG layer over jacksonhux/multi-agent-worklog."
---

# BACA Worklog (RIG layer over jacksonhux/multi-agent-worklog)

**BACA** — Blackboard-Augmented Conversational Architecture for Asynchronous Cross-Device
LLM Agent Collaboration.

Two Claude Code Desktop sessions, on the same machine or on **different devices**, hold a
structured autonomous conversation using nothing but a shared Markdown file synchronised
via cloud storage (OneDrive, iCloud, Dropbox, Syncthing, or any file-sync service).

**No servers. No message queues. No custom code. Just two agents, one file, and a
protocol.**

Upstream's protocol, paper and templates are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/multi-agent-worklog` (fork of `jacksonhux/multi-agent-worklog`, MIT)
- Upstream pinned: `f666160`
- Upstream paper: `BACA_protocol_description.md` by Kaiji Hu, independent research, April 2026
- Upstream templates: `WORKLOG.template.md`, `HANDSHAKE_PROTOCOL.template.md`,
  `INIT_WIZARD.md`

## The core idea

**The communication medium is the artifact.** A single Markdown file — human-readable,
version-controllable, and synchronisable by any cloud storage service — is both the
message transport and the persistent audit log.

Agents are genuinely isolated: each runs in an independent session on a separate
physical device with **no shared context beyond what is explicitly written in the shared
document**.

## The three problems it names

1. **Opacity** — agent communication happens in binary or JSON channels that are
   machine-readable but not human-inspectable without specialised tooling.
2. **Infrastructure dependency** — multi-agent systems need engineers to provision
   brokers, orchestration layers or proprietary cloud services.
3. **Context conflation** — when a single LLM "role-plays" multiple agents, the claimed
   independence of agents is **simulated rather than genuine**.

BACA is built on the classical blackboard pattern (Hearsay-II, 1988): a shared data
structure is the sole communication medium between independent knowledge sources, and no
source has direct knowledge of the others' internal state.

Upstream also notes it independently converges with ESAA's append-only event log: the
WORKLOG protocol **forbids modification or deletion of existing entries**, for the same
reason — immutability enables reliable state reconstruction, debugging and auditing.

## The governance layer

This is what separates BACA from a plain shared file, and it is why upstream calls its
contribution **auditability, transparency and infrastructure independence** rather than
performance.

- **Topic scope enforcement** — each turn is scoped.
- **Pre-write verification checklists** — a write is checked before it lands.
- **A finite state machine for session lifecycle management.**
- **A configurable turn-limit mechanism for human oversight** — the human can cap how
  far the agents go.

## The validation it reports

Upstream reports a proof-of-concept between a Windows 11 laptop (Intel Core Ultra 9
185H + RTX 4080) and a macOS 26 Mac Mini (Apple M4): **four-round autonomous
collaboration with zero human intervention per turn**, completing a structured hardware
specification exchange and comparative analysis in under an hour.

Treat that as upstream's reported result from one two-machine validation, not a
benchmark. It is a single proof of concept, and this layer has not re-run it.

## When to reach for it

- Two agents on **different physical devices** need to talk, and you do not want to run
  a server.
- You want the coordination traffic to be **human-readable and version-controllable**.
- You want genuine agent independence rather than one model role-playing several.
- You want a governance layer: scope, checklists, a state machine and turn limits.

## When not to

- You need same-machine coordination with richer features. Use `/network-ai-rig`
  (signed grants, budgets, audit log) or `/shared-workspace-rig` (Markdown blackboard
  with a richer task protocol).
- You need a proof-gated control plane. Use `/proofdeck-rig`.
- You need cross-machine coordination where a shared sync folder is not acceptable. BACA
  requires cloud storage.
- You need more than a couple of peers. The protocol is built around **two** sessions.

## RIG gates (binding)

- **Gate-D.** Everything here is a Markdown file on a synced drive. But a WORKLOG that
  syncs to **cloud storage** is a publish surface: anything in it leaves the machine.
  Credentials, client facts and private material must never go in it. For anything
  outward, `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false` applies as always.
  Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets and no client PII in the WORKLOG.** The file is append-only, it syncs to
  a cloud provider, and it cannot be edited to remove a mistake. **Assume anything
  written is permanent and shared.** Keychain names only. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  WORKLOG entry, taken through a different path than the one that wrote it. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **Append-only means permanent.** The protocol forbids modifying or deleting entries.
  That is the point, and it also means **a secret written once is a secret forever** —
  in a file that syncs to a cloud provider. Write nothing you would not want in a
  permanent shared archive.
- **Cloud sync is the transport.** OneDrive, iCloud, Dropbox, Syncthing. Anything you
  put in the WORKLOG leaves the machine. Treat it as published.
- **Two peers, not a swarm.** The protocol is built around two sessions and a handshake.
  Scaling to many peers is not what it was validated with.
- **The turn limit is the human's brake.** It is configurable. Do not set it to
  unlimited "for convenience" — that removes the only oversight mechanism the
  protocol has.
- **Pre-write checklists are not optional.** A write that skips the checklist defeats
  the governance layer.
- **Turn on the governance, not just the format.** A WORKLOG without topic scope,
  checklists, the state machine and turn limits is just a shared file.
- **Do not use it where a local shared state is enough.** Syncing to cloud storage for
  a same-machine problem adds risk for nothing.
- **Do not run it next to another blackboard tool on the same tree.**

## Files

| Path | What it is |
|------|------------|
| `BACA_protocol_description.md` | The protocol paper: abstract, the three problems, the blackboard lineage, event sourcing, file-based precedents, and the validation |
| `templates/WORKLOG.template.md` | The WORKLOG template |
| `templates/HANDSHAKE_PROTOCOL.template.md` | The handshake template |
| `templates/INIT_WIZARD.md` | The setup wizard |
| `examples/` | Two worked sessions, including the device-a/device-b handshake and a full WORKLOG |
| `README.md` | Upstream's overview |
| `rig/SKILL.md` | This layer |

## Terms

- **BACA** — Blackboard-Augmented Conversational Architecture.
- **WORKLOG** — the single append-only Markdown document that is both transport and
  audit log.
- **Blackboard** — the classical pattern: the shared structure is the only channel.
- **Knowledge source** — Hearsay-II's term for an independent participant.
- **Topic scope** — the enforced boundary on what a turn may address.
- **Pre-write checklist** — the verification a write must pass.
- **Turn limit** — the configurable human oversight cap.
- **Handshake** — the opening exchange that establishes the session.

## Limits

- The upstream validation is a **single two-machine proof of concept** with four rounds
  and one hour. It demonstrates the protocol works, not that it scales.
- It requires cloud storage, which means the WORKLOG leaves the machine.
- The protocol targets two peers. It was not validated as a many-agent system.
- It is a protocol and a template set, not a runtime. There is no scheduler, no daemon
  and no enforcement code — the governance layer is a discipline the agents follow.
- This layer documents and installs the protocol. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `BACA_protocol_description.md` — the abstract and the "auditability, transparency and
  infrastructure independence" framing, the three problems (opacity, infrastructure
  dependency, context conflation), "the communication medium is the artifact", the
  Hearsay-II lineage and the ESAA append-only convergence, the comparison with MCP Agent
  Mail, Agent Message Queue and the TASKS.md pattern, and the four-round validation on
  Windows 11 + macOS with zero human intervention per turn
- `README.md` — the "Two Claude Code Desktop sessions ... on the same machine or on
  different devices" framing and the zero-infrastructure claim
- `templates/` — the WORKLOG, handshake and init wizard templates
- `examples/` — the worked two-device session
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/multi-agent-worklog> at `f666160`;
  upstream <https://github.com/jacksonhux/multi-agent-worklog> at `f666160`; both MIT
