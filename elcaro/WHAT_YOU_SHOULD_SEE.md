# What you should SEE — Elcaro Fractal Projection

A chart checklist for the current script `elcaro_fractal_projection.pine` (587 lines, Pine v6). This is a reading / alerting aid only. It places no orders and does not create TradingView alerts by itself.

**RULE #1:** the Elcaro forecast (HSH_FM) vertical scale is **not price**. The forecast is used only as signed leg lengths in bars (direction + timing). Every price on the chart (path height, boxes, trail, zones) comes from real, non-Heikin-Ashi price: last regular close, ATR, and the recent swing range. Never treat a forecast y-value, a box number, or a projected turn as a target.

Andrew's method stays authoritative where it and the Elcaro guide agree: confirm only on a **closed** candle; a blinking open-bar marker is not a signal.

The companion document `READER_HOW_TO_READ.md` describes the **Elcaro Fractal Reader** (tops / bottoms, rough BUY / SELL zones, and which signal to pick when several appear). Those Reader marks are **not** all in this Fractal script today — see the last section.

---

## 1. Correct setup (do this first)

Chart: BTCUSD.P (or your symbol), preferably **1H**, regular candles (Heikin-Ashi is allowed but the script then uses regular OHLC behind the scenes and the badge will say so).

Add these studies (do not edit or overwrite **MRM ELCARO** or any existing script):

1. **HSHS_Vol_Div_MTF** on 1H — you need its plots: VOL, HighBand, LowBand, Center Line, and VOL +1 sigma (required for entries: σ2 first, σ3 add).
2. **HSH_Trail** on the chart timeframe — you need the plot **Trail CLEAN**.
3. Optional second **HSH_Trail** set to the senior timeframe (4H by default, or 1D) — plot **Trail CLEAN**, for the exit flip.
4. **Elcaro Fractal Projection** (this script), once it has been added as a **new** script. On first add it will look empty or stuck on WAIT until inputs are linked.

**Link the inputs** (cog on the Fractal script → Inputs → Source dropdowns). Pick the named plot from the Elcaro study, not `close`:

| Group | Input | Link to |
|---|---|---|
| HSHS_Vol_Div_MTF (1H) | VOL | HSHS_Vol_Div_MTF → VOL |
| | HighBand | → HighBand |
| | LowBand | → LowBand |
| | Center Line | → Center Line |
| | VOL +1 sigma (required for entries) | → VOL +1σ / +1 sigma. Gates the first entry at σ2 and the add at σ3 — never a target or a size. |
| HSH_Trail | Trail CLEAN | HSH_Trail → Trail CLEAN |
| | Senior-TF Trail CLEAN (optional) | 2nd HSH_Trail (4H or 1D) → Trail CLEAN. If left unlinked, the senior flip uses a price proxy and the badge says `proxy`. |

Forecast legs (optional, direction + timing only): "Legs A" is a list such as `-3,58,-24` (down 3 bars, up 58, down 24). "Legs start" is the open time of the first bar. Leave them empty and the path uses the flagged **FALLBACK** (average spacing of recent price pivots — not Elcaro timing).

