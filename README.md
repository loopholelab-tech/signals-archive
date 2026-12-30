# loopholelab signals archive

Every card the loopholelab system sent to its Tracker channel, with what the coin did afterwards. Nothing removed, nothing edited after the fact.

The [track record](https://github.com/loopholelab-tech/track-record) counts the first card per coin per day. This archive keeps every card, so repeat cards, late cards and misses are all here.

**1076 cards** from 2026-11-22 to 2026-12-30 (UTC), **630** with a complete 7-day result. Updated 2026-12-30 05:41 UTC. Full data: [cards.csv](cards.csv).

## By card type

Within 7 days of the card, for types with 15 or more complete cards.

| Card | Cards | Reached 1.5x | Reached 2x | Reached 5x | Halved | Median day 7 |
|---|--:|--:|--:|--:|--:|--:|
| Breakout Board | 234 | 55% | 29% | 7% | 82% | 0.28x |
| Brewing | 75 | 63% | 33% | 13% | 80% | 0.08x |
| Fast Mover | 54 | 61% | 24% | 4% | 89% | 0.18x |
| Ladder | 39 | 41% | 13% | 3% | 54% | 0.60x |
| Signal | 30 | 57% | 33% | 10% | 83% | 0.19x |
| Runner | 27 | 70% | 37% | 7% | 93% | 0.24x |
| Early Move | 27 | 70% | 44% | 7% | 100% | 0.05x |
| Setup Armed | 26 | 65% | 35% | 4% | 58% | 0.67x |
| Setup Triggered | 25 | 68% | 48% | 8% | 68% | 0.20x |
| A+ Breakout | 22 | 59% | 36% | 14% | 36% | 0.84x |
| Setup Forming | 18 | 56% | 44% | 0% | 72% | 0.34x |
| Scorecard Call | 15 | 93% | 67% | 13% | 100% | 0.02x |

| **All cards** | **630** | **60%** | **33%** | **7%** | **79%** | |

## How it is measured

- **Market cap at the card** is the price when the card went out, from 1-hour candles, checked against the number printed on the card. A card is left out only when the two disagree.
- **Peaks** are candle highs, as a multiple of the market cap at the card. Real exits land below the peak.
- **Halved** means the coin traded at half the card's market cap or lower at some point within 7 days.
- 184 of 1260 cards could not be measured this way and are not in the file.

These are small, young coins. Many cards don't run, and some coins go to zero within minutes.

<sub>Research only. Past cases do not predict future results.</sub>
