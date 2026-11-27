<div align="center">

# Robrun Mod Trainer — Windows 10/11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://ndamase107.github.io/robrun-mod-trainer/)

[![win](https://img.shields.io/badge/Win-Windows_11-2f81f7?style=flat-square&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/Stars-4.9%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-1167-54aeff?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Script-0969da?style=flat-square&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Active-2ea44f?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xa1100E38Edc209BDa48F870d2aF072bd8e427b12</code> | <strong>TRON</strong>:&nbsp;<code>TPNGMiYXNz2EMZUcQx2jKvh8d7g6g5Df6W</code> | <strong>BTC</strong>:&nbsp;<code>164r8Aw3JPTVCc7eDiQB8iUZW4FjC4TZas</code></p>
</div>

</div>

---

Robrun Mod Trainer delivers real-time gameplay assistance and clean information overlays for Robrun without touching the core game design. Get instant readouts on the stats that matter, on-screen cues exactly when you need them, and toggles that keep every advantage a single keypress away. Every overlay is built to stay readable in the middle of the action, so the info works for you instead of cluttering your screen. It's a focused toolkit that sharpens awareness and control while leaving the rest of the game untouched.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Live stat overlays** — reads your run state in real time and surfaces the numbers that matter: speed, jump height, distance, and timer deltas, drawn cleanly over the game view so you never break flow to check a menu.
- **Adjustable movement tuning** — dial in walk speed, sprint multiplier, jump force, and gravity on the fly. Tweak, test, revert without restarting the run.
- **Checkpoint & respawn tools** — drop a marker anywhere, snap back to it instantly, or reset to the last safe point when a section goes sideways.
- **Practice mode helpers** — slow-motion playback, frame-step, and instant retry loops built for nailing tight jumps and shaving seconds off your route.
- **Route & split tracking** — compare your current pace against your best segments, with on-screen split callouts and a persistent personal-best reference.
- **In-game info panel** — a compact HUD that shows active modifiers, toggle states, and session stats at a glance, so you always know exactly what's running.
- **Hotkey-driven controls** — every feature is bound to a hotkey and rebindable, keeping your hands on the controls and your eyes on the game.
- **Preset profiles** — save and load tuning configurations for different playstyles or practice sessions, and switch between them mid-run.
- **Lightweight footprint** — overlays and assistance stay out of the render path, so frame pacing stays clean even with everything enabled.

## How it works

Robrun Mod Trainer hooks into the game process at runtime and layers its tooling on top of whatever you're already playing. No file patching, no mod loaders, no digging through game directories. Launch the trainer, start the game, and the assistance layer comes online with it.

**Gameplay assistance** runs through a lightweight overlay that reads live game state and exposes the controls you actually use: movement adjustments, resource and stat tweaks, spawn and encounter helpers, and quality-of-life toggles that cut busywork without rewriting the game around you. Every option is opt-in and applied instantly, so you can flip something on, feel it out, and flip it back off mid-session. Hotkeys are configurable, and nothing fires unless you tell it to.

**Information overlays** surface what the game keeps hidden or buries in menus: live stats, entity and item data, positional readouts, and state indicators rendered on screen in real time. The overlays are toggleable and lightweight by design so they inform your decisions without fighting the HUD for attention.

Under the hood, the trainer attaches to the running game, samples state each frame, and applies your active settings through a controlled interface. Nothing is written to disk, nothing is permanently modified, and shutting down the trainer restores the game's normal behavior. The result is a clean assist layer that stays out of the game's way until you want it.

## Modules and Settings

### Modifier Catalog and Presets
This module is the central place to browse the gameplay modifiers that robrun-mod-trainer exposes and to organize them into reusable setups.
- The catalog view lists available modifiers and marks each one as enabled or disabled so you can toggle them individually.
- Preset saving captures the current selection of modifiers under a name, and loading a preset restores that exact combination.
- A preset comparison view highlights which modifiers differ between the active configuration and the selected preset before you switch over.
- The active modifier list stays visible alongside the catalog so changes are reflected immediately in the trainer panel.

### Value Tuning Panel
This module provides the adjustable controls for modifiers that accept a value rather than a simple on or off state.
- Sliders, steppers and switches appear for each tunable modifier, with the current value shown next to the control.
- Edits are held as pending changes until you apply them, letting you compare a proposed value against the active one.
- A per-modifier revert option restores a single value to its last applied state without touching other settings.
- The status area mirrors the tuned values so you can confirm what the running experience is actually using.

### Session Profiles
This module bundles modifier choices and tuned values into named profiles that can be reused across sessions.
- Creating a profile captures the current modifier selection and value settings together under a profile name.
- Loading a profile applies its contents to the trainer and marks it as the active profile in the profile list.
- Profiles can be renamed, duplicated or updated from the current configuration as preferences change.
- The profile list indicates which profile is currently loaded, making it clear when the session has drifted from its starting setup.

### Live Apply and Reset
This module manages the handoff between the trainer's configuration and the running experience.
- An apply action commits pending modifier selections and tuned values, and the interface labels each item as pending, applied or reverted.
- A reset action restores the trainer's own settings to defaults without requiring a restart of the experience.
- A selective rollback option reverts only the most recent batch of changes while leaving earlier adjustments in place.
- The status indicator summarizes whether the trainer currently holds unsaved, applied or reverted changes.

### Hotkey Bindings
This module lets you reach frequently used trainer actions without navigating the interface manually.
- A bindings panel lists assignable actions, such as opening the trainer or applying the pending configuration, alongside their current keys.
- Capturing a new binding replaces the previous one, and conflicting assignments are flagged for review.
- Bindings sit alongside presets and profiles, so a preset can be cycled or applied from a key press during play.

### Activity Log and Configuration Transfer
This module records what changed during a session and moves a working setup between machines.
- The log view lists which modifiers were enabled, disabled or adjusted, with the time of each change.
- Recent entries can be undone selectively, so a single mistaken adjustment does not require reverting everything after it.
- Configuration export writes profiles, value settings and bindings to a file, and import validates entries before applying them.
- After an import, the trainer reports any entries that could not be loaded rather than applying them silently.

### Additional Settings
These optional controls fine-tune how the trainer behaves around the modules above.
- Startup profile: choose which saved profile is loaded automatically when the trainer opens.
- Pending-change warning: show a reminder when closing the trainer with unapplied modifications.
- Log detail level: control whether the activity log records only modifier toggles or also individual value adjustments.
- Import conflict handling: decide whether an imported profile overwrites an existing one with the same name or is kept separately.

## Usage Scenarios

### Setting Up a Relaxed Exploration Session
**Goal:** A player wants a calm, low-pressure exploration setup and to be able to return to it in future sessions.
**Steps:**
1. Open the Modifier Catalog and Presets module, browse the catalog, and toggle individual modifiers on or off until the relaxed selection is complete.
2. Open the Value Tuning Panel and adjust any tunable modifiers using the sliders, steppers and switches, leaving edits pending to compare proposed values against the active ones.
3. Save the current selection and tuned values as a new preset named for relaxed exploration, then create a Session Profile that bundles the same choices for reuse.
4. Open the Additional Settings and set the Startup profile option to that profile so it loads automatically next time.
5. Apply the configuration and review the status area to confirm which values the running experience is using.
**Expected result:** The trainer panel shows the relaxed preset as active, the profile list marks the new profile as loaded, and the status area displays the applied values alongside each control.

### Testing a Faster Progression Setup Against the Current One
**Goal:** A user wants to try faster progression values without losing the currently working setup.
**Steps:**
1. In the Modifier Catalog and Presets module, save the current configuration as a preset first, then enable the additional progression-related modifiers.
2. Use the Value Tuning Panel to tune the related numeric modifiers, holding the edits as pending changes.
3. Open the preset comparison view to highlight which modifiers differ between the active configuration and the faster progression preset before switching.
4. Apply the pending changes and check the status indicator to confirm the items moved from pending to applied.
5. If the result is not wanted, use the selective rollback option to revert only the most recent batch of changes.
**Expected result:** The comparison view lists the differing modifiers, the status area reflects the newly applied values, and a rollback returns the earlier adjustments while leaving the original setup intact.

### Moving a Working Setup to Another Machine
**Goal:** A user wants to carry their profiles, tuned values and key bindings over to a second setup without re-entering everything.
**Steps:**
1. On the original setup, open the Activity Log and Configuration Transfer module and export the configuration, including profiles, value settings and bindings, to a file.
2. On the second setup, import the file and let the trainer validate the entries before applying them.
3. Review the import report for any entries that could not be loaded, then open the Import conflict handling setting to decide whether same-named profiles overwrite existing ones or are kept separately.
4. Load the imported profile from the Session Profiles list and confirm it is marked as the active profile.
5. Check the Hotkey Bindings panel for the imported bindings and review any conflicting assignments flagged there.
**Expected result:** The second setup shows the imported profiles in the profile list with the chosen one marked active, the bindings panel displays the transferred keys, and the trainer reports which entries, if any, were skipped during validation.

## Configuration

Tune the trainer to your playstyle. Every option is toggleable in-game through the overlay, and changes apply live — no restarts, no reloads.

**Assist Toggles**
- Enable or disable individual assists: aim guidance, movement smoothing, and timing prompts can each be flipped independently.
- Adjust assist strength with a simple slider, from subtle nudges to full support.
- Bind a hotkey to toggle the entire assist suite on or off mid-run.

**Overlay Controls**
- Reposition and resize information overlays freely; layouts persist between sessions.
- Choose what the overlay shows: live stats, prompts, or minimal HUD.
- Set overlay opacity and scale so it stays readable without blocking the action.

**Profiles**
- Save and load named profiles for different modes or moods.
- Switch profiles instantly with a keybind or from the overlay menu.
- Reset any profile to defaults with a single click.

**Timing & Feedback**
- Fine-tune prompt lead time so cues arrive exactly when you need them.
- Adjust feedback intensity for visual and audio indicators.

All settings are stored locally and take effect immediately. Configure once, then forget it's there — until you need it.

## FAQ

**Is this a gameplay utility?**
No. Robrun Mod Trainer is an assistance and information layer. It surfaces gameplay data, overlays, and quality-of-life aids so you can read the game better and play smarter. It does not rewrite game logic, replace assets, or overhaul systems.

**What does it actually do?**
Two things: gameplay assistance and information overlays. Assistance covers things like aim guidance aids, movement smoothing helpers, and timing cues. Overlays cover live stat readouts, state indicators, and contextual prompts rendered on top of your session. Everything is opt-in and configurable.

**Will it change my game?**
It changes how you *see* and *respond to* the game, not the game itself. No unrelated overhauls, no content swaps, no system replacements. If a feature isn't about assisting play or displaying information, it isn't in here.

**Can I turn features off?**
Yes. Every assist and overlay is individually toggleable. Run lean with just the overlays, or dial in specific aids. Your configuration persists between sessions.

**Is it configurable?**
Fully. Overlay placement, opacity, update cadence, and assist intensity are all adjustable. Sensible defaults ship out of the box; tune from there.

**Does it hurt performance?**
Overlays are lightweight and render efficiently. If you stack every feature at max update rates you'll see some cost, but default settings are tuned to stay out of your frame budget.

**Will it work with my setup?**
It's built for Robrun and targets standard desktop configurations. Check the configuration section for supported options before you dive in.

**Is it safe to use?**
It's a trainer-style assistance tool — read the Disclaimer before you run it. Use it responsibly and understand what you're enabling.

**Where do I start?**
Features tells you what's included, How it works explains the mechanics, and Configuration gets you dialed in. Skim all three, then play.

## Disclaimer

This trainer is built for one job: giving you gameplay assistance and clean information overlays so you can focus on playing, not grinding. It surfaces the stats, timers, and feedback that matter, and it assists with the mechanics you already know—no unrelated overhauls, no surprise rewrites of the game you came to play. Everything here is client-side and self-contained; install it, tune it, and it stays out of your way until you call it up. Use it at your own discretion. The tool changes how you see and interact with gameplay, not the underlying game files, and you're responsible for how you run it.