# PineScript Indicators

Custom TradingView indicators written in PineScript v6.

## Indicators

### Bollinger Bands (`bollinger-bands.pine`)

Standard Bollinger Bands with visual breakout/reversal markers.

**Features:**
- 20-period SMA with 2 standard deviation bands
- Visual markers for band breakouts and reversals
- Alerts for all signal types

**Signals:**
- Green triangle: Price breaks above upper band
- Red triangle: Price breaks below lower band
- Orange X: Price returns inside bands (reversal confirmation)

### Consensus Voting (`consensus-voting.pine`)

Multi-indicator confluence system that aggregates votes from 5 indicators to generate long/short signals.

**Indicators & Voting:**

| Indicator     | Condition       | Vote |
|---------------|-----------------|------|
| BBP           | < 0 (oversold)  | +1   |
| BBP           | > 1 (overbought)| -1   |
| Momentum      | > 2%            | +1   |
| Momentum      | < -2%           | -1   |
| Stochastic    | < 20            | +1   |
| Stochastic    | > 80            | -1   |
| Golden Cross  | Fast > Slow MA  | +1   |
| Golden Cross  | Fast < Slow MA  | -1   |
| Volume ROC    | Positive        | +0.5 |
| Volume ROC    | Negative        | -0.5 |

**Decision Rule:**
- Total ≥ +3 → **GO LONG**
- Total ≤ -3 → **GO SHORT**
- Otherwise → **HOLD**

**Features:**
- Real-time vote table in top-right corner
- LONG/SHORT label markers on chart
- Background color during active signals
- Configurable thresholds and periods
- Alerts for long/short signals

## Installation

1. Open TradingView
2. Go to Pine Editor (bottom panel)
3. Copy/paste the indicator code
4. Click "Add to chart"

## License

MIT
