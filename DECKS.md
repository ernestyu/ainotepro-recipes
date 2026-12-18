# Demo deck index

[Back to README](README.md) · [简体中文](DECKS.zh.md) · [Resource catalogue guide](RESOURCES.md)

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

The sidecar is authoring data. AINotePro Resource reads only root `resources.json`, where the published deck entry repeats the display data and declares its package and optional previews. Update both the sidecar and the matching catalogue entry in the same commit. Do not publish a bare `.apkg` as a plugin resource without complete metadata, a matching catalogue entry, and verified package facts.

The plugin validates the catalogue-declared path, byte size, and SHA-256 before passing a downloaded package to Anki's native import operation. It does not inspect or alter the package itself.
