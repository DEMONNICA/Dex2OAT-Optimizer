> `Changelog:`
> - All significant changes to this project will be documented here.
---

> [7.0.0]
>
> - Added `gamelist.conf` support in `Dex` (`game_priority_compile`) to force-compile installed listed games, set each game's FPS target from the detected device refresh rate (fallback 60fps), apply `--downscale 0.9` in custom game mode, and opt the games in to the Game Driver (`game_driver_opt_in_apps`, `updatable_driver_production_opt_in_apps`).
> - Added `reset-games` mode in `Dex`, and automatic game mode reset for listed games in `uninstall.sh`, to revert game mode settings back to device defaults.
> - Added `charge-mode`, `charge-mode-off` and `charge-mode-auto` modes in `Dex` to temporarily lower the CPU/GPU clock for the active listed game while charging, only when CPU or GPU temperature actually exceeds a safe threshold (read from `thermalservice`). Target clocks are detected dynamically per device and restored afterwards.
> - Added a periodic background monitor in `service.sh` that calls `charge-mode-auto` every 3 minutes.
> - Added `optional_system_settings` in `Dex` to conditionally tune `touch_pressure_sensitivity` only on devices where the setting is present, with backup and restore support (including in `uninstall.sh`).
> - Added `dalvik.vm.heapminfree=2m` in `Dex`, with backup and restore support.
> - Added `MODE.md` documenting the manual modes, and added `MODE.md` and `gamelist.conf` to the module file list in `customize.sh` so they are extracted and checksum-verified on install.
> - Added `set_donate_link` in `customize.sh` to insert a `donate=` link into `module.prop` after the banner line, using Sociabuzz when the device timezone is `Asia/Jakarta` and PayPal otherwise.
> - Added `FinaSU` and `Aster` APatch variant detection in `customize.sh`.
> - Changed `ReSukiSU` detection to `BakaSU` and `SukiSU Ultra` detection to `SukiSU Nova` (package `com.sukisu.nova`) in `customize.sh`, including the spoofed-app label check.
> - Changed the `ksud`-based spoofed fallback detection in `customize.sh` to a simplified generic match, removing the separate `VortexSU`/`ReSukiSU` branches.
> - Changed the RAM label calculation in `device_info` of `customize.sh` to a shared `ram_label` function, removing the separate 2GB, 3GB and 32GB tiers.
> - Changed the kernel version line in `customize.sh` to add a "✦" decoration.
> - Changed the devil name list in `print_random_devil_message` in `customize.sh`, replacing `Lucius` with `Baal` and sorting the names alphabetically.
> - Changed `verify_module_id` in `verify.sh` to also verify the module author (`@illumi`), and to strip carriage returns from `id`, `name` and `author` before comparing.
> - Changed the `description` in `module.prop` to better reflect what the module actually does.
> - Changed the APatch detection condition in `detect_root_all` of `customize.sh` to check the `/data/adb/ap` directory before the `APATCH` variable.
> - Fixed `Dex` overwriting `original_props.txt` on every run, which replaced the original values with already-tuned ones (notably `persist.*` properties) from the second boot onward, so `restore` and `uninstall.sh` could no longer revert them. The backup is now created only once.
> - Fixed `Dex` logging `dalvik_prop finished` and sending the "System is fully tuned" notification even when `resetprop` was missing and property tuning was skipped.
> - Fixed `device_capitalized` in `device_info` of `customize.sh` leaking into the global scope by declaring it as `local`.
> - Removed the CPU architecture (`ARCH_ABI`) display from the Android version line in `customize.sh`.
> - Removed `FolkLite`, `VortexSU` and `Kokoro Mask` detection from `customize.sh`.
> - Removed user-facing `echo` status messages from `Dex` (restore, lock and `resetprop` warnings); `log()` entries and exit codes remain.
---

