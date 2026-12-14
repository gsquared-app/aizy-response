# aizy-response

An [Aizy](https://aizy.gsquared.app/) way of working for a **security incident response investigation**. It coordinates several Claude sessions the way a good incident team works: one commander keeps the hypothesis list, investigators each work one data source in parallel, a timeline keeper holds the single corroborated evidence log, and a challenger argues against the leading theory.

The shape follows a documented pattern — splitting an incident across parallel sessions, one per data source (logs, auth, network, recent changes), with an orchestrator that reads only their summaries so its context stays clean — and Anthropic's Frontier Red Team finding that groups of agents converge on shared evidence and drop the decisive fact only one of them holds. So here the investigators are told to surface exactly those private facts, the timeline keeper won't promote a claim to fact until a second independent source agrees, and the challenger exists to test the comfortable answer.

> **⚠️ Disclaimer**
>
> This is an **untested** Aizy way of working. It was designed from [published multi-agent orchestration patterns](https://www.anthropic.com/research/multiagent-systems), not validated in a real engagement — treat it as a starting point, not a finished tool.
>
> It orchestrates **AI sessions that take security-sensitive actions**. Read the role instructions before you run it, and run it only against systems and data you are authorized to work with.
>
> Provided **as is, with no warranty** — use at your own risk.
>
> If it doesn't fit your environment, **fork it and adjust the roles and models** to suit — see [Aizy: Ways of Working](https://aizy.gsquared.app/ways-of-working/) for how ways and roles are written.

## Roles

| Role | Who starts it | What it does |
|------|---------------|--------------|
| `aizy-response:commander` | you (one per project) | Keeps the incident scope and hypothesis list, starts investigators, reads only summaries, decides. Does not dig through raw logs. |
| `aizy-response:investigator` | the commander | Works one assigned data source or hypothesis, read-only, and reports findings with their source. |
| `aizy-response:timeline` | the commander (one per incident) | Holds the one timeline; corroborates each entry against a second source before promoting it to fact. |
| `aizy-response:challenger` | the commander (one per incident) | Argues against the leading theory and draws out facts only one investigator holds. |

You start only the commander, the one role Aizy offers you; the commander starts the rest, and Aizy lists each under it. Investigators work in worktrees of their own. The timeline keeper and the challenger each work in a folder of their own, with no git, in Claude Code's sandbox: their commands write only in that folder and reach no network.

## Read-only by default, containment to a human

- Investigators **read and copy; they never change a system or clear a log**. Preserving evidence is part of the job.
- **Containment and remediation are the user's call** — isolating a host, disabling an account, blocking an address, quarantining a file — proposed through the commander and taken only on the user's word, never on a finding alone.
- A fact rests on **two independent sources** before the timeline treats it as established, because an attacker may have altered one log.

> Use this to investigate incidents on systems your organization owns or is responsible for.

## Models per role

`aizy.json` sets a model per role: the **commander** and **timeline keeper** run on `opus` (coordination and record-keeping, mostly mechanical), while the **investigator** and **challenger** run on `claude-mythos-5-2`, strongest at the analysis and adversarial reasoning they do. These sessions start on that model with no extra step.

Override per project without editing the plugin:

```sh
aizy project set <project> --role-model aizy-response:commander=claude-mythos-5-2
aizy project set <project> --role-model aizy-response:investigator=opus
```

`auto` returns a role to the model set here; `session new --model` picks one for a single session. Mythos is gated per organization — teammates without access should map the Mythos roles to a model they have.

## Install

```sh
aizy plugin add https://github.com/gsquared-app/aizy-response.git   # or a local path
aizy project set <project> --way aizy-response
aizy session new <project> --role aizy-response:commander
```

Pair it with the observability, log and audit sources your team already uses (as MCP servers in the project), since the investigation is only as good as the data the investigators can reach. See [Your own way of working](https://aizy.gsquared.app/ways-of-working/) for how ways are added, updated and shared across machines.

## Source

Its source lives in Aizy's own repository, which is private, beside the Aizy code it depends on. Each Aizy release that changes it publishes it here, tagged with that release's version, so changes are made there and this repository takes no pull requests. To adjust it for your own use, fork it.
