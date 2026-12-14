# Decisions needed from the project owner

Nothing below was decided without you. Each item says what was done in the meantime and what it blocks.

| # | Decision | Done meanwhile | Blocks |
|---|---|---|---|
| 1 | **Supported After Effects versions.** ✅ **Decided 2026-12-14: After Effects 2027 only.** | `installer/supported_ae_versions.json` lists only After Effects 2027 (`"confirmed": true`, so `build_windows.ps1` no longer blocks a release build on this). The panel's CEP host range is `[27.0,99.9]` (`ae_host/panel/CSXS/manifest.xml`). Older versions were dropped, not tested. The 2027 registry key (`27.0`) and folder (`Adobe After Effects 2027`) follow the pattern of earlier versions and are **unverified** (`installer/ae_locations.json`). | Nothing, once you have checked the install paths on a real 2027 machine (`docs/install_test_checklist.md`, item 7). Say if you also want 2026 or earlier. |
| 2 | **Code-signing certificate.** | The installer builds unsigned (a `-Sign` switch is ready). INSTALL.md explains the Windows SmartScreen warning. The panel is also unsigned: it needs either a signed ZXP (cert + `ZXPSignCmd`) or `PlayerDebugMode=1` (set by the installer only with `-UnsignedPanel`, not for public release). | Public release without warnings. Buying a certificate is your call. |
| 3 | **Sample character.** | I created an original one (`service/voxy_service/assets/sample_character.png`, CC0, drawn by this project's code). | Replace it if you want your own art. |
| 4 | **Product license.** | `LICENSE.md` is a placeholder (all rights reserved). | Anything public. |
| 5 | **AGPL-3.0 upscayl-ncnn.** | Run as a separate program; obligations listed in `THIRD_PARTY_NOTICES.md`. | Bundling it. Please confirm you accept AGPL's source-offer duty for the shipped binary (or choose a different upscaler). |
| 6 | **Training data.** | `data/raw/` was empty. The generator draws its own CC0 characters and only uses reference sheets that have a provenance row with a known license or owner permission. | Real-art quality: send the reference sheets with their licenses. |
| 7 | **Real-art model quality.** | Models were trained on synthetic data only, on a CPU. | Release quality. Needs training on the RTX 3060 plus a corrected real-art set. |
| 8 | **Panel technology.** | CEP (HTML) panel behind a thin adapter; UXP migration is a swap of `adapters/cep.js`. See `docs/panel-technology.md`. Since the 2027 target was chosen, searches show After Effects now has a UXP **public beta** (27.1 and later) and CEP is still on until December 2028, so CEP stays the safer choice for 2027. | Confirm. I still could not read Adobe's own pages (only search summaries). |
| 9 | **Download page URL** for `docs/README-public.md`. | `DOWNLOAD_URL_TO_BE_SET` placeholder. | Public page. |
| 10 | **Windows version target.** | Windows 10/11 64-bit assumed. | INSTALL.md wording. |
| 11 | **Background layer placement.** | The redrawn background is added as one "Background" layer at the bottom of the composition, outside the groups. | Say if you want it inside a group. |
| 12 | **"Replace the single Hair layer".** | Replace switches the old Hair layer off (not delete) so Restore can bring it back. | Say if you want it deleted. |
