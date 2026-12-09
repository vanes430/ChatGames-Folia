# ChatGames-Folia

Folia/Canvas 26.1.2 patch layer for ChatGames-Premium 2.0.4 (proprietary base
jar vendored at `libs/chatgames/ChatGames-Premium-2.0.4.jar`).

ChatGames 2.0.4 already declares `folia-supported: true`, but all of its
scheduling goes through `ChatGamesScheduler`, which delegates to a bundled
copy of FoliaLib. This patch layer removes that scheduler facade entirely:
every call site now invokes the Folia schedulers directly (global region /
entity / async) from its own class file, with no FoliaLib, PaperLib or
scheduler wrapper/helper classes in patched code. The original jar remains the immutable
base (Layer 1); source patches are Layer 2. No resource overrides are
needed beyond what the jar already ships.

## How it works

```
libs/chatgames/ChatGames-Premium-2.0.4.jar   (proprietary base, never edited)
        │  decompile_src.sh (Vineflower, shaded lib/ tree excluded)
        ▼
work/decompiled/  →  edit only in work/patched/  →  generate_patches.sh
        ▼
patches/*.patch   (generated outputs; headers from patches/meta.toml)
        ▼
./gradlew clean build  →  build/libs/ChatGames-Premium-2.0.4-folia-patched.jar
```

- Requires JDK 25.
- `canvas-api` is resolved dynamically (`26.1.2.build.+` in
  `gradle/libs.versions.toml`); patched sources compile against Canvas API
  plus the original jar.
- Shaded tree `org/nsider/chatgames/lib/**` is never decompiled or edited;
  it stays in the final jar via Layer 1 (this includes the bundled FoliaLib
  copy, which the shaded inventorymanager library still references
  internally and which therefore stays dormant-but-present).

See `AGENTS.md` for the hard rules agents must not break.
