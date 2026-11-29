# Elcaro deploy status (times in Dubai)

## 30 Nov 2026 01:55 Dubai — σ2 / σ3 entry rule

- Changed: `elcaro_fractal_reader.pine` and `elcaro_fractal_projection.pine` now need VOL to reach σ2 on the entry side before a first LONG/SHORT, and mark an ADD (second entry, no size) only after a later σ3 touch plus a new closed-bar trigger. σ1 is never an entry. CLAUDE.md, READER_HOW_TO_READ.md and WHAT_YOU_SHOULD_SEE.md updated to match.
- Compile: **not run.** The public `translate_light` endpoint was blocked by the network proxy from the cloud box and from the desktop VM. `deploy/chk_pine.sh` and `deploy/build_push*.py` were not in the bundle.
- Not done: no deploy, no push script run, no TradingView save, no alerts. `deploy/push_fractal.mjs` and `deploy/push_reader.mjs` still embed the **old** Pine source; rebuild them before any deploy.
