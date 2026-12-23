# MH3G Exclusive Gear for Monster Hunter 3 Ultimate

The Japanese version of Monster Hunter 3 Ultimate (MH3G HD Ver.) had crossover armor and weapons that never came to the
West. Most of it is still in the US and European game, but switched off: no recipes, "DUMMY" for a name, and Leather
where the armor should be. This mod brings it back, on Cemu and on Cha-Cha (the PC port).

Version 1.1.0. For the US and European versions. The Japanese version already has all of this.

![Captain J armor and the Starlight Gate in Moga Village](captain-j.png)
![Demon's Visage at the Smithy](smithy.png)

## What's in it

- **47 armor pieces and 7 weapons,** with their real models, forged at the Smithy like any other gear. The armor comes with
  MH3U Revival and Cha-Cha; the weapons are the download on this page.
- **The Japanese looks of 19 more weapons** (optional, also in the download). The West kept these weapons but gave them
  other models and names. Switch this on and Tenebra is Tessaiga again.
- **English names and descriptions** for the gear and its tickets. They are new translations, so they won't match
  other guides word for word. They stay in English when the game is set to another language.
- **The quests that give the tickets.** Each set needs a ticket, and each ticket comes from an event quest.

Your game files are never changed.

### Armor

| Set | Ticket | Quest |
| --- | --- | --- |
| Captain J (10 pieces) | Legend J Ticket | JUMP: Hellgate's Keeper |
| Buccaneer J (10) | Pirate J Ticket | JUMP: Twin Red Menaces |
| Blue Star (10) | Studio G Pass | USJ: Azure Rathalos Hunt |
| Booyah (6), Armed Front (2) | Armed Invitation | Armed Front: A Man's Duel! |
| Training Corps and Maneuver Gear (6) | Training Corps Pass | Attack on Titan: Day Off |
| MonHun Club (2) | Captain's IOU | Flooded Forest Free-for-all |
| Giroro Mask (1) | Keronian's Soul | Sgt. Frog: Invasion Plan |

### Weapons

| Weapon | Type | Ticket | Quest |
| --- | --- | --- | --- |
| Houma no Tsurugi, upgrades to Tenma no Tsurugi | Great Sword | Lion's Claw | Gigginox Buffet |
| Demon's Visage | Hammer | Proof of the Mightiest | Baki: The Demon's Genes |
| Overlord Sword | Long Sword | Sword Saint's Scroll | YAIBA: Wind and Thunder Gods |
| Starlight Gate | Long Sword | Studio Pass | USJ: Plesioth 3D |
| Pirate J Edge, upgrades to Buccaneer J Edge | Dual Blades | Top Secret Formula | Colorful Beasts |

The Smithy lists a piece once you have had its ticket, as with other gear.

### Japanese looks

These weapons are in the Western game under the name on the left. Stats and recipes stay the same.

| In the West | Type | In Japan |
| --- | --- | --- |
| Lion's Bane | Great Sword | True Roaring Cleaver |
| Anima Reaper | Great Sword | Captain J Blade |
| Eisenfaust | Great Sword | Outlaw's Last Stand |
| Sanctioned Sword | Sword and Shield | Thunder Corodrite |
| Majestic Scepter | Hammer | Crazy D |
| ML001: Baltzenger, Banderlance "Byakko" | Lance | Brain Fox, Hundred Foxes |
| Tenebra, Tenebra D | Long Sword | Tessaiga, Tessaiga D |
| Rising Soul | Long Sword | Lightning Works |
| Sinister Saints | Switch Axe | Pirate J Axe |
| Dragon's Roar | Switch Axe | Slash Fox |
| Baron's, Marquis's, Duke's Blazon | Gunlance | Silver, Gold, Platinum Crown |
| Lightning Blaze | Gunlance | Voltic Works |
| Bushido | Dual Blades | Ultrahard Blades |
| Voltage Verve, High Voltage Verve | Hunting Horn | Blitz Works, Giga Blitz Works |

## Install

You need Monster Hunter 3 Ultimate, US or European version, with the v1.3 update installed (Cemu's game list shows it as
version **v32**).

### The armor

It comes with these, already switched on:

- **Cemu:** [MH3U Revival](https://github.com/Matt-Wood-23/mh3u-revival/releases/latest) v1.0.2 or later. Keep **Add the
  official event quests** ticked on the launcher's Join tab, and it adds the ticket quests to your save.
- **Cha-Cha:** [Cha-Cha MH3U Revival](https://github.com/Matt-Wood-23/Cha-Cha-MH3U-Revival/releases/latest)
  v0.3.0-revival.11 or later. The MH3U Revival launcher adds the ticket quests here too, or get them in
  **DLC → Official → Quests**.

To use it in a Cemu of your own, copy `MH3U_ExclusiveGear` from the bundle's `portable\graphicPacks` folder into your Cemu's
`graphicPacks` folder (**File → Open Cemu folder**). The ticket quests are only added to the bundle's own Cemu.

### Install the weapons

The seven weapons need model files the US and European game doesn't have, so they are a separate download:
`MH3G_Exclusive_Gear_Weapons_1.1.0.zip` on the [Releases page](https://github.com/Matt-Wood-23/mh3g-exclusive-gear/releases).
The same zip works for Cemu and Cha-Cha.

**On Cemu:**

1. Close Cemu. Copy the `MH3U_ExclusiveGear` folder from the zip into the bundle's `portable\graphicPacks` folder, over the
   one that's there. It adds a `content` folder next to `rules.txt`.
2. In Cemu, open **Options → Graphic packs → Monster Hunter 3 Ultimate → Mods → MH3G Exclusive Gear** and pick the preset
   **Armor and weapons (needs the weapons download)**. Without the files from step 1 the weapons are invisible.
   For the Japanese looks as well, pick **Armor, weapons and Japanese looks (needs weapons download 1.1.0)**.
3. Close Cemu and start the game from the launcher, which now adds the weapons' ticket quests too.

**On Cha-Cha:** extract the zip into the `mods` folder in Cha-Cha's data folder, where `mods.ini` is. With the MH3U Revival
launcher that is `ChaCha\data\mods`. You should end up with `mods\MH3U_ExclusiveGear\content\`. Then restart Cha-Cha.
For the Japanese looks as well, switch on **MH3G Weapon Looks** under **DLC → Mods**.

The Japanese looks need MH3U Revival v1.0.3 or Cha-Cha v0.3.0-revival.12, or later.

## Playing online

It works in online rooms, and players on Cemu and Cha-Cha see each other's gear. Players without the mod can join you as
usual. They see Leather armor and iron weapons on you instead.
The Japanese looks are only for your own screen: players without them see the Western look.

If you also use the Transmog pack on Cemu, use the one that comes with MH3U Revival v1.0.2 or later. Older ones show this
gear as Leather.

## Updating and removing

- **To update:** updates of MH3U Revival and Cha-Cha update the armor and leave the weapons' files alone.
- **To switch it off:** untick it in Cemu's graphic packs, or in Cha-Cha under **DLC → Mods**. The gear stays in your box. It
  is called "DUMMY" and looks like Leather or iron until it's back on.

## Not tested yet

Cemu on Linux and Steam Deck, and Cemu with an AMD graphics card. There is no version for a real Wii U.

## Problems and feedback

Please open an issue on this project's GitHub page:
<https://github.com/Matt-Wood-23/mh3g-exclusive-gear/issues>.

If the gear doesn't show up on Cemu, include Cemu's `log.txt` (in the bundle: `portable\log.txt`). A working setup has a line
starting `Applying patch group 'MH3U_ExclusiveGear_`.

## Credits

Monster Hunter and all the gear in this mod are © Capcom and the owners of the series it crosses over with. This is an
unofficial fan project, not made or endorsed by any of them. You need your own copy of Monster Hunter 3 Ultimate to use
it.

## AI disclosure

This mod was made with a lot of help from AI (Claude, by Anthropic): working out how the game hides the gear, writing the
patches and tools, translating the names and descriptions, and writing this page. There is no AI-generated art: every
model and texture comes from Capcom's own game.
