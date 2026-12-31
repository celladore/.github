<div align="center">
  <img src="https://avatars.githubusercontent.com/u/317610057?v=4" alt="Celladore Systems" width="80">

# Celladore Systems

### Build AI systems that keep work, decisions and costs visible.

Founder-led AI engineering and software modernization · South Africa

[**Explore our products**](https://celladoresystems.com/) · [**Try Baton previews**](https://github.com/celladore/celladore-plugins/releases/tag/baton-v0.2.9-preview) · [**Discuss a project**](mailto:jurie@celladoresystems.com)

</div>

---

## Start with the work, not the model

We build software for people working with AI and help organizations introduce it
into existing systems. Our focus is on practical integration, accountable
handoffs, observable model usage, and the evidence behind an outcome.

| **Coordinate** | **Route** | **Account** |
| --- | --- | --- |
| [Baton](https://celladoresystems.com/baton) | [Sluice](https://celladoresystems.com/products/sluice) | [Docket](https://celladoresystems.com/products/docket) |
| Who owns the work? | Which model should handle it? | What did it cost, and why? |

These are distinct products with their own maturity and access boundaries.
They are designed to work together without making a customer adopt the entire
toolchain.

## Featured · Baton

<img src="https://raw.githubusercontent.com/celladore/celladore-plugins/5d0e85c5140dc96361d13492f93703d7a4e1dc1f/plugins/baton/common/assets/icon.svg" alt="Baton product mark" width="58" align="right">

**One person. Multiple agents. One shared record of the work.**

Switching AI tools should not mean reconstructing the last task, decision,
evidence or handoff. Baton is designed to preserve those records for an
individual or a team, while the agents themselves do the work.

> [!TIP]
> **Baton source previews are public.**
> [Get the 0.2.9 agent packages](https://github.com/celladore/celladore-plugins/releases/tag/baton-v0.2.9-preview)
> or explore the [0.1.1 Obsidian local preview](https://github.com/celladore/baton-obsidian/releases/tag/0.1.1).

```mermaid
flowchart TD
    A["One task and owner"] --> B["Agent A: work + evidence"]
    B --> C["Baton: shared record"]
    C --> D["Human reviews the next step"]
    D --> E["Agent B: picks up the context"]
    E -. "Record the outcome" .-> C
```

*Conceptual workflow.* The diagram shows the intended coordination model,
not proof of a connected cross-agent workflow in the public source previews.

### Pick your environment

| Public source | Installation route | Current boundary |
| --- | --- | --- |
| [Claude Code](https://github.com/celladore/celladore-plugins) | Custom marketplace / 0.2.9 ZIP | New directory approval and connected acceptance pending; existing directory 0.2.7 separate |
| [Codex](https://github.com/celladore/celladore-plugins) | Custom marketplace / 0.2.9 ZIP | Connected acceptance pending; declared read-only profile |
| [Grok Build / Antigravity](https://github.com/celladore/celladore-plugins/releases/tag/baton-v0.2.9-preview) | 0.2.9 source packages | Disconnected |
| [Gemini CLI](https://github.com/celladore/baton-gemini) | Direct GitHub extension | Disconnected skills only |
| [Obsidian](https://github.com/celladore/baton-obsidian) | BRAT / 0.1.1 release assets | Local desktop workbench; connected sync not enabled |

For Gemini CLI, use its documented direct-extension route:

```sh
gemini extensions install https://github.com/celladore/baton-gemini
```

For Obsidian desktop, add `celladore/baton-obsidian` through BRAT, or follow the
[release asset installation instructions](https://github.com/celladore/baton-obsidian).
Use a disposable vault for the local preview. These are documented source-install
routes, not proof of connected access, a verified native BRAT install, or
official gallery/community-directory approval.

[All six preview packages and checksums](https://github.com/celladore/celladore-plugins/releases/tag/baton-v0.2.9-preview) ·
[Baton product and access information](https://baton.celladoresystems.com/)

Installation does not create an account, activate OAuth, grant workspace
access or enable paid access. Baton accounts are in private beta. The public
GitHub previews and the existing Claude directory listing are separate from
connected product acceptance.

## Engineering toolkit

Explore the products that address different parts of an AI-enabled system.

| Product | What it focuses on | Stage |
| --- | --- | --- |
| [Baton](https://celladoresystems.com/baton) | Task ownership, decisions, evidence and handoffs | Private beta; public source previews |
| [Sluice](https://celladoresystems.com/products/sluice) | Model routing, gateway policy and telemetry | Public alpha |
| [Docket](https://celladoresystems.com/products/docket) | AI cost attribution and reconciliation | Controlled alpha |
| [Cognitive Mesh](https://celladoresystems.com/products/cognitive-mesh) | Bounded execution, context and governance | Alpha preview |
| [Mill](https://celladoresystems.com/xtox) | Document and media conversion | Alpha; CLI published |
| [Swashplate](https://celladoresystems.com/swashplate) | Consistent agent configuration and review policies | Private preview |
| [Whet](https://celladoresystems.com/whet) | Durable engineering and PR workflows | Private preview |
| [Deck](https://celladoresystems.com/deck) | Desktop operations workspace | Internal early alpha |
| [Tarmac](https://tarmac.celladoresystems.com/) | Venture opportunity and operating workspace | Early alpha |

Stage labels describe maturity and access, not source visibility or service
commitments. Most product source repositories are private. Evaluate individual
capabilities and arrange controlled product access separately.

## Work with us

Celladore is a founder-led engineering business. We help teams move from an AI
idea to a useful, maintainable workflow with clear success criteria.

- **AI adoption and enablement:** choose a valuable use case, design a focused
  pilot, and measure quality, cost and operating outcomes.
- **Software modernization:** evolve existing applications, APIs, integrations
  and cloud infrastructure without forcing a wholesale rewrite.
- **Governed AI systems:** design model selection, access boundaries, human
  review, observability and attribution around the business problem.

Start with one agreed outcome and evidence of success. Expand when the
workflow proves its value.

[**Discuss an engineering engagement**](mailto:jurie@celladoresystems.com) ·
[Visit Celladore](https://celladoresystems.com/)

## Public repositories

- [celladore-plugins](https://github.com/celladore/celladore-plugins) — canonical
  agent packages, source marketplace and Baton preview releases.
- [baton-obsidian](https://github.com/celladore/baton-obsidian) — standalone
  public local-preview distribution.
- [baton-gemini](https://github.com/celladore/baton-gemini) — standalone
  public Gemini CLI extension source.
- [.github](https://github.com/celladore/.github) — community profile and
  contribution defaults.

For contributions to accessible repositories, use the relevant issue tracker
and our [contribution guide](https://github.com/celladore/.github/blob/main/CONTRIBUTING.md).
Report security concerns through the [security policy](https://github.com/celladore/.github/blob/main/SECURITY.md),
not through a public vulnerability report.

[Plugin support](https://celladoresystems.com/plugins/support) · [Privacy](https://celladoresystems.com/plugins/privacy) · [Terms](https://celladoresystems.com/plugins/terms)
