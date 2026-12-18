<img align="right" width="158" src="launcher-art/war-for-haven-thumbnail-2.png" alt="Jak 3 · War For Haven">

# War For Haven

**[Install with OpenGOAL](#install-and-play)** · [Standalone ZIP](https://github.com/Destroyer13579/war-for-haven/releases/download/v1.4.13/War-For-Haven-v1.4.13.zip) · [What’s new](https://github.com/Destroyer13579/war-for-haven/releases/tag/v1.4.13) · [Helpful for modders](MODDING.md)

Turn Haven City into a three-way conquest battle in **Jak 3**. Fly a Hellcat with a friend on the turret, lead a Metal Head attack through the Slums, or march a Blast Bot into the Port. Fight solo, team up, or pick rival factions on two PCs.

The war keeps moving across the city. While you defend one district, another army can take a post behind you. Check **L3** for the war map and **R3** for the field guide and each army’s plan.

**New in v1.4.13** — Ride together on a Guard Bike, see smoother vehicle movement and get more reliable hit detection when a guest plays Jak. Both players should update before joining.

**Balance update** — The Freedom League starts with 5,000 reserves against 6,000 each for KG and Metal Heads. The League still needs balancing, and I’ll keep tuning it in future updates.

<br clear="right">

## Choose your side

| Army | Playable units | Heroes |
| --- | --- | --- |
| Freedom League | Rifleman, Tazer, Grenadier | Jak, Ashelin, Sig |
| KG Death Bots | Roboguard, Spydroid, Flying Turret, Blast Bot | Cyber Errol |
| Metal Heads | Grunt, Predator, Flitter, Spyder, Mantis, Flamer | Krew |

**Capture a post** by clearing the defenders and staying inside the capture area. White posts are neutral. The outnumbered League must defend its posts against two larger armies. Hold all **21 posts for 15 seconds** or eliminate both rivals. An army is out when it has no posts and no reinforcements left.

**Earn a hero** at 40 points. A kill earns 1, neutralizing a post earns 3 and capturing one earns 5. At the prompt, choose with Left or Right and press Up to accept or Down to wait.

<details>
<summary><strong>See the faction screen and learn a few hero moves</strong></summary>

![Faction selection at Port HQ with all three armies and the starting controls](screenshots/factions.png)

- **Jak** needs 50 kills to transform with L2. Health drops are rare. Jump and press Square as Dark Jak to spend the transformation on one Dark Bomb.
- **Ashelin** can dodge while aiming. Move left or right and press Circle.
- **Sig** charges the Peacemaker by emptying three six-shot loads. Press R2 when you want to use it.
- **Cyber Errol** fires plasma with R1, throws a bomb with R2 and slams the ground with Circle. His bombs recharge in eight seconds.
- **Krew** summons clones with Square. His R2 burst still works while his R1 blaster cools.

</details>

## Install and play

You’ll need **64-bit Windows 10 or newer**, **OpenGL 4.3** and **your own Jak 3 PS2 disc image**. Choose one method. Both include Sig and Krew’s extra audio.

| Installation method | Download | Disk space |
| --- | ---: | --- |
| OpenGOAL Launcher (recommended) | ~53 MB | ~7.1 GB for the mod in addition to your existing Jak 3 installation |
| Standalone Windows ZIP | ~47 MB | Allow **12 GB free** for setup. The installed folder is about 11.6 GB. |

**Why does it take more space after installation?** OpenGOAL uses your Jak 3 files to build a separate, playable copy for the mod. This keeps your regular game intact. About 3.4 GB of the mod folder is Jak 3 audio archives. The standalone installer also keeps its own extracted disc files. Sizes are approximate and exclude your original ISO.

### 1. OpenGOAL Launcher (recommended)

1. Install **Jak 3** in the [OpenGOAL Launcher](https://opengoal.dev/).
2. Open **Settings → Mods**. Paste the address below into **Mod Source URL** and select **Add**.

   ```text
   https://raw.githubusercontent.com/Destroyer13579/war-for-haven/main/mods.json
   ```

3. Open **Jak 3 → Features → Mods**. Install or update **War For Haven** to **v1.4.13**, then press **Play**.

### 2. Standalone Windows ZIP

1. Download [War-For-Haven-v1.4.13.zip](https://github.com/Destroyer13579/war-for-haven/releases/download/v1.4.13/War-For-Haven-v1.4.13.zip) and extract everything to a fresh folder outside Program Files and cloud storage. Keep your old installation and saves.
2. Run `1 - Install War For Haven.bat`, choose your Jak 3 ISO and wait for **DONE**.
3. Run `2 - Play War For Haven.bat`.

### Start a war

At the title screen, press **Start**, choose **War For Haven** and select a new save slot. Press **L3** for the war map and **R3** for the field guide.

For **Solo**, choose your settings and select **Continue**. Choose a faction with Left or Right and press **X**. Select a friendly post with the stick and a unit with Up or Down. Press **X** to deploy.

## Play with a friend

Both players need **v1.4.13**. Sign in to Steam on both PCs and add each other as friends. Steam may show **Spacewar**.

1. **Host** — Choose **Host**, confirm the Steam guide with X, set **Aim Assist** and **Friendly Fire**, then select **Continue** to open the room. Both settings default to **No**. Hellcat and Guard Bike pilots have auto-aim regardless of that setting. Friendly fire affects players and computer-controlled units.
2. **Guest** — Choose **Join** after the room opens. The game searches your Steam friends and uses the host’s settings. Wait for the room to sync before choosing a faction. Press **Circle** to cancel a slow search and try again.
3. **Both players** — Pick the same faction for **co-op** or different factions for **versus**. Choose a post and unit independently. **Both players press X to ready up** before a new war starts.

If several friends are hosting, put the host’s 17-digit Steam ID on the first line of `coop.txt` in the game’s settings folder. Clear that line to restore automatic discovery. The included `README.txt` covers direct connections and joining a war in progress.

## PlayStation controls

| Button | Action |
| --- | --- |
| Left stick / Right stick | Move / Look |
| X | Confirm or jump |
| L1 / L2 | Aim, with unit-specific actions shown on the HUD |
| R1 | Attack |
| Circle | Melee. Ashelin can dodge while aiming and moving sideways |
| Square | Reload or use your unit’s special action |
| Triangle | Board or exit a vehicle |
| L3 / R3 | War map / Field guide |

Watch the lower-left panel for your unit’s controls. **Blast Bots** aim with L1, fire the laser with R1 and launch bombs with L2. You can do both while moving and knock enemies down as you pass.

Press **R3** to open the [field guide](screenshots/controls.png). Use **D-pad Left or Right** to change pages. Read it during deployment if you have time. The war keeps running while you read in the field.

**League drivers** can land and stop near guards to pick up a passenger on a Guard Bike or a passenger and gunner in a Hellcat. Land again to let the AI passenger out. Exit to unload the whole crew.

**Riding with a friend** — Pick the Freedom League together. Have the driver land and hold still. Stand beside the vehicle and press **Triangle** to ride on the Guard Bike or take the Hellcat turret. Press **Triangle** again to get off. A player stays on the bike when it lands.

[Join the War For Haven Discord](https://discord.gg/HQkAf8CDBv) · [Report a problem](https://github.com/Destroyer13579/war-for-haven/issues) · [Helpful for modders](MODDING.md) · [All releases](https://github.com/Destroyer13579/war-for-haven/releases)

War For Haven by Destroyer13579. Built with [OpenGOAL](https://github.com/open-goal/jak-project) and [ENet](http://enet.bespin.org). Jak 3 is by Naughty Dog. This independent fan project is unaffiliated with Naughty Dog or Sony.