> [6.6.6]
>
> - Added `detect_root_all` in `customize.sh` with comprehensive root detection for all supported variants.
> - Added `VortexSU` and `Kokoro Mask` detection in `customize.sh`.
> - Added aapt-based spoofed build fallback in `customize.sh`.
> - Added RAM information display to `device_info` in `customize.sh`.
> - Added `.method` file-based root detection in `service.sh`.
> - Added boot completion wait loop in `service.sh`.
> - Added `verify_module_id` in `verify.sh` for module identity verification from the ZIP.
> - Added extended hash algorithm support (`md5`, `sha384`, `sha224`, `sha1`) to `extract` in `verify.sh`.
> - Added lock mechanism (`$MODDIR/.dex_opt_lock`) in `Dex` to prevent multiple instances from running.
> - Added caller-supplied `MODDIR` argument support in `Dex`, allowing `service.sh` to pass its resolved path directly instead of `Dex` re-resolving it.
> - Added `restore` mode in `Dex` to revert Dalvik/ART properties from backup on demand.
> - Added `full` mode in `Dex` to force a full dexopt reset on the next run.
> - Added RAM-adaptive `heapgrowthlimit`/`heapsize` tiers in `Dex`.
> - Added RAM-adaptive `heapstartsize` tier and `heaptargetutilization`/`heapmaxfree` properties in `Dex` for reduced GC pauses and faster heap allocation on app launch.
> - Added `resetprop` availability check in `Dex`, skipping property tuning with a warning if missing.
> - Added execution logging (`dex_last_run.log`) in `Dex` for each optimization stage.
> - Added `dalvik.vm.madvise.*file.size`, `dalvik.vm.profilebootclasspath`, and SDK-gated `dalvik.vm.dex2oat-resolve-startup-strings` properties in `Dex`.
> - Added `notify_status` in `Dex` using a temp-file notification approach, called after optimization completes.
> - Added a 60-second settle delay in `service.sh` after boot completion, before triggering `Dex`, to avoid competing with launcher and app startup.
> - Changed `customize.sh` root detection order to APatch → KernelSU → Magisk.
> - Changed APatch `.method` format in `customize.sh` to 5 lines including app version.
> - Changed `customize.sh` root detection to loop-based variant matching.
> - Changed `customize.sh` device information display into unified `device_info` function.
> - Changed `customize.sh` Android codename labels to square bracket format.
> - Changed `customize.sh` devil message display to name-only format.
> - Changed `verify_module` success message in `customize.sh`.
> - Changed `icon` in `customize.sh` to extract `DEX.jpg` only.
> - Changed `service.sh` root detection order to APatch → KernelSU → Magisk.
> - Changed `service.sh` description format to match the pipe-separated style (no brackets).
> - Changed `MODDIR` resolution in `service.sh` and `uninstall.sh` from `cd/pwd` to `readlink -f`, with a `dirname` fallback.
> - Changed `module.prop` description to accurately reflect the module's actual tuning and recompilation behavior.
> - Changed `Dex` execution to run automatically from `service.sh` in the background after boot, instead of manual trigger.
> - Changed background execution in `service.sh` to use `setsid` only, removing the `nohup`/plain-exec fallback chain.
> - Changed full dexopt reset in `Dex` to run only once (tracked by a marker file), with subsequent runs doing incremental compilation only.
> - Changed execution order in `main_dexopt` in `Dex` so cache reset happens before priority compilation, preventing wasted work.
> - Changed SDK comparisons in `Dex` from `-eq`/`-ge` to `case` matching to avoid crashes on non-numeric values.
> - Changed multiple sequential `su` calls in `Dex` (`dalvik_prop`, `clean_all_cache`, `clean_dalvik_cache`, `secondary_dexopt`) into single batched calls per function.
> - Changed `Dex` shebang from `#!/bin/sh` to `#!/system/bin/sh` to match the rest of the module's scripts.
> - Changed `restore` mode in `Dex` and the restore logic in `uninstall.sh` to delete properties (`resetprop -d`) instead of setting them to an empty string when the backup value is empty.
> - Changed license from GNU General Public License to Apache License 2.0.
> - Fixed `nproc`/`df` in `Dex` lacking fallback defaults, which could crash `dalvik_prop` on unexpected output.
> - Fixed `find` commands in `uninstall.sh` running without root on `/data/data` and system cache directories, silently failing to clean anything.
> - Removed `01.png` and `02.png` icon extraction from `customize.sh`.
> - Removed `SKIPUNZIP` and `DEBUG` flags from `customize.sh`.
> - Removed dependency check from `verify.sh`.
> - Removed `zip` path cleaning from `extract` in `verify.sh`.
> - Removed `action.sh`; its execution and notification logic were merged into `service.sh` and `Dex`.
---

