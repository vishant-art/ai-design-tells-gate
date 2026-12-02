# ai-design-tells-gate

Twenty signs that a page looks AI-made, with a score before and after, and a rule to check every screenshot at full size on desktop and mobile.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/ai-design-tells-gate ~/.claude/skills/ai-design-tells-gate
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Node.js and Playwright for the screenshots: `npx playwright install chromium` once.
- Any Chromium-based browser with DevTools to run the score script (or Playwright's `page.evaluate`).
- Your page at a URL or as a local file.

## First run

```bash
npx playwright screenshot --viewport-size=1440,900 --full-page https://example.com before-1440.png
npx playwright screenshot --viewport-size=390,844 --full-page https://example.com before-390.png
```

Swap in your page's URL. You get two full-page PNGs. Then open the page in Chrome, open DevTools > Console, paste all of `scripts/slop-score.js` and press Enter. It logs `slop-score N/100 at 1440px` with a count for each tell it found. In Claude Code, ask "does this page look AI-made? run the design tells gate".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.
- `references/`: longer reference material the skill reads when needed.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
