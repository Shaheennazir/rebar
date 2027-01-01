# Rebar

[![Rebar installs on skills.sh](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fwww.skills.sh%2Fshaheennazir%2Frebar&query=%2F%2Fspan%5Bcontains%28.%2C%27total%20installs%27%29%5D%2Ftext%28%29%5B1%5D&label=skills.sh%20installs&color=black)](https://skills.sh/shaheennazir/rebar)

Rebar is a UI design skill for coding agents. It helps your agent decide what belongs on screen, build with the components you already have, and critique the rendered result.

The entire workflow fits in [one Markdown file](SKILL.md). You can use it for a new interface, a focused redesign, or a review with no code changes.

## Install

Install [Node.js](https://nodejs.org/) and [Git](https://git-scm.com/) if needed. Run this from your project directory, then select your agent and the project scope.

```sh
npx skills add Shaheennazir/rebar
```

To install for Codex across projects, run this instead.

```sh
npx skills add Shaheennazir/rebar --agent codex --global
```

Check your installation with `npx skills list` or `npx skills list --global`.

## Example prompts

Name Rebar in your request. Include the screen or route, the user’s goal, and anything the agent should preserve.

**Explore a direction**

> Use Rebar to design a mobile homepage for a neighbourhood paint shop. Customers arrive with a photo of a wall and want to leave with three shades to sample. Find references for comparing colours and propose a layout. Stop before writing code.

**Redesign an existing flow**

> Use Rebar to improve our receiving screen. Clerks need to spot missing packages before confirming a delivery. Reuse our components, keep the API unchanged, and test two cases on mobile and desktop. In the first, all packages arrive. In the second, two are missing.

**Critique without editing**

> Use Rebar to audit the attached checkout screenshots. Rank the three biggest obstacles to completing a purchase. For each one, point to the evidence, explain the impact, and suggest the smallest effective change. Leave the files untouched.

## How Rebar works

For an open brief, Rebar looks for a product solving the same problem and a reference from another field with a similar constraint. It compares two ways to organise the content, then carries the chosen direction through three layers.

| Layer | Design decision |
| --- | --- |
| **Bones** | What leads, what belongs together, and what stays visible on a small screen? |
| **Flesh** | Which content and controls help people finish the task or recover from a mistake? |
| **Skin** | How should type, spacing, colour, and imagery express the brand and guide attention? |

After building the interface, the agent checks narrow and wide layouts, tests the main flow, and looks for four kinds of problems.

- **Focus** — Does the most prominent element deserve attention first?
- **Identity** — Could an unrelated product use this page after a logo swap?
- **Clutter** — What can disappear without losing meaning or usability?
- **Consistency** — Does the same action work the same way across screens?

The agent fixes the most consequential issues, renders the interface again, and compares the result.

Web research and visual checks depend on the tools available to your agent. Rebar asks it to report anything it couldn’t verify.

## License

[MIT](LICENSE) © 2027 Shaheen Nazir
