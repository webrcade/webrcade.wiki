# Control Mapping Audit — Proposed Standard

Target/proposed control-mapping scheme across every webrcade app, built from actual committed code (not published docs — docs were found to describe combos that were never implemented anywhere). Not yet implemented anywhere except Jaguar's in-progress rough draft. Rows use each app's real registered type key from `webrcade-app-common/src/apps/applist.js`, not repo/directory names (those can differ).

Target design assumes the touch overlay always uses **distinct buttons** (Pause, plus Keypad/Keyboard where applicable) — not the old base-class "tap anywhere pauses" default.

## Legend

| Abbreviation | Meaning |
|---|---|
| LT | Left Trigger |
| RT | Right Trigger |
| LA | Left Analog stick click (L3) |
| RA | Right Analog stick click (R3) |
| ST | Start button (literal press) |
| SL | Select button (literal press) |
| X | X face button |
| LB / RB | Left / Right bumper |
| CTRL | Control key (keyboard) |
| ESC | Escape key (keyboard) |
| C+S | Ctrl+Shift (keyboard) |
| C+E | Ctrl+Enter (keyboard) — folded into C+S in this table since both are variants of the same `isEscapeKeySequence` check in the shared base library and always co-occur |
| Shift-R | Right Shift key (keyboard) |
| VKeypad/VKbd | On-screen keypad or virtual keyboard overlay |

**Combo notation**: `SL/RT+LA` means the function fires from either a literal Select press OR a Right-Trigger+Left-Analog-click combo (both synthesize the same internal control ID, unconditionally, in the shared `Controller.isControlDown()` — this is fixed engine behavior, not a per-app choice). Same pattern for `ST/RT+RA`.

**Blank cells** in the Select/Start "Does" columns mean the button is read by the app but produces no defined function (either genuinely unused, or the target console has no such physical button).

## Groups (GRP column)

- **GRP1** — no keypad/vkbd feature; standard pause; Select/Start map to real console buttons (or nothing, where the console has none)
- **GRP2** — no keypad/vkbd; standard pause combo; no ESC keyboard binding (Select/Start forwarded raw, function unconfirmed)
- **GRP3** — console numeric-keypad family (Coleco/A5200/Astrocade lineage): LT+RA/CTRL opens keypad, Select also opens keypad as a legacy/bonus path
- **GRP4** — computer virtual-keyboard family (Apple II/IIGS/Commodore/ScummVM lineage): LT+RA opens vkbd, Select also opens vkbd as a bonus path, no keyboard shortcut (keyboard is reserved for the emulated computer)
- **GRP5** — DOS (DOSBox Pure): same shape as GRP4 but narrower — only LT+RA opens vkbd, Select has no bonus path
- **GRP6** — Atari Jaguar family: LT+RA/CTRL opens keypad; Select/Start are both already busy with real Jaguar controller functions (Pause/Option), so no legacy Start-opens-keypad path exists here
- **GRP7** — Nintendo DS (melonDS): no keypad/vkbd, auto-shown real touchscreen instead; pause combo narrowed (LT+RA/RTRIG/Start/Select repurposed for stylus emulation)
- **GRP8** — PRBoom (Doom): no webrcade pause menu or controller wiring at all; relies entirely on DOOM's own native in-game menu

## Full table

