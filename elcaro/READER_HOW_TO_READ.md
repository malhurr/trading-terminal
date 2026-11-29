# How to read the Elcaro Fractal Reader

This is the reading guide for **Elcaro Fractal Reader** (`elcaro_fractal_reader.pine`, Pine v6, short title "Elcaro Reader"). It is a **new, separate** script. It must never be merged into or overwrite **MRM ELCARO**, "MRM Elcaro reader", Elcaro Fractal Projection, or any other existing script.

**RULE #1:** the FM forecast scale is not price. Tops, bottoms, zones and the path's height are placed from **real, non-Heikin-Ashi price** (confirmed pivots, ATR, the trail, VOL events). Forecast legs, if you set them, only help with **when** a turn is due.

This is a reading / alerting aid only. No orders, no exact entry prices, no take-profit levels, no fixed stops. Confirm only on a **closed** candle. A forming mark is not shown. Creating a TradingView alert needs Mohamed's separate approval; the script does not create any.

---

## 1. Link the inputs first

Same source-linking as Elcaro Fractal Projection. Cog → Inputs → pick the named plot, not `close`:

| Group | Input | Link to |
|---|---|---|
| HSHS_Vol_Div_MTF (1H) | VOL, HighBand, LowBand, Center Line | those plots on HSHS_Vol_Div_MTF |
| | VOL +1 sigma (required for entries) | VOL +1σ. First entry needs σ2, the add needs σ3. Without it the verdict cannot become LONG/SHORT. |
| HSH_Trail | Trail CLEAN | HSH_Trail → Trail CLEAN |
| | Senior-TF Trail CLEAN (optional) | a second HSH_Trail set to 4H or 1D → Trail CLEAN. If left unlinked, the senior flip uses a price proxy and the panel says `proxy`. |

Optional: Legs A (e.g. `-3,58,-24`) and "Legs start" for Elcaro path timing. Empty legs + fallback on → the path is flagged **FALLBACK (pivots, not Elcaro timing)**.

