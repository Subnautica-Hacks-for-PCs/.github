<p align="center"><a href="#esp-loot">ESP & Loot</a> · <a href="#inventory-tools">Inventory Tools</a> · <a href="#movement">Movement</a> · <a href="#config">Config</a> · <a href="#setup">Setup</a> · <a href="#tuning">Tuning</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">Subnautica Hacks for PCs</h1>

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="subnautica hacks for pcs esp inventory movement download" height="56">
  </a>
</p>

<p align="center"><b>Written the way a tool gets written when the author plays the game.</b></p>
<p align="center"><sub>External build · 2026 · Windows 10 / 11 · 64-bit</sub></p>

Running Subnautica on hardware from a few years ago means every unnecessary draw call is visible in the corner of your eye. The overlay here is deliberately boring: flat rectangles, no gradients, no animation, no blurred panel behind the menu. Built around a stock mouse with no onboard profile support.

> **What this is:** an external panel for **Subnautica** — written the way a tool gets written when the author plays the game. It manages tools for a copy you already own; it does not download or supply the game.

| | |
|---|---|
| Product | Subnautica Hacks for PCs |
| Type | External panel |
| Game | Subnautica |
| Platform | Windows 10 / 11, 64-bit |
| Config | Plain text, `config/panel.ini` |
| Status | Concept build |

---

<a id="reality"></a>
## ⚠️ What this is not

Every module can be switched off independently. A build where the aim module cannot be disabled is a build that will get someone caught by their own settings, not by the game.

---

<a id="esp-loot"></a>
## ESP & Loot

- Distance readout with a configurable cap
- Minimal mode — two colours, boxes only
- Colour themes that survive bright and dark maps
- Visibility state — visible, occluded, last known
- Per-element toggles for every marker
- Refresh rate limiter so the overlay does not cost frames

The visibility state is the part that decides whether an overlay is usable. A box through a wall and a box in the open look identical in most builds, which is why those overlays get switched off after a week.

---

<a id="inventory-tools"></a>
## Inventory Tools

- Container highlighting through walls
- Inventory sort by value, weight or slot
- Crafting cost lookup without leaving the game
- Loot filter with per-rarity rules and a saved profile
- Auto-pickup whitelist with a weight cap
- Stash search that reads tooltips, not just names
- Bulk split and merge in one action

The whitelist is the part people skip, and it is the reason auto-pickup fills an inventory with the wrong things.

---

<a id="movement"></a>
## Movement

- No-clip confined to free-camera mode
- Climb assist for ledges the game refuses
- Speed multiplier with a conservative ceiling
- Super jump height control
- Instant stop that cancels momentum on release
- Movement profile that disables itself in menus
- Teleport to map marker or squad member
- Gravity scale adjustment

Movement modules are the ones people break their own game with. Every value here has a ceiling for that reason, and the ceiling is lower than the one you would pick.

---

<a id="config"></a>
## ⚙️ Config reference

`config/panel.ini` holds 12 keys. Everything else derives from them.

| Key | Type | Meaning |
|---|---|---|
| streamproof | 0 / 1 | Exclude the overlay from capture software |
| smooth_ms | 5–200 | Travel time from trigger to target |
| vis_check | 0 / 1 | Refuse engagement on occluded targets |
| hitbox | head / chest / nearest | Priority when several parts are visible |
| log_level | quiet / normal / debug | How much reaches logs/session.log |
| save_on_exit | 0 / 1 | Write the active profile when the panel closes |
| profile | name | Selects a file from config/profiles/ |
| trigger_delay | 0–250 ms | Delay before the trigger fires |
| overlay_hz | 30–144 | Overlay refresh cap, independent of the game |
| loot_filter | name | Rarity rules for highlighting |
| weight_cap | number | Stop auto-pickup above this weight |
| craft_lookup | 0 / 1 | Show recipe costs in the tooltip |

