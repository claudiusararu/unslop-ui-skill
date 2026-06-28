# no-ai-slop

A skill that stops AI coding tools (Cursor, Claude Code, v0, Lovable, Bolt) from
producing generic, AI-looking UI.

AI- and template-built interfaces share a recognizable set of "tells" - Inter
everywhere, purple-to-blue gradients, cream backgrounds, grey low-contrast text,
a pill above the hero, icon-card grids, em-dashes, fade-up-on-everything. This skill
turns the full catalog of those tells into hard rules your AI obeys, plus universal
quality rules (consistency, responsive/mobile), so what it builds looks deliberately
designed instead of generated.

Framework-agnostic. MIT licensed. Free.

## What's here
- `.claude/skills/no-ai-slop/SKILL.md` - the skill. Layer 1 (the always-on anti-tell
  rules + consistency + responsive) and one sample style direction.
- `TELLS.md` - the full catalog: ~100 tells across 9 categories (typography, color,
  backgrounds, layout, components, imagery, icons, copy, motion), each with why it
  reads as AI and the fix. Web-researched; kept current.
- `examples/aerolaunch-hero/` - a real hero rebuilt with the skill. Open it in a browser.

## Use it
Point your AI at `SKILL.md` and have it obey both layers, or drop the skill into a tool
that loads `.claude/skills/`. Run the self-check at the bottom of `SKILL.md` against
anything it builds.

## Going further (the paid layer)
The open base above makes your AI stop shipping slop. The full product adds **design
directions** (neo-brutalism, editorial, and more) each with a matching **UI kit** - real
prebuilt components your AI assembles from, so the output is consistent and on-brand, not
just tasteful. You pick a direction and export a ready-to-install package. From the makers
of [AeroLaunch](https://aerolaunch.app).

## Contributing
The catalog is meant to stay current as AI defaults shift. Spotted a tell that isn't
here, or a fix that's better? Open an issue or PR.

## License
MIT. See `LICENSE`.
