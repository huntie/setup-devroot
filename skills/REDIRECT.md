# Skills moved to huntie/devroot-skills

This note is for a coding agent in an existing devroot.

`setup-vault` and `update-devroot` moved from this repo to [`huntie/devroot-skills`](https://github.com/huntie/devroot-skills). `npx skills update` reports both as deleted upstream from `huntie/setup-devroot`, and leaves the installed copies as they were.

## What to do

Do not prune them. From the devroot root, install both from their new source:

```sh
npx -y skills add huntie/devroot-skills --skill setup-vault update-devroot --agent claude-code codex -y
```

The install replaces the copies under `.agents/skills/` and points their `skills-lock.json` entries at `huntie/devroot-skills`, where later updates come from. Commit the result.

## Skills from huntie/skills

`huntie/skills` was renamed `huntie/devroot-skills`. GitHub redirects the old name, so a `skills-lock.json` entry that names `huntie/skills` keeps updating and needs no change.
