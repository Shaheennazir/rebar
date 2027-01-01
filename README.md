# Rebar v0.3.0

[![Rebar installs on skills.sh](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fwww.skills.sh%2Fshaheennazir%2Frebar&query=%2F%2Fspan%5Bcontains%28.%2C%27total%20installs%27%29%5D%2Ftext%28%29%5B1%5D&label=skills.sh%20installs&color=black)](https://skills.sh/shaheennazir/rebar)

Rebar is a [single-file UI design skill](SKILL.md) for coding agents. It draws art direction from posters, paintings, books, packaging, signs and physical objects. **Websites and other interfaces are never creative references.**

The agent can search online for a work, study it, and look for its maker’s explanation. It separates documented intent from its own interpretation. It can also inspect your product, use your components and consult technical documentation.

## From a moodboard to a whole page

For new pages, Rebar asks the agent to render a moodboard before implementation. It pairs reference studies with samples of the actual interface. You can see how the palette is distributed, what the surfaces feel like, where the light comes from, and how the same edge treatment works on a photograph, button and selected state.

The agent compares two full-page compositions. Before polishing the opening, it applies the direction to the header, open menu, a section in the middle and the footer. A final check hides the hero and logo to see whether the rest of the page still belongs to the same product.

## A design decision in practice

Imagine a printed paint fan. Each leaf keeps the shade name and mixing code on the colour itself, so they travel together when you pull one out.

On a phone, that same relationship can turn a saved shade into a card to show at the counter. The customer’s colour, code and finish stay together. The next section helps them get the paint mixed. Someone who hasn’t chosen a colour yet still gets the selection guide.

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

**Direct a whole page**

> Use Rebar to design a landing page for a print workshop. Visitors should learn how two inks can produce a third colour, pick a class and find the studio. Show me the moodboard, the open menu, and the complete mobile and desktop designs.

**Redesign an existing flow**

> Use Rebar to improve our receiving screen. Clerks need to spot missing packages before confirming a delivery. Keep the API and components. Test a complete shipment and one with two packages missing, on mobile and desktop.

**Critique without editing**

> Use Rebar to audit these checkout screenshots. Rank the three biggest obstacles to completing a purchase. Point to the evidence, explain the consequence, and suggest the smallest effective change. Leave the files untouched.

## What to expect

When typography is open, Rebar asks the agent to compare three type families using the actual headline, navigation and most difficult text.

| Layer | Question |
| --- | --- |
| **Bones** | What leads, what belongs together, and how does the next screen respond to a choice? |
| **Flesh** | Can people tell what a control will do and recover if something goes wrong? |
| **Skin** | How do type, colour, spacing and imagery direct attention at the size people see them? |

The agent renders alternatives for the weakest section beyond the opening and the most generic shared component. It checks their effect on the whole page, explains one tradeoff and flags anything it couldn’t verify.

Research and visual comparisons depend on the agent’s tools. If access is limited, Rebar keeps the same restriction on creative references and asks the agent to disclose the gap.

## License

[MIT](LICENSE) © 2027 Shaheen Nazir
