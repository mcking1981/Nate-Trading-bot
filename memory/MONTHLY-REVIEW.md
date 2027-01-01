# Monthly Review

Monthly deep-dive verdicts appended here on the 1st of each month.

Template for each entry:

## Month ending YYYY-MM-DD

### Open Positions at Review Date
| Ticker | Entry Date | Entry Price | Current Price | Unrealized P&L | Regime at Entry |

### Position Verdicts (sub-agent analysis)
| Ticker | Original Thesis | Thesis Status | Current Sector Momentum | Verdict | Reasoning |
|--------|-----------------|---------------|------------------------|---------|-----------|
| SYM    | ...             | Intact/Broken | Bullish/Neutral/Bearish | KEEP/TIGHTEN/EXIT | ... |

### Actions Taken
<!-- EXIT verdicts acted on by the monthly routine; TIGHTEN verdicts queued for next midday run -->
- ...

### Monthly Observations
- ...

---

## Month ending 2026-06-01

### Open Positions at Review Date
| Ticker | Entry Date | Entry Price | Current Price | Unrealized P&L | Regime at Entry |
|--------|------------|-------------|---------------|----------------|-----------------|
| WDAY | 2026-05-26 | $124.60 | $131.20 (Alpaca API; intraday low — sub-agent research shows close ~$146.85; confirm stop status) | +$396 (+5.30%) | CHOP |

### Position Verdicts
| Ticker | Thesis Status | Sector Momentum | Verdict | Reasoning |
|--------|---------------|-----------------|---------|-----------|
| WDAY | Intact | Bullish | KEEP | Q1 FY27 beat, raised margins, and AI platform (Sana + Google Gemini) momentum fully in force. XLK strongly bullish at 52-week highs with 40% projected earnings growth. Intraday drop to $131.20 (below 7% trailing stop at $135.96) appears to be a wick — confirm whether GTC stop order d827db51 executed; if not, hold with current 7% trail. |

### Actions Taken
- None — all theses intact. KEEP verdict only.
- ⚠️ ACTION REQUIRED: Verify GTC trailing stop order d827db51 (WDAY, stop $135.96) — Alpaca shows current price $131.20 which is below stop level. Confirm fill status before next market open.

### Monthly Observations
- Regime distribution this month (May 26–Jun 1): CHOP x3 confirmed entries — all research log stamps CHOP (VIX 16.70–16.82, SPY +7.4–7.6% above 50DMA)
- No sector cooldowns active — Avoid Sectors block empty in TRADING-STRATEGY.md
- Bot launched mid-May with one position (WDAY); only 6 trading days of history this review period — thin sample, next monthly will have a fuller picture
- WDAY trailing stop tightened from 10% to 7% at some point (HWM $146.19 confirms +17% peak gain achieved), consistent with strategy rule to tighten at +15%

---

## Month ending 2026-11-01

### Open Positions at Review Date
| Ticker | Entry Date | Entry Price | Current Price | Unrealized P&L | Regime at Entry |
|--------|------------|-------------|---------------|----------------|-----------------|
| XOM | 2026-09-01 | $163.00 | $187.25 (Fri 10/30 close) | +$1,091.25 (+14.88%) | CHOP |

### Position Verdicts
| Ticker | Thesis Status | Sector Momentum | Verdict | Reasoning |
|--------|---------------|-----------------|---------|-----------|
| XOM | Intact | Bullish | KEEP | Breakout thesis ($161.68 trigger, $177 target) played out; new 52wk high $188.50 post-earnings, Barclays PT $200, UBS $199, no Sells. Energy "More Favored" (Schwab), oil firm on Middle East tension. Consensus PT ($167.70) well below price = valuation stretch; stop is 10% trail at $169.65, tighten to 7% at +15% (≈$175.3 at HWM $188.50). |

### Actions Taken
- None — all theses intact.
- Tighten queued for next market-day midday/open: XOM trail 10%→7% once +15% confirmed (currently +14.88%).

### Monthly Observations
- Regime distribution this month: CHOP throughout (SPY ±0.6% vs 50DMA, VIX ~17-18)
- Sector cooldowns active: none (Avoid Sectors block empty)
- Book is only 17% deployed vs 60% CHOP target with 3 open slots; XOM is the sole position — under-deployed, patience has cost opportunity (NVDA/CAT/GEV all failed checks).
- XOM entry (Sep 1) was originally logged late via reconciliation; process gap fixed since.
- Phase P&L -0.70% vs $50,000 baseline.