| Alias (real type key) | GRP | VKeypad Gamepad | VKeypad Keyboard | Radial Keypad (right stick) | Pause Gamepad | Pause Keyboard | Select Mapping | Select Does | Start Mapping | Start Does | Overlay (top-right) | Direct Keyboard→Keypad |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| colem | GRP3 | LT+RA | CTRL | right stick tilt, LB/RB confirm; disabled in Super Action mode | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | opens keypad | ST/RT+RA/Enter | | Pause, Keypad | 0-9, Minus→*, Equal→# |
| retro-5200 *(experimental)* | GRP3 | LT+RA | CTRL | right stick tilt, LB/RB confirm; disabled when `twinStick` active | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | opens keypad | ST/RT+RA/Enter | Atari Start | Pause, Keypad | 0-9, Minus→*, Equal→# |
| retro-mame-astrocade | GRP3 | LT+RA | CTRL | not yet designed — 24-key layout needs paging, plus unresolved paddle-control contention | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | opens keypad | ST/RT+RA/Enter | | Pause *(Keypad button not yet built)* | none — grid only, no direct passthrough |
| retro-virtual-jaguar *(experimental)* | GRP6 | LT+RA | CTRL | right stick tilt, LB/RB confirm; suppressed while LTRIG held | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Jaguar Pause | ST/RT+RA/Enter | Jaguar Option | Pause, Keypad | 1-9, 0, Minus→*, Equal→# |
| retro-virtual-jaguar-cd *(experimental)* | GRP6 | LT+RA | CTRL | right stick tilt, LB/RB confirm; suppressed while LTRIG held | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Jaguar Pause | ST/RT+RA/Enter | Jaguar Option | Pause, Keypad | 1-9, 0, Minus→*, Equal→# |
| retro-mame-apple2 | GRP4 | LT+RA | | N/A — full keyboard, not a numeric grid | SL+X, LT+LA | C+S | SL/RT+LA | toggles vkbd | ST/RT+RA | | Pause, Keyboard | full keyboard mapping |
| retro-mame-apple2gs *(experimental)* | GRP4 | LT+RA | | N/A | SL+X, LT+LA | C+S | SL/RT+LA | toggles vkbd | ST/RT+RA | | Pause, Keyboard | full keyboard mapping |
| retro-commodore-c64 | GRP4 | LT+RA | | N/A | SL+X, LT+LA | C+S | SL/RT+LA | toggles vkbd | ST/RT+RA | C64 Return key | Pause, Keyboard | full keyboard mapping |
| scummvm | GRP4 | LT+RA | | N/A | SL+X, LT+LA | C+S | SL/RT+LA | toggles vkbd | ST/RT+RA | opens pause directly | Pause, Keyboard | full keyboard mapping |
| dos (retro-dosbox-pure) | GRP5 | LT+RA | | N/A | SL+X, LT+LA | C+S | SL/RT+LA | | ST/RT+RA | | Pause, Keyboard | full keyboard mapping |
| tyrquake | GRP2 | | | N/A | SL+X, LT+LA | C+S | SL/RT+LA | | ST/RT+RA | | Pause | N/A |
| retro-mame-cdi | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-parallel-n64 *(experimental)* | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | N64 Start | Pause | N/A |
| fceux | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | NES Select | ST/RT+RA/Enter | NES Start | Pause | N/A |
| retro-fceumm | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | NES Select | ST/RT+RA/Enter | NES Start | Pause | N/A |
| snes9x | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | SNES Select | ST/RT+RA/Enter | SNES Start | Pause | N/A |
| retro-snes9x | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | SNES Select | ST/RT+RA/Enter | SNES Start | Pause | N/A |
| vba-m-gba | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GBA Select | ST/RT+RA/Enter | GBA Start | Pause | N/A |
| vba-m-gb | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GB Select | ST/RT+RA/Enter | GB Start | Pause | N/A |
| vba-m-gbc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GBC Select | ST/RT+RA/Enter | GBC Start | Pause | N/A |
| retro-mgba-gba | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GBA Select | ST/RT+RA/Enter | GBA Start | Pause | N/A |
| retro-sameboy-gb | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GB Select | ST/RT+RA/Enter | GB Start | Pause | N/A |
| retro-sameboy-gbc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | GBC Select | ST/RT+RA/Enter | GBC Start | Pause | N/A |
| retro-melonds | GRP7 | (auto touchscreen) | | N/A — real DS touchscreen, not a keypad | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | DS Select | ST/RT+RA/Enter | DS Start | Pause | N/A |
| js7800 | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | 7800 Select switch | ST/RT+RA/Enter | 7800 Reset switch | Pause | N/A |
| retro-prosystem *(dead code)* | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | 7800 Select switch | ST/RT+RA/Enter | 7800 Reset switch | Pause | N/A |
| javatari | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | 2600 Select switch | ST/RT+RA/Enter | 2600 Reset switch | Pause | N/A |
| retro-stella | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | 2600 Select switch | ST/RT+RA/Enter | 2600 Reset switch | Pause | N/A |
| retro-stella-latest | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | 2600 Select switch | ST/RT+RA/Enter | 2600 Reset switch | Pause | N/A |
| fbneo-arcade | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | arcade Coin | ST/RT+RA/Enter | arcade Start (per-player) | Pause | N/A |
| fbneo-capcom | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | arcade Coin | ST/RT+RA/Enter | arcade Start (per-player) | Pause | N/A |
| fbneo-konami | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | arcade Coin | ST/RT+RA/Enter | arcade Start (per-player) | Pause | N/A |
| fbneo-neogeo | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | arcade Coin | ST/RT+RA/Enter | arcade Start (per-player) | Pause | N/A |
| retro-opera | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-picodrive-32x | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Genesis Mode | ST/RT+RA/Enter | Genesis Start | Pause | N/A |
| retro-picodrive-32xcd | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Genesis Mode | ST/RT+RA/Enter | Genesis Start | Pause | N/A |
| genplusgx-gg | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Start | Pause | N/A |
| genplusgx-md | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Genesis Mode | ST/RT+RA/Enter | Genesis Start | Pause | N/A |
| genplusgx-sg | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| genplusgx-sms | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Start | Pause | N/A |
| retro-genplusgx-gg | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Start | Pause | N/A |
| retro-genplusgx-md | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | Genesis Mode | ST/RT+RA/Enter | Genesis Start | Pause | N/A |
| retro-genplusgx-segacd | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Start | Pause | N/A |
| retro-genplusgx-sg | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-genplusgx-sms | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Start | Pause | N/A |
| beetle-psx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift | PSX Select | ST/RT+RA/Enter | PSX Start | Pause | N/A |
| beetle-pcfx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-pce-fast | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | PCE Select | ST/RT+RA/Enter | PCE Run | Pause | N/A |
| retro-neocd | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-yabause *(experimental)* | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Saturn Start | Pause | N/A |
| retro-pokemini | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-mednafen-lynx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Lynx Pause | Pause | N/A |
| mednafen-lnx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | Lynx Pause | Pause | N/A |
| retro-mednafen-npc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| mednafen-ngc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | | Pause | N/A |
| retro-mednafen-ngp | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | NGP Option | Pause | N/A |
| mednafen-ngp | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | | ST/RT+RA/Enter | NGP Option | Pause | N/A |
| retro-mednafen-pce | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | PCE Select | ST/RT+RA/Enter | PCE Run | Pause | N/A |
| mednafen-pce | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | PCE Select | ST/RT+RA/Enter | PCE Run | Pause | N/A |
| retro-mednafen-sgx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | PCE Select | ST/RT+RA/Enter | PCE Run | Pause | N/A |
| mednafen-sgx | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | PCE Select | ST/RT+RA/Enter | PCE Run | Pause | N/A |
| retro-mednafen-vb | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | VB Select | ST/RT+RA/Enter | VB Start | Pause | N/A |
| mednafen-vb | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | VB Select | ST/RT+RA/Enter | VB Start | Pause | N/A |
| retro-mednafen-ws | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | toggles screen rotation | ST/RT+RA/Enter | WS Start | Pause | N/A |
| mednafen-ws | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | toggles screen rotation | ST/RT+RA/Enter | WS Start | Pause | N/A |
| retro-mednafen-wsc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | toggles screen rotation | ST/RT+RA/Enter | WSC Start | Pause | N/A |
| mednafen-wsc | GRP1 | | | N/A | SL+X, LT+LA | C+S, ESC | SL/RT+LA/Shift-R | toggles screen rotation | ST/RT+RA/Enter | WSC Start | Pause | N/A |
| prboom | GRP8 | | | N/A | | | | | | | none — no pause at all | N/A |

