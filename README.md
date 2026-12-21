# Idleon Tower Defense Lab

[Open Tower Defense Lab](https://coujak.github.io/Idleon-Tower-Defense-Lab/)

Plan tower placements across eight Worship maps, then replay up to ten waves spawned together. Start with an empty layout on any map or compare account-based presets.

## Try a run

1. Choose a map and wave range. Use the demo stats or import an Idleon Toolbox JSON export.
2. Select a tower and click a green section of a platform. Click a placed tower to edit its level and traits, drag to move it, or right-click to remove it.
3. Add a phase to copy your layout and set its trigger. A boss health trigger waits for regular enemies to clear and every remaining boss to reach the threshold.
4. Optionally configure Hunter’s **Stop Right There** and set the Hunter’s position. Check your effective talent level and cooldown in game.
5. Select **Simulate**. Click a tower during playback to inspect it. Open **Run report** for phase timings, total damage, boss damage and kills. Expand **Individual towers by phase** to compare placements.

## Tower presets

Reimport your Toolbox JSON after upgrading to v1.7 to load saved checkpoint points. Choose the checkpoint balance, an estimate before the first wave or your own starting budget. Estimates use prior wave kills, Salt Lick and the saved meal multiplier. They omit voting bonuses, rush rewards and extra starting bonuses.

Compare up to three layouts using your available towers, upgrade prices and support traits. The search adjusts Party Starter paths and runs the candidates through the simulator. The best tested result is a suggestion, with no guarantee of an optimal solution. Check the build order for placement costs and refunds. The budget covers the entire plan without counting future kill rewards. Applying a layout changes only the selected phase.

## Saves and privacy

The simulator reads your export in the browser and stores derived stats and layouts locally. You can export and load a layout under **Tools**. When moving from localhost, export the layout there first, then load it here and reimport your stats. Never post your account JSON in a public issue.

## Accuracy

Combat results are estimates. Enemies have individual health and positions. Enemies can overlap at their simulated positions. The top enemy’s health bar is visible on the map. Expand **Individual enemies** below the replay and select a sprite to highlight its wave, health and status. Poison ticks resolve on half-second simulation steps. Crowd control, attack timing, and area effects are approximations. See **Model & limits** in the simulator before using a time estimate to plan a long run.

## Running offline

Download `index.html` and open it in a modern browser. The simulation worker and artwork are embedded in the page. No installation or server is required.

An unofficial fan project by Coujak. IdleOn and its game artwork belong to their respective owners.
