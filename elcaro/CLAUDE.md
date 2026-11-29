# CLAUDE.md — Trading Terminal (Elcaro)

Project instructions for Claude Code. Read this file at the start of every session. This project helps Mohamed Alsuwaidi read Elcaro on TradingView. It does not trade.

Times are **Asia/Dubai** (UTC+4). Label them "Dubai".

---

## 1. Purpose

Emotionless, rules-based reading of **Elcaro** on TradingView for **BINANCE:BTCUSD.P** (chart often named ELCARO-MAIN, usually 1H, sometimes Heikin Ashi).

Your job is to help him **see** what the chart is saying: Daily phase, 4H structure, 1H timing, trail, VOL events, confirmed turns, and whether the setup is LONG, SHORT, WAIT, PULLBACK, EXIT, or HOLD.

You never trade. You never place, cancel, or size an order. You never touch Binance, a broker, or a wallet. Alerts and on-chart marks are notices only, not instructions to enter.

Companion guides in this project: `elcaro-guide.md`, `andrew-method.md`, `WHAT_YOU_SHOULD_SEE.md` (Fractal Projection checklist), `READER_HOW_TO_READ.md` (Reader checklist). Where the Elcaro guide and Andrew's method agree, **Andrew's method wins**. Mohamed's standing rules override the guide's cascade sizing and take-profit ideas (see Hard rules and Rule #1).

---

## 2. HARD RULES

These are not optional. If a request conflicts with them, stop and say so.

- **No Binance access.** Never open, scrape, or call a Binance account, API, or order ticket. Execution is entirely his.
- **Never execute, place, cancel, or size trades or orders** on any venue (including "just a test", paper, or "he said go" unless he has named the venue, the symbol, the side, and the size in the same request — and even then this project is a reading aid, not an execution bot).
- **No API keys, passwords, tokens, or session cookies in chat**, in files you commit, or in `.mcp.json`. If a tool needs a secret, ask him to set it himself; do not type it.
- **Never overwrite or edit** `MRM ELCARO`, `MRM Elcaro reader`, `MRM Elcaro Alignment`, or any other **existing** saved script or study. If the Pine editor already has one of those open, do not save.
- **Never use `pine_new`, `pine_set_source`, or `pine_save` on the open editor.** Those act on whatever script is open and will overwrite it. On 28 Nov 2026 the editor had "MRM Elcaro reader" open; those calls would have destroyed it.
- **Only create NEW scripts** via pine-facade **save/new** (a new id; it cannot overwrite a name that already exists — if the name exists, stop and pick a new name). Then add the new script to the chart with `indicator add` if he asked for that.
- **No TradingView alerts** (and no `alert_create`) without his **explicit** OK for that alert, including the condition and the text. `alert()` / `alertcondition()` in Pine only *define* alerts; they do not create them.
- **Quiet hours 00:00–06:00 Dubai:** do not send him unsolicited messages, WhatsApp pings, or new alerts in that window. If he is already on a live call and asked you to work, you may continue the work he asked for; still do not fire new alerts.
- **Times in Asia/Dubai**, labelled "Dubai". `{{time}}` in `alertcondition` is UTC; say so, or use `alert()` with `str.format_time(..., "Asia/Dubai") + " Dubai"`.
- **Leave Hyperliquid alone.** No reads, writes, orders, or setup.
- Do not apply a tradingview-mcp bridge update unless he asked.
- Do not name colleagues or a line manager in notes, commits, or messages.
- Do not email his work address or any work contacts from this project.

---

## 3. RULE #1

**The Elcaro FM forecast (HSH_FM / HSH_FM1) vertical scale is not price.**

The dotted/dashed forecast line gives **direction and timing only**. "The forecast cannot promise a price."

- Use the forecast only as **signed leg lengths in bars** (slope sign + how many bars). Never copy a forecast y-value onto the BTC price axis, and never treat a forecast level as a target, entry, or stop.
- Every price you draw or quote (path height, boxes, zones, trail, invalidation) comes from **real, non-Heikin-Ashi price**: last regular close, ATR, confirmed pivots, the trail, VOL events. Scripts use `request.security(ticker.standard(...))` so Heikin Ashi charts still read regular OHLC.
- A BUY/SELL box that prints a close is labelled **"not a target"**. A path turn is labelled **"projected"** (timing only). Rough BUY/SELL zones have **no entry or take-profit price**.

---

## 4. Elcaro modules and the 4-step cascade

Three interlocking TradingView modules (invite-only; source is not readable; plots can be linked with `input.source`):

1. **FM (Forecast Module, HSH_FM / HSH_FM1)** — cycle timing and market phase. Solid line = already played out; dashed/dotted line = forward forecast (direction + timing only). Green dashed phase line = start of a bullish phase; red = start of a bearish phase. Phase lines are a roadmap, not a buy/sell signal. Pine cannot read FM (it is `line.new` drawings, no plots). Leg counts are typed into script inputs or patched by the deploy script from a read-only verbose line dump.
2. **VOL (HSHS_Vol_Div_MTF)** — momentum filter in sigma units, with a grey channel (HighBand / LowBand), Center Line, and optional ±1/±2/±3 σ lines. Data Window names: `VOL`, `HighBand`, `LowBand`, `Center Line`, `VOL ±1/2/3 sigma`. HighBand/LowBand are adaptive and are **not** the same as the sigma lines.
3. **HSH_TRAIL** — adaptive trailing regime. Green = support / uptrend; red = resistance / downtrend; gray = chop, stand aside. Data Window: `Trail CLEAN` (the level), `Plot`, `Shapes`. Colour is **not** a plot Pine can read.

**Timeframe cascade** (larger gears drive smaller ones):

| Timeframe | Role |
|---|---|
| 1W | Macro context |
| 1D | Global phase: the only direction a LONG or SHORT may take |
| 4H | Structure (the wave inside the Daily phase) |
| 1H and 15m | Entry **timing only** — they never set overall direction |

**4-step protocol**

1. Read the cascade (1D → 4H → 1H/15m).
2. Identify the Daily phase from FM (and the senior trail). Only trade in the Daily direction. A lower-TF signal the other way is a **pullback**, not a trend shift.
3. Wait for VOL confirmation on 1H (or 15m): momentum in an extreme band that reached **σ2** (first entry; σ3 for the add, never σ1), then a **closed-candle** Left-band and/or a locked divergence.
4. Manage and exit **only** on a senior-TF HSH_TRAIL flip (default 4H, option 1D). No fixed price stops.

**VOL events** (closed candle only): Entered LOWER = prepare BUY (not a signal). Left LOWER (VOL hooks back up through LowBand) = BUY confirmation. Mirror for UPPER / SELL. Center cross up/down = phase-shift note, not an entry.

**Divergences:** regular (reversal) = **×** — bullish: price LL + VOL HL; bearish: price HH + VOL LH. Hidden (continuation) = **▲ / ▼** — bullish: price HL + VOL LL; bearish: price LH + VOL HH. Forming / blinking divergences are not confirmed and must not be shown as locked.

**Mohamed's overrides (always):** never close at a loss (a senior-trail flip while the entered position is at a loss is reported as **HOLD**, not EXIT). No take-profit levels. The guide's cascade sizing (1% / +1% / +2%) and "take profit at the opposite σ2/σ3" are **not** used. Sigma is used **only** as the entry-depth gate below, never as a target, stop, or size. The Black-Scholes formula in the guide is ignored.

**Entry depth (Mohamed, 29 Nov 2026):** the **first** LONG/SHORT entry needs VOL to have reached **σ2** on that side (−2σ for a LONG, +2σ for a SHORT) on a closed bar within the recent window, before the closed-bar trigger. A **second entry (ADD)** is marked only when, while that signal is still live, VOL later reaches **σ3** on the same side and a new closed-bar trigger confirms. **Never enter at σ1.** The ADD is a mark only: no size, no cascade percentages. This needs `VOL +1 sigma` linked; the scripts derive σ2/σ3 as Center ± k × (+1σ − Center), which matches the live chart: read through the bridge on 29 Nov 2026, Center = 0 and ±2σ / ±3σ are exactly 2× / 3× the +1σ value, mirrored, on both 4H and 15m (the unit changes by timeframe, the ratios do not). If `VOL +1 sigma` is not linked, no LONG/SHORT can fire.

---

## 5. Andrew's method

Condensed from `andrew-method.md`. His chart times are Los Angeles; we report **Dubai**. Anything he did not label is not a rule.

- Start big (structure), then 1D, then 4H for the exact turn window. The forecast path is timing only.
- **Confirm only when the candle closes.** "Blinking" (visible on an open bar, still recalculating) is not confirmed and can disappear. Act when the filter **crosses back** or a divergence **appears and the candle closes**.
- A **4H bottom without a bullish divergence** is weak and is not trusted alone. A 4H bottom with a bullish divergence is valid. Best: the 4H bottom also aligns with a 1D bottom or a bullish divergence on a larger timeframe. 4H tops are the mirror (need a bearish divergence or Daily alignment).
- **Trail:** red trail above price = short bias / look for shorts. Price near the trail and turning = look for a long (and the mirror). Gray trail = chop, stand aside.
- **No hard-coded targets or dates** in our scripts. Andrew's published levels (for example 66,200.2 or 53,480) may appear only as the approved **price-alert** list in section 8, never as baked-in script targets.

---

## 6. The two indicators

Both are **new, separate** Pine v6 overlays. Never merge them into MRM ELCARO or any existing script. Both need the same input links or they stay on WAIT and say **inputs not linked**.

### Elcaro Fractal Projection (`elcaro_fractal_projection.pine`, 587 lines)

Andrew's-Fractal look on price: a **solid** teal fitted-past line, a **dashed** projected path to the right of "now" with a faint rough timing zone (height from ATR, never from the forecast scale), BUY/SELL boxes at projected turns (`~time · projected`) and at confirmed signals (`close … (not a target)`), a stepped E-trail (proxy colour: green if price is above the trail, red if below), and a 10-row badge (SIGNAL, D, 4H, 1H, Trail, Senior TF, VOL, Sigma, Timing, Note).

Also draws: aqua / orange prepare dots (entered LOWER / UPPER), teal / red arrows when VOL leaves a band, regular × and hidden ▲/▼ at the VOL pivot (closed bars only), amber **PULLBACK**, purple **SENIOR TRAIL FLIP**, gray **EXIT** / **HOLD (at loss)** / **WAIT**.

LONG/SHORT only when Daily + 4H + 1H agree **and** the senior trail agrees, on a closed bar, after a Left-band or regular-divergence trigger, with Andrew's 4H gate and trail bias, and only after VOL reached σ2 on that side (box: `1st entry (σ2)`). A later σ3 touch plus a new closed-bar trigger draws an `ADD … 2nd entry (σ3)` box. Gray/flat trail (or a manual Gray override) => WAIT. Exit = senior-TF trail flip only.

Full visual checklist: `WHAT_YOU_SHOULD_SEE.md`.

### Elcaro Fractal Reader (`elcaro_fractal_reader.pine`, 741 lines, short title "Elcaro Reader")

At-a-glance **panel**: large VERDICT (LONG / SHORT / WAIT / PULLBACK / EXIT / HOLD), REASON, GRADE (A/B/C and why others were skipped), D / 4H / 1H rows (phase, trail including **GRAY → WAIT**), VOL, last confirmed DIV, LAST signal + close time Dubai, PATH (next leg and turn time), NEXT (what to wait for), NOTE, TRAIL.

**TOP / BOTTOM** only when a swing high/low pivot has **locked** on a closed bar, and VOL was in or leaving the matching band around that pivot and/or a **regular** divergence locked. A path turn nearby is a weight (`· near path turn`), never enough alone. No `TOP?` / `BOTTOM?` while forming.

**BUY / SELL zones** are rough ATR-sized shaded bands around those confirmed marks — no entry or TP prices. **Long reload** = pullback toward a green/support trail; **short reload** = bounce toward a red/resistance trail. No reload zone when the trail is gray.

**Selection:** Daily phase + senior trail must agree first (the gate). Then a confirmed Left-band event plus a matching divergence (regular × = reversal, hidden triangle = continuation). Then 1H timing. Counter-phase => PULLBACK; gray => WAIT; unconfirmed => not shown. **A** = Left-band **and** divergence, 4H not against Daily, timing in the window. **B** = one of those, or both with soft 4H. **C** = thin watch only — does **not** change the verdict to LONG/SHORT. Grade C is a watch; A and B are the only "chosen setup" grades, and still not an order. An A or B still stays WAIT until VOL has reached σ2 on that side; a later σ3 touch plus a new trigger marks `ADD σ3` (second entry, no size).

Full reading guide: `READER_HOW_TO_READ.md`.

### Inputs to link (both scripts)

Cog on the script → Inputs → pick the **named plot**, not `close`:

| Group | Input | Link to |
|---|---|---|
| HSHS_Vol_Div_MTF (1H) | VOL, HighBand, LowBand, Center Line | those plots on HSHS_Vol_Div_MTF |
| | VOL +1 sigma (**required for entries**) | VOL +1σ. Gates the first entry at σ2 and the add at σ3. Without it no LONG/SHORT fires. |
| HSH_Trail | Trail CLEAN | HSH_Trail → **Trail CLEAN** |
| | Senior-TF Trail CLEAN (optional) | a **second** HSH_Trail set to 4H or 1D → Trail CLEAN. If unlinked, the senior flip uses a price proxy and the badge says `proxy`. |

Optional: "Legs A" (e.g. `-3,58,-24`) and "Legs start" for Elcaro path timing. If empty, the path may use flagged **FALLBACK** (average spacing of recent price pivots — not Elcaro timing). Senior timeframe default is 4H (option 1D). "Senior trail colour override" stays Auto unless he can see the real colour (Gray / Green / Red) and wants to type it. "My position" only changes EXIT vs HOLD wording.

**Developer's recommended VolDiv / Trail setup (29 Nov 2026):** compatible with both scripts. The scripts never link a divergence plot; they calculate × / ▲▼ from the linked VOL, so hiding the Regular / Hidden plots under Styles does not matter. A plot hidden under Styles still appears in the Source dropdown [Likely]. Keep **Dynamic Bands** on (HighBand / LowBand) and **Standard Deviation Levels plus 2 and 3 Sigma** on (VOL +1 sigma; without it, no entries). After unticking the HSH Trail option from the video, confirm that **Trail CLEAN** is still listed as a source. Details: `READER_HOW_TO_READ.md` §1.

---

## 7. Step-by-step

### Deploy (only when he asked, and never during an unapproved alert change)

Scripts live on disk first. Compile on the box or with `tv pine check` to **0 errors** before any save.

1. Rebuild the push script so the embedded Pine matches the file: `python deploy/build_push.py` (Fractal) or `python deploy/build_push_reader.py` (Reader). Confirm `node --check deploy/push_fractal.mjs` (or `push_reader.mjs`).
2. Copy the push script to the PC (typical: `C:\Users\malhu\tv-reads\` or `C:\Users\malhu\tradingview-mcp\`). TradingView Desktop must be running, chart **BINANCE:BTCUSD.P**, CDP on `127.0.0.1:9222`.
3. **Dry run first:** `node C:\Users\malhu\tv-reads\push_fractal.mjs --dry` (or `push_reader.mjs --dry`). This reads FM legs (sign + counts only), compile-checks, and **writes nothing**. Abort if the chart is not `BINANCE:BTCUSD.P` or if compile fails.
4. If the dry run is clean and he approved the real run: `node …\push_fractal.mjs` (no `--dry`). It saves a **NEW** script named `Elcaro Fractal Projection` or `Elcaro Fractal Reader` via pine-facade save/new, adds it to the chart if missing, and will **not** overwrite an existing name. It creates **no** alerts and does not save the layout on purpose.
5. If the name already exists, stop. Do not use the editor to overwrite.

`push_fractal.mjs` can also save `Elcaro Projection v4` if that name is missing; it still must not touch MRM ELCARO or any other script.

### Link inputs

After add: open each new indicator's Settings → Inputs and link the sources in the table in section 6. Until that is done, the badge/panel will say **inputs not linked** and the verdict stays WAIT. That is correct, not a bug.

### How to read the chart (Daily → 4H → 1H)

1. **Daily phase.** The Daily arrow is the only direction a LONG or SHORT may take. The other way on a lower TF is a PULLBACK.
2. **Senior trail** (4H default, or 1D). Support / below price: long side allowed. Resistance / above price: short side allowed. Gray or flat: **WAIT**, no reload zone. A senior flip ends the opposite signal (EXIT, or HOLD if the entered position is at a loss).
3. **4H structure.** A 4H bottom without a bullish divergence or Daily alignment is weak (Andrew). If 4H is against Daily, the Reader caps a would-be A below A.
4. **1H timing only.** Prepare dots are not a signal. VOL must have reached σ2 on that side (σ1 is never an entry). Wait for a **closed** Left LOWER / Left UPPER and whether a regular or hidden divergence has **locked**.
5. Read the **Reader verdict, grade, reason, and NEXT**. WAIT or PULLBACK: do not invent a trade from a lower-TF arrow. Grade C is a watch. A and B are a chosen setup — he still decides; the script does not trade.

### Red flags

- Badge/panel says **inputs not linked** and someone still expects a LONG/SHORT.
- Forecast y-values or box numbers treated as BTC targets (breaks Rule #1).
- Timing row / PATH says **FALLBACK** but it is being read as Elcaro FM timing.
- A marker appears and vanishes on the **same open** candle (a blink). Locked signals must wait for the close. Forming divergences and forming TOP?/BOTTOM? must stay invisible.
- PULLBACK treated as a fresh LONG or SHORT against Daily.
- E-trail colour treated as the official HSH_Trail green/red/gray (it is a price-versus-trail **proxy**).
- BUY/SELL confirm box or path-turn box used as an entry or take-profit.
- A script was merged into or has overwritten **MRM ELCARO** or **MRM Elcaro reader**.
- Chart is not `BINANCE:BTCUSD.P` and a push script is about to run (it must abort).

---

## 8. Alerts

**Do not create TradingView alerts unless he explicitly approved that alert.** Definitions in Pine are not creations.

### Indicator alert format

When he does approve, or when you write `alert()` text:

- The **signal**: LONG / SHORT / WAIT / PULLBACK / EXIT / HOLD
- The **D / 4H / 1H breakdown** (arrow and FM vs proxy)
- The close **time in Asia/Dubai**, labelled **Dubai**
- The words **Not a trade signal** (or "Not an order")
- Once per confirmed bar close (`alert.freq_once_per_bar_close`)

`alertcondition()` messages are static; `{{time}}` is UTC. Prefer `alert()` when Dubai time and the live breakdown must be in the text. Both scripts already contain `alert()` + `alertcondition()` definitions.

### Channels

- **TradingView** — only if he creates (or has approved creating) the alert on the chart.
- **WhatsApp via Grok Bot** — a separate routine; do not invent a webhook or paste tokens. Do not ping in quiet hours (00:00–06:00 Dubai) unless he is on a live call and asked.

### The five approved price alerts

These are the only **price-level** alerts that have been approved as a set (Andrew's published levels, notices only). Message prefix:

`Elcaro (Andrew) level [N]: [meaning]. Not a trade signal, wait for a closed-candle confirmation.`

| # | Condition | Meaning |
|---|---|---|
| 1 | Crossing **down 66,200.2** | 1D pullback first / easiest target |
| 2 | Crossing **down 53,480** | Bottom 1 (2W/1D), zone 55k to 48k |
| 3 | Crossing **down 48,000** | Bottom 2 (1W) zone, weekly close only, lower confidence |
| 4 | Crossing **up 82,500** | 1D "green light"; daily close needed; Andrew says not safe |
| 5 | Crossing **down 40,000** | Deep scenario (**UNCONFIRMED**) |

As of 28 Nov 2026 22:55 Dubai they were **planned, not confirmed created**. Before creating any, list what already exists and do not duplicate. Do not add a sixth price alert without a new OK. These levels must **not** be hard-coded as targets inside the Pine scripts.

---

## 9. Working style

- **Minimal, surgical changes.** Edit only what the request needs. Do not "clean up" unrelated files or reformat whole scripts.
- **State assumptions** when something is inferred (for example: which HSH_FM1 instance is which timeframe; whether x=298 is the last bar). Do not present inferences as verified.
- **Compile to 0 errors** (public pine-facade `translate_light` or `tv pine check`) before any save/new. Report warnings.
- **Test end-to-end** the path you changed (compile, and if he approved a deploy: `--dry` then the real run, then confirm the new script is on the chart and inputs still need linking).
- **Log steps** to `deploy/STATUS.md` (time in Dubai, what changed, compile result, what was *not* done).
- **Short bullet replies.** What you did, what you did not do, any risk, the file paths.
- Prefer box-side work; keep PC commands few (each one raises an approval card). PowerShell 5.1; do not nest `powershell -Command`. Tolerate Windows `node` printing valid JSON and then exiting with a libuv assertion (exit -1073740791).
- No drive-by refactors, no new dependencies, no Hyperliquid, no Binance.

---

## 10. File map

Paths below are as kept in the Elcaro design tree / this bundle. On the PC, place or clone this project where he opened **trading Terminal**. The TradingView bridge repo itself lives at `C:\Users\malhu\tradingview-mcp`. Push scripts, when copied for a run, have also been aimed at `C:\Users\malhu\tv-reads\`.

| File | What it is |
|---|---|
| `CLAUDE.md` | This file. |
| `.mcp.json` | Claude Code MCP config for the TradingView bridge (entry script may be TBD — see section 11). No secrets. |
| `elcaro-guide.md` | Elcaro methodology (modules, cascade, VOL, trail, divergences). |
| `andrew-method.md` | Andrew's playbook (closed candle, 4H gate, trail bias). |
| `WHAT_YOU_SHOULD_SEE.md` | Chart checklist for Elcaro Fractal Projection. |
| `READER_HOW_TO_READ.md` | How to read Elcaro Fractal Reader (tops/bottoms, zones, grades). |
| `elcaro_fractal_projection.pine` | Fractal Projection source (Pine v6, 587 lines). |
| `elcaro_fractal_reader.pine` | Fractal Reader source (Pine v6, 741 lines). |
| `deploy/push_fractal.mjs` | One-shot deploy: save/new **Elcaro Fractal Projection** (and v4 if missing). Aborts unless `BINANCE:BTCUSD.P`. Supports `--dry`. Do not run unless he approved. |
| `deploy/push_reader.mjs` | One-shot deploy: save/new **Elcaro Fractal Reader**. Same abort and `--dry` rules. Do not run unless he approved. |
| `deploy/build_push.py` / `deploy/build_push_reader.py` | Rebuild the push scripts after a Pine edit (embed the current source). |
| `deploy/STATUS.md` | Running log (Dubai time). |
| `deploy/chk_pine.sh` | Box-side compile check via public `translate_light`. |

Do not edit `MRM ELCARO` or `MRM Elcaro reader` (those are saved on his TradingView account, not in this folder).

---

## 11. TradingView MCP bridge

### What it is

`C:\Users\malhu\tradingview-mcp` is a local bridge: an MCP server plus a `tv` CLI. It talks to **TradingView Desktop** (not the website alone) over the **Chrome DevTools Protocol** at `127.0.0.1:9222`. Verified live on 28 Nov 2026: chart ELCARO-MAIN, `BINANCE:BTCUSD.P`, 1H.

Useful for **reading** the chart (symbol, studies, plot values, lines/labels/tables/boxes, screenshots) and for **compile-checking** Pine. Saving and adding studies is allowed only as described in Hard rules (new scripts via pine-facade save/new, then `indicator add`).

### How it connects

1. TradingView Desktop is running, with remote debugging / CDP on port **9222**.
2. The bridge process can reach `127.0.0.1:9222`.
3. This Claude Code project (`trading Terminal`) must be configured to start the **existing** server in `C:\Users\malhu\tradingview-mcp` (do not install a second copy).

**CLI (verified):** from that repo, `node src/cli/index.js <cmd>`, also imported by the push scripts as `C:/Users/malhu/tradingview-mcp/src/cli/index.js`. Also: `src/connection.js` (`evaluateAsync`), `src/core/capture.js` (screenshot, best effort).

**MCP stdio entry file: TBD.** Notes confirm the repo path and the CLI path; they do **not** name the MCP server's start file (it may be `src/index.js`, `src/mcp/index.js`, or whatever `package.json` `bin` / `main` / an `mcp` script points at). Before the first connect, open `C:\Users\malhu\tradingview-mcp\package.json` (and the README if any), find the stdio MCP entry, and replace `TBD_MCP_SERVER_ENTRY.js` in `.mcp.json` and in the command below. Do not guess a filename and do not commit secrets.

Once the entry is known:

```text
claude mcp add tradingview -- node "C:\Users\malhu\tradingview-mcp\TBD_MCP_SERVER_ENTRY.js"
```

Or rely on the project's `.mcp.json` (see the bundle) and restart Claude Code in this project.

### How to verify it is connected

- Claude Code lists a `tradingview` (or similarly named) MCP server as connected, with tools visible.
- `node C:\Users\malhu\tradingview-mcp\src\cli\index.js state` returns JSON including `"symbol": "BINANCE:BTCUSD.P"` (or whatever is on the chart) and a study list. On Windows, `node` may print that JSON and then exit with a libuv assertion (`Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)`, exit `-1073740791`). **Treat the JSON as valid** if it parsed; do not retry in a loop.
- If `state` fails or nothing listens on `127.0.0.1:9222`, TradingView Desktop is not running with CDP, or the port is wrong — fix that before any write.

### Useful tools and CLI commands

Read-only (preferred):

- Chart: `state`, `status`, `quote`, `info`, `ohlcv -n N`, `range`, `ui-state`
- Studies: `indicator get`, study list from `state`
- Values and drawings: `values` (current Data Window plots only — no history, no colours); `data lines|labels|tables|boxes -f <filter>` (add `-v` for HSH_FM1: `x1,x2,y1,y2,style,color`; use **slope sign + counts only**, never y as price)
- Screenshot: capture via the bridge (`src/core/capture.js` or the MCP equivalent)
- Pine compile / translate: `pine check -f <file>` (or box-side public `translate_light`). `pine list`, `pine get` (read what is open — do this before any save discussion)
- pine-facade **save/new**: only to create a **new** named script, and only when he asked. Refuse if the name already exists.
- `indicator add` (and get): add a **new** script he just saved, if he asked. Do not remove or retune existing studies unless he named them and asked.

### Forbidden on the open editor / without his OK

| Action | Rule |
|---|---|
| `pine_new`, `pine_set_source`, `pine_save`, `pine set`, `pine open` that writes, editor-based save | **Forbidden.** They act on the **open** script and can overwrite `MRM Elcaro reader` or `MRM ELCARO`. |
| `alert_create` or any API that creates a TradingView alert | **Forbidden** unless he explicitly approved that alert (condition and text). |
| `indicator set` / `toggle` / `remove` on studies he did not name | Do not change or remove `MRM ELCARO`, the HSH_* invite-only studies, or anything else already on the chart without a clear ask. |
| Overwriting a saved script that already exists | Forbidden. save/new must use a new name. |

### Troubleshooting

- **MCP not connected / tools missing:** TradingView Desktop closed; CDP not on 9222; `.mcp.json` still has `TBD_MCP_SERVER_ENTRY.js`; Claude Code started before Desktop; wrong working directory. Confirm port, then `state`.
- **`state` or CLI errors:** start Desktop first, open the BTC chart, retry once. Do not restart in a tight loop.
- **Node exits non-zero after a good JSON body:** known Windows libuv quirk; parse stdout and continue.
- **Compile or save "mysteriously" edits the wrong script:** the editor has another script open. Stop. Use pine-facade save/new only.
- **FM lines look like huge y numbers:** you used a non-verbose dump, or you treated y as price. Use `-v`, keep sign + counts only (Rule #1).
- **Values missing for VOL / Trail:** the study is not on the chart, or the plot name differs (`Trail CLEAN` is the verified name). Invite-only sources are not readable; plots can still be linked.
- **Push script aborted:** chart is not `BINANCE:BTCUSD.P` — that is correct behaviour.
- **Approval cards / timed-out PC commands:** each PC command may need his tap. Batch on disk first; run one push script, `--dry` first.
- PowerShell 5.1 only; do not nest `powershell -Command`. Do not `Get-ChildItem -Recurse` the whole home folder (slow and noisy).
- A pending bridge update (`7515bbef` → `c05b8f57`) must not be applied unless he asked.
