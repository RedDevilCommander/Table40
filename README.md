# Table40

An unofficial virtual tabletop for Warhammer 40,000. Bring your own army or lead Space Marines against Tyranids in the tutorial.

**[Download Table40 v1.1.0](https://github.com/RedDevilCommander/Table40/releases/download/v1.1.0/Table40-v1.1.0.zip)** · [Installation guide](#install-table40) · [First game](#try-your-first-squad) · [Objective control preview](#objective-control-preview)

[![A Space Marine squad and Impulsor face a Hive Tyrant across a desert battlefield. The ruler shows a gap of 10.4 inches.](screenshots/battlefield.jpg)](screenshots/battlefield.jpg)

*To check range, point at a model, hold **Tab** and move the pointer to another model. Start on empty ground to measure freely.*

## Install Table40

You’ll need **Ironfield Desktop with Miniatures support**. These steps were tested with Windows RC4 (1.0.0-alpha.26), available through [Ironfield account downloads](https://playironfield.com/account.html#downloads) for accounts with access. The game includes 1,518 datasheets and 45 layouts. You can play the tutorial without a model library.

**No GitHub account is required.** The ZIP includes both files you need. Choose one installation method.

### Download and play

1. [Download Table40-v1.1.0.zip](https://github.com/RedDevilCommander/Table40/releases/download/v1.1.0/Table40-v1.1.0.zip) and extract both files into one folder.
2. In Ironfield, open **My Games → Import game → Open local file** and select `game.json`.
3. Check that the preview says **Warhammer 40,000 · v1.1.0**, then select **Install game**.
4. If prompted, open **Data and folder options → Choose data file** and select `Table40-v1.1.0.ifpack` from the extracted folder.

### Install through a GitHub link

Use this route to check for updates in Ironfield. Download and extract [Table40-v1.1.0.zip](https://github.com/RedDevilCommander/Table40/releases/download/v1.1.0/Table40-v1.1.0.zip) first so you have the data file ready.

1. Open **My Games → Import game → From GitHub**.
2. Paste `https://github.com/RedDevilCommander/Table40` and leave **Private repository** unchecked.
3. Select **Preview game**, check **Warhammer 40,000 · v1.1.0** and choose **Install game**.
4. In RC4, open **Data and folder options → Choose data file** and select the extracted `Table40-v1.1.0.ifpack`.

**Already signed in to GitHub CLI?** You can skip the ZIP. Tick **Private repository** in step 2 to use RC4’s authenticated download. It fetches and verifies both files, even for this public repository.

### Prepare your table

Choose **Play with counters** to start immediately. To use your own miniatures, choose **Scan my computer**, review the matches and select **Save and play**.

| When the data file is missing | When the table is ready |
| --- | --- |
| [![Prepare your table asks for a matching data file.](screenshots/data-file.png)](screenshots/data-file.png) | [![A verified table shows its datasheet and layout counts with a Play with counters button.](screenshots/table-setup.png)](screenshots/table-setup.png) |

**Stuck on setup?** Scanning only finds models and maps. If the datasheet count is missing, select the extracted `.ifpack` with **Choose data file**. For an authenticated installation, you can also use **Restore from GitHub**. Once the count appears, you can play even if the scan finds nothing.

**Already installed?** Open **Manage** on the Warhammer 40,000 card. Use **Check for update** for a public GitHub link, **Check via GitHub CLI** for an authenticated installation or **Open updated file** for a local copy. Keep using the original source for an existing game.

## Try your first squad

On the **Play** screen, choose **Tutorial → Import list**. The sample list includes nine Marines. Table40 matches each one to your local collection and uses a counter for any missing model.

| With counters | With matching miniatures |
| --- | --- |
| [![Blue counters represent the sample squad on the sand.](screenshots/tutorial-counters.jpg)](screenshots/tutorial-counters.jpg) | [![The same squad appears as miniatures with all nine models matched.](screenshots/tutorial-miniatures.jpg)](screenshots/tutorial-miniatures.jpg) |

Use **Jump to** in the tutorial to practise any of these actions. Select a screenshot for a closer look.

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

Open **Armies → New army**. Paste your list and select **Review list**, or choose **Open file** for a `.ros` or `.rosz` roster. Under **Validate model selections**, you can keep the recommended miniature or pick a different model for each loadout. Select **Save army** when you’re done.

[![The army builder shows three Tempestor Prime options with Alternative 1 selected and saved on this device.](screenshots/model-choices.jpg)](screenshots/model-choices.jpg)

## Start a match

- **On one device**, choose **Play Offline**. Pick a saved army or a **Practice force** for each side and confirm with **Use army**.
- **With a friend**, sign in and choose **Play Online → Host or join → Create private room**. Share the code with your opponent. They enter it under **Join with a code** and select **Join game**. Use the same game version and data on both devices.

Choose your dispositions, then have the host select **Generate Mission & Layout** and pick a layout. Once both sides are ready, choose **Load Table**. Deploy your armies, press **P** and select **Start game** to roll for first turn.

## Objective control preview

**These controls require an upcoming Ironfield Miniatures player.** The current Table40 download is still v1.1.0. Reinstalling the game won't change the controls in an older client.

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
