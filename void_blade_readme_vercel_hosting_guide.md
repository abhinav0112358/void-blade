# VOID BLADE: Dunwall Echoes

A 3D *Dishonored*-inspired first-person / third-person action-combat game built in a single HTML file with **Three.js**, **Web Audio**, and a **real-time adaptive AI** that learns and counters your fighting patterns.

---

## Features

- **Real-Time Adaptive Pattern-Learning AI**: Tracks your attack frequency, 1-step & 2-step Markov sequences, and strafing habits live. Repeat patterns and enemies will start dodging, parrying, or deflecting bullets—mix up your strikes for **Unpredicted Hits (+35% DMG)**.
- **3 Unique Opponents (Distinct 3D Facial Features & AI Tiers)**:
  - **City Watch Officer** — Scarred face, handlebar mustache, beard, and peaked brass-badged helmet (*Standard AI*)
  - **The Whaler** — Hooded Dunwall gasmask, brass-rimmed glowing goggles, and twin respirators (*High AI*)
  - **Void Archon** — Porcelain assassin mask, glowing cyan Void forehead sigil, iron jawplate, and crown spikes (*Apex AI*)
- **Dynamic Enemy Combat**: Enemies unleash **Upside-Down Strikes**, **Slashes Across**, and **Piercing Thrusts**, chain 2-hit combos, perform **Shadow-Dodges**, and raise active **Parry Stances** (break them with your pistol or Void powers).
- **Selectable Void Powers**:
  - **Special `[E]`** *(quick-switch mid-duel with `1`, `2`, `3`)*: **Blink Strike**, **Far Reach**, or **Bend Time**
  - **Ultimate `[Q]`** *(shatters guard & scrambles AI memory)*: **Void Tempest**, **Void Swarm**, or **Shadow Walk**
- **Dunwall Flintlock Pistol**: 6-round chamber with 3D tracer rounds, muzzle flash, recoil, and reload mechanics.
- **Agility Double Jump**: Press `SPACE` twice to surge forward in mid-air and chain into Aerial Plunge Slashes.
- **Zero Build Step**: 100% self-contained single-file web app with procedural cobblestone textures and synthesized Web Audio.

---

## Controls

| Action | Key / Mouse |
| :--- | :--- |
| **Move / Strafe** | `W` `A` `S` `D` |
| **Jump / Double Jump Forward Surge** | `SPACE` (tap twice) |
| **Sword 3-Hit Combo / Aerial Plunge / Riposte** | `Left Mouse Button (LMB)` |
| **Block / Perfect Parry** *(time when blade glows)* | `CTRL` |
| **Fire Dunwall Pistol** | `F` or `Right Mouse Button (RMB)` |
| **Reload Pistol** | `R` |
| **Special Void Power** | `E` *(switch with `1`, `2`, `3`)* |
| **Ultimate Void Power** | `Q` |
| **Toggle Lock-On** | `Middle Mouse (Scroll Click)` or `G` |
| **Toggle First-Person / Third-Person** | `V` |
| **Toggle Fullscreen** | `B` |
| **Pause / Loadout Menu** | `ESC` or `P` |

---

## How to Upload to GitHub & Host Free on Vercel

Because **VOID BLADE** is a self-contained static HTML game with no backend or build tools required, it is already **100% Vercel-ready**.

### Step 1: Prepare Your Files
1. Create a folder on your computer named `void-blade`.
2. Download or copy `void_blade.html` into that folder and **rename it to `index.html`**.
3. Save this `README.md` file in the same folder.

Your folder should look like this:
```text
void-blade/
├── index.html
└── README.md
```

*(Optional: If you prefer keeping the filename `void_blade.html` instead of renaming it to `index.html`, create a file named `vercel.json` in the same folder with this content:)*
```json
{
  "rewrites": [
    { "source": "/", "destination": "/void_blade.html" }
  ]
}
```

---

### Step 2: Upload to GitHub (No Terminal Required)
1. Sign in to [GitHub](https://github.com) and click **+ → New repository**.
2. Name it `void-blade`, set it to **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag and drop `index.html` and `README.md` (and `vercel.json` if you used it).
5. Click **Commit changes**.

---

### Step 3: Deploy Live on Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with **Continue with GitHub**.
2. Click **Add New... → Project**.
3. Find your `void-blade` repository and click **Import**.
4. Leave all settings at their defaults:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** *(leave blank)*
   - **Output Directory:** *(leave blank)*
5. Click **Deploy**.

In ~20 seconds, Vercel will give you a live link like `https://void-blade.vercel.app` that you can share with friends!

> **Bonus:** Once hosted on your own Vercel HTTPS URL, browser Pointer Lock works natively without preview-iframe restrictions—so your mouse stays smoothly locked inside the game area in both windowed and fullscreen modes.