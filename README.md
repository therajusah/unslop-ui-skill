# unslop-ui

A Claude Code skill that removes "AI slop" from user interfaces.

It gives the agent 50 concrete rules, each naming a pattern that makes a UI look machine-generated and the fix for it. Use it while building new UI, or point it at existing screens for a review.

## What it catches

| Section | Examples |
|---|---|
| Decoration | Purple gradients and glows, colored left borders, grid backgrounds, eyebrow labels, sparkle icons, emoji as icons, fake live dots, fade-in on everything, the beige and serif look |
| Color and emphasis | Color with no meaning, a badge on every row, several primary buttons, no visual anchor |
| Copy | Filler text, "Seamlessly", "Supercharge", greetings, "Submit" buttons, "Oops! Something went wrong", invented stats, mixed date and number formats |
| Layout and alignment | Near-miss alignment, uniform spacing, too many font sizes, squeezed text, page width that changes between tabs, layout shift |
| Components and interaction | Four controls for one job, tiny "View" links, detached quick actions, nested modals, default scrollbars |
| States and behavior | Empty state then spinner then content, toasts for the obvious, filters lost on reload |

The one principle under all of them: every element must carry information or enable an action. If it does neither, it goes.

## Install

```sh
npx skills add therajusah/unslop-ui-skill
```

This uses the [skills](https://skills.sh) CLI and works with Claude Code, Cursor, Codex and other agents. It installs into the current project. Add `-g` to install for all projects, or `--agent claude-code` to target one agent.

Without npx, for Claude Code only:

```sh
git clone https://github.com/therajusah/unslop-ui-skill ~/.claude/skills/unslop-ui
```

## Use

The skill triggers on its own when you build or review UI. You can also ask for it directly:

```
/unslop-ui review src/app/dashboard
```

```
Unslop the pricing page
```

A review reports each hit as `file:line`, the rule, and the fix, then applies the fixes unless you asked for review only.

## Guardrails

The rules remove noise, not function. The skill keeps accessibility text, error messages, confirmation of destructive actions, and anything you asked for explicitly. It follows your existing design system instead of replacing it.

## Credit

The rules are distilled from the five-part video series "How to unslop your UI" by [@gkurttech](https://x.com/gkurttech):
[part 1](https://x.com/gkurttech/status/2136014514784989589),
[part 2](https://x.com/gkurttech/status/2136422260567314558),
[part 3](https://x.com/gkurttech/status/2137095387035128179),
[part 4](https://x.com/gkurttech/status/2137453999968153607),
[part 5](https://x.com/gkurttech/status/2137800281685471526).
The ideas are theirs. The grouping, wording, guardrails and review format here are an independent write-up.
