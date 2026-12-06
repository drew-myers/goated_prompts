# goated_prompts

Canned [pi](https://pi.dev) prompt templates inspired by Mitchell Hashimoto's "Goated Prompts".

## Prompts

- `/hashi-simplify`: Pass through the current diff for simplification opportunities (net less code, fewer overdefensive checks, fewer redundant tests).
- `/hashi-commits`: Break the current work down into reviewable incremental commits.
- `/hashi-api [language]`: Do an inline API and documentation pass on the diff (optional language argument, defaults to the codebase's language).
- `/hashi-handoff`: Turn the current plan into a markdown handoff prompt for another trusted agent.

## Install

```bash
pi install git:github.com/drew-myers/goated_prompts
```

Then run `/reload` in an active pi session.

## Source

![Mitchell Hashimoto's Goated Prompts](./goated-prompts.png)
