# karabiner-warp

Karabiner-Elements rules that make macOS-native text-editing shortcuts work inside [Warp](https://warp.dev) terminal — specifically inside TUI apps like [opencode](https://opencode.ai), Claude Code, and any other tool that uses the kitty keyboard protocol.

## The problem

Warp's kitty keyboard implementation is incomplete: when an inner TUI app pushes kitty mode, Warp encodes plain `Ctrl+U` / `Ctrl+W` as proper CSI u sequences but **silently sends `Cmd+Backspace`, `Opt+Backspace`, `Cmd+Left/Right` as legacy bytes (or nothing at all)** that the inner app drops.

Result: macOS-native shortcuts you use everywhere else in macOS just don't work inside Warp + opencode.

Upstream issues tracking the root cause:
- [warpdotdev/warp#9725](https://github.com/warpdotdev/warp/issues/9725)
- [anomalyco/opencode#25267](https://github.com/anomalyco/opencode/issues/25267)
- [warpdotdev/warp#8462](https://github.com/warpdotdev/warp/issues/8462)

## What this fixes

When Warp is the focused app, Karabiner translates the keys at the OS level **before** Warp sees them, so opencode receives clean `Ctrl+*` sequences via the kitty protocol:

| Mac shortcut | Becomes | Effect in opencode |
|---|---|---|
| `Cmd + Delete` | `Ctrl + U` | Delete to start of line |
| `Opt + Delete` | `Ctrl + W` | Delete previous word |
| `Cmd + Left` | `Ctrl + A` | Move to start of line |
| `Cmd + Right` | `Ctrl + E` | Move to end of line |

## Installation

### 1. Install Karabiner-Elements

```bash
brew install --cask karabiner-elements
```

Open it once. macOS will prompt you to:
- Allow the system extension (System Settings → Privacy & Security → **Allow**)
- Grant Input Monitoring to `karabiner_grabber` and `karabiner_observer`

### 2. Drop the rule file in place

Pick the file matching your keyboard layout and copy it to Karabiner's complex modifications folder:

**QWERTY (US/UK/most layouts):**
```bash
mkdir -p ~/.config/karabiner/assets/complex_modifications
curl -fsSL https://raw.githubusercontent.com/<your-username>/karabiner-warp/main/warp-opencode-qwerty.json \
  -o ~/.config/karabiner/assets/complex_modifications/warp-opencode.json
```

**AZERTY (French):**
```bash
mkdir -p ~/.config/karabiner/assets/complex_modifications
curl -fsSL https://raw.githubusercontent.com/<your-username>/karabiner-warp/main/warp-opencode-azerty.json \
  -o ~/.config/karabiner/assets/complex_modifications/warp-opencode.json
```

### 3. Enable the rules

1. Open Karabiner-Elements
2. Go to **Complex Modifications** tab
3. Click **Add rule** (or **Add predefined rule**)
4. Find the four rules with titles starting with **"Warp:"** and click **Enable** on each

### 4. Test

Open Warp, run `opencode`, type some text in the chat box, then try:
- `Cmd+Delete` → clears the line
- `Opt+Delete` → deletes the previous word
- `Cmd+Left` / `Cmd+Right` → jumps to line start/end

## Why two layout files?

Karabiner uses **physical** key positions, named after the US-QWERTY layout. On AZERTY, the physical keys for `A`, `Q`, `W`, `Z` are swapped vs QWERTY:

| QWERTY label | AZERTY label at same physical position |
|---|---|
| Q | A |
| W | Z |
| A | Q |
| Z | W |

So to send the **character** `a` on AZERTY, Karabiner needs to press the physical key at QWERTY's `Q` position (`"key_code": "q"`). The AZERTY file accounts for this; the QWERTY file uses straight QWERTY keycodes.

`U` and `E` are at the same position on both layouts, so those don't need adjustment.

## Why only when Warp is focused?

Each rule has a condition limiting it to Warp's bundle ID:
```json
"conditions": [{
  "type": "frontmost_application_if",
  "bundle_identifiers": ["^dev\\.warp\\.Warp"]
}]
```

This means `Cmd+Delete` etc. still work normally in Slack, Notes, browsers, every other app.

## Removing it

In Karabiner-Elements → Complex Modifications → click the trash icon next to each rule.

Or delete the file:
```bash
rm ~/.config/karabiner/assets/complex_modifications/warp-opencode.json
```

## License

MIT — do whatever you want.
