# Safe Crystals Parity Manifest

- **Upstream:** `https://github.com/mrkoszos/nocrystalbreak`, commit `11fa868`, MIT
- **Target:** Minecraft `26.4.1` on Marrow (SDK `^0.3.18`), client only

| Upstream | Here | Status |
|---|---|---|
| Attacking obsidian with an end crystal in the main hand fails | The attack press is cancelled before the game counts it (`.Input`) | `done` |
| A held attack that reaches obsidian is refused too | The client's block actions are captured while attack is held and the aim is on the block (`.ClientTick`). The first tick of the slide can still start the slow dig | `done` |
| A refused press does not swing the arm | Same | `done` |
| Using (placing the crystal) is untouched | The capture is never on while use is held, and a use press lifts it first | `done` |
| Toggle key, `B` | Same, in the controls menu | `done` |
| Action bar "Safe Crystals: Enabled/Disabled", green and red | Same, translatable | `done` |
| Options `enabled`, `showActionbarMessages` | Same, Marrow's settings screen | `done` |
| Key field in the settings screen | The controls menu only | `limit:no key field in the settings screen` |
| Hidden option `developerLogs` | Left out, upstream does not show it either | `done` |

## Better than the original

| Change | Why | Proof |
|---|---|---|
| Bedrock is guarded like obsidian | `NoCrystalBreakClient.java:70` checks `Blocks.OBSIDIAN` only | test `with a crystal in hand an attack on obsidian or bedrock is held back` |
| No other mods needed | Upstream's `fabric.mod.json` depends on `fabric-api` and `cloth-config` | `marrow.blood` has no deps |