A profile is a text file. Copy it to another machine and the behaviour is identical — same radius, same smoothing, same priority. Nothing is hidden behind an account and nothing is written to the registry.

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the orange Download button at the top of this page
2. Extract outside Program Files — the panel writes its own config
3. Right-click Panel.exe -> Run as Administrator
4. Start Subnautica and load into a practice, offline or private session
5. Press the menu key, enable one module, save the profile
6. Raise one value per session until it stops feeling wrong
```

**Three notes worth reading before step 1:**

- **Close capture software on the first run.** Two overlay hooks in one process is the most common reason for a black screen.
- **Match the display scaling.** A 1440p panel on a 125 % desktop places the FOV ring off centre.
- **Run as Administrator if the game does too.** A lower-integrity process cannot draw over a higher one.

---

<a id="tuning"></a>
## 🎛️ Tuning order

Six values, in sequence. The list is short because most settings people change first have the smallest effect.

| Step | Setting | Why it comes here |
|---|---|---|
| 1 | Sensitivity multiplier | A wrong base makes every other slider feel random |
| 2 | FOV radius | Wide FOV hides bad smoothing |
| 3 | Hitbox priority | Only matters after the radius is correct |
| 4 | Per-weapon profile | Last, because it multiplies everything above |
| 5 | Overlay elements | Cosmetic, so it comes after the behaviour |
| 6 | Log level | Only useful once the setup is stable |

Most people start at step 5 and wonder why nothing feels consistent.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Colours unreadable on one map | Theme tuned for a dark scene | Use the light theme |
| Overlay flickers | Two overlays fighting for topmost | Disable one of them |
| Game crashes on launch | Overlay conflict with another tool | Close capture software, retest |
| Antivirus deletes the loader | Heuristic on packed binaries | Add an exclusion for the folder |
| Settings not saving | Folder is read-only | Move out of Program Files |
| Menu key does nothing | Key already claimed by the game | Rebind it in config/panel.ini |
| Panel lags behind the cursor | Overlay on a different refresh rate | Match overlay_hz to the display |
| Trigger fires too early | Delay below reaction floor | Raise trigger_delay |

---

<a id="faq"></a>
## ❓ FAQ

**Does it work in windowed mode?**
Yes. Borderless is recommended; exclusive fullscreen is the case that breaks overlays.

**Why are the defaults so conservative?**
Because an overshoot is harder to diagnose than a weak setting. Raising a value takes ten seconds; finding out why a duel felt wrong takes an evening.

**How do I remove it completely?**
Close the panel, delete the folder. If you copied a profile elsewhere, delete that too.

**Is the log safe to share?**
It records timestamps, module states and config values. It does not record your account name or anything from chat.

**How often are builds updated?**
When the game changes something the panel reads. There is no calendar, only a version note.

**Can any panel guarantee a result?**
No. Nothing external can promise a particular outcome in a protected match, and any page that says otherwise is either lying or about to be removed.

**Why is there no one-click setup?**
Because the correct values depend on your sensitivity, display and FOV. A preset that works for the author is a guess for you.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

**Core terms — the ones people type first**
subnautica hacks, subnautica hack, subnautica cheats, subnautica cheat, subnautica hacks pc, subnautica cheats pc, subnautica hacks for pcs, subnautica cheats for pcs, subnautica hacks for pc, subnautica cheats for pc, subnautica hack download, subnautica cheat download, subnautica hacks 2026, subnautica cheat 2026, subnautica hack tool, subnautica cheat tool

**Aimbot — its own search stream**
subnautica aimbot, subnautica aim assist, subnautica silent aim, subnautica aimbot download, subnautica aimbot settings, subnautica aimbot fov, subnautica aimbot smooth, subnautica aimbot config, subnautica aim lock, subnautica aimbot pc, subnautica aimbot 2026, subnautica aimbot hitbox

**ESP and wallhack — second largest**
subnautica esp, subnautica wallhack, subnautica esp download, subnautica box esp, subnautica skeleton esp, subnautica player esp, subnautica radar hack, subnautica see through walls, subnautica esp settings, subnautica esp distance, subnautica chams, subnautica glow esp

**Problem intent — highest conversion**
subnautica hacks not working, subnautica hack not working after update, subnautica hack crash, subnautica hack wont inject, subnautica hack not loading, subnautica hack error, subnautica hack antivirus, subnautica hack black screen, subnautica overlay not showing, subnautica hack after patch

**Question intent**
are subnautica hacks safe, can you get banned for subnautica hacks, do subnautica hacks work, is there a subnautica aimbot, best subnautica hacks, subnautica hacks reddit, subnautica cheat review, subnautica hack legit, is subnautica hack worth it

**Long tail — almost no competition**
subnautica hacks after update 2026, subnautica hacks on new pc, subnautica hacks second account, subnautica hacks without admin, subnautica hack folder location, subnautica hacks uninstall, subnautica hacks low end pc, subnautica hacks 60 fps, subnautica hack config file, subnautica hacks two monitors

**Download intent**
how to get subnautica hacks, how to install subnautica hacks, subnautica hacks download, subnautica hack loader, subnautica hack injector, where to download subnautica hacks, subnautica hacks no key, subnautica cheat loader 2026

**Format searches**
subnautica trainer, subnautica trainer pc, subnautica mod menu, subnautica cheat menu, subnautica external cheat, subnautica private cheat, subnautica cheat panel, subnautica overlay hack, subnautica cheat program

**Loot and inventory**
subnautica loot filter, subnautica auto loot, subnautica inventory hack, subnautica item highlight, subnautica stash search, subnautica loot radar, subnautica resource hack

**Building and placement**
subnautica blueprint tool, subnautica build helper, subnautica base design tool, subnautica placement grid, subnautica material counter

**Comparison**
best subnautica hacks 2026, subnautica hacks vs, subnautica cheat comparison, top subnautica cheats, subnautica aimbot vs aim assist, best subnautica cheat 2026, subnautica hack tier list

**Movement**
subnautica speed hack, subnautica fly hack, subnautica teleport hack, subnautica noclip, subnautica super jump, subnautica walk speed, subnautica gravity hack, subnautica movement mods, subnautica sprint hack

---

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="subnautica hacks esp inventory movement config download" height="56">
  </a>
</p>

<p align="center"><sub>Subnautica · 2026 · <code>subnautica-hacks-for-pcs</code></sub></p>
