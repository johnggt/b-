# Methodology Implementation Notes

The course terminology is implemented as deterministic, configurable Pine Script rules so the indicator can run without discretionary repainting.

## Automatic A/V SNR detection

- **A-shaped resistance** is detected from confirmed pivot highs.
- **V-shaped support** is detected from confirmed pivot lows.
- Zone width is ATR-normalized and can be expanded with an input multiplier.
- Freshness is tracked by counting confirmed touches after zone creation.

## Fresh and unfresh zones

A zone is fresh until price revisits the zone by the configured number of touches. The dashboard and labels distinguish fresh from unfresh zones.

## GAP and Hidden GAP

- Bullish gap: current low is above the high two bars back.
- Bearish gap: current high is below the low two bars back.
- Hidden gaps use displacement bodies that overlap candle ranges but leave a body-to-body imbalance.

## Storyline engine

The storyline combines higher-timeframe bias, current price location relative to nearest SNR, breakout state, roadblocks, engulfing quality, trendline confluence, and risk/reward.

## Breakout detection

- **External breakout**: close breaks the latest confirmed support/resistance zone boundary.
- **Internal breakout**: close breaks the latest internal swing high/low.

## Roadblocks

Roadblocks are nearby opposing SNR zones, gaps, or trendlines inside the configured ATR distance from price or target.

## Setup classification

- **Setup 1**: fresh SNR rejection with engulfing confirmation.
- **Setup 2**: breakout and retest continuation.
- **Setup 3**: gap or hidden-gap reaction with trendline confluence.
- **Setup 4**: quasi-modo / failed-engulf reversal at an external level.

## Engulfing engine

The script classifies perfect, hidden, quasi-modo, and failed engulfing patterns using candle bodies, wick breaks, and follow-through validation.


## Review hardening notes

- Nearest support/resistance is recalculated on every confirmed bar to prevent stale zones from influencing signals.
- Zone freshness counts only first re-entry touches, not every candle that remains inside a zone.
- Overlapping same-side SNR zones can be merged to reduce object pressure and noisy duplicated levels.
- Gap zones are capped with FIFO cleanup so chart object limits are respected.
- Roadblocks include opposing SNR, active gap zones, and projected trendlines.

## Interface cleanup and three signal stages

To reduce a crowded chart, the default interface mode is **Clean**. Clean mode hides S1/S2 markers, GAP boxes, trendlines, and zone text by default while keeping S3 execution markers, nearest SNR zones, the dashboard, and RR trade-plan labels visible.

Each entry method now emits three mandatory signal stages:

1. **S1 Storyline** — location/bias watch signal from SNR, breakout, gap, or QM context.
2. **S2 Confirmation** — entry-method confirmation from engulfing, breakout, or trendline confluence.
3. **S3 Execution** — actionable signal after storyline, roadblock filter, and probability threshold agree.

S3 labels include entry price, stop loss, take profit, position quantity, and the configured RR target directly on the chart.
