# Malaysian SNR Emperor — TradingView Pine Script v6

This repository contains a production-oriented TradingView Pine Script v6 implementation inspired by the Malaysian SNR Emperor methodology described in the supplied course brief.

## Contents

- `src/snr_emperor_v6.pine` — main indicator script with modular sections for SNR zones, gaps, storylines, breakouts, roadblocks, setups, engulfing patterns, trendlines, scoring, dashboard, alerts, and risk management.
- `docs/methodology.md` — implementation notes and operational definitions used by the script.

## TradingView installation

1. Open TradingView Pine Editor.
2. Copy the contents of `src/snr_emperor_v6.pine` into a new script.
3. Save the script and add it to a chart.
4. Configure the primary, medium, and higher timeframe inputs to match your trading plan.
5. Use **Clean** interface mode for uncluttered charts, or switch to **Full** to display S1/S2/S3 entry-stage markers and more context.

## Non-repainting design

The script uses confirmed pivots, confirmed bar state gates, and `request.security()` with `barmerge.lookahead_off`. Signals are intentionally delayed until their source conditions are confirmed. Zone freshness is based on confirmed re-entry touches, and nearest SNR levels are recalculated each bar to avoid stale state.

## Disclaimer

This indicator is educational tooling only. It is not financial advice and does not guarantee profitable trading outcomes.
