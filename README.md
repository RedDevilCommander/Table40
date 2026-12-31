# Table40

An unofficial tabletop for Warhammer 40,000. Start with the guided battle or bring your own army.

**[Download Table40 1.4.2](https://github.com/RedDevilCommander/Table40/releases/download/v1.4.2/Table40.ironfield)** · [Get Ironfield](https://playironfield.com/account.html#downloads) · [First game](#try-your-first-squad)

[![A Space Marine squad and Impulsor face a Hive Tyrant across a desert battlefield. The ruler shows a gap of 10.4 inches.](screenshots/battlefield.jpg)](screenshots/battlefield.jpg)

## Install Table40

Use the latest [Ironfield desktop client](https://playironfield.com/account.html#downloads) for your platform. The client is an early access download for eligible accounts. No GitHub account is required to install this public game.

1. In **My Games** choose **Import game → From GitHub**.
2. Paste `https://github.com/RedDevilCommander/Table40` and leave **Private repository** unchecked.
3. Choose **Preview game**. Check for **Warhammer 40,000 · 1.4.2**, then **Install game → Play**.

For GitHub installs, restart Ironfield and open **My Games** while online. Ironfield checks automatically. Choose **Update · v1.4.2** on the game card, review the update and confirm installation. You can also open the card menu and choose **Check for updates**.

To install offline, download **Table40.ironfield** and choose **Import game → Open local file**. The file includes the approved game and rules data. For an existing local install, download **Table40.ironfield** and choose **Manage → Open updated file**. Both players should use the same release.

Ironfield alpha.36 and later show the Cinder Ridge artwork in My Games. Standalone versions alpha.34 and alpha.35 show the default card. If you still use a legacy Miniatures client, keep the [1.1.0 ZIP](https://github.com/RedDevilCommander/Table40/releases/download/v1.1.0/Table40-v1.1.0.zip) until you update Ironfield.

## New in 1.4.2

Open **Update log → v1.4.2** in Table40 for nine illustrated examples. Select a picture to enlarge it. The guide works offline.

### Added

- **ForceOrg models** — In **Model Library → Link bundles**, choose your local Assetbundles folder or individual .unity3d files to use supported models such as Angron.
- **Rotate in place** — Hover over a model and tap **Q** or **E** to turn it 15°. Hold to keep turning. Change the keys in **Game settings → Keyboard & mouse**.
- **Mission actions** — Right-click eligible terrain or objectives to place or remove markers such as Death Trap. Scoring stays manual.
- **Terrain styles** — Import fitted Tideglass, Lantern Fen, Sunfall or Switchyard 09 sets in **Camera & table**. Only your view changes. You can switch back to Original.

### Improvements

- **Multiplayer** — Choose movement preview quality in **Game settings → Network**. Automatic adapts to the connection. Final moves and dice results take priority.
- **Private rooms** — Play Online opens on **Host or join**. A new room offers to copy its code. Use **Copy code** to retry or select it manually. Find or watch is disabled.
- **Mission Orders** — All 18 secondaries have clearer map labels. The orders panel stays below CP and VP, including with an enlarged scoreboard.

### Fixes

- **Wyches** — Reimport your list to separate the Hekatrix, regular Wyches and models with gladiatorial weapons. Paste, TXT, ROS and ROSZ are supported.
- **Terrain drops** — With Hover while dragging models and Lift over obstacles on, lifted models can settle on terrain even when dice physics is off.

Model bundles and fitted terrain sets are separate. Link bundles again when you reopen the game. Your saved armies and the other player’s terrain appearance stay unchanged.

## New in 1.4.1

Open **Update log → v1.4.1** in Table40 for eight illustrated examples, including the replay settings. Select a picture to enlarge it. The guide works offline.

- **Replays** — In **Play → Load replay** or **Ironfield account → Replays**, choose **Manage** beside a match to rename it, star it or add a private note. Search by name or select **Favourites**. Deletion requires confirmation and is unavailable for the active recording. Separate replay files in Documents are kept.
- **Replay settings** — During a game, open **Game settings → Replays → Match replays**. You can also check recording and checkpoint settings here. The new management controls use Ironfield **alpha.43** or later. Earlier clients keep their existing replay controls.
- **Miracle Dice** — With a Sisters of Battle army, open **Armies → Miracle Dice**. Roll to gain a die or adjust a face with **+** and **−**. Click a die or drag it to **Spend here** to spend its exact value.
- **Transports** — Open the passenger list and use **Unload** beside a single model. Squad and **Unload all** options remain available.
- **Status effects** — Open the arrow beside a manual effect such as Battle shock and choose **Remove effect**. Other effects on the unit stay in place.
- **Model loading** — Keep playing as reinforcements load. Small notices show each player’s progress and offer recovery options if a miniature can’t load.
- **Ruins** — Metal panels and striped edges distinguish upper floors from the ground plate. Press **2** to hide them and **1** to show them with the default controls.

## New in 1.4.0

Open **Update log** on the main menu for eight screenshots and step-by-step examples. Click a screenshot to enlarge it. The guide works offline.

- **Show weapons** adds attack dice for the selected models and loadouts. Variable attacks such as D6+3 resolve automatically. You roll the attack dice yourself. Reopen the panel to clear the check marks.
- **Model Library** lets you browse and rotate miniatures, check bases and stand-ins, and save one model or a collection from a local .t40models file. Model files come separately. Your existing army choices stay in place.
- **Mission scoring** includes 25 primary and 18 secondary reference cards. Press **P** or choose **Show mission scoring**. These are scoring summaries, with secondary references for the Defender. Enlarge the scoreboard or switch on Stream mode in **Game settings → Camera & table**.
- **Table controls** now show your bindings and illustrated examples. Open **Controls** or press **?**. Tap **Shift** mid-drag to measure another leg. Hover a model and press **F** to flip it.
- **Dice and turns** include combined Sustained and Lethal Hits, more visible opponent dice and a command point for each side when automatic CP is enabled.
- **Armies and terrain** gain bearer-specific enhancement highlights, base and hull resizing, corrected Beserk launcher bases, clearer wound and coherency indicators, and draggable squad statuses. Start a new layout to see corrected ruin walls. Use **Table Aids → Dense terrain** to highlight known Dense sections.
- **Private rooms** refresh compatible map choices when plans change. The account menu now contains your profile, match history, replays and backups.

## Local model collections in 1.3.10

You can now import painted miniatures and an optional army from a local Table40 collection. Get the collection JSON and its matching model files from the creator. The game download includes the importer. Model files are supplied separately.

1. **Link your library.** If you already use local models, add the supplied OBJ files to `Models` and textures to `Images`. Keep the existing index and avoid overwriting files. Relink the library after adding files. For a self-contained collection, choose the parent folder containing `Workshop`, `Models` and `Images`.
2. **Review the file.** In **Armies → Model collections**, choose **Choose JSON file** or **Review linked file**. Table40 checks each local file and shows the miniatures. You can open an included army as a draft or use the list alone with counters.
3. **Choose your models.** Import the collection, open an army and go to **Review models → All models**. Pick your collection, select a miniature for each loadout, then choose **Done → Save army**. Your previous matches stay in place until you change them.

A regular army list still opens from **Armies → Import file** or **Open file** in Army Builder. The supported formats are TXT, ROS, ROSZ and exported Army Builder JSON. Use **Model collections** to update or remove a collection. Removing it leaves your files and saved armies in place.

## Models and squads in 1.3.9

Open **Update log** next to **Model Library** on the main menu for short notes on this release and the previous two, even offline.

- **Sync models mid-game.** In a private match, open **Armies → Sync models** to retry missing miniatures. Both players must agree before sharing new models outside the original selection.
- **Name a miniature.** Right-click it and choose **Edit model** to give it a name or restore the original. Its datasheet and stats stay the same.
- **Flip models.** Show just the bases of one model or a whole selection. Vehicles without bases keep a selectable footprint. Flip again to bring the models back.
- **Select by base.** Dragging a box past a banner or weapon leaves the miniature unselected. For Frame models, touching any part of the frame counts.
- **Deploy leaders with their squads.** If several squads fit, use **Unit attachments** to choose the right one.
- **Review model matches.** Find more local miniatures and see which files are missing or which weapons still need checking.

## Army builder, tutorials and model sharing in 1.3.8

**Army builder** — Imported lists now separate specialist loadouts. For example, you can choose different miniatures for a Cadian vox-caster, meltagun and plasma gun. Matching recognises more names, including Chaos Cultists, and labels close matches as stand-ins.

**Review models** — Missing models appear first in red. Amber marks stand-ins. Choose a loadout to browse up to 100 suggestions from your local collection, search by name or weapon, and preview a replacement. You can undo the change or keep the counter.

**Tutorial** — Open **Play → Tutorial** for 20 Basic and 40 Advanced lessons. The searchable checklist saves your progress on this device. Use the gear to choose **Minimal** or **Advanced** in Table40 settings. Both modes include every lesson.

**Private rooms** — **Share and download models** starts checked. Both players confirm their choice with **Use army**. If both agree, Table40 exchanges missing visuals for the selected armies. Only share models you have permission to share. Either player can stop or restart sharing in **Match setup** without rejoining.

A direct connection can reveal your IP address to your opponent. For relay-only play, turn sharing off before choosing your army and leave **Use direct play even without model sharing** off. Stopping sharing leaves an existing direct game connection open.

## Dice tray and unit coherency in 1.3.7

**Dice tray** — Select a unit and adjust wounds with the tray in either **Screen bottom** or **Snap to board**. On short screens, scroll the selection bar sideways for more tools. Selecting another model brings the wound controls back into view.

**Unit coherency** — To split a squad such as Kommandos, drag-select the squad, right-click one of its models and switch **Unit coherency** off. This hides the 2″ and 9″ warnings for the whole unit and keeps your selection. Switch it back on to check distances again. The squad stays together on the roster.

Under **Game settings → Gameplay → Battlefield**, turn **Unit coherency** off to hide all coherency warnings on this device. Turning it back on restores each unit’s saved choice.

## Terrain drops and miniature choices in 1.3.6

Release a lifted model over terrain to let it settle. A broad platform can support the base. A narrow rail can tip the model onto the ground beside it. Hold both mouse buttons to slide along the current floor.

Right-click a miniature to see it rotate in **Unit options**. When your local library has alternatives, use **Miniature** to try another sculpt. The choice applies to that piece on your device and keeps its base, weapons and stats. The same dropdown is available in **Unit rules** and the army builder.

The scoreboard no longer shows linked model and counter totals. If a local miniature fails to load, choose **Missing models · Why?** to troubleshoot.

## Movement and coherency in 1.3.5

The movement distance stays beside the model you picked up. When a model exceeds its allowance, the number glows yellow and the largest excess in the group appears underneath. Reduced motion keeps the yellow warning steady.

Leaders, their retinues and bodyguards now share the 2″ and 9″ coherency checks. Table40 reads attachment labels from army lists. If your list omits them, right-click the leader, expand **Unit attachments**, choose the bodyguard unit and select **Attach**. Use **Detach** to separate them again. Each unit keeps its own datasheet and weapons.

## Terrain in 1.3.4

New event layouts have corrected joins and edge projections. On **Purge the Foe vs Disruption A**, for example, the gate and barricade meet at a right angle. The setup preview, flat footprints and 3D terrain follow the same outline.

Existing saves keep their original terrain. To see the changes, start a new match or reapply the layout. Save a copy first if you have moved scenery. Both players should update before joining a room.

## Start a game

On **Prepare your game**, choose **Scan for models** and review the access request. Check the matches, then choose **Play game**. You can also **Choose folder** to select a library yourself or **Play with counters** to start immediately. Models are separate from the game download.

[![Prepare your game with Scan for models highlighted beside the Cinder Ridge battle.](screenshots/prepare-your-game.png)](screenshots/prepare-your-game.png)

**Remember your models** on Ironfield clients that support saved libraries (alpha.37 or later). Tick **Remember this model library** in the access request, then select **Play game**. Next time, Table40 checks the saved library and opens the lobby automatically. If your library moves or its index changes, you can reconnect it on the setup screen. Alpha.36 and earlier require a new scan or folder selection each time.

In **Game settings → Model library**, you can scan again, choose a different folder or disconnect and forget the library. Choose **Show setup on next launch** to revisit import settings and rules updates.

Use **Search rules updates** on the setup screen to check a unit or ability. The game includes 1,518 datasheets, 45 event layouts and 1,669 searchable entries from the 9 December 2026 data revision.

For a local match choose **Play Offline**, choose both armies, select **Generate Mission & Layout** and ready both sides. Both players need the same edition to play together. Keep your profile and replay exports private.

## Moving from 1.1.0

Keep your previous client and export any armies or progress you need before switching. The new game installs separately. The new edition does not automatically copy your previous client’s library. Use **Profile → Import library** for compatible backups and check the import preview before confirming. Relink your own models on each device. Keep the originals until you have checked the result.

## Try your first squad

On the **Play** screen, choose **Tutorial → Start Basic → Import list**. The sample list includes nine Marines. Table40 matches each one to your local collection and uses a counter for any missing model.

| With counters | With matching miniatures |
| --- | --- |
| [![Blue counters represent the sample squad on the sand.](screenshots/tutorial-counters.jpg)](screenshots/tutorial-counters.jpg) | [![The same squad appears as miniatures with all nine models matched.](screenshots/tutorial-miniatures.jpg)](screenshots/tutorial-miniatures.jpg) |

Use the **Feature checklist** in the tutorial to practise any of these actions. Select a screenshot for a closer look.

| Unload a squad | Show an aura |
| --- | --- |
| [![Five green outlines beside an Impulsor show where its passengers will land.](screenshots/disembark.jpg)](screenshots/disembark.jpg) | [![A six-inch ring surrounds the Hive Tyrant.](screenshots/aura.jpg)](screenshots/aura.jpg) |
| Drag a squad onto the Impulsor until **Release to embark** appears. Select the transport, choose **Unload** and drag the circle until the outlines turn green. | Select the Hive Tyrant, open **Ability**, choose **Onslaught** and select **Apply**. Move the model to see the six-inch ring follow it. |

| Find a Deep Strike landing | Score a secondary |
| --- | --- |
| [![Red circles show exclusion zones. An Inceptor in the green area reads Clear to arrive.](screenshots/deep-strike.jpg)](screenshots/deep-strike.jpg) | [![The match scorecard shows two drawn secondary cards for Blue and the round totals.](screenshots/scorecard.jpg)](screenshots/scorecard.jpg) |
| Press **J** until **Blue** appears. Drag an Inceptor outside the red zones and release when you see **Clear to arrive**. | Press **P** and select **Start game**. Reopen the scorecard, choose **Draw 2** on your side and click the points on a card when you earn them. |

### Roll the dice

Press **R** on an empty tray to roll six dice. Use the **+** buttons to add more, then choose **Roll all**. The tray groups results by face. Drag just the dice you want to reroll into the grinder on the left.

[![The shared dice tray shows 56 dice grouped by result, with the reroll grinder on the left.](screenshots/dice-tray.jpg)](screenshots/dice-tray.jpg)

## Bring your own army

Open **Armies → New army**. Paste your list and select **Review list**, or choose **Open file** for a `.ros` or `.rosz` roster. Choose **Review models** to see missing miniatures first, or **Step through** to check each loadout in order. Keep the recommendation or choose a different miniature. Select **Save army** when you’re done.

[![The army builder shows three Tempestor Prime options with Alternative 1 selected and saved on this device.](screenshots/model-choices.jpg)](screenshots/model-choices.jpg)

## Start a match

- **On one device**, choose **Play Offline**. Pick a saved army or a **Practice force** for each side and confirm with **Use army**.
- **With a friend**, sign in and choose **Play Online → Host or join → Create private room**. Share the code with your opponent. They enter it under **Join with a code** and select **Join game**. Use the same game version and data on both devices.

Choose your dispositions, then have the host select **Generate Mission & Layout** and pick a layout. Once both sides are ready, choose **Load Table**. Deploy your armies, press **P** and select **Start game** to roll for first turn.

## Objective control

| Read the floor | Right-click terrain |
| --- | --- |
| [![Two red models contribute four OC and one blue model contributes two OC to Objective 6.](screenshots/objective-control.png)](screenshots/objective-control.png) | [![Two sticky choices above the terrain with a separate padlock beside them.](screenshots/terrain-menu.png)](screenshots/terrain-menu.png) |

Save your current session first. Download the [three-model example](examples/OC-example.json) using **Download raw file**, then choose **Session → Open session** at an offline table. Zoom in on the hall on the right. Turn on **Table Indicators → Objectives** if the numbers are hidden.

Each model in this example contributes 2 Objective Control (OC). Move one red model off the objective to turn a 4–2 lead into a 2–2 tie. Move the other red model away and the floor shows 0–2. The totals disappear when the last model leaves. A question mark means a model's OC is unknown.

Right-click the hall and choose **Make sticky for Blue** or **Make sticky for Red**. The marker records who controls the objective while the numbers keep showing what the models contribute. Right-click again to remove the marker. Use the padlock to move or rotate scenery.

### Finding the table controls

- Hover over a sidebar icon to read its description on the right. The five tools are Select, Table Indicators, Table Aids, Drawing and Advanced Aids.
- Press **Shift+Space** for the whole table. Open **1v1** to choose a map.
- At low camera angles, click the score badge to open the scorecard. Press **Esc** to return to play. Choose a primary mission and **Track primary actions** to find the counters.
