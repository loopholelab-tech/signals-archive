# loopholelab signals archive

Every card the loopholelab system sent to its Tracker channel, with what the coin did afterwards. Nothing removed, nothing edited after the fact.

The [track record](https://github.com/loopholelab-tech/track-record) counts the first card per coin per day. This archive keeps every card, so repeat cards, late cards and misses are all here.

**1143 cards** from 2026-11-22 to 2026-12-30 (UTC), **686** with a complete 7-day result. Updated 2026-12-31 05:41 UTC. Full data: [cards.csv](cards.csv).

## By card type

Within 7 days of the card, for types with 15 or more complete cards.

| Card | Cards | Reached 1.5x | Reached 2x | Reached 5x | Halved | Median day 7 |
|---|--:|--:|--:|--:|--:|--:|
| Breakout Board | 248 | 56% | 30% | 8% | 81% | 0.30x |
| Brewing | 75 | 63% | 33% | 13% | 80% | 0.08x |
| Fast Mover | 63 | 62% | 27% | 3% | 90% | 0.22x |
| Ladder | 49 | 37% | 10% | 2% | 53% | 0.59x |
| Signal | 33 | 52% | 30% | 9% | 85% | 0.23x |
| Setup Armed | 31 | 65% | 35% | 10% | 61% | 0.62x |
| Early Move | 28 | 71% | 43% | 7% | 100% | 0.05x |
| Runner | 27 | 70% | 37% | 7% | 93% | 0.24x |
| Setup Triggered | 27 | 67% | 48% | 11% | 67% | 0.41x |
| A+ Breakout | 23 | 57% | 35% | 13% | 35% | 0.80x |
| Setup Forming | 23 | 52% | 43% | 4% | 78% | 0.33x |
| Scorecard Call | 15 | 93% | 67% | 13% | 100% | 0.02x |

| **All cards** | **686** | **58%** | **32%** | **8%** | **78%** | |

## How it is measured

- **Market cap at the card** is the price when the card went out, from 1-hour candles, checked against the number printed on the card. A card is left out only when the two disagree.
- **Peaks** are candle highs, as a multiple of the market cap at the card. Real exits land below the peak.
- **Halved** means the coin traded at half the card's market cap or lower at some point within 7 days.
- 185 of 1328 cards could not be measured this way and are not in the file.

These are small, young coins. Many cards don't run, and some coins go to zero within minutes.

<sub>Research only. Past cases do not predict future results.</sub>