Senior timeframe default is **4H** (option **1D**). "Senior trail colour override" stays **Auto** unless you can see the real trail is gray / green / red and want to type it (Pine cannot read the trail's colour). "My position" only changes EXIT vs HOLD wording; it never sends an order.

If VOL / bands / Center Line / Trail CLEAN are still on `close`, the verdict is **WAIT** and the note says **inputs not linked**. No tops, no grades, no zones from VOL.

VOL, divergences and Left-band events come from this **linked 1H filter**. The D and 4H panel rows show phase (and the senior trail on the senior-TF row). They do not invent a separate Daily or 4H VOL.

### Developer's recommended setup (29 Nov 2026) and linking

The developer's setup works with both scripts. Notes on it:

- **The scripts never link a divergence plot.** They link only VOL, HighBand, LowBand, Center Line and VOL +1 sigma (HSHS VolDiv MTF), plus Trail CLEAN (HSH Trail). The × and ▲/▼ divergences are calculated inside the script from the linked VOL and real price pivots. Hiding the Regular / Hidden Bullish / Bearish plots under Styles therefore changes nothing for the scripts. The script's divergence marks may not line up exactly with VolDiv's own × marks, because the script uses its own pivot length (default 5).
- **A plot hidden under Styles can still be linked** [Likely]: Styles only changes what is drawn, and the plot stays in the Source dropdown with its values. Check it by eye: after linking, the VOL row must show a σ number (not `σ not linked`) and the verdict must not say `inputs not linked`.
- **Settings the scripts depend on:**
  - **Dynamic Bands ON.** This provides HighBand and LowBand.
  - **Standard Deviation Levels plus the 2 and 3 Sigma levels ON.** This provides VOL +1 sigma. If it is off, the +1σ value is empty, entries are blocked and the panel says so.
  - Not used by the scripts: drawing Volume Sigma as solid plus dashed, and switching off the Multi-Timeframe trend highlight.
- **HSH Trail:** the option to untick is shown only in the video and is not named here. After unticking it, check that **Trail CLEAN** is still in the Source dropdown. If it is gone, stop and report it.
- **Timeframe:** the developer's reference image is 4H. For the scripts, link the VolDiv and Trail running on the chart you read for timing (usually 1H). The senior trail comes from a second HSH Trail set to 4H or 1D.
- **What you should see** (matches the reference image):
  - On price, the trail drawn green / red / gray.
  - The VolDiv pane: an orange VOL line, stepped white HighBand / LowBand, dashed sigma levels, a dotted Center at 0, and × marks.
  - The FM pane below: its scale runs into the billions. It is not price (Rule #1).
  - In that image VOL seldom reaches the outer dashed levels. With the σ2 entry rule, expect long stretches of WAIT. That is correct.

---

## 2. The at-a-glance panel (top right)

| Row | What it shows |
|---|---|
| **VERDICT** (large) | **LONG**, **SHORT**, **WAIT**, **PULLBACK**, **EXIT**, or **HOLD**. |
| **REASON** | A plain-language sentence for that verdict. |
| **GRADE** | **A**, **B**, or **C (watch)** for a chosen long/short candidate, plus why other candidates were skipped. No grade when the verdict is WAIT / PULLBACK / EXIT / HOLD for a gate failure. |
| **D** | ▲/▼/– · FM or proxy · phase bullish/bearish/flat. If senior TF is 1D, the senior trail is also on this row. |
| **4H** | Direction · source. If senior TF is 4H (the default), the senior trail is on this row (`trail`, `proxy`, or `manual`, and `FLIP` or `GRAY → WAIT` when that applies). |
| **1H** | Direction · source · the chart trail, including **GRAY (chop) → WAIT**. Trail colour on the chart is a price-versus-trail **proxy** (green if price is above it, red if below), not the official HSH_Trail colour. |
| **VOL** | `in LOWER (prepare BUY)`, `in UPPER (prepare SELL)`, `left LOWER (BUY confirm)`, `left UPPER (SELL confirm)`, above/below/at centre, optional centre-cross note, sigma value with `σ2 low/high reached` (or `σ not linked (entries need σ2)`). Or `not linked`. |
| **DIV** | Last **confirmed** divergence: `× bull (regular)`, `× bear (regular)`, `▲ hid bull (continuation)`, `▼ hid bear (continuation)`, and how many bars ago. Forming divergences are not listed. |
| **LAST** | Last locked verdict and the close time in Asia/Dubai, labelled **Dubai**. |
| **PATH** | Next projected leg (up or down), the next BUY or SELL turn time in Dubai, and whether timing is Elcaro FM legs or FALLBACK. |
| **NEXT** | What to wait for now (link inputs, leave chop, wait for Left-band / divergence, or wait for a senior-trail flip to exit). |
| **NOTE** | `inputs not linked`, `zones are rough, not entries or TP`, `FM A/B disagree`, `HA chart: prices use regular candles`, or `Path timing is FALLBACK, not Elcaro`. |
| **TRAIL** | Chart trail state + senior trail state, including gray = WAIT. |

**Verdict meaning**

- **LONG / SHORT** — Daily phase and the senior trail agree, and the chosen candidate is grade **A** or **B**. Grade **C** is a watch only: the verdict stays **WAIT** (or a previous A/B signal) and the grade row says `C (watch)`.
- **WAIT** — not aligned, gray/flat trail, inputs not linked, still waiting for a closed-bar trigger, or only a thin C watch.
- **PULLBACK** — a lower-TF trigger (Left-band or regular divergence) fired against the Daily phase or the senior trail. Not a new LONG or SHORT.
- **EXIT** — the senior-TF trail flipped against an active signal on a closed senior bar.
- **HOLD** — that flip happened, but "My position" is filled and that side is at a loss. Do not close at a loss; this is a notice only.

---

## 3. How it marks TOPS and BOTTOMS

A mark is allowed only when all of this is true on a **closed** bar. While a swing is still forming there is **no** `TOP?` or `BOTTOM?` label — not even a faint one. The label is **TOP** or **BOTTOM** only (plus `· near path turn` when the forecast timing is close). No price is printed as a target.

**BOTTOM**

1. A price **pivot low** has locked (`pivLen` bars, default 5, on both sides, closed data).
2. And at least one of: VOL was **in** the lower band, or **left LOWER**, in the window around that pivot, **and/or** a **regular bullish** divergence (price LL + VOL HL, the green ×) locked on that area.
3. A projected **BUY turn** (end of a down leg) inside the alignment window (default 12 one-hour bars) is a weight, not a veto: it adds `· near path turn`. A path turn **alone**, with no confirmed pivot and no VOL / regular-divergence lock, is **not** a bottom.

**TOP** is the mirror: confirmed pivot high, VOL in or leaving the **upper** band and/or a **regular bearish** divergence (price HH + VOL LH, the red ×), optionally near a projected **SELL turn**.

Hidden divergences (▲ / ▼) support continuation in an already-aligned phase. They do **not** by themselves mark a fresh TOP or BOTTOM.

---

## 4. How it shows BUY and SELL zones

Zones are **rough shaded bands**. No exact entry or take-profit price is printed.

- **BUY zone** — a pale teal band around a confirmed BOTTOM, height from ATR (`BUY/SELL zone half-height = k x ATR`, default 1.5), width a set number of bars forward (default 24). Label: `BUY zone`.
- **SELL zone** — the mirror around a confirmed TOP. Label: `SELL zone`.
- **Long reload zone** — when the trail is in a green / support regime (price above the trail, or colour override Green) and is **not** gray: a pale band under the trail, depth `k x ATR` (default 1.0). Label: `long reload (pullback toward green / support trail)`.
- **Short reload zone** — the mirror when the trail is in a red / resistance regime (price below the trail, or override Red). Label: `short reload (bounce toward red / resistance trail)`.

If the trail is **gray** (flat-trail proxy over N bars, default 20, or override Gray), **no** reload zone is drawn and the verdict is WAIT.

The faint teal envelope around the **dashed projected path** is a timing-uncertainty band (height from ATR, never from the forecast scale). It is not a BUY or SELL zone. Do not confuse the three.

---

## 5. Signal selection and A / B / C grades

When several marks are live, the Reader picks **one** side, gives it a grade, and says why the others were skipped (GRADE row).

**Rejected immediately** (never the chosen LONG / SHORT):

- Counter-Daily-phase or against the senior trail → **PULLBACK**.
- Gray / flat trail → **WAIT**.
- Unconfirmed / still-forming pivot or divergence → not shown, not graded.
- Inputs not linked → **WAIT**.

**Ranking**

1. **Daily phase + senior trail** must agree with the candidate's direction. This is the gate.
2. Then a confirmed **Left-band** event plus a matching **divergence** (regular × for reversal, hidden triangle for continuation).
3. **1H timing** only after that: the Left-band event itself is the 1H timing, and/or a path turn in the same window. 1H does not set direction. (If you are on a 15m chart, timing is this chart; the script does not invent a separate 15m filter.)

**Grades** (applied only when the gate in step 1 is open):

- **A** — Left-band **and** a matching divergence are both recent (inside the "event is recent" window, default 24 bars), 4H is not against Daily, and 1H timing is in the window. This is the only "take it seriously" grade, with **B**.
- **B** — Left-band **or** a matching divergence, but not both; or both but 4H is against Daily. Valid but weaker.
- **C** — Alignment is there but the trigger is thin (only a path-turn window, or only a pullback toward the trail). **Watch only** — does not flip the verdict to LONG or SHORT.
- No grade — rejected as PULLBACK, WAIT, or unconfirmed.

The GRADE row also states why others were skipped, for example `skipped 1H short trigger: against Daily/senior → PULLBACK`, `no confirming divergence yet`, or `trigger is thin … → watch, not a decision`.

Exit / invalidation is still only the **senior-TF trail flip**. Cascade sizing (1% / +1% / +2%) and "take profit at the opposite σ2/σ3" are not used. Sigma is only the entry-depth gate: first entry after σ2, `ADD σ3` (second entry, no size) after a later σ3 and a new closed-bar trigger, never at σ1.

---

## 6. How to read, step by step (Daily → 4H → 1H)

1. **Daily (phase).** The Daily arrow is the only direction a LONG or SHORT may take. A lower-TF signal the other way is a PULLBACK.
2. **Senior trail (4H default, or 1D).** Support / below price: long side allowed. Resistance / above price: short side allowed. Gray or flat: stand aside, WAIT, no reload zone. A senior flip ends the opposite signal (EXIT, or HOLD if at a loss).
3. **4H (structure).** If 4H is against Daily, a setup that would have been A is capped below A (grade B at best).
4. **1H (timing only).** Prepare dots (entered band) are not a signal. Wait for a closed-bar **Left LOWER / Left UPPER** and whether a regular or hidden divergence has **locked**. This is when, not whether.
5. **Then read VERDICT, GRADE, REASON, and NEXT.** If it says WAIT or PULLBACK, do not invent a trade from a lower-TF arrow. A C is a watch. A and B are the only grades that mean "the Reader has a chosen setup," and even then you decide; the script does not trade.

---

## 7. Alerts (definitions only)

`alert()` fires on a confirmed bar close, once per close, for LONG/SHORT (with grade), WAIT, EXIT/HOLD, PULLBACK, and a confirmed TOP or BOTTOM. The text includes the D/4H/1H breakdown, the grade, and the close time in Asia/Dubai labelled **Dubai**. There are also `alertcondition()` definitions for those events plus prepare BUY/SELL. Nothing creates a TradingView alert until you approve and create one yourself.
