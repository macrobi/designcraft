# Hungarian spelling and hyphenation

Set the document text's character language to Hungarian (shown as Magyar in
the Hungarian interface; use `Hungarian`, `hu` or `hu-HU` in commands). This is
separate from the interface language. Spelling
uses the shared per-language path described in [Spelling](spelling.md). A
Hunspell dictionary on its own does not provide layout hyphenation.

The optional verified `hu` Language pack supplies hyphenation patterns. Native builds
read installed packs under the shared Craft Fonts store’s `language-packs` directory;
restart a native app after adding or replacing a pack. Web builds use explicitly
embedded packs. Without
usable patterns, Preflight still reports Hungarian as unavailable. A standard
pack provides ordinary breaks; replacement patterns additionally permit
`asszony` → `asz-szony`, `könnyen` → `köny-nyen` and `hosszú` → `hosz-szú`
when a line actually breaks there. The added glyphs are display only; the
document and PDF logical text retain the original spelling.

To test a build with the optional pack, first verify and unpack the archive
outside the source tree. The directory given to the build must contain
`hu/pack.toml`, the pack files and their licences. No pack data is added to
this repository.

```sh
export CRAFT_PROOF_PACKS_DIR=/absolute/path/to/unpacked-language-packs
export CRAFT_PROOF_EMBED_PACKS=hu
cargo test --locked -p designcraft-compose hungarian -- --include-ignored --test-threads=1
cargo test --locked -p designcraft-pdf hungarian -- --include-ignored --test-threads=1
cargo test --locked -p designcraft-engine hungarian_preflight_observes_pattern_availability
```

Run the Preflight test again with both pack variables unset to verify the
missing-pack warning. These tests do not publish or install a pack. The
expanded pack and installer rollout are separate from this change.

For a native installed-pack check without embedding, use a disposable Craft
Fonts store with the verified `language-packs/hu` directory and run the
Preflight test on its own with `CRAFT_FONT_STORE` pointing to that store and
`DESIGNCRAFT_TEST_INSTALLED_HU=1`. No app installs or updates the pack.
