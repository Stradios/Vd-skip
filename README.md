# Vd-skip – WoW 3.3.5a NPC Dialogue Skipping Addon
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M8K423K344)

**Version 4.0**

**Vd-skip** is a lightweight addon for *World of Warcraft: Wrath of the Lich King (3.3.5a)* that streamlines NPC interactions by automatically skipping unnecessary dialogue with vendors and flight masters — but only when no quests are available or active, and never when the NPC offers a service you might need, such as setting your hearthstone.

Inspired by retail WoW's modern conveniences, Vd-skip enhances your gameplay flow by:

- Instantly opening **vendor** windows if no quests are present
- Immediately showing the **flight map** if the NPC has no quests
- Automatically skipping **empty quest greetings**
- Respecting quest availability — never skips when quests are offered or active
- **Never skipping innkeepers, bankers or trainers**, so their gossip options stay reachable
- Providing **slash commands** to toggle features on the fly

---

## ✨ Features

### 🔁 Automatic Dialogue Skipping
- **Vendors**: Auto-selects vendor window if the NPC has no quests
- **Flight Masters**: Skips gossip and shows map if no quests exist
- **Empty Quest Greetings**: Auto-closes when no quests are available or active
- **Smart Quest Detection**: Won't skip if the NPC has active or available quests
- **Gossip Cleanup**: Closes redundant gossip frames after merchant/taxi opens

### 🛡️ Protected NPCs (new in 4.0)
Some NPCs combine a vendor option with a service you still want to reach. Vd-skip detects these by their gossip option type and leaves the dialogue untouched:

| NPC type      | Gossip option type | Why it is protected                          |
|---------------|--------------------|----------------------------------------------|
| **Innkeeper** | `binder`           | Lets you set your hearthstone ("Make this inn your home") |
| **Banker**    | `banker`           | Keeps the bank option reachable              |
| **Trainer**   | `trainer`          | Keeps training reachable                     |

- Works for every NPC of these types automatically — no NPC ID lists to maintain
- Quest givers are always protected too: NPCs with available or active quests are never skipped, so you can still accept, continue and turn in quests
- Want to protect more NPC types? Add the option type to the `PROTECTED_TYPES` list near the top of `Vd-skip.lua`
- Not sure what type an NPC uses? Turn on `/vdskip debug` and open the NPC — every gossip option is printed with its type

---

## 🔧 Slash Commands

Use `/vdskip` followed by an option to toggle features:

| Command              | Description                              |
|----------------------|------------------------------------------|
| `/vdskip vendors`    | Toggle vendor window auto-opening        |
| `/vdskip flight`     | Toggle automatic flight map opening      |
| `/vdskip quests`     | Toggle skipping of empty quest greetings |
| `/vdskip debug`      | Toggle debug logging in chat             |
| `/vdskip`            | Show current status of all options       |

---

## 📦 Installation

Copy `Vd-skip.lua` and `Vd-skip.toc` into a folder named `Vd-skip` inside `Interface/AddOns/` of your WoW 3.3.5a installation, then restart the game or reload the UI.

---

### Example Output
![](https://raw.githubusercontent.com/Stradios/Vd-skip/refs/heads/main/no-vd-skip.gif)
![](https://raw.githubusercontent.com/Stradios/Vd-skip/refs/heads/main/vd-skip-addon.gif)