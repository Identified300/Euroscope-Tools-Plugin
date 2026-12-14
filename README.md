# EuroScope Tools

A small suite of EuroScope controller tools sharing one on-screen panel. Build
produces **`EuroScopeTools.dll`** (load it in EuroScope under OTHER SET →
Plug-ins → Load).

## Tools

### CRR — Continuous Range Readout
A live distance number (rounded nm) next to selected aircraft, measured to a
fix. Colour is a property of the **fix**: assign aircraft to a fix and they show
their range in that fix's colour. Fixes are drawn on the scope as `* NAME`
(click a label to abbreviate to the first letter). On-scope text size is
adjustable.

**Quick command (`.c`):**
```
.c <FIX> <NAME>        add a fix at sector point FIX, called NAME (green)
.c <FIX>               add a fix, named after the point
.c <CALLSIGN> <NAME>   show that aircraft's range to fix NAME
```
`.c LINNG L` makes a green fix called `L`; then `.c ACA227 L` shows ACA227's
range to it. (`.c` decides which you mean by whether NAME is already a fix.)

**Full commands:**
```
.crr fix <NAME> [colour]    define/colour a fix (drawn as * NAME)
.crr add <CS> [FIX]         show CS's range to FIX (last fix if omitted)
.crr remove <CS>            stop showing an aircraft
.crr color <FIX> <colour>   recolour a fix
.crr abbrev <FIX>           full name / first letter on the scope
.crr delfix <NAME>          delete a fix and its aircraft
.crr font <size>            on-scope text size (8-28)
.crr list | clear | panel | collapse | help
```
Colours: white red orange yellow green cyan blue magenta grey, or `r,g,b`.

### PTL — Predicted Track Line
A bright green line from each aircraft showing where it will be in N minutes at
its current ground speed and track. Direction is taken from the aircraft's
position history (so it follows the real ground track regardless of map rotation
or magnetic variation); length is `groundspeed × minutes`.

```
.ptl on | off | toggle      show/hide the green vector line
.ptl mine                   only aircraft you are tracking
.ptl all                    all aircraft
.ptl len <0-5>              length in minutes, 0.5 steps
.ptl help
```

## Panel

Drag the header to move; `?` lists the commands, `-`/`+` collapses it.

- Swatches — set the current colour (used for new fixes).
- `Font` — on-scope text size: left-click +2, right-click −2.
- CRR fixes / aircraft — click a fix name to recolour, `x` to delete.
- PTL — `ON/OFF`, `My trks / All a/c`, and `Length` (left +0.5, right −0.5, 0–5 min).

(Most controls show a tooltip on hover explaining the click behaviour.)

## Build

1. Visual Studio 2022 with *Desktop development with C++*.
2. Put the EuroScope SDK files in `lib/`: `EuroScopePlugIn.h`, `EuroScopePlugIn.lib`.
3. Open `EuroScopeTools.sln`, set **Release / x86**, Build → `Release/EuroScopeTools.dll`.

(CMake: `cmake -A Win32 -B build && cmake --build build --config Release`.)

## Notes
- PTL needs at least one prior radar position to know the track direction, and
  ignores effectively stationary targets (GS ≤ 5).
- "My tracks only" uses the correlated flight plan's tracking-controller flag.
- The panel opens on the middle-left of the scope, and its position is saved
  per ASR: move it, then save your EuroScope settings, and it reopens there.
- Fixes, aircraft, colours and PTL settings live for the session (not yet
  saved between restarts).
- Not compiled here — the EuroScope SDK is proprietary and the build is
  Windows/MSVC-only. If an SDK symbol differs in your version it's a small fix.

## License
MIT
