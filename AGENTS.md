# AGENTS.md — chatgames-folia

Patch layer Folia/Canvas 26.1.2 untuk ChatGames-Premium (proprietary, base jar
`libs/chatgames/ChatGames-Premium-2.0.4.jar` — persis satu jar di folder itu).

## Hard rules

- Edit hanya `work/patched/`. Jangan pernah edit `work/decompiled/`
  (read-only) atau `patches/*.patch` langsung — regenerate dengan
  `tools/scripts/generate_patches.sh`.
- Folia schedulers langsung di call site: `Bukkit.getGlobalRegionScheduler()`,
  `getRegionScheduler()`, entity `getScheduler()`, async scheduler. Dilarang
  FoliaLib / PaperLib / `Bukkit.getScheduler()` / `BukkitRunnable` / wrapper
  scheduler buatan sendiri di kode yang di-patch. Delay awal task minimum
  1 tick (0 ditolak Folia). Konteks workspace: helper scheduler terpusat
  hanya ada di NightCorePlugin (night-plugins) — repo ini tidak bergantung
  ke NightCore, dan facade internal `ChatGamesScheduler` dihapus
  sepenuhnya: semua call site memanggil Folia API langsung di file
  masing-masing.
- Baris yang disentuh patch wajib bersih dari nama obfuscated
  (`var1`, `var2x`, `nullxx`, …) — rename variabelnya di scope method terkait.
  Strip leftover Lombok `@Generated` saat menyentuh file.
- Header patch hidup di `patches/meta.toml` (target path → subject/body).
  File `.patch` adalah output generate murni — jangan edit manual.
- Shaded tree `org/nsider/chatgames/lib/**` tidak pernah di-decompile/di-edit;
  dia tetap di jar via Layer 1. Ini termasuk FoliaLib bundled yang masih
  direferensikan library inventorymanager secara internal (dormant untuk
  ChatGamesScheduler setelah di-rewrite direct Folia).
- Command privat, tidak boleh nabrak plugin lain. Jangan tambah command/alias
  baru tanpa cek label jar lain di server.
- Java 25 toolchain; `canvas-api` di version catalog selalu dinamis
  `26.1.2.build.+` — jangan hardcode nomor build.

## Commands

```bash
bash tools/scripts/decompile_src.sh      # libs/chatgames/*.jar -> work/decompiled/
bash tools/scripts/apply_patches.sh      # work/decompiled -> work/patched + apply patches
bash tools/scripts/generate_patches.sh   # regenerate patches/ (headers dari meta.toml)
./gradlew clean build                    # -> build/libs/ChatGames-Premium-<VER>-folia-patched.jar
```

`work/decompiled/`, `work/patched/`, `build/` gitignored dan bisa
diregenerate — jangan pernah commit ketiganya.
