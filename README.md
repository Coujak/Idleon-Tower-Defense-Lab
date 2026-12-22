# Idleon Tower Defense Lab

[Open Tower Defense Lab](https://coujak.github.io/Idleon-Tower-Defense-Lab/) · [Sushi Station Lab](https://coujak.github.io/Idleon-Sushi-Combo-Optimizer/)

Build and replay tower layouts across all eight Worship maps in *Legends of Idleon*. Try the demo, import your [Idleon Toolbox](https://idleontoolbox.com/) JSON, or edit Construction levels and bonuses in **Tools**.

## Try a run

1. Choose a map and starting wave. For example, enter **251** to plan through the boss at **260**.
2. Select a tower and click a green platform section. New towers start at level 1. Click a placed tower to edit it, drag to move it, or right-click to remove it.
3. Use **Tower presets** for a suggested layout or **Optimize upgrades** to keep your placements and compare upgrades.
4. Select **Simulate**. In **Automatic** mode, the countdown calls each wave. Use **Next wave** to call one early, up to the boss.
5. Click a tower during playback to inspect its stats. **Run report** breaks down damage and kills by tower and phase.

Use **Enlarge map** to zoom and pan. Press Esc to return to the page.

## Plan a layout change

Select **+ Phase** to copy the current layout, edit the copy, and choose when it should take over. For example, replace Poisonic Elders with Stormcallers at 60% boss health. That trigger waits until regular enemies are gone and every remaining boss meets the threshold.

To model Hunter crowd control, configure **Stop Right There** and select **Position Hunter**. Check the talent level and cooldown against your character.

## Read the budget

| Label | Meaning |
| --- | --- |
| Current phase cost | What it would cost to build the selected layout from scratch. |
| Total points required | The most points needed at any stage of the plan, including purchases, upgrades, and sale refunds. |
| Remaining points | Starting budget minus total points required. |

Edit **Budget** to use your actual starting points. The estimate can use a saved checkpoint and earlier wave rewards. It omits rush rewards, voting bonuses, and extra starting bonuses. The plan does not count future kills toward your budget.

## Save and share

**Export preset** saves your layout for sharing. Use **Import preset** to try someone else’s plan with your own stats. The simulator stores derived account stats and layouts in your browser. Keep your account JSON private.

## Accuracy and offline use

Attack timing, crowd control, and area effects are approximations. See **Model & limits** before relying on a long-run estimate. Presets compare a limited set of layouts.

For offline use, download `index.html` and open it in a modern browser. The simulation worker and artwork are embedded in the page.

Unofficial fan project by Coujak. Idleon and its artwork belong to their respective owners.
