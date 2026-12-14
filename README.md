# 3D Printing Skills

Agent skills for 3D printing workflows. Works with Claude (Claude Code, Claude apps with skills) and other agents that read SKILL.md files.

## Skills

| Skill | What it does |
| --- | --- |
| [no-ams-split](no-ams-split/SKILL.md) | Converts a multicolor (AMS) model into single-color parts that print without an AMS and fit together. Picks joints and clearances, lays out one plate per color, and flags parts that will be hard to support. |
| [layered-relief-prints](layered-relief-prints/SKILL.md) | My preferences for layered relief prints (signs, wall art, characters, animals) built from an image mockup: stacked-color depth, glue-in pockets, and how to split and hang pieces bigger than the plate. |

## Install

Claude Code:

```
git clone https://github.com/willkinsey/3d-printing-skills.git
cp -r 3d-printing-skills/no-ams-split ~/.claude/skills/
```

Claude app: upload the `no-ams-split` folder as a skill in Settings.

## Defaults

Tuned for a Bambu Lab P1S, 0.4 mm nozzle, PLA, and Bambu Studio. Clearances are starting points from measured prints and published guides. Print a small fit test before committing to full plates.

## Contributing

Changes go through pull requests so each update can be reviewed before it lands. Fit measurements from your own successful prints are welcome: include printer, nozzle, material, joint type, and clearance.

## License

MIT. See [LICENSE](LICENSE).
