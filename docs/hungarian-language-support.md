# Hungarian spelling and hyphenation

Set the document's character language to Hungarian (hu or hu-HU); the UI
language alone does not select a proofing language. DesignCraft uses the
shared craft-proof library for spelling and Hungarian hyphenation. It does
not vendor another dictionary engine or Hungarian patterns.

## Language data

The optional updated hu Language pack, built in craft-i18n, contains the
existing Hunspell spelling pair and standard hyphenation patterns plus
`hyphenation.nonstandard`. All upstream data is pinned and verified by the
pack builder. No linguistic data is committed in DesignCraft. The full
licence texts and source provenance are included in the pack.

Native DesignCraft reads the suite's installed Language packs from the
shared font store, unless preferences are disabled. Configured and system
Hunspell dictionaries may also provide spelling. A spelling dictionary
alone does not supply the nonstandard hyphenation data. A pack installed
after startup is picked up on restart. The shared reader retains its
standard-pattern fallback; only the updated pack enables inserted letters.
Without usable Hungarian data for a word, automatic Hungarian line breaks
are disabled rather than guessed from English patterns.
An embedded pack is optional and usable on the web as well as native.

For release/test builds, obtain and verify the updated pack and unpack it
as `hu/` under a common folder:

```sh
export CRAFT_PROOF_PACKS_DIR=/absolute/path/to/unpacked-language-packs
export CRAFT_PROOF_EMBED_PACKS=hu
```

The existing format's standard patterns accompany the nonstandard file.
Publish a new immutable pack/index only after the updated installer and
reader and relevant consumers support the new filename.

## Layout and proofing

Nonstandard opportunities include a source boundary and display-only
letters. For example, asszony becomes asz-szony at a chosen line break.
The composed line width includes the additional letters, whereas story
text and extracted PDF text keep their original spelling. Explicit
hyphenation exceptions and no-break ranges take precedence, as before.
Hungarian spelling checks numbers with suffixes and uppercase words;
canonical Unicode lookup keeps the original story and byte offsets.

The default suite checks generic paths; the real Hungarian pack checks
are explicitly ignored until the verified pack is selected. Use an
isolated environment without competing native Hunspell dictionaries and
the real craft-fonts build input for the small-caps test:

```sh
cargo test --locked -p designcraft-compose hungarian -- --include-ignored --test-threads=1
cargo test --locked -p designcraft-pdf hungarian -- --include-ignored --test-threads=1
cargo test --locked -p designcraft-engine hungarian -- --include-ignored --test-threads=1
```

Shared linguistic fixture coverage belongs to craft-proof; the app tests
cover its integration, line breaking, rendering, PDF text, and proofing
options.