## Flags / caveats

- **Not yet implemented anywhere** except Jaguar's in-progress rough draft, which itself still needs to be reconciled against this final spec (its Select/Start are already busy with real Jaguar functions, so the Select/Start swap applied to GRP3 doesn't apply there).
- **Experimental apps** (`retro-5200`, `retro-mame-apple2gs`, `retro-virtual-jaguar`, `retro-virtual-jaguar-cd`, `retro-parallel-n64`, `retro-yabause`) all sit behind a single `enableExperimentalApps(b)` flag in `applist.js` — real and reachable, just not active by default.
- **retro-prosystem** is fully dead code — not part of the experimental block, not registered anywhere in `applist.js` at all.
- **GenPlusGX sub-console rows** (gg/sg/sms/segacd variants) have their "Select/Start Does" cells inferred by analogy with the confirmed `md` (Genesis) variant, not independently reverified — worth a targeted check before relying on them.
- **Overlay and Radial Keypad columns for GRP1/GRP2/GRP7/GRP8 rows describe target design intent, not independently confirmed current behavior** — only colem, retro-5200, retro-mame-astrocade (partial), and retro-virtual-jaguar/-cd have been directly verified this session. The rest assume the standard "Pause-only" distinct-button overlay per the target design, not a per-app code check.
- **Astrocade's 24-key calculator-style keypad layout and its right-stick/paddle contention** are a separate, unresolved design problem this table doesn't fully resolve — see `project_astrocade_editor_todo` memory. Its Keypad overlay button and radial keypad are both not yet built.
- **PSX** uses `KCODES.SHIFT` rather than `SHIFT_RIGHT` specifically for its Select keyboard binding — functionally equivalent, noted for precision.
