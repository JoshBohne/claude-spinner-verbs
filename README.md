# Claude Spinner Verbs

Replace Claude Code's default loading verbs ("Cogitating…", "Pondering…") with **legendary alternatives** from Tolkien's Middle-earth, Herbert's Dune, and Martin's Westeros.

> *"Consulting the Palantír…"*
> *"Riding the Sandworm…"*
> *"Hatching Dragon Eggs…"*

## Themes

| File | Theme | Count |
|------|-------|-------|
| [`verbs/lotr.json`](verbs/lotr.json) | The Lord of the Rings | 22 |
| [`verbs/dune.json`](verbs/dune.json) | Dune | 10 |
| [`verbs/asoiaf.json`](verbs/asoiaf.json) | A Song of Ice and Fire / Game of Thrones / House of the Dragon | 27 |
| [`verbs/all.json`](verbs/all.json) | All three combined | 59 |

## Install

Add a `spinnerVerbs` block to your Claude Code `settings.json` (`~/.claude/settings.json` on macOS/Linux, `%USERPROFILE%\.claude\settings.json` on Windows). The `verbs` array is the contents of whichever JSON file you want.

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": [
      "Consulting the Palantír",
      "Riding the Sandworm",
      "Hatching Dragon Eggs"
    ]
  }
}
```

### Use a single theme

Copy the contents of `verbs/lotr.json` (or any other theme file) into the `verbs` array.

### Use them all

Copy `verbs/all.json` into the `verbs` array — Claude will rotate through all 59.

### Modes

- `"replace"` — use only your custom verbs
- `"append"` — your verbs are added to the default rotation

## Pick your own subset

The verbs are plain strings. Mix and match — pick your favorite ten, drop the ones that don't land, or add your own. There are no rules.

## Contributing

Open a PR with new verbs that fit one of the existing themes, or propose a new theme file (e.g. `verbs/wheeloftime.json`, `verbs/hitchhikers.json`). Keep entries:

- **Short** — fits in a status line, ~3-5 words ideal
- **Verb-leading** — *"Consulting…"*, *"Forging…"*, *"Riding…"*
- **Recognizable** — references that fans of the source material will smile at

## License

[MIT](LICENSE) — use them anywhere.
