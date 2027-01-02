# loopholelab signals archive

Every card the loopholelab system sent to its Tracker channel, with what the coin did afterwards. Nothing removed, nothing edited after the fact.

The [track record](https://github.com/loopholelab-tech/track-record) counts the first card per coin per day. This archive keeps every card, so repeat cards, late cards and misses are all here.

**1363 cards** from 2026-11-22 to 2027-01-02 (UTC), **765** with a complete 7-day result. Updated 2027-01-02 05:41 UTC. Full data: [cards.csv](cards.csv).

## By card type

Within 7 days of the card, for types with 15 or more complete cards.

| Card | Cards | Reached 1.5x | Reached 2x | Reached 5x | Halved | Median day 7 |
|---|--:|--:|--:|--:|--:|--:|
| Breakout Board | 271 | 56% | 30% | 8% | 80% | 0.33x |
| Fast Mover | 79 | 59% | 30% | 3% | 84% | 0.29x |
| Brewing | 75 | 63% | 33% | 13% | 80% | 0.08x |
| Ladder | 67 | 40% | 16% | 3% | 55% | 0.59x |
| Setup Triggered | 37 | 70% | 41% | 8% | 62% | 0.41x |
| Signal | 36 | 47% | 28% | 8% | 83% | 0.37x |
| Setup Armed | 33 | 61% | 33% | 9% | 64% | 0.62x |
| Early Move | 29 | 69% | 41% | 7% | 100% | 0.06x |
| Runner | 27 | 70% | 37% | 7% | 93% | 0.24x |
| A+ Breakout | 25 | 56% | 32% | 12% | 32% | 0.80x |
| Setup Forming | 23 | 52% | 43% | 4% | 78% | 0.33x |
| Scorecard Call | 15 | 93% | 67% | 13% | 100% | 0.02x |
| Late Card | 15 | 67% | 40% | 0% | 80% | 0.08x |

| **All cards** | **765** | **58%** | **32%** | **8%** | **76%** | |

## How it is measured

- **Market cap at the card** is the price when the card went out, from 1-hour candles, checked against the number printed on the card. A card is left out only when the two disagree.
- **Peaks** are candle highs, as a multiple of the market cap at the card. Real exits land below the peak.
- **Halved** means the coin traded at half the card's market cap or lower at some point within 7 days.
- 193 of 1556 cards could not be measured this way and are not in the file.

These are small, young coins. Many cards don't run, and some coins go to zero within minutes.

<sub>Research only. Past cases do not predict future results.</sub>
