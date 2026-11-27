# oikoy.packs

Content expansion packs for [Oikoy](https://github.com/ecodiallc/oikoy).

An Oikoy host downloads packs from this repository at runtime, so a family can
add birthday-party prompts or a themed survey set without waiting for an app
release. A room that installs nothing plays the content the app ships with; a
room with no internet plays it too.

## What is here

```
index.json                        the catalog the app reads
rack-it/<id>.json                 Rack-It prompt decks
survey-says/<id>.json             Survey Says question pools
guess-the-book/<id>.json          Guess the Book verse decks
```

`index.json` is **generated** — do not hand-edit it. Edit or add a pack file,
then regenerate from the Oikoy repo:

```
dart run tool/gen_packs.dart
```

and copy `packs/` over this repository's root. (In Oikoy the two live side by
side: `packs/` in the Oikoy checkout *is* this repository's contents.)

## Authoring a pack

A pack is the same JSON shape the game already ships, so it gets the same
parser and the same invariants. Nothing new to learn:

**Rack-It** — `prompts`, each with a unique `id` and non-empty `text`:

```json
{ "version": "1.0.0", "prompts": [{ "id": "bp001", "text": "…" }] }
```

**Survey Says** — `questions`, each with a unique `id`, `text`, optional
`instructions`, and at least two `answers`. A `count` is the number of people
who gave that answer in the survey, and therefore its points, so answers are
ranked by it — give each one a distinct count:

```json
{
  "version": "1.0.0",
  "questions": [
    {
      "id": "ft001",
      "text": "…",
      "answers": [
        { "text": "…", "count": 41 },
        { "text": "…", "count": 22 }
      ]
    }
  ]
}
```

**Guess the Book** — `verses`, each with a unique `id`, `text`, and the
`book` / `chapter` / `verse` it comes from. `book` must be a name the game
knows.

```json
{
  "version": "1.0.0",
  "verses": [
    { "id": "pp001", "text": "…", "book": "psalms", "chapter": 23, "verse": 1 }
  ]
}
```

A pack may also carry catalog metadata beside its content, which the parsers
ignore:

| Key | Meaning |
|---|---|
| `name` | Shown in the app. Defaults to the file name, title-cased. |
| `description` | One line under the name. |
| `minAppVersion` | Oldest Oikoy build this pack may be offered to. |

The file name is the pack's `id`, so `rack-it/birthday-party.json` is the pack
`birthday-party`. Renaming the file renames the pack, which an installed copy
would not follow — ship a new version under the same name instead.

### Rules the generator enforces

- The game's own parser must accept the file. Anything it refuses stops the
  publish.
- At least two entries. A one-prompt deck cannot fill a round.
- Unique `id`s across the pack, as the parser requires.

## How the app uses it

1. The packs screen fetches `index.json`.
2. A pack's file is downloaded and its `sha256` is checked against the catalog
   before the bytes are used. A mismatch is refused.
3. The pack is parsed with the game's own parser. A pack that fails is never
   stored.
4. It lands in the device's preferences and appears in the host's Pack picker.

Only the host downloads. Players get content from the host over the local
network, so the table needs no internet even in a room playing a downloaded
pack.

The catalog also carries a `version` (a publication stamp and counter) and each
pack's `sha256` and `path`. Those are generated; the app compares a pack's
version against the installed one so an update replaces rather than duplicates
it.

## Publishing a change

1. Edit or add the pack file in the Oikoy checkout. Bump its `version` if the
   content changed — an unchanged version is an update the app will not offer.
2. `scripts/push-packs.sh` in the Oikoy checkout. It regenerates `index.json`,
   validates every pack, copies the result here, commits and pushes. Nothing is
   pushed when the packs are already current, and a pack that fails its game's
   parser stops the publish before anything is copied.
3. Commit the pack and the regenerated `index.json` in the Oikoy checkout too.
   That `packs/` directory is the source of truth; this repository is what hosts
   read.

The app reads `index.json` from
`https://raw.githubusercontent.com/ecodiallc/oikoy.packs/main/index.json`, so a
commit on `main` is live within a few minutes — there is no build and no
release. `raw.githubusercontent.com` caches for a few minutes as well, so a
just-pushed pack can take that long to appear to a host that is already online.

A pack's `path` in the catalog is relative to this repository's root, so
`rack-it/birthday-party.json` here is
`.../ecodiallc/oikoy.packs/main/rack-it/birthday-party.json` to the app. A pack
deleted in the Oikoy checkout is withdrawn here by the same script, which is
what keeps the catalog from offering a file that no longer exists.
