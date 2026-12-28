# loopholelab signals archive

Every card the loopholelab system sent to its Tracker channel, with what the coin did afterwards. Nothing removed, nothing edited after the fact.

The [track record](https://github.com/loopholelab-tech/track-record) counts the first card per coin per day. This archive keeps every card, so repeat cards, late cards and misses are all here.

**893 cards** from 2026-11-22 to 2026-12-28 (UTC), **569** with a complete 7-day result. Updated 2026-12-28 10:39 UTC. Full data: [cards.csv](cards.csv).

## By card type

Within 7 days of the card, for types with 15 or more complete cards.

| Card | Cards | Reached 1.5x | Reached 2x | Reached 5x | Halved | Median day 7 |
|---|--:|--:|--:|--:|--:|--:|
| Breakout Board | 217 | 54% | 30% | 8% | 82% | 0.28x |
| Brewing | 75 | 63% | 33% | 13% | 80% | 0.08x |
| Fast Mover | 46 | 61% | 24% | 2% | 87% | 0.25x |
| Early Move | 27 | 70% | 44% | 7% | 100% | 0.05x |
| Signal | 26 | 62% | 35% | 12% | 85% | 0.16x |
| Runner | 25 | 68% | 36% | 8% | 96% | 0.11x |
| Ladder | 25 | 36% | 16% | 4% | 60% | 0.59x |
| Setup Armed | 24 | 67% | 38% | 4% | 54% | 0.68x |
| Setup Triggered | 20 | 70% | 50% | 10% | 75% | 0.08x |
| A+ Breakout | 18 | 61% | 39% | 17% | 33% | 0.85x |
| Setup Forming | 16 | 62% | 50% | 0% | 69% | 0.34x |
| Scorecard Call | 15 | 93% | 67% | 13% | 100% | 0.02x |

| **All cards** | **569** | **60%** | **34%** | **8%** | **80%** | |

## How it is measured

- **Market cap at the card** is the price when the card went out, from 1-hour candles, checked against the number printed on the card. A card is left out only when the two disagree.
- **Peaks** are candle highs, as a multiple of the market cap at the card. Real exits land below the peak.
- **Halved** means the coin traded at half the card's market cap or lower at some point within 7 days.
- 183 of 1076 cards could not be measured this way and are not in the file.

These are small, young coins. Many cards don't run, and some coins go to zero within minutes.

<sub>Research only. Past cases do not predict future results.</sub>
