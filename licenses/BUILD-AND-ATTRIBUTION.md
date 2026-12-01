# not-aim-xbox-port

Windows x64 compatibility runtime derived from VIctory. Modification date 2026-11-27. The runtime and these modifications are available under GPL-3.0-or-later. See LICENSE. The bundled source of each Cargo dependency retains its own notices under vendor.

Build on Windows with Rust 1.98.1, the x86_64-pc-windows-msvc target, Visual Studio C++ Build Tools and a Windows SDK. After extracting this archive, run these commands from the directory containing Cargo.toml. Cargo uses the included registry sources.

```powershell
.\build-port.ps1
target\diag\victory.exe --version
cargo test --offline --locked --profile diag -p victory-gpu --features diagnostics --lib shell::tests
cargo test --offline --locked --profile diag -p victory-formats --lib bcpack
```

Set VICTORY_BCPACK_TABLES to an independently supplied BCPack table file before testing the external-table path or starting the game. The supported file is 77,982 bytes with SHA-256 1f1d4760419202bb5672f0c428ce51e456b5d08fbaec8f371d043fd94e01c36b. The runtime checks the file when the texture decoder first needs it. The public executable has no copy of these tables. See the launcher's README for the Windows profile, the game directory, NVIDIA's separately obtained Streamline 2.14.16 runtime and the portable launcher scripts supplied as source in the parent archive.

The source snapshot includes the modified Windows project, test fixtures, build scripts, locked crate sources, and build files used for this release. Build tools and the Rust toolchain can be obtained independently. The Rust Standard Library's notices are included in the parent archive.

## Attribution

Based on [Op-lite/victory-scarlett](https://github.com/Op-lite/victory-scarlett/tree/bc264a417413f969ff0ec3849e5f34259f0df680). Sources adapted from [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound/tree/02fc18a20a1e1771374babcb44084f8de3275b96) include controller integration and NVIDIA Streamline integration. The display-mode and FidelityFX interop sources also credit [DexNom/VIctory](https://github.com/DexNom/VIctory). See README-upstream.md and the individual source headers for earlier contributors.

Ported from [Anaconda](https://github.com/e85442695-beep/anaconda) (GPL-3.0-or-later): the diffuse ambient floor (`VICTORY_AMBIENT_FLOOR`, `victory-gpu/src/ambient.rs`) and the raised priority of helper threads the submitting thread waits for (`VICTORY_HELPER_PRIORITY`, `victory-gpu/src/cores.rs`). The launcher's `VICTORY_VRAM_MB`, `VICTORY_TEARING` and several other settings follow Anaconda's names.

Ported from [VIctory-NVIDIA](https://github.com/) (GPL-3.0-or-later): static samplers primed in their kept order when the device is made, before Streamline, and pipelines whose samplers all hold primed places kept in the pipeline library with those places in their names (`victory-gpu/src/pipeline/sampler_order.rs`, `library.rs`); the heat-haze shader hash left out by default.

Local work includes ultrawide DLSS presentation, per-career pipeline scheduling, CPU and thread profiling, keyboard/mouse integration, independent game-cache entries for output modes, and the portable launcher. The release updates the window title and reads the texture decoding tables at run time. All game files and generated results are supplied or created on the user's computer.

The Full HD profile caps both higher entries of the guest's SDR mode list at 1920 × 1080 and applies the frontend projection at the selected dimensions. Its 18 MiB scanout pool holds the two tiled 1080p scanout surfaces. DLSS Quality targets a scene size of 1280 × 720. A larger monitor displays a centered 1920 × 1080 borderless client at native pixel size. The display mode and scale are part of the prepared image's cache path.

The optional VICTORY_SKIP_UNUSED_STAMPS experiment is disabled by default. Its guarded path skips writes to a redundant page-generation table only with compatible journal settings. The recorded profile logs whether these guards enabled the change.

Optional, off by default: MFG Unlocker (github.com/dashdogy/MFG-Unlocker, MIT, by its author, not part of VENOM) is downloaded on request from its own release v1.7.2, checked against the SHA-256 the author published, and loaded before Streamline (VENOM_MFG_UNLOCKER=1 / VENOM_FORCE_3X_RTX40=1). Loading it the way VIctory-NVIDIA does is ported from VIctory-NVIDIA (GPL-3.0-or-later). It is not made or supported by NVIDIA.

## foxhound (readmet3xt-lab/foxhound, GPL-3.0-or-later)

The engine's Windows 10 support (apps/victory/src/agility.rs and build.rs: the D3D12SDKVersion / D3D12SDKPath
exports and the delay-loaded d3d12.dll) is taken from foxhound, whose version matching follows
trustno1-coder/VIctory-NVIDIA. On Windows 10, Start.ps1 fetches Microsoft's D3D12 Agility SDK runtime
(D3D12Core.dll, package Microsoft.Direct3D.D3D12 1.620.2 from nuget.org) onto the player's PC and keeps it only when
it is validly signed by Microsoft; it is not shipped with VENOM and stays under Microsoft's licence (LICENSE.txt beside it).

