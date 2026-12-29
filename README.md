# unslop-ui

A Claude Code skill that removes "AI slop" from user interfaces.

It gives the agent 50 core rules, each naming a pattern that makes a UI look machine-generated and the fix for it, plus 130 extended rules for full reviews. Use it while building new UI, or point it at existing screens for a review.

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

## Extended rules

[`references/extended-rules.md`](references/extended-rules.md) adds rules the core set does not cover: motion, charts and data, form and control states, accessibility basics, right-to-left and CJK text, and process rules for safe cleanup. The agent loads it only when needed, so the core skill stays short.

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

The extended rules draw on the skills @gkurttech recommends in [the same thread](https://x.com/gkurttech/status/2137800282390036811). Each was read in full, reduced to what the core rules lack, merged, and rewritten:

- [gwevans/skills](https://github.com/gwevans/skills) by Grant Evans (MIT)
- [impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus (Apache-2.0)
- [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (CC BY 4.0)
- [Hallmark](https://usehallmark.com) by Hassan El Mghari and contributors (MIT)
- [unslop-anything](https://unslop-anything.dev) by Erkam Yaman (MIT)
- [Una Kravets' gist](https://gist.github.com/una/0d38779ee4957903d0f20098c2126cd2)
- [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) by Felipe Basurto (MIT)
- [febbhav/signs-of-ai-design](https://github.com/febbhav/signs-of-ai-design) by Febian (CC BY-SA 4.0)

Those projects ship things this one does not, such as detector scripts and design modes. Use them directly if you want that.
