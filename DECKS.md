# Demo deck index

[Back to README](README.md) · [简体中文](DECKS.zh.md)

Demo decks are small, representative Anki packages. They are intentionally separate from prompt recipes: a deck carries its own note types, card templates, cards, and any packaged media.

| Demo deck | What it demonstrates | Download |
| --- | --- | --- |
| [Active English Demo Deck](decks/active-english.meta.json) | One complete Active English example card for inspecting the card presentation, packaged resources, and Anki import flow. It is not a complete vocabulary collection. | [Active-English.apkg](decks/Active-English.apkg) |

## Metadata contract

Each published demo deck has a sidecar file at:

```text
decks/<stable-id>.meta.json
```

The metadata identifies the public package path, exact byte size, SHA-256 checksum, localized title and description, Anki compatibility, and optional preview or related recipe references. The package filename may retain a user-facing or historical name; the stable metadata ID is the plugin-facing identity.

The AINotePro Resources tab reads only demo decks with `"kind": "demo-deck"` and `"status": "published"`. It validates the declared path, byte size, and SHA-256 before passing the downloaded package to Anki's native import operation. Do not publish a bare `.apkg` as a plugin resource without its sidecar metadata.
