# PSASBR Single `patch.psarc` Mod Manager (PS3 & RPCS3)

A standalone Windows tool for combining character model swaps, brand-new Slot 4 (`c3`) costumes, portraits, HUD icons, and merged voice lines into a **single PS3 retail AES-CTR `patch.psarc`** — compatible with both **RPCS3** and **real PS3 consoles (CFW / HEN)** with **zero EBOOT patches** required.

---

## Features

- **Online Mod Catalog + Offline Local Mods:** Fetch verified mods directly from the built-in GitHub Releases catalog (auto-verified via SHA-256), or use local `.zip` packs / folders in `mods/`.
- **Modular Sub-Component Toggles:** Pick exactly which parts of each mod to install (models/textures, portraits, Option A HUD icon, alternate color palettes/swatches, and voice lines).
- **Single-Pass Retail AES-CTR Builder:** Packs all selected mods into one clean `patch.psarc` in a single pass while keeping your base `patch.psarc` strictly read-only.
- **Slot-Level Audio Bank Merger (`SBlk v5`):** Splices individual voice cues (such as announcer select lines in `front_end_vo.eng.bnk`) per slot without overwriting other characters or custom lines.
- **Conflict Checker:** Warns before building if two selected mods modify the same file paths.
- **Built-In PS3 FTP Client:** Connect directly to **webMAN MOD** or **multiMAN**, auto-detect your installed PSASBR Title ID, pull your `patch.psarc`, and push the rebuilt `patch.psarc` back to your PS3 with automatic `.bak` backup.

---

## Included Starter Mods

| Mod | Target Character & Slot | What's Included |
| :--- | :--- | :--- |
| **Albert Wesker → Drake** | Nathan Drake (`c0`–`c3`) | Wesker `c0`–`c3` meshes/textures, equipment swaps, CSS/loadscreen portraits, roster & HUD icons, `dravo-drake` voice bank + 4 merged announcer lines |
| **C. Viper → Nariko** | Nariko (`c0` & Goddess) | C. Viper `c0` and Goddess models & textures |
| **Master Chief → Isaac (`sbi`)** | Isaac Clarke (`c1`) | Master Chief `c1` meshes/textures & CSS portrait |
| **Specter → Spike Slot 4 (`c3`)** | Spike (new `c3` slot) | Standalone zero-EBOOT 4th costume slot (no disc/USRDIR files required), `p1`–`p3` alternate color palettes + matching CSS swatches, Ape Escape 2 portraits, Option A custom HUD face icon |
| **Jetstream Sam → Raiden Slot 4 (`c3`)** | Raiden (new `c3` slot) | Standalone zero-EBOOT Unmasked Jetstream Sam 4th costume slot, isolated red Murasama blade, `p1`–`p3` alternate color palettes + matching CSS swatches, official-render CSS & VS Load portraits |
| **Gordon Freeman → Isaac (`sbi`) Slot 4 (`c3`)** | Isaac Clarke (new `c3` slot) | Standalone zero-EBOOT Half-Life Gordon Freeman 4th costume slot, 4 HEV suit palettes + matching CSS swatches, custom CSS & VS Load portraits, Option A custom HUD face icon |

---

## Quick Start (RPCS3 / PC)