---

## Month ending 2026-12-01

### Open Positions at Review Date
| Ticker | Entry Date | Entry Price | Current Price | Unrealized P&L | Regime at Entry |
|--------|------------|-------------|---------------|----------------|-----------------|
| WMT | 2026-11-24 | $131.26 | $129.70 (Mon 11/30 close) | -$57.61 (-1.19%) | BEAR |

### Position Verdicts
| Ticker | Thesis Status | Sector Momentum | Verdict | Reasoning |
|--------|---------------|-----------------|---------|-----------|
| WMT | Weakening | Neutral | TIGHTEN | Stock-specific thesis holds (post-Q3 PT raises: TD Cowen $147, BofA $139, Guggenheim $140, WF $135; still > $128.22 trigger). Sector edge fading: staples' record outperformance vs tech (XLP ATH mid-Nov) began unwinding 11/30 on staples→tech rotation. Tighten trail 10%→7% off $133.19 HWM (~$123.87 stop, ~4.5% below price, above $122.07 manual cut). |

### Actions Taken
- None — no EXIT verdicts.
- Tighten queued for next midday run: WMT trail 10%→7% (~$123.87 off $133.19 HWM; >3% from price, never moves stop down).

### Monthly Observations
- Regime distribution this month (26 stamps, 11/1–11/30): BEAR x15, CHOP x11, BULL x0. Persistent BEAR since 11/17 (VIX peaked ~35.9 11/19-22, eased to ~23.8 by 11/30).
- Sector cooldowns active: none (Avoid Sectors block empty).
- XOM (Nov 1 KEEP) stopped out 11/3 on 10% trail @ $169.62, +$297.90 (+4.06%) vs +14.9% peak — never reached +15% tighten trigger; giveback of ~11pp argues for earlier partial tightening in regime flips.
- Book ~10% deployed (1 of 2 BEAR slots, WMT only); flat cash dodged the mid-Nov drawdown (S&P -8.6% week of 11/16). Phase P&L -2.40% vs $50,000 baseline.
- Process gaps: Tavily HTTP 432 (quota) 3+ days; DST cron drift caused market-open to fire pre-bell and miss a live WMT trigger 11/23.

---

## Month ending 2027-01-01

### Open Positions at Review Date
| Ticker | Entry Date | Entry Price | Current Price | Unrealized P&L | Regime at Entry |
|--------|------------|-------------|---------------|----------------|-----------------|
| — | — | — | — | — | — |

No open positions this month-end. Alpaca: equity $48,502.77, 100% cash, 0 positions, 0 open orders.

### Position Verdicts
| Ticker | Thesis Status | Sector Momentum | Verdict | Reasoning |
|--------|---------------|-----------------|---------|-----------|
| — | — | — | — | No positions to review |

### Actions Taken
- None — no open positions. No tightens queued.

### Monthly Observations
- Regime distribution this month (31 stamps, 12/1–12/31): BEAR x18 (12/1–12/18), CHOP x13 (12/19–12/31), BULL x0. Thu 12/31 close: SPY $723.41 = -1.68% vs 50DMA $735.76 (Yahoo closes), VIX 17.69 → still CHOP, only ~0.3% above the ~$721.0 BEAR line.
- Sector cooldowns active: none (Avoid Sectors block empty). Staples: 1 failed trade (WMT).
- December P&L: -$296.85 (-0.61%) vs 11/30 snapshot $48,799.62; SPY -1.30% ($732.92 → $723.41, price only) → ~+0.7pp, from holding cash, not stock picks. Phase P&L -2.99% vs $50,000 baseline.
- WMT (Dec 1 TIGHTEN) cut 12/15 @ $121.67, -$354.72 (-7.30%) — the month's only closed trade, 0 new entries. Queued 7% trail (~$123.87) was skipped 12/1 (within 3% of price) and never placed; at that level the loss would have been ~$81 smaller before slippage.
- Flat since 12/15: 0% deployed vs 60% CHOP target, 0 slots used in both CHOP weeks. Market-open cron still fires pre-bell (13:47 UTC); since 12/28 runs hold to ~09:45 ET for a live check, so entries are possible again but none triggered. Move cron to 14:47 UTC.
- Tavily still HTTP 432 (re-tested this run).
