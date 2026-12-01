# Dex2OAT Optimizer — Manual Modes

This module runs automatically on every boot with no action required. This guide is only for users who want to trigger specific behavior manually from a root terminal.

## How to Run

All modes are run with the following pattern from a root terminal (Termux, a root browser terminal, etc.):

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT <mode>"
```

Replace `<mode>` with one of the modes below. Running without `<mode>` performs the regular automatic optimization (the same one that runs on every boot).

---

## Mode List

### `full`
Forces a complete re-optimization on the next run, instead of the usual incremental compilation.

**When to use:** after a major system update, after installing or removing many apps at once, or when you suspect the previous compilation results are not optimal.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT full"
```

---

### `restore`
Reverts every property set by the module back to its original value (from before the module was ever active), without running any optimization.

**When to use:** you want to temporarily disable the tuning without uninstalling the module.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT restore"
```

---

### `reset-games`
Reverts the game mode settings (FPS, downscale, driver) of the games in the list back to the device's default configuration.

**When to use:** you want to undo the game-specific tuning without affecting the rest of the system tuning.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT reset-games"
```

---

### `charge-mode`
Temporarily lowers the CPU/GPU clock for the game currently being played, **only if** the device is charging **and** the CPU/GPU temperature is actually high. If the conditions are not met, nothing is changed.

**When to use:** playing a game while charging and the device feels hot or laggy.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT charge-mode"
```

---

### `charge-mode-off`
Restores the CPU/GPU clock to its normal value after `charge-mode` has been applied.

**When to use:** after you finish playing while charging, or when you want to cancel the effect of `charge-mode`.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT charge-mode-off"
```

---

### `charge-mode-auto`
The automatic version of `charge-mode` — it checks the current conditions and decides on its own: it lowers the clock when the conditions are met (charging, a listed game is active, high temperature), or restores it to normal once the conditions are no longer met.

This mode **runs automatically in the background every 3 minutes** with no need to run it manually — the module already calls it through a periodic monitor. It is available here only for manual checks when needed.

```
su -c "/data/adb/modules/DEX2OAT/Dex /data/adb/modules/DEX2OAT charge-mode-auto"
```

---

## Notes

- Running any of the modes above manually is optional. The module keeps running normally on every boot without any action.
- `charge-mode` (including its automatic version) will not change anything if the device is not charging, no game from the list is active, or the device temperature is still normal — so it is safe to run at any time just to check.
- Heat and performance adjustment (`charge-mode`) already runs automatically in the background while the module is active — users generally do not need to run this mode manually at all.