"Senior timeframe" default is **4H** (option **1D**). "Senior trail colour override" stays **Auto** unless you can see the real trail is gray / green / red and want to type it (Pine cannot read the trail's colour). "My position" is wording only (HOLD vs EXIT); it never sends an order.

A correct linked setup looks like: a teal **solid** fitted-past line on recent bars, a teal **dashed** projected path to the right of "now" with a faint rough zone, a stepped E-trail, a 10-row badge at the top right that does **not** say "inputs not linked", and D / 4H / 1H each showing ▲ or ▼ plus `FM` or `proxy`.

---

## 2. The badge (top right)

| Row | What you should see |
|---|---|
| **SIGNAL** | Green **LONG**, red **SHORT**, amber **PULLBACK ▲/▼**, or gray **WAIT**. LONG / SHORT only when Daily + 4H + 1H agree **and** the senior trail agrees. |
| **D, 4H, 1H** | Direction arrow and source: `FM` if forecast legs are set for that timeframe, otherwise `proxy` (price EMA). |
| **Trail** | `below price` (long bias), `above price (short bias)`, `GRAY (chop): stand aside`, or `not linked`. Colour of this stepped line is a **proxy** (green if price is above the trail, red if below) — not the real HSH_Trail colour. |
| **Senior 4H** (or 1D) | Arrow plus `trail`, `proxy`, or `manual`, and `FLIP` when the senior trail has just flipped on a closed senior bar. |
| **VOL** | `in LOWER (prepare BUY)`, `in UPPER (prepare SELL)`, `left LOWER (BUY confirm)`, `left UPPER (SELL confirm)`, `above centre` / `below centre` / `at centre`, or `not linked`. A recent centre cross adds `centre cross UP (phase bullish shift)` or `DOWN (phase bearish shift)`. |
| **Sigma** | e.g. `-2.3 σ · sigma2 (BUY side) · σ2 low reached` if +1 sigma is linked; otherwise `not linked (link VOL +1 sigma: entries need σ2)`. First entry needs σ2, the ADD box needs a later σ3; σ1 is never an entry. |
| **Timing** | `Elcaro FM legs`, `FALLBACK (pivots)`, or `no legs set`. |
| **Note** | Why it is WAIT / PULLBACK, or `exit = senior 4H trail flip (no stops / TP levels)`. May add `FM A/B disagree` or `HA chart: prices use regular candles`. |

**"inputs not linked"** in the Note / SIGNAL stays WAIT: VOL, HighBand, LowBand, Center Line, or Trail CLEAN is still on the default `close`. Link them.

---

## 3. Markers, colours, and when they appear

All of these update on a **closed** candle only. An open bar must not lock a signal (Andrew: blinking is not confirmed).

| What | Look | When it appears | Meaning |
|---|---|---|---|
| Fitted past | Solid teal line (`#00897b`, thick) on the last ~150 bars | Always, if "Fitted past" is on | Smooth path of **past** price. Not a forecast. |
| Projected path | Dashed teal curve to the right of the last bar, with a faint teal **rough zone** around it | Last bar, if legs or fallback exist | Timing from FM legs (or flagged fallback); **height from ATR / swings, never from the forecast scale**. The rough zone is a wide uncertainty band, not a target. |
| BUY turn / SELL turn boxes on the path | Small teal / red boxes on future turns, text `BUY turn` or `SELL turn` plus `~dd MMM HH:mm · projected` | At projected turn times | **Timing only.** Not a confirmed top or bottom, not an entry. |
| Path caption | Tiny teal label at "now" | Last bar | `timing from Elcaro forecast, size from price volatility` or `FALLBACK path: timing from price pivots, not Elcaro`. |
| E-trail | Stepped line, green if price is above it, red if below | When Trail CLEAN is linked | Bias aid (Andrew: red trail above price = short bias; price near the trail and turning = long look, and the mirror). |
| Red invalidation band | Pale red box along the trail, text `invalidation: close below trail` or `close above trail` | When "Red invalidation zone" is on and the trail is linked | Area on the far side of the trail. Not a stop price. |
| Aqua dot below the bar | Tiny circle | VOL **entered LOWER** on a closed bar | **Prepare BUY.** Not a signal. |
| Orange dot above the bar | Tiny circle | VOL **entered UPPER** on a closed bar | **Prepare SELL.** Not a signal. |
| Teal arrow up below the bar | Tiny arrow | VOL **left LOWER** (crossed back up through LowBand) on a closed bar | **BUY confirmation** event. Becomes a LONG only if D/4H/1H and the senior trail agree; otherwise it may be only a pullback. |
| Red arrow down above the bar | Tiny arrow | VOL **left UPPER** | **SELL confirmation** event. Same alignment rule. |
| Green or red **×** plus `div` | At the VOL pivot bar (a few bars back) | Regular divergence, confirmed: price LL + VOL HL (bull, below) or price HH + VOL LH (bear, above) | Reversal divergence. Forming (open-bar) divergences are **not** drawn. |
| Green ▲ / red ▼ plus `hid` | At the VOL pivot bar | Hidden divergence, confirmed: price HL + VOL LL (bull) or price LH + VOL HH (bear) | Continuation divergence. Forming ones are not drawn. |
| Amber **PULLBACK ▲/▼** label | Amber label on the bar | A lower-timeframe trigger (left-band or regular divergence) against the Daily phase or the senior trail | **Not a LONG or SHORT.** Counter-phase only. |
| Purple **SENIOR TRAIL FLIP** label | Purple label | Senior-TF trail flipped on a closed senior bar (Auto mode) | Exit / invalidation of the opposite side. No fixed stops, no take-profit levels. |
| Green **BUY** / red **SELL** box | Box on the confirm bar, text `BUY` or `SELL` and `close <price> (not a target)` | SIGNAL just changed to LONG or SHORT on a closed bar | Confirmed aligned signal. The number is the confirm-bar close, **not a target**. |
| Gray **EXIT**, **HOLD (at loss)**, or **WAIT** label | Gray label above the bar | Signal just turned off | EXIT = senior trail flipped against the signal and (if you filled "My position") you are not at a loss. **HOLD (at loss)** = the flip happened but the entered position is at a loss — do not close at a loss; this is a notice only. WAIT = alignment / gray trail / inputs lost, not a senior flip. |

Candle colouring by signal is **off** by default.

---

## 4. When LONG, SHORT, WAIT, PULLBACK, HOLD are correct

- **LONG:** Daily, 4H and 1H all up, senior trail not against the long, a closed-bar BUY trigger (left LOWER or a bullish regular divergence), 4H bottom rule satisfied (bullish divergence recently **or** Daily already aligned), trail bias OK (trail below price, or price near the trail and turning up), and the filter is not stretched at the HighBand. Gray trail is off.
- **SHORT:** the mirror (all down, left UPPER or bearish regular divergence, 4H top rule, trail above or near and turning down, not stretched at the LowBand).
- **WAIT:** D/4H/1H not aligned, **or** the trail is gray (flat-trail proxy over N bars, default 20, or you set the colour override to Gray), **or** inputs are not linked, **or** you are simply still waiting for a closed-bar left-band / divergence trigger.
- **PULLBACK:** a lower-TF trigger fired but it is against the Daily phase or the senior trail. Never treat this as a new LONG or SHORT.
- **EXIT / HOLD:** only the senior-TF trail flipping against the open signal (or gray / inputs lost). Never a fixed stop or a sigma take-profit. HOLD if "My position" is filled and that side is at a loss.

---

## 5. Red flags (something is wrong, or you are misreading it)

- Badge Note says **inputs not linked**, or Trail / VOL say `not linked`, and you still expect a LONG or SHORT.
- Projected path **prices** are being read as Elcaro targets, or someone is lining up the FM line's y-scale with BTC price. That breaks Rule #1.
- Timing row says **FALLBACK (pivots)** but you think the turns are Elcaro FM timing. Fallback is degraded.
- A marker appears and then vanishes on the **same open** candle — that would be a repaint / blink. This script must not lock signals until the bar closes. Forming divergences must stay invisible.
- BUY / SELL box or path-turn box treated as an entry or take-profit price. The confirm box is labelled **not a target**; path turns are labelled **projected**.
- A PULLBACK label treated as a fresh SHORT or LONG against the Daily phase.
- E-trail colour treated as the official HSH_Trail green / red / gray. It is a price-versus-trail **proxy**. Real gray (chop) is either the flat-trail proxy or your manual override.
- FM A/B disagree in the Note: the two forecast-leg inputs point different ways; trust direction less until that is cleaned up.
- You are looking for confirmed **TOP / BOTTOM** labels, a letter **A / B / C** grade, or shaded **BUY zone / SELL zone / trail reload** bands — those belong to the **Reader**, not this Fractal script (see `READER_HOW_TO_READ.md`).
- The script was merged into or has overwritten **MRM ELCARO**. It must stay a separate new script.

---

## 6. Alerts (definitions only)

The script has `alert()` on a confirmed bar close (once per close) for LONG / SHORT, WAIT, EXIT or HOLD, and PULLBACK, with the D/4H/1H breakdown and the time in Asia/Dubai labelled **Dubai**. It also has eight `alertcondition()` definitions (those plus prepare BUY / SELL and divergence confirmed). **Nothing creates a TradingView alert** until you (Mohamed) approve and create one yourself.