> [5.5.0]
>
> - Added module banner in `customize.sh` for KernelSU Next.
> - Added ART/JIT reset in `Dex` for improved compilation performance.
> - Added automatic storage-based selection for `dalvik.vm.appimageformat` in `Dex`.
> - Added automated cache cleanup (`cache`, `Dropbox`, `tombstones`) in `Dex`.
> - Added experimental JPG asset in `service.sh` for notification header.
> - Added `Backup` property in `Dex` to restore property to its original state (BETA).
> - Changed execution in `action.sh` to run directly without requiring a terminal.
> - Changed `dex2oat` in `Dex` to use dynamic thread allocation, CPU core binding, and persistent background optimization.
> - Changed `service.sh` for improved stability and efficiency.
> - Changed `customize.sh` for cleaner and more reliable code.
> - Changed `uninstall.sh` for better performance.
> - Changed `HASH` verification in `verify.sh` with an enhanced algorithm.
> - Changed lockdir management in `Dex` to a streamlined approach.
> - Changed reboot and installation notification messages in `service.sh`.
> - Changed notification design in `service.sh`.
> - Changed runtime verbosity in `Dex` to be quieter.
> - Changed `module.prop` description for clarity.
> - Removed support for Android 9.
> - Removed obsolete logging from `Dex`.
---

> [5.0.0]
>
> - Added notification system with a custom icon in `Dex` for user feedback.
> - Added automatic integrity check logic in `Dex` for safer execution.
> - Added `log()` function in `Dex` for unified logging with timestamps.
> - Added new Dalvik properties (`heapgrowthlimit`, `heapsize`, `dex2oat-threads=$(nproc)`) in `Dex` for performance tuning.
> - Added error handling and fallback logging in `Dex` when setting system properties or executing compile commands fails.
> - Added lock mechanism (`/data/local/tmp/dex_opt_lock`) in `Dex` to prevent multiple instances from running.
> - Added `/data/dalvik-cache` cleanup step in `Dex` before optimization.
> - Changed `Dex` execution from automatic to manual for improved stability.
> - Changed `service.sh` to better support `module.prop` integration and service management.
> - Changed `Dex` script structure with a complete rewrite for readability and maintainability.
> - Changed boot and storage readiness checks in `Dex` to use retry and timeout mechanisms.
> - Changed logging method in `Dex` from `illumi` to a direct function call.
> - Changed Dalvik/ART property application in `Dex` with improved syntax and validation.
> - Changed optimization functions in `Dex` to a modular, renamed structure (`run_dexopt`, `notify_user`, `main_dexopt`, `secondary_dexopt`, `advanced_art_opt`).
> - Changed `dex2oat` process wait logic in `Dex` with a longer delay (0.5s) to reduce CPU usage.
> - Changed log output messages in `Dex` to be more user-friendly and informative.
> - Changed notification system in `Dex` to use `cmd notification post` with dual icon support.
> - Removed legacy `illumi -c` function from `Dex`.
---

> [4.0.0]
>
> - Added `wait_until_login` function in `Dex` to delay execution until boot completion and storage availability.
> - Added new Dalvik properties in `Dex`.
> - Changed Dalvik property function in `Dex`.
> - Changed main and secondary Dex optimization logic in `Dex`.
> - Changed `Dex` execution to run via `service.d` automatically on device restart.
> - Changed `service.sh` for module compatibility.
> - Changed logs and notifications in `Dex` for improved clarity.
> - Changed execution flow in `Dex` for synchronization and simplification.
---

> [2.5.0]
>
> - Changed build with major revisions from the previous version.
---

> [1.0.0]
> 
> - Initial release.
---