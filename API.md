# API

For macro and module authors.

`game.modules.get("dxcufgbs-glowing-dice-cores").api`

| Member | What it is |
| --- | --- |
| `SYSTEM_ID` | The Dice So Nice system id, `"dxcufgbs-glowing-cores"` |
| `EFFECTS` | The glow ids the `effect` option accepts |
| `PULSES` | The pulse ids the `pulse` option accepts |
| `DEFAULTS` | The default system options |

To give a user's dice a glow from a macro or another module, set their Dice So Nice appearance for a die type to `system: "dxcufgbs-glowing-cores"` with `systemSettings` holding any of the option ids above (`effect`, `colours`, `core`, `glow`, `intensity`, `coreSize`, `speed`, `pulse`, `rim`, `body`, `bloom`). Missing or invalid values fall back to the defaults.
