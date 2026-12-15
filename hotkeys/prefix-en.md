---
title: prefix key
---

# prefix key (default Ctrl+M)

> **Language** · [中文](prefix-zh.md) · **English** · [日本語](prefix-ja.md)

[← Back to Settings help](../settings-help-en.md)

prefix is the master switch for every gmux hotkey. Every built-in action and binding first takes one prefix press, then a second key.

---

## Default value and how to change it

- Default: `Ctrl+M` (`[hotkey].prefix` in the config file).
- Change: in **Settings → Hotkeys → Prefix key**, click the edit button (✎), press the new combination, then press `Enter` or ✓ to confirm; `Esc` or ✕ cancels. Modifier-only presses are not recorded.
- Settings capture requires at least one modifier: Windows accepts Ctrl / Alt / Shift; macOS accepts Command / Option / Control / Shift. Windows does not accept Win by default until you tick **Allow Win key as modifier**; that checkbox is hidden on macOS, which always accepts Command.
- When editing the config file directly, `[hotkey].prefix` is validated by each platform's parser and does not require a modifier. Modifier spellings in config: Windows accepts Ctrl/Control, Shift, Alt, Win/Super/Cmd/Meta; macOS accepts Ctrl/Control, Alt/Opt/Option, Shift, Cmd/Command/Win/Super (not Meta). Accepted main keys differ by platform:
  - Windows: letters, digits, `F1`–`F24`, arrow keys, common named keys (`Space`, `Enter`/`Return`, `Esc`/`Escape`, `Tab`, `Backspace`/`Back`, `Delete`/`Del`, `Insert`/`Ins`, `Home`, `End`, `PageUp`/`PgUp`, `PageDown`/`PgDn`), and the 11 OEM punctuation keys (`;`, `/`, `` ` ``, `[`, `\`, `]`, `'`, `,`, `.`, `-`, `=`, including their Shift symbols).
  - macOS: letters, digits, `F1`–`F12`, `Space`, `Enter`/`Return`, `Tab`, `Esc`/`Escape`, and the same 11 OEM punctuation keys; arrows, `Home`/`End`/`PageUp`/`PageDown`/`Insert`/`Delete`/`Backspace`, and `F13`–`F24` are not recognized.
- Confirming writes the config and immediately triggers an engine reload, with no restart required; a successful reload re-registers prefix and aborts any in-progress prefix wait. If registering the new combination fails, see "What if prefix is taken".

---

## How it works

Pressing prefix enters the **AwaitingChord state**; when idle the engine does not intercept the keyboard, and it only swallows keys acting as a chord or cancel signal during the wait.

1. The default wait is **2000 ms** (adjustable in **Hotkeys → Prefix key → PREFIX timeout**). The Settings UI and the write command enforce a **500 ms** minimum, and the runtime treats values below 500 ms as 500 ms; Windows has no upper bound, macOS clamps to **500–10000 ms**.
2. The next key during the wait decides what happens:
   - A built-in action chord (20 default actions: `n/p/l/r/f/q/z/m/e/space/w/g/c/x/d/o/?/a/s/t`; `?` is equivalent to `/`) → fires that action.
   - A binding key (valid keys in the next section) → fires that binding.
   - `Esc` → silent cancel (the key is swallowed).
   - Timeout with no key → silent cancel.
   - Other keys are platform-specific:
     - **Windows**: recognizable keys (letters/digits, `F1`–`F24`, named keys, OEM punctuation) are swallowed and end the wait; if no action or binding matches, they are only logged and are not passed through. Unrecognized keys (such as unmapped numpad keys) end the wait and are **passed through** to the focused window. `Backspace` is not a cancel key but an ordinary chord: it ends the wait and is swallowed. The keyboard hook handles keydown only; keyup always passes through.
     - **macOS**: during the wait, the event tap swallows every non-prefix keydown; nothing passes through. `Esc`, `Tab`, and `Backspace` silently cancel; letters, digits, the 11 OEM punctuation keys, `Space`, and `Enter` act as chords and end the wait; unmapped keys (function keys, arrows, `Home`/`End`, etc.) are swallowed **without ending the wait**—the wait continues until timeout or the next mapped key. Pressing prefix again or auto-repeating prefix is swallowed without restarting the timer; auto-repeat of other keys never fires a chord.
   - Pressing a modifier alone during the wait does not cancel it (on Windows modifiers pass straight through; Ctrl / Shift / Alt / Win / Caps Lock / Num Lock / Scroll Lock are all treated as modifiers). Mouse clicks do not cancel the prefix wait (only picker/layout-selection and similar panel phases are cancelled by clicks).
   - Foreground app switches cancel the wait: Windows ignores gmux's own OSD window; macOS ignores app activations induced by gmux itself when placing windows.

---

## Triggering a binding (prefix + binding key)

Each binding row in the Layouts page left column shows its trigger key in a fixed `⌃M·1`, `⌃M·a` form (`⌃M` is a hardcoded example that does not follow the current prefix); chordless bindings show a localized no-chord label. The Layouts detail header, tour, Help cheatsheet, and onboarding show the current prefix (macOS renders it with `⌘`/`⌥`/`⌃`/`⇧` symbols).

- `prefix` `<binding key>` → fires the binding. There are 85 valid binding keys: digits `0-9`, letters `a-z`, function keys `F1`–`F24`, named keys (`Space`, `Enter`, `Tab`, arrows, `Home`/`End`, `PageUp`/`PageDown`, `Insert`, `Delete`, `Backspace`), and OEM punctuation (`;`, `/`, `` ` ``, `[`, `\`, `]`, `'`, `,`, `.`, `-`, `=`); the action chord picker offers the same 85 keys.
- At runtime macOS maps only the 26 letters, 10 digits, 11 OEM punctuation keys, `Space`, and `Enter` to chords; other keys cannot fire a chord (`Esc`/`Tab`/`Backspace` silently cancel the wait, and other unmapped keys are swallowed while the wait continues). The action chord picker still lists all 85 keys on macOS.
- Binding keys and action chords are canonicalized: lowercased, with `:`→`;`, `?`→`/`, `~`→`` ` ``, `{`→`[`, `}`→`]`, `|`→`\`, `"`→`'`, `<`→`,`, `>`→`.`, `_`→`-`, and `+`→`=`. Action chords cannot be `esc`; config validation rejects duplicate action chords, action chords colliding with binding keys, and collisions between bindings after canonicalization; a default action chord is dropped automatically if an explicit action or binding claims it.
- Variants are matched in declaration order in two passes, both requiring every display listed in the profile to match by label. It first looks for the first variant whose profile display count equals the current physical display count and where all displays match; if none, it looks for the first variant whose profile display count is strictly less than the physical count (extra physical displays are ignored) and whose displays all match. Variants requiring more displays are skipped. If several qualify, the first in declaration order wins; uniqueness is not required.
- The Free tier considers only variants whose profile is the "first single-display profile"; if the config has no single-display profile, every binding has no matching variant. Non-reserved bindings are counted in compile order (unmatched entries and follower-expanded entries also take a slot); matched bindings at position 10 and later are locked in the Free tier and only log when fired.

After pressing:

- No matching variant: logs; if the config still contains the binding, shows "No matching variant for current displays" per the silent-toast rules. A chord matching no action or binding only logs.
- Windows of already-running apps are **moved** to their target slots; apps that are not running are launched according to the variant's launch method.
- After firing, the binding becomes the "current layout"; `prefix+r`, `prefix+n/p/l`, `prefix+w`, etc. all act on the current layout. On Windows the layout is always recorded after a normally completed placement round; on macOS it is recorded only if at least one window is confirmed placed in a slot—otherwise the previous binding ownership is restored and the old layout is kept.

---

## What if prefix is taken

If prefix fails to register—because the combination is occupied by another app (AutoHotkey script, OneNote, WeCom, QQ screenshot, etc.), macOS lacks Accessibility permission, or some other parse/registration failure occurs—the engine enters **Disabled**:

- The tray icon turns into a **red warning**.
- The tray tooltip and system notification distinguish the cause: when window access is available (always true on Windows), they report that prefix is occupied and direct you to right-click the tray → **Retry prefix**; when macOS lacks Accessibility permission, they direct you to enable gmux in System Settings → Privacy & Security → Accessibility. A ready notification is also sent when recovering from Disabled to Active.
- Right-click tray → **Retry prefix** re-registers the current prefix; the menu item is enabled only while Disabled.
- When macOS lacks permission, a background check runs every 2 seconds and retries registration automatically once granted; you do not need to click the menu item.
- Alternatively, choose a non-conflicting combination in **Settings → Hotkeys**.
- If registering the new combination fails after changing prefix: when previously Active, it first tries to restore the old prefix (Windows shows an error message box; macOS only logs it); if restoring also fails, or it was already Disabled, it enters/stays Disabled. The config file has already been written with the new value, but the engine keeps the old config when this reload fails.

---

## Advanced: prefix self-heal on inactivation

- **Windows**: the resident low-level keyboard hook can occasionally be silently removed by Windows when the system is busy. The engine increments `silent_streak` only when the deadline timer expires while in the `AwaitingChord` phase (i.e. no key arrived during the whole wait); timeouts in other phases do not count, and draining any chord from the hook queue resets the count. Once it reaches **2**, the **next prefix press** uninstalls the old hook and installs a new one (then enters the wait) and resets the count to zero; a failed reinstall is only logged.
- **macOS**: when the event tap is disabled by the system for timeout or user input (`TapDisabledByTimeout` / `TapDisabledByUserInput`), the tap callback immediately re-enables it; if no tap can be created due to missing Accessibility permission, the 2-second permission check retries automatically (see above).

This self-heal is transparent to the user, with no action required.

---

## Silent toasts

Corresponds to the checkbox **Show a hint when a hotkey has no effect** under **Hotkeys → Silent action hint**. On by default (`[hotkey].silent_op_toast = true`); toggling it immediately writes the config and reloads.

- When enabled, some "action has no effect" paths show a short toast card (some with a second line), about **2.5 seconds** by default. Examples: firing a binding with no variant matching the current displays ("No matching variant for current displays"), switching/splitting a layout with no active layout, splitting a non-leaf region, no apps configured, no app-picker match, `prefix+o` naming a nonexistent display, failed quick-swap preconditions, and so on.
- The same message shows at most once every 3 seconds (deduplicated by message key regardless of placeholder values); even when not shown, the engine logs a `silent-op feedback` entry.
- The card appears centered in the work area of the anchor display: normally chosen by "display of the focused window → display under the cursor → configured default display"; the no-match hint for an already-open `prefix+o` picker stays on that picker's display.
- With the switch off, the silent hints above no longer appear (logs are kept), but feedback outside the silent-toast path is unaffected: for example `ax_permission_lost`, macOS `show_desktop_unsupported`, failure to return to the target display's desktop or a missing "Switch to Desktop N" shortcut (`desktop_unavailable`/`home_shortcut_required`, from `prefix+a`, `prefix+t`, save layout, temporary swap, etc.), temporary window stale (`open_temp_stale`), and snapshot saved/empty (`snapshot_saved`/`snapshot_empty`) are still shown directly.
- Even with the switch on, some failures never show a silent hint: `focus_region` with no selected region or no window in the slot (logs only); `split_region` on a region too small to split (does not toast "region too small", instead opens the app picker locked to Replace mode; if no apps are configured at all, shows the `split_no_apps` hint); Free-tier locked bindings at position 10 and later; and chords matching no action or binding (logs only).

---

## Interaction with the Settings window

- When the Settings window is focused and the engine is not in a keyboard-capture state, `F1` opens the **Help** page; only **About** (`/about`) and **Open-source licenses** (`/oss`) do not respond—every other page (including onboarding) navigates.
- The default action `prefix+?` (equivalent to `/`) calls `open_help`: if a Settings window exists it is brought to front and navigated to Help; if not, a Settings window is created and opens directly to Help. Pressing `F1` during the wait does not open Help: on Windows it acts as the `f1` chord and ends the wait (firing a matching binding if any, otherwise only logging); on macOS the unmapped `F1` is swallowed by the event tap and the wait continues.
- **Windows**: when the Settings window's WebView2 has focus, the system does not dispatch keyboard callbacks to gmux's low-level keyboard hook (global hotkeys still fire), so the engine sends `engine://prefix-capture` when entering/leaving an armed keyboard interaction (prefix wait and the following region/list/app-picker/swap phases), and the Settings page captures keys in the capture phase:
  - The modifier/lock keys `Shift`/`Ctrl`/`Alt`/`Meta` (left/right), `CapsLock`, `NumLock`, and `ScrollLock` pass through and the wait or selection continues;
  - Other keys have their default prevented: physical key codes that map to virtual keys (letters, digits, `F1`–`F24`, named keys, OEM punctuation; no numpad) are converted to virtual keys via a US layout (with Shift state) and sent to the engine's same input state machine through `feed_prefix_key`;
  - Unmappable physical key codes are swallowed without forwarding, so the wait eventually ends by timeout; losing window focus stops capture in Settings; after forwarding, if the armed snapshot returned by the engine is false (or an exit event arrives from the engine), Settings also stops capturing.
- **macOS**: keyboard capture is entirely owned by the process-level event tap; Settings key forwarding is inert on macOS (`normalize_key` always returns `None`, `feed_input_key` is a no-op); `F1` is swallowed by the tap during the wait and the wait continues.
