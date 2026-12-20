# Options, Keybinds & Installing Packs

Everything you need to know to customize **Reimagined Intro** and install custom Intro Packs.

> **Tip:** Almost every setting adapts to your **active Intro Pack**. If a setting is greyed out, the pack you currently have selected does not include that feature (for example, `Intro Volume` shows `No Audio` if a pack has no sound file).

## Opening Menus & Keybinds

On the **Title Screen**, you have three ways to access Reimagined Intro:

1. **Minecraft Options:** Click **Options... > Reimagined Intro...** *(can be hidden in settings)*.
2. **Keyboard Shortcuts:** Works directly on the **Title Screen**.
3. **Mod Menu (Fabric):** Click **Reimagined Intro** in the Mods list.

### Default Keybinds

You can rebind any key under **Options > Controls > Key Binds > Reimagined Intro**.

| Default Key | Action | Where it works |
| :---: | :--- | :--- |
| **`F6`** | **Replay Startup Intro** | Title Screen *(if the active pack has an intro)* |
| **`F7`** | **Open Options** | Title Screen *(useful if you hide the Options button!)* |
| **`F8`** | **Open Intro Packs** | Title Screen |
| **`ESC`** | **Skip Intro / Stop Audio** | Skips during intro playback; stops leftover intro audio on the Title Screen |

## Installing Intro Packs

Open the **Intro Packs** screen (**`F8`** or **Options > Reimagined Intro...**) to switch between **Installed** and **Online** packs:

1. **Online Marketplace (`Online` tab):**
   - Browse official and community packs, type in the search bar to filter by name/author, and click **Download**.
   - Click the refresh button (**`🗘`**) to check for newly added packs.
2. **Direct URL (`Online` tab > `+ URL`):**
   - Paste any direct `.zip` link (such as a GitHub Release link) and click **Download & Install** *(max `512 MB`)*.
3. **Local `.zip` or Folder (`Installed` tab > `Open Folder`):**
   - Click **Open Folder** to open `.minecraft/intros/`.
   - Drop a pack `.zip` or unzipped pack folder inside, then return to Minecraft and click **`🗘`** to load it.

### Using Pack Cards
- **Select** *(or click the card)*: Makes the pack active.
- **Preview**: Plays the pack's startup intro right away.
- **`✕` (Red button)**: Uninstalls a custom pack from your `intros` folder *(the built-in **Reimagined Intro** pack cannot be removed)*.
- **Hover any card**: Shows version, resolution, FPS, file size, included features (`Intro`, `Title Screen`, `Audio`), and description.

## All Options Explained

Press **`F7`** on the Title Screen (or click **Options...** inside the Intro Packs screen) to open **Reimagined Intro Options**.

![Reimagined Intro Options Overview](https://cdn.modrinth.com/data/cached_images/dced7adb41ec9d9658db19f1ea4c4d657bc2a4bc_0.webp)

### Startup Intro
- **Values:** `Yes` *(default)* / `No`
- **What it does:** Plays the active pack's startup animation right after the Mojang loading screen when launching Minecraft.
- **Note:** Disabled if the active pack does not include an [`intro/`](Creating-and-Submitting-Packs#1-folder-structure) animation.

### Title Screen
- **Values:** `Animated` *(default)* / `Static`
- **What it does:**
  - **`Animated`**: Plays the active pack's looping animation across the Title Screen background and hides the overlapping vanilla Minecraft logo/version watermark for a clean cinematic look.
  - **`Static`**: Displays a standard rotating Minecraft panorama instead (uses the pack's custom [`panorama/`](Creating-and-Submitting-Packs#1-folder-structure) if included, or falls back to Minecraft's vanilla panorama).
- **Note:** Locked to `Static` if the active pack does not include [`loop/`](Creating-and-Submitting-Packs#1-folder-structure) frames.

| Before (`Static`) | After (`Animated`) |
| :---: | :---: |
| ![Title Screen Static](https://i.ibb.co/NdyPBPTm/before.png) | ![Title Screen Animated](https://i.ibb.co/gbYd7tXs/after.webp) |

### Skip Prompt
- **Values:** `Yes` *(default)* / `No`
- **What it does:** Controls whether the subtle `ESC to skip` hint appears in the bottom-right corner ~1.5 seconds into the startup intro. Even when hidden, pressing **`ESC`** still skips the intro.

| Before (`No` — Hidden) | After (`Yes` — Shown) |
| :---: | :---: |
| ![Skip Prompt Hidden](https://i.ibb.co/0VZMtvtV/hidden.png) | ![Skip Prompt Shown](https://i.ibb.co/qM4bK8c5/show.png) |

### Options Button
- **Values:** `Shown` *(default)* / `Hidden`
- **What it does:** Shows or hides the **Reimagined Intro...** button inside Minecraft's **Options** menu. Hide this if you want a completely clean vanilla Options menu — you can still open Reimagined Intro anytime with **`F7`** or **`F8`** on the Title Screen (or via Mod Menu on Fabric).

| Before (`Shown`) | After (`Hidden`) |
| :---: | :---: |
| ![Options Button Shown](https://i.ibb.co/PvnZ4MLH/before.png) | ![Options Button Hidden](https://i.ibb.co/CKMz1HY5/after.png) |

### Intro Volume
- **Values:** `0%` – `100%` *(default `100%`)*
- **What it does:** Adjusts playback volume for the active pack's [`audio.ogg`](Creating-and-Submitting-Packs#1-folder-structure). Displays `No Audio` if the current pack has no audio file.

### Resolution, FPS & Cache Controls
If high-resolution (`1440p`) packs feel laggy on your PC or use too much memory, you can downscale playback right inside Options — **no separate Lite version needed**.

- **Resolution (`Max` / `1080p` / `720p` / `480p`):**
  - Lowers the frame resolution used during playback while keeping the aspect ratio intact. Only presets lower than the active pack's source resolution are shown.
- **FPS (`Max` / `60` / `30` / `15`):**
  - Lowers playback frame rate by sampling fewer frames over the same duration, keeping **audio perfectly in sync**. Only presets lower than the pack's native FPS are shown.
- **`Apply` Button:**
  - Starts preparing the downscaled frame cache under `.minecraft/cache/reimagined-intro/`. Shows generation progress (`%`), then turns green (**`Ready`**) once finished.
- **`✕` (Clear Button):**
  - Resets both **Resolution** and **FPS** back to **`Max`** and deletes cached downscaled files to free disk space.

## Config File, Mod Compatibility & Upgrading from v2

- **Config Location:** Settings are stored in `.minecraft/config/reimagined-intro.json`.
- **Mod Compatibility (`4.1.0+`):** Compatible with loading/fade-removal mods such as **RRLS (Remove Reloading Screen)** and **Fadeless** — Reimagined Intro plays on initial startup while leaving mid-game resource pack and server pack reloads untouched.
- **Upgrading from v2 (FancyMenu):** Reimagined Intro `3.0.0+` is completely standalone. If old v2 FancyMenu layouts are detected on startup, a built-in migration prompt will offer to disable them cleanly so screens do not overlap.
