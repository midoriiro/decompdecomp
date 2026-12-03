# Global Compilers & Tools

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:508–513; js/pages.js:152–250; js/project.js:682–711; app.css:540–545,1065–1070.

## Layout and filters

Compilers & tools / What builds your games. Intro explains automatic project toolchain installation and proprietary consent (IDO, CodeWarrior, Visual C++). showToolsPage loads state and renderTools. toolChips: All, dynamic unique platform groups in backend order (first slash replaced with comma-space in label), Tools for entries without platform. Per-group counts and total count from S.st.toolchains; selected chip on; toolFilter retained in page memory, not persisted preference. toolGrid auto-fill minmax(270px, 1fr), gap 12px. No fixed compiler catalog hardcoded in UI.

## Cards and state precedence

Header name and conditional proprietary/platform/Linux VM chips; description t.use. Local copies displayed before action row (see [LOCAL_TOOLCHAIN](LOCAL_TOOLCHAIN.md)).
| Condition (ordered) | Action/status |
| --- | --- |
| !supported | not available for this computer |
| local and installed | Add a copy |
| local and not installed | Choose your folder |
| installed (nonlocal) | ✓ installed |
| changed (nonlocal, not installed) | changed since you installed it; Install again |
| other supported nonlocal | Install |

Install button disabled during installToolchain call, reenabled finally; proprietary native confirmation with source when available; [INSTALL_TOOLCHAIN](INSTALL_TOOLCHAIN.md) covers job dialogue. Success reloads state/catalog and relevant project stats, error feedback. No uninstall control for downloaded tools in this card; Remove applies to registered local copies.

## Linux runner card

Prepended when linux_vm exists and filter is All or filtered rows contain linux_vm toolchain. Local Linux compiler runner / macOS; dedicated Colima VM, local compiles, no network. Ready checkmark or backend reason; Check Linux runner / Prepare Linux runner both call prepareLinuxVm and same dialog. See [LINUX_RUNNER](LINUX_RUNNER.md). Runner card not included in toolchain category counts.

Parity: TLS-01–16, TLS-18–19. Exact dynamic catalog and runtime availability deferred.
