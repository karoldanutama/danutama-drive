# Watkins Glen — cross-platform transfer and sector development

December 12–14, 2026. This is a follow-up to the [December 11 Ferrari baseline](2026-12-11.md), not a replacement.

## Matched car-specific references

TrackTitan: AndrewMcW (Andrew McWilliam). Coach Dave Delta: lwhitehead_ (Luke Whitehead). Same personal bests across both services, not independent laps. The December 12 snapshots after removing the onboard-video filter retained the same reference and PB times. December 14 Ferrari uses the previously captured Andrew reference; BMW Andrew and both Luke references are visible in current captures.

| Car | Snapshot | PB | Andrew | Relative | Luke | Relative |
| --- | --- | --- | --- | --- | --- | --- |
| Ferrari 296 GT3 | Dec 12 | 1:46.159 | 1:44.435 | 101.65% | 1:44.504 | 101.58% |
| Ferrari 296 GT3 | Dec 14 | 1:45.961 | 1:44.435 | 101.46% | 1:44.504 | 101.39% |
| McLaren 720S Evo LMGT3 | Dec 12 | 1:46.343 | 1:44.528 | 101.74% | 1:44.748 | 101.52% |
| BMW M4 LMGT3 | Dec 12 | 1:46.351 | 1:44.475 | 101.80% | 1:44.735 | 101.54% |
| BMW M4 LMGT3 | Dec 14 | 1:46.002 | 1:44.475 | 101.46% | 1:44.735 | 101.21% |

On December 12 the three PBs span 0.192s; mean relative pace is 101.73% against Andrew and 101.55% against Luke. On December 14 I drove eight Ferrari laps and immediately switched to the BMW for twelve laps. PBs improved by 0.198s and 0.349s respectively compared with December 12. They now differ by only 0.041s and both round to 101.46% against Andrew. Against Luke, BMW is 101.21% and Ferrari 101.39%. McLaren has not been retested in the supplied December 14 evidence.

## Sector changes

| Car | Sector | Dec 12 PB split | Dec 14 PB split | Time gained |
| --- | --- | ---: | ---: | ---: |
| Ferrari 296 GT3 | S1 | 36.821 | 36.606 | 0.215 |
| Ferrari 296 GT3 | S2 | 28.669 | 28.736 | -0.067 |
| Ferrari 296 GT3 | S3 | 40.669 | 40.619 | 0.050 |
| BMW M4 LMGT3 | S1 | 36.802 | 36.568 | 0.234 |
| BMW M4 LMGT3 | S2 | 28.777 | 28.763 | 0.014 |
| BMW M4 LMGT3 | S3 | 40.772 | 40.671 | 0.101 |

Positive gain means faster. Ferrari S1 improved by 0.215s and BMW S1 by 0.234s, a difference of 0.019s. BMW S1 accounts for 67% of its 0.349s improvement. Ferrari S2 regressed slightly despite the improved lap. The sector sums match each PB. S1 contains the Bus Stop, but S1 alone cannot isolate gains within that complex.

## Ferrari mini-sector diagnostic: December 13 versus 14

Same reference michael0309, 1:45.456; distinct from the esports benchmark above. December 13 PB 1:46.110; December 14 PB 1:45.961. Displayed SQ deltas in seconds:

| SQ | Dec 13 | Dec 14 | Change (today minus yesterday) |
| --- | ---: | ---: | ---: |
| 1 | +0.14 | +0.02 | -0.12 |
| 2 (Bus Stop) | +0.30 | +0.21 | -0.09 |
| 3 | +0.01 | +0.01 | 0.00 |
| 4 | -0.06 | +0.03 | +0.09 |
| 5 | +0.01 | +0.08 | +0.07 |
| 6 | +0.18 | +0.12 | -0.06 |
| 7 | -0.00 | +0.04 | +0.04 |
| 8 | +0.05 | +0.16 | +0.11 |

These displayed SQ deltas do not reconcile with the full-lap improvement of 0.149s; do not sum them as a complete time budget. At approximately 1714–1716m the cumulative displayed delta fell from +0.342s to +0.106s; this includes upstream gains. Today's trace screenshot is blank, so pedal-input changes cannot be directly verified. Yesterday's visible trace shows a comparatively prolonged initial brake application and a different secondary brake application; speed loss occurs before the first full-throttle pickup. Coach Dave's textual advice is not entirely internally consistent (earlier/harder braking versus excessive pressure); validate timing and pressure with traces rather than treating the prose as ground truth.

| Condition | Dec 13 | Dec 14 | michael0309 |
| --- | ---: | ---: | ---: |
| Air | 18 C | 18 C | 28 C |
| Track | 22 C | 23 C | 40 C |
| Displayed fuel | 13.78 L | 16.86 L | 6.64 L |

Latest Ferrari leaderboard (current patch, practice) flags SQ2 with an estimated 0.50s opportunity and suggests a 19% reduction in average braking force for a possible 0.20s gain. This is a coaching estimate, not a validated target or instruction to scale all braking. Earlier Luke comparison flagged +0.68s in SQ2; its car and exact lap are not established by the screenshot.

## Interpretation and next tests

The immediate car switch supports transferable circuit execution rather than solely Ferrari-specific learning. It does not isolate technique from accumulated track familiarity, fuel, setup, tyre state, or temperature. S1 gains across both cars are particularly useful evidence. S2's sustained-load rotation is now comparatively comfortable, whereas rapid transitions at the Bus Stop remain a training priority. Compare brake-release timing, residual brake pressure, speed, steering reversal, coasting duration and exit speed in the same car under comparable conditions. Test McLaren again if useful, and measure consecutive clean laps separately from PBs.

The historical 12-circuit Ferrari assessment remains frozen. Replacing only its Watkins Glen result with the new Ferrari PB against the same Andrew reference would yield a mean of approximately 101.58%, not a new controlled cross-circuit assessment.