1. **Download the App**
   - Go to the [**Releases**](https://github.com/Squodo97/psasbr-mod-manager/releases) page and download **`PSASBR_Mod_Manager.exe`**.
   - Place `PSASBR_Mod_Manager.exe` inside its own dedicated folder (for example, `C:\PSASBR_Mod_Manager\`) so its downloaded mods, settings, and output folders stay organized.
   - *Note:* Because this is an unsigned community `.exe`, Windows SmartScreen may show *"Windows protected your PC"* on first launch — click **More info → Run anyway**.

2. **Fetch & Select Mods**
   - Launch `PSASBR_Mod_Manager.exe` (the online catalog URL for this repository is already pre-filled).
   - Click **Refresh Online Mods**, download the mods you want, and check the boxes on the left to enable them and toggle their sub-components.

3. **Set Your Paths (`Build patch.psarc` tab)**
   - **Base patch.psarc:** Browse to your clean, unmodified game update `patch.psarc` (e.g., from `dev_hdd0/game/<TitleID>/USRDIR/patch.psarc`). *This file is never modified, and no disc/BDVD or DLC USRDIR folders are required.*
   - **Output patch.psarc:** Where the newly built `patch.psarc` will be saved.

4. **Build & Install in RPCS3**
   - Click **Build Unified patch.psarc**.
   - Back up your original `patch.psarc`, then copy the newly built output `patch.psarc` into your RPCS3 game update folder:
     ```text
     <rpcs3>/dev_hdd0/game/<TitleID>/USRDIR/patch.psarc
     ```
     *(Common Title IDs: `BCES01436` EU, `BCUS98472` US, `BCJS30083` JP, `NPEA00383` EU PSN, `NPUA80316` US PSN, `NPJA00090` JP PSN.)*

---

## Direct PS3 Transfer via FTP (CFW / HEN)

You can pull your game files from a real PS3 and push your rebuilt `patch.psarc` directly over your local network:

1. Enable FTP on your PS3 (**webMAN MOD** or **multiMAN**) and verify your PS3 and PC are on the same network.
2. Open the **PS3 FTP (webMAN / HEN)** tab in the app.
3. Enter your **PS3 IP** (leave **User (blank=anon)** and **Password** blank for standard anonymous webMAN FTP) and click **Connect & Auto-Detect PSASBR**.
4. *(Optional)* Click **Pull patch.psarc from PS3** if you don't already have your base `patch.psarc` on your PC.
5. Build your modded archive in the **Build patch.psarc** tab.
6. Return to **PS3 FTP (webMAN / HEN)**, keep **Backup remote patch.psarc -> patch.psarc.bak before pushing (if no .bak exists)** checked, and click **Push Output patch.psarc to PS3**.

---

## Adding Local / Offline Mods

Want to use mods downloaded separately or test your own packs offline?

- **Drag & drop** a mod `.zip` directly onto the Mod Manager window, **or**
- Click **Import Local Mod (.zip)...**, **or**
- Click **Open mods/ Folder** and place unpacked mod folders (`mod.json` + assets) directly inside `mods/` next to `PSASBR_Mod_Manager.exe`.

---

## Creating & Packaging Custom Mods

To make a custom mod readable by **PSASBR Single `patch.psarc` Mod Manager**, package it with a `mod.json` manifest and folders whose structure mirrors internal `patch.psarc` paths.

### 1. Folder / `.zip` Layout

```text
my_custom_mod/
├── mod.json
├── thumb.png                         # Optional (128x128 PNG preview icon)
├── models_tex/                       # Folder name matches component "files_dir"
│   └── characters/
│       └── nariko/
│           ├── costumes/_ps3/
│           │   └── nariko.c0.p0.cskn
│           └── textures/_ps3/
│               └── narikobody_d.ctxr
└── portraits/                        # Optional second toggleable component
    └── ui/
        └── textures/
            └── character_select/
                └── portraits_char/_ps3/
                    └── char_nariko_c0.ctxr
```

- Every file inside a component's `files_dir` is injected at `/<relative-path>` inside `patch.psarc` (casing is automatically matched to existing archive entries when present).
- When zipping for distribution or drag-and-drop import, `mod.json` may live either **directly at the root** of the `.zip` or **inside a single top-level folder** (such as `my_custom_mod/mod.json`).
- Each mod needs a unique `id` (use lowercase letters, numbers, and underscores). Local folders in `mods/` take priority over cached online mods with the same `id`.

### 2. Example `mod.json`

```json
{
  "id": "my_nariko_swap",
  "name": "My Custom Mod -> Nariko",
  "character": "Nariko",
  "slot": "c0",
  "version": "1.0.0",
  "author": "YourName",
  "description": "Replaces Nariko Costume 0 (c0) meshes, textures, and CSS portrait.",
  "thumbnail": "thumb.png",
  "components": [
    {
      "id": "models_tex",
      "name": "Models & Textures",
      "description": "Custom CSKN meshes and CTXR textures.",
      "default_enabled": true,
      "files_dir": "models_tex"
    },
    {
      "id": "portraits",
      "name": "CSS Portrait",
      "description": "Character Select portrait override.",
      "default_enabled": true,
      "files_dir": "portraits"
    }
  ]
}
```

### 3. Optional Advanced Component Fields

For specialized mods (zero-EBOOT 4th slots, balance-safe fallback bundles, or voice cue merging), components also support:

| Field | Purpose |
| :--- | :--- |
| `fallback_files_dir` | Copies files **only if not already present** in the user's Base `patch.psarc` or staged by another mod (preserves official and community `.cbws` balance patches). |
| `bnk_patches` | Array of `{ "target_bnk", "cue", "sub_index", "blob_file" }` entries for slot-level Sony SCREAM `SBlk v5` audio merging (e.g., splicing individual lines into `/sound/banks/levels/_ps3/front_end_vo.eng.bnk`). |
| `c3_patch` | Unlocks a new 4th costume slot (`c3`), registers the portrait in `frontend.csmo`, and adds default `colorvariants.bcsv` swatches dynamically. |
| `swatch_override` | Overrides Character Select swatch colors in `colorvariants.bcsv` for a costume slot. |
| `cgpr_stream_hud_option_a` | Remaps a `c3` costume's `.cgpr` / `.cgpr.stream` HUD icon references cleanly without EBOOT edits. |

---

## Notes & Troubleshooting

- **Always build from a clean Base `patch.psarc`:** Do not feed an older modded `patch.psarc` into **Base patch.psarc** unless you intentionally want to keep existing custom audio lines merged inside `front_end_vo.eng.bnk`. Always keep an untouched backup copy of your original `patch.psarc`.
- **No game assets included:** This repository does not host or distribute any copyrighted game files; you must supply your own clean `patch.psarc` from your legal copy of *PlayStation All-Stars Battle Royale*.

---

## Building From Source (Developers)

```powershell
python -m pip install PySide6 pycryptodome pyinstaller
python build_exe.py
```

This outputs `dist/PSASBR_Mod_Manager.exe` and runs an automated `--self-test` verification.
