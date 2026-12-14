# Sales Super Skill

**Prepare for calls, review sales conversations and choose the next step for a deal.**

Codex · 2026.12.14 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What it does

```text
$sales-super-skill Review this buyer conversation. Which question did the rep never answer?
```

The exact exchange, missed question and a draft response.

## Why use it

If the buyer asked about delivery time, another pitch will not answer that concern. Find where the conversation left the buyer’s actual problem.

## How it works

1. Supply deal context and the conversation.
2. Separate buyer statements from assumptions.
3. Select a next step and draft a reply.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install the Codex skill from https://github.com/NGerasimoB/sales-super-skill, branch main.
Copy the root contents including resources, excluding .git, to $CODEX_HOME/skills/sales-super-skill/
(normally ~/.codex/skills/sales-super-skill/). Preserve local edits.
Check dependencies and skill discovery without running production tasks.
```

<details>
<summary><strong>Requirements</strong></summary>

Codex · Windows / macOS / Linux

Codex and supplied materials suffice. CRM access needs separate authorization.

</details>

<details>
<summary><strong>Manual setup</strong></summary>

Download and extract the [ZIP](https://github.com/NGerasimoB/sales-super-skill/archive/refs/heads/main.zip) or run:

```sh
git clone --depth 1 https://github.com/NGerasimoB/sales-super-skill.git
```

Copy the extracted contents without `.git` to `$CODEX_HOME/skills/sales-super-skill/`. Defaults: `~/.codex` or `%USERPROFILE%\.codex` on Windows. Check this path: `skills/sales-super-skill/SKILL.md`.

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

In a new chat type `$sales-super-skill` and check the skill picker. Save local edits and replace only this skill folder to update. To uninstall, remove it and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Prompt | Result |
| :--- | :--- |
| `$sales-super-skill Prepare discovery questions` | A call plan |
| `$sales-super-skill Rank open deals by buyer readiness` | Priorities with reasons |
| `$sales-super-skill Shorten this pitch to one paragraph` | A concise value proposition |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Is a CRM required?</strong></summary>

Not for a supplied conversation.

</details>

<details>
<summary><strong>Will the buyer receive the draft?</strong></summary>

No. Drafting and sending are separate.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.14 · First standalone publication of this package.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [SKILL.md](SKILL.md)
- [references/positioning-and-content-path.md](references/positioning-and-content-path.md)
- [references/buyer-value-and-sales-dialogue.md](references/buyer-value-and-sales-dialogue.md)

</details>

<details>
<summary><strong>License and sources</strong></summary>

[get-zeked/sales-super-skill](https://github.com/get-zeked/sales-super-skill) · [MIT](LICENSE)

</details>

---

Packaged by [NGerasimoB](https://github.com/NGerasimoB) · [Skill catalog](https://github.com/NGerasimoB#readme)
