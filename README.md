# loopholelab signals archive

Every card the loopholelab system sent to its Tracker channel, with what the coin did afterwards. Nothing removed, nothing edited after the fact.

The [track record](https://github.com/loopholelab-tech/track-record) counts the first card per coin per day. This archive keeps every card, so repeat cards, late cards and misses are all here.

**1231 cards** from 2026-11-22 to 2027-01-01 (UTC), **742** with a complete 7-day result. Updated 2027-01-01 05:41 UTC. Full data: [cards.csv](cards.csv).

## By card type

Within 7 days of the card, for types with 15 or more complete cards.

| Card | Cards | Reached 1.5x | Reached 2x | Reached 5x | Halved | Median day 7 |
|---|--:|--:|--:|--:|--:|--:|
| Breakout Board | 267 | 56% | 31% | 8% | 80% | 0.32x |
| Brewing | 75 | 63% | 33% | 13% | 80% | 0.08x |
| Fast Mover | 74 | 58% | 27% | 3% | 88% | 0.28x |
| Ladder | 62 | 39% | 15% | 3% | 56% | 0.55x |
| Signal | 35 | 49% | 29% | 9% | 83% | 0.30x |
| Setup Armed | 33 | 61% | 33% | 9% | 64% | 0.62x |
| Setup Triggered | 31 | 68% | 42% | 10% | 68% | 0.37x |
| Early Move | 29 | 69% | 41% | 7% | 100% | 0.06x |
| Runner | 27 | 70% | 37% | 7% | 93% | 0.24x |
| A+ Breakout | 23 | 57% | 35% | 13% | 35% | 0.80x |
| Setup Forming | 23 | 52% | 43% | 4% | 78% | 0.33x |
| Scorecard Call | 15 | 93% | 67% | 13% | 100% | 0.02x |
| Late Card | 15 | 67% | 40% | 0% | 80% | 0.08x |

| **All cards** | **742** | **58%** | **32%** | **8%** | **77%** | |

## How it is measured

- **Market cap at the card** is the price when the card went out, from 1-hour candles, checked against the number printed on the card. A card is left out only when the two disagree.
- **Peaks** are candle highs, as a multiple of the market cap at the card. Real exits land below the peak.
- **Halved** means the coin traded at half the card's market cap or lower at some point within 7 days.
- 194 of 1425 cards could not be measured this way and are not in the file.

These are small, young coins. Many cards don't run, and some coins go to zero within minutes.

<sub>Research only. Past cases do not predict future results.</sub>
