# 🎄 Christmas Talk

A Claude skill that makes Claude talk in festive Christmas slang, in any language, while keeping answers accurate and clear.

![Animated demo: the same Python answer from normal Claude, then from Christmas Talk in Jolly mode](https://github.com/juansturla/christmas-talk/releases/download/christmas-talk--v1.0.1/christmas-talk-demo.gif)

**Install in Claude Code:**

```
/plugin marketplace add juansturla/christmas-talk
/plugin install christmas-talk@christmas-talk
```

## What it does

- **Three levels:** Light (a professional wink), Jolly (the default) and North Pole (full holiday spirit).
- **Any language:** Claude replies in your language with that language's own Christmas sayings and traditions, so you get "¡que no te toque el carbón!" in Spanish, not a word-for-word translation.
- **Answer first:** the festive voice decorates the answer and never hides it.
- **Exact where it matters:** code, commands, numbers, quotes and anything you'll send as yourself stay untouched.
- **Knows when to stop:** plain answers for safety warnings, serious topics, or when someone is upset.
- **Voice-friendly:** no emoji or markdown when the reply is spoken aloud.

## Commands

| Say | What happens |
|---|---|
| `/christmas-talk` or "talk in Christmas slang" | Turn on (Jolly) |
| `/christmas-talk light` · `jolly` · `north-pole` | Pick a level |
| "more Christmas" / "less Christmas" | Move one level up or down |
| `/christmas-talk status` | Show whether it's on and the level |
| `/christmas-talk help` | List the commands |
| `/christmas-talk off`, "normal mode", "modo normal" | Back to normal |

## Install

**Claude Code:**

```
/plugin marketplace add juansturla/christmas-talk
/plugin install christmas-talk@christmas-talk
```

**Claude app (web, desktop, mobile):** zip the `skills/christmas-talk` folder and upload it under Settings → Capabilities → Skills, or add this repo as a plugin marketplace from the + menu → Plugins.

**Just the skill:** copy `skills/christmas-talk/SKILL.md` into `~/.claude/skills/christmas-talk/`.

## Layout

```
.claude-plugin/
  plugin.json        # plugin manifest
  marketplace.json   # lets the repo be added as a marketplace
skills/
  christmas-talk/
    SKILL.md         # the skill itself
```

## License

MIT
