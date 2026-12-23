# Learning Journal

## 2026-04-28

### Session Context

- Track: Spa-Francorchamps
- Car focus: Mercedes AMG GT3 Evo (comparison baseline: Ferrari 296 GT3)
- Goal: solve rear-light instability at Eau Rouge / Blanchimont and validate race pace consistency

### Key Problem and Diagnosis

Initial symptom was repeatable: rear became unstable when the car hit/landed after kerb compression at Eau Rouge. I first over-focused on ARB changes, but the session showed the issue was mainly aero-platform behavior rather than simple roll stiffness.

Main diagnosis:

- Aggressive setup had high rake and edgy platform behavior in high-speed compression/crest transitions.
- Rear instability was amplified during kerb strike + landing phases (platform event), not only in steady-state cornering.
- The car needed a calmer platform first; rotation tuning should come after stability is secured.

### Setup Learning

The switch from the aggressive Coach Dave setup to the balanced one solved the confidence issue immediately (Eau Rouge became comfortably flat).

Detailed setup comparison (Aggressive -> Balanced) and observed effect:

| Area | Aggressive | Balanced | Interpretation |
| --- | --- | --- | --- |
| Rear ride height | 7.1 cm | 6.2 cm | Major rake reduction. Biggest stabilizer for Eau Rouge compression/crest transition. |
| Front ride height | 5.0 cm | 5.0 cm | Front held constant, so platform shift came from rear drop (cleaner cause/effect). |
| Rake (F:R) | 5.0:7.1 | 5.0:6.2 | Less pitch-sensitive aero platform; reduced sudden rear lightness at kerb landing. |
| Rear ARB | 14 (D4-D4, hard) | 12 (D3-D3) | Softer rear lateral stiffness reduced snap tendency during fast load transfer. |
| Front toe | -0.059 deg (toe-out) | 0.000 deg (neutral) | Less initial high-speed yaw nervousness; calmer turn-in at very high speed. |
| Rear toe | 0.117 deg | 0.117 deg | Stability baseline unchanged; improvement came from platform and ARB changes, not rear toe gain. |
| Front packers | 0.5 cm | 1.0 cm | More front support in compression helped avoid excessive pitch event through Eau Rouge. |
| Front dampers | SB 4 / FB 7 / SR 8 / FR 7 | SB 6 / FB 7 / SR 9 / FR 7 | More front platform control under load, aiding stability when car compresses and unloads. |
| Rear dampers | SB 5 / FB 7 / SR 9 / FR 5 | SB 6 / FB 7 / SR 9 / FR 7 | More rear rebound/bump support in this lower-rake package improved landing composure. |
| Rear wing | 4.0 deg | 4.0 deg | No wing change. Confirms issue was not solved by pure aero level increase. |
| Diff preload | 40 Nm | 40 Nm | No diff change during baseline switch. Confirms stability fix occurred before driveline tuning. |

Most important differences and effects (priority order):

1. Rake reduction (from 5.0/7.1 to 5.0/6.2) stabilized high-speed aero platform.
2. Softer rear ARB (14 -> 12) reduced rear snap tendency over load transitions.
3. Front toe moved to neutral reduced high-speed nervousness.
4. Front/rear damper + front packer package improved compression and landing behavior at Eau Rouge.

What this ruled out:

- ARB alone was not the root fix (front ARB experiments had limited effect before full setup swap).
- Wing and diff were not primary causes in this case because both remained unchanged between the two baseline files.

Core principle reinforced:

- Aero/platform stability first (wing/rake/ride platform), then mechanical balance, then diff and dampers for fine-tuning.

### Driving Style Learning

Subjective feel was very clear and useful:

- AMG feels "hammer" (punchy, rigid, load-and-hold).
- 296/Corvette feel "dancing" (more rotationally expressive and shapeable mid-corner).

Interpretation for adaptation:

- Do not force AMG to behave like a mid-engine car.
- Use cleaner initial steering, straighter brake completion, and smoother early throttle squeeze.
- Prioritize platform settlement over aggressive kerb usage in Eau Rouge complex.

### Pace and Consistency Outcome

AMG stint (cleaned):

- Median pace: ~2:21.53
- Best lap: 2:21.073
- Consistency (std dev): ~0.28s

296 reference (cleaned overall):

- Median pace: ~2:21.21
- Best lap: 2:20.484
- Consistency (std dev): ~0.49s

Takeaway:

- AMG is currently ~0.32s/lap slower on median vs 296 reference, but significantly more consistent in this run.
- This validates the balanced AMG setup as race-usable now.

### What Changed in My Understanding Today

1. High rake is not free downforce forever; beyond a window it increases pitch sensitivity and can create sudden rear-light behavior in compressions/crests.
2. ARB is not the first lever for this Spa symptom; platform tools (rake/wing) matter more.
3. A stable setup that feels less "fast" can produce better race execution through confidence and repeatability.
4. Car personality mismatch is real: adaptation target is technique translation, not setup over-correction.

### Next Session Plan

1. Keep balanced AMG setup as baseline.
2. Run micro A/B only (one change at a time):
   - Diff preload 40 -> 35 Nm (then 30 only if exits remain stable)
   - Rear toe-in one step lower if searching for minor pace
3. Evaluation criteria:
   - Eau Rouge landing stability
   - Pouhon delta repeatability lap-to-lap
   - Exit traction at La Source / Bus Stop / Bruxelles
4. Pace target: preserve metronome consistency and reduce median from ~2:21.5x toward ~2:21.2x.

## 2026-04-29

### Session Context

- Track: Spa-Francorchamps
- Car: Mercedes AMG GT3 Evo
- Starting point: continued saved race state into stint 2 with no tyre change
- Goal: validate worn-tyre behavior and test in-stint balance tools under traffic variance

### Stint 2 Conditions and Inputs

- Tyres: no change from stint 1 (used set carried over)
- Traffic: more sporadic vs stint 1
- In-stint setup changes:
  - Brake bias: 46 -> 45
  - TC lateral/slip map: reduced from 5/6 range to 3

Reason for changes:

- Mid-corner rotation felt degraded on worn tyres, most severe at Stavelot 1 entry-to-apex phase.
- Car felt reluctant to rotate; rearward BB and lower TC were used to recover yaw response.

### Pace Outcome

Stint 1 clean reference (same race):

- Median: 2:21.527
- Best: 2:21.073
- Std dev: 0.280

Stint 2 (no tyre change, cleaned):

- Median: 2:22.919
- Best: 2:22.193
- Std dev: 0.585

Delta (stint 2 vs stint 1):

- Median loss: +1.392s/lap
- Variance increase: std dev approximately doubled

### Interpretation

Primary finding:

- Pace drop is consistent with expected used-tyre second-stint degradation, not a sudden setup failure.

Secondary findings:

- In-stint BB and TC changes likely improved rotation feel but could not offset baseline tyre grip loss.
- TC reduction helped free rotation but likely increased instability risk on exits, contributing to higher variance.
- Stavelot 1 was the clearest corner-level indicator of front-limited rotation on worn tyres.

### Driver/Car Character Learning

- AMG remains a "set then send" car: once platform is settled, throttle commitment is strong (No Name/Pouhon phase behavior).
- Compared to Ferrari/Corvette, AMG rewards decisive power application more, but carries higher physical demand through steering torque and correction workload.
- Practical race decision validated: AMG is excellent for learning platform commitment, while Porsche/Ferrari remain preferred race tools for lower fatigue cost.

### Practical Rules Captured Today

1. On worn tyres, diagnose the problem first:
   - If exit traction is the issue, increase TC.
   - If mid-corner rotation is the issue, reduce TC carefully and/or move BB rearward.
2. For Stavelot 1 "won't turn" symptom, BB -1 is an effective first in-stint response.
3. Keep TC adjustments incremental on worn tyres (one step at a time) to avoid trading push for snap/variance.

### Next Test Plan

1. Repeat same format with fresh tyres for stint 2 to isolate tyre-age effect.
2. Keep balanced baseline fixed; test BB 46 vs 45 first before larger TC changes.
3. Compare stint-2 median and sigma directly against this run to quantify pure tyre reset benefit.

## 2026-05-10

### Session Context

- Track: Circuit de Barcelona-Catalunya
- Scope: Coach Dave hotlap leaderboards meta analysis (GT3 multi-car)
- Cars analyzed: Ferrari 296, McLaren 720S, Aston Vantage, Lexus RCF, Corvette Z06 GT3R, Porsche 911 GT3R
- Driver tag: `oldark.`
- Goal: determine whether rank consistency with different lap times reflects driving inconsistency or leaderboard ecosystem effects

### Data Snapshot Used

- Ferrari 296 GT3: `1:42.434`, `P28/399`
- McLaren 720S GT3: `1:43.206`, `P13/264`
- Aston Vantage GT3: `1:43.083`, `P13/235`
- Lexus RCF GT3: `1:42.819`, `P22/353`
- Corvette Z06 GT3R: `1:42.788`, `P9/153`
- Porsche 911 GT3R: `1:43.386`, `P44/553`

### Meta Reading Table (Important, as of 2026-05-10)

Important: this table reflects only the leaderboard snapshots available today in this journal session.

| Car | Pool | My Time | Rank | Percentile | Gap to P1 | Gap to P10 | P10-P50 | P50-P99 | Pro Presence (Known Today) | Important Meta Read (Today) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| Ferrari 296 GT3 | 399 | 1:42.434 | P28 | Top 93.0% | +1.059s | +0.314s | 0.721s | 0.561s | Yes (`jardier` in top 10) | Meta-heavy board: high adoption + tight density + known high-level front pack. |
| McLaren 720S GT3 | 264 | 1:43.206 | P13 | Top 95.1% | +1.331s | +0.054s | 1.044s | 0.815s | Yes (`jardier` in top 10) | Near pro-adjacent cutline; only hundredths needed for top-10. |
| Aston Vantage GT3 | 235 | 1:43.083 | P13 | Top 94.5% | +1.500s | +0.312s | 1.205s | 0.961s | Not confirmed in this snapshot | Broad spread; good rank ROI with moderate pace gain. |
| Lexus RCF GT3 | 353 | 1:42.819 | P22 | Top 93.8% | +1.120s | +0.333s | 0.708s | 0.606s | Not confirmed in this snapshot | Dense serious board; many optimized laps in upper-midfield. |
| Corvette Z06 GT3R | 153 | 1:42.788 | P9 | Top 94.1% | +1.638s | -0.466s | 1.431s | 1.340s* | Not confirmed in this snapshot | Best pace-to-rank conversion; smaller pool with wider spread. |
| Porsche 911 GT3R | 553 | 1:43.386 | P44 | Top 92.0% | +2.084s | +0.754s | 0.824s | 0.439s | Not confirmed in this snapshot | Deepest shark tank; largest pool and toughest top-10 access. |

*Note: Corvette table in the source snapshot ends at P99 row display; `P50-P99` computed from the last available row in that snapshot.

### Key Finding

Consistent position band across cars is real. Absolute lap times vary, but relative competitiveness remains stable.

- Percentile cluster across all six cars is approximately top `92%` to `95%`.
- This supports a stable cross-car driver baseline at Barcelona despite different raw times.
- Main variance source is leaderboard distribution and field quality, not major swings in core pace level.

### Distribution and Compression Learning

Two compression bands were kept for interpretation:

- `P10-P50`: competitive-core density
- `P50-P99`: long-tail/upper-mid spread

Observed pattern:

- Ferrari and Lexus show tighter competitive-core spacing (`P10-P50` around ~0.7s), indicating dense optimized pace clusters.
- Porsche has the deepest participation pool and remains tightly packed in upper-midfield despite larger absolute gaps to P1/P10.
- Corvette shows the widest spread profile among sampled boards, enabling better rank conversion for similar pace quality.
- McLaren and Aston sit in a mixed profile: decent pool depth with broader spread than Ferrari/Lexus.

Ferrari compression confirmation from current snapshot:

- `P10 = 1:42.120`, `P99 = 1:43.402`, so `P10-P99 = 1.282s`.
- Equivalent density from `P10` to `P99` is about `7.0 drivers per 100 ms` on average.
- Local clustering can feel higher (roughly `8-9 drivers per 100 ms`) in specific pockets.

### Pro-Presence and Field-Quality Adjustment

Known real-driver presence changed interpretation of rank quality.

- `jardier` (Jaroslav Honzik) appears in at least:
  - McLaren leaderboard (`P9`, `1:43.103`)
  - Ferrari leaderboard (`P6`, `1:41.913`)
- This means top-10 thresholds in those boards are not purely community-amateur references.

Implication:

- McLaren `P13` at `1:43.206` is not just near top-10 numerically; it is near a pro-adjacent cutline.
- Ferrari rank should be interpreted through field density plus top-end quality, not rank number alone.

### Car-By-Car Meta Read (Barcelona)

1. Ferrari 296 GT3
   - High-adoption and high-density board behavior.
   - Strong raw pace in this sample but rank is suppressed by crowding and mature setup meta.
2. McLaren 720S GT3
   - Very close to top-10 cutoff; high rank ROI per small time gain.
   - Presence of Honzik in front pack raises top-10 quality threshold.
3. Aston Vantage GT3
   - Solid rank and broader spread than Ferrari/Lexus.
   - Improvement path likely extraction/commitment rather than pure adaptation deficit.
4. Lexus RCF GT3
   - Strong absolute competitiveness with dense upper band.
   - Requires clean execution to gain each position due to compact spacing.
5. Corvette Z06 GT3R
   - Best position conversion (`P9`) in sample.
   - Smaller pool + wider spread creates favorable rank mechanics once inside top-10.
6. Porsche 911 GT3R
   - Largest pool and hardest ladder depth.
   - Lower visible rank still maps to high percentile; interpreted as shark-tank effect rather than collapse.

### What Changed in My Understanding Today

1. Rank consistency across cars can coexist with larger raw lap-time variance when board distributions differ.
2. Percentile is a more stable performance signal than position for cross-car comparison.
3. Barcelona Ferrari board behaves like a meta-heavy environment: popular, dense, and quality-loaded.
4. Pro-presence in top-10 materially changes how near-cutline results should be valued.
5. A tenth of a second at Barcelona can carry large positional value in compressed bands.

### Practical Rule Update

- For cross-car self-evaluation, prioritize this order:
  1. percentile,
  2. gap to top-10,
  3. compression context (`P10-P50`, `P50-P99`),
  4. pro-presence signal,
  5. raw rank number.

### Next Analysis Step

1. Build a quality-adjusted leaderboard score per car combining percentile, pool size, compression, and pro-presence.
2. Add rank-gain-per-`0.10s` estimate around current rank for each car to optimize training ROI.

### Addendum: Spa Meta Finding (2026-05-10)

Important: this addendum is based on the Spa leaderboard snapshots reviewed later on the same day.

#### Spa Leaderboard Snapshot Used

- Porsche 911 GT3R: `2:20.087`, `P40/853`
- Ferrari 296 GT3: `2:19.812`, `P21/571`
- Aston Vantage GT3: `2:19.901`, `P12/308`
- Corvette Z06 GT3R: `2:19.581`, `P18/337`
- Mercedes AMG GT3: `2:20.175`, `P35/645`

#### Spa Meta Reading Table (Important, as of 2026-05-10)

| Car | Pool | My Time | Rank | Percentile | Gap to P1 | Gap to P10 | P10-P50 | P50-P99 | Important Meta Read (Today) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Ferrari 296 GT3 | 571 | 2:19.812 | P21 | Top 96.5% | +2.095s | +0.338s | 0.774s | 0.515s | Deep and dense board; result is elite despite strong field depth. |
| Aston Vantage GT3 | 308 | 2:19.901 | P12 | Top 96.4% | +1.232s | +0.043s | 1.282s | 1.140s | Highest short-term top-10 ROI; only hundredths needed. |
| Porsche 911 GT3R | 853 | 2:20.087 | P40 | Top 95.4% | +1.986s | +1.085s | 1.221s | 0.644s | Largest shark tank; rank number looks lower but percentile remains very strong. |
| Corvette Z06 GT3R | 337 | 2:19.581 | P18 | Top 95.0% | +2.184s | +0.459s | 1.577s | 0.875s | Wider spread gives decent position gain potential with moderate pace gain. |
| Mercedes AMG GT3 | 645 | 2:20.175 | P35 | Top 94.7% | +2.370s | +0.716s | 0.987s | 0.521s | Large competitive field with tight lower top-100 clustering. |

#### Interpretation Shift vs Barcelona

Spa appears to fit the current driving archetype better in hotlap context:

- Percentile band is tightly clustered around top `94.7%` to `96.5%` across five cars.
- This suggests robust cross-car transfer at Spa even when raw rank differs by pool size.
- Lower-looking ranks in Porsche/AMG are primarily field-depth effects, not a collapse in relative level.

#### Technique Finding: Peak Brake Precision at Spa vs Barcelona

Spa also requires non-peak braking in many corners, but recovery behavior differs by lap context.

- Over-braking in flow corners such as Pouhon causes major local momentum loss, but part of the loss can be partially recovered later through line and commitment phases.
- Over-braking in Barcelona final-sector corners (for example Sabadell/final complex entry) is less recoverable because exit speed is immediately monetized onto the straight.

Operational takeaway:

- Both tracks reward brake modulation and release timing.
- Barcelona punishes small peak-brake errors more severely due to lower recovery opportunity and stronger exit-amplification.

#### Corner-Specific Barcelona Reinforcement

For Repsol, Seat, Wurth, and Campsa, rotation authority depends on precise peak and release timing.

- Too much peak brake overloads front grip and suppresses rotation.
- Too little peak brake fails to generate required yaw/load transfer.
- Fast laps come from correct peak duration plus clean release handoff from braking to turning.

### Addendum: Sebring Meta Finding (2026-05-10)

Important: this addendum is based on Sebring leaderboard snapshots reviewed on the same day.

#### Sebring Leaderboard Snapshot Used

- Ferrari 296 GT3: `2:02.050`, `P7/346`
- Aston Vantage GT3: list shows `oldark.` at `P14` (`2:02.327`) while prior note mentioned `P13`
- Lexus RCF GT3: `2:02.153`, `P17/387`
- Porsche 911 GT3R: headline `2:02.104`, `P29/683`, with known tracker anomaly on displayed `P1-P3`
- Mercedes AMG GT3: `2:02.318`, `P22/451`

#### Sebring Meta Reading Table (Important, as of 2026-05-10)

| Car | Pool | My Time | Rank Used | Percentile | Gap to P1 | Gap to P10 | P10-P50 | P50-P99 | Data Confidence | Important Meta Read (Today) |
| --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| Ferrari 296 GT3 | 346 | 2:02.050 | P7 | Top 98.3% | +0.555s | -0.280s | 1.142s | 0.759s | High | Elite conversion; already inside top-10 with margin. |
| Aston Vantage GT3 | 256 | 2:02.327 | P14 (list) | Top 95.3% | +1.638s | +0.374s | 1.187s | 1.169s | High | Broad spread board; high rank-jump potential per tenth. |
| Lexus RCF GT3 | 387 | 2:02.153 | P17 | Top 95.9% | +0.803s | +0.208s | 0.789s | 0.779s | High | Dense but fair structure; near top-10 threshold. |
| Porsche 911 GT3R | 683 | 2:02.104 (headline) / 2:02.153 (table) | Cleaned list (drop shown P1-P3) | ~Top 95.9%* | +0.508s (cleaned) | +0.077s (cleaned) | 0.658s (cleaned) | 0.779s (cleaned) | Medium (anomaly) | After removing bugged P1-P3, pace is top-10-adjacent in this snapshot. |
| Mercedes AMG GT3 | 451 | 2:02.318 | P22 | Top 95.6% | +1.124s | +0.264s | 0.858s | 0.639s | High | Competitive core with moderate compression; steady gains possible. |

*Percentile context uses the headline pool/rank reference; Porsche row is flagged due to tracker anomaly handling.

#### Sebring Interpretation

- Cross-car Sebring percentile band remains tightly high (approximately top `95.3%` to `98.3%`).
- This reinforces Sebring as a strong style fit: technical load transfer, bump management, and rhythm continuity translate well.
- Ferrari is currently the clearest performance anchor (high percentile and top-10 conversion).
- Lexus and AMG are near-cutline boards where small gains can produce immediate rank movement.
- Porsche requires anomaly-aware interpretation, but cleaned deltas still indicate strong competitiveness.

## 2026-05-11

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Session window: yesterday to today, including a concentrated 2-hour multi-car hotlap block
- Cars run in the same block: Ferrari 296 GT3, Corvette Z06 GT3R, Mercedes AMG GT3, Porsche 911 GT3R
- Goal: validate whether return pace after long break aligns with current Spa/Sebring/Barcelona training transfer

### Timeline Snapshot (Yesterday -> Today)

- Ferrari progression sequence captured:
  - `1:43.940` (55-lap session)
  - `1:43.823` (short 4-lap return)
  - `1:43.757` (same-day improvement)
- Same-day multi-car bests:
  - Ferrari 296 GT3: `1:43.757`
  - Corvette Z06 GT3R: `1:44.044`
  - Mercedes AMG GT3: `1:44.183`
  - Porsche 911 GT3R: `1:44.294`

### Imola Meta Reading Table (Important, as of 2026-05-11)

| Car | Pool | My Time | Rank | Percentile | Gap to P1 | Gap to P10 | P10-P50 | P50-P99 | Important Meta Read (Today) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Ferrari 296 GT3 | 418 | 1:43.757 | P17 | Top 96.2% | +1.321s | +0.179s | 0.667s | 0.681s | Strongest result of the block; dense board and near top-10 threshold. |
| Porsche 911 GT3R | 603 | 1:44.294 | P45 | Top 92.7% | +1.836s | +0.625s | 0.786s | 0.455s | Deep pool with tight lower top-100 compression; harder to gain rank quickly. |
| Corvette Z06 GT3R | 187 | 1:44.044 | P17 | Top 91.4% | +1.450s | +0.358s | 1.357s | 1.770s | Wider spread profile; medium gain can produce larger position jumps. |
| Mercedes AMG GT3 | 414 | 1:44.183 | P36 | Top 91.5% | +1.327s | +0.758s | 1.030s | 0.541s | Competitive board with meaningful top-10 gap; requires larger extraction step. |

### Additional Ferrari Compression Confirmation (Imola)

- `P3 = 1:43.100`, `P28 = 1:43.973` -> `0.873s` across 26 positions (25 gaps).
- This is approximately `0.035s` per position in that upper cluster.
- Interpretation: tiny execution changes can move multiple rank slots in one session.

### What Changed in My Understanding Today

1. Return pace at Imola after a long break remains highly competitive, confirming strong training transfer from Spa/Sebring/Barcelona.
2. Ferrari continues to function as the highest-confidence benchmark car in dense, paid-platform leaderboard conditions.
3. Imola remains a track-character fit: technical flow with recoverable chains, unlike Barcelona's higher error-propagation sequences.
4. Cross-car spread in same-day testing is structured, not random, indicating stable adaptation and consistent technique baseline.

### Practical Next Step

1. Prioritize Ferrari for near-term rank conversion (`+0.179s` to top 10).
2. Use Corvette as secondary ROI board for position gain efficiency.
3. Treat Porsche and AMG as deeper extraction projects focused on sector-specific hotlap commitment.

## 2026-05-21

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Race car: Ferrari 296 GT3
- Hotlap car after race: Aston Martin Vantage GT3
- Race format: full ELMS-style grid, damage ON, tyre warmers OFF, changing weather
- Real-life constraint: race completed across multiple days due to full-time work; maximum 2 stints per day
- Goal: validate endurance race execution, mixed-weather tyre strategy, and post-race hotlap transfer

### Ferrari 296 GT3 Race Phase Summary

The race should be interpreted by weather phase rather than as a single stint average.

| Phase | Laps Used | Best | Median | Avg | Std Dev | Read |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Stint 1 dry early | 13 | 1:44.529 | 1:45.003 | 1:44.991 | 0.216s | Excellent dry race pace and consistency. |
| Stint 1 drizzle transition | 4 | 1:45.283 | 1:46.092 | 1:46.126 | 0.626s | Grip loss begins, still controlled. |
| Stint 2 dry/cooling before damp | 7 | 1:45.814 | 1:46.155 | 1:46.285 | 0.374s | Slower tyre/traffic phase, stable. |
| Stint 2 damp transition | 8 | 1:47.975 | 1:49.692 | 1:49.478 | 1.065s | Transition phase, high uncertainty. |
| Stint 3 full wet stabilized | 15 | 1:58.841 | 2:00.654 | 2:00.792 | 1.353s | Wet pace stabilized after adaptation. |
| Stint 4 drying damp | 7 | 1:51.897 | 1:53.369 | 1:53.161 | 0.785s | Drying-line recovery phase. |
| Stint 5 dry/cold recovery | 12 | 1:44.369 | 1:45.715 | 1:45.847 | 0.811s | Pace returned, but cold-tyre risk remained. |

### ELMS Reference Context: Car 55 Spirit of Race Ferrari LMGT3

Car `55` from `data/elms/2025/imola/23_Analysis_Race.csv` was used as a real-world race benchmark.

| Driver | Best | Median | Avg | Std Dev | Theoretical |
| --- | ---: | ---: | ---: | ---: | ---: |
| David PEREL | 1:44.066 | 1:44.704 | 1:44.737 | 0.500s | 1:43.927 |
| Matthew GRIFFIN | 1:44.300 | 1:45.935 | 1:46.975 | 3.374s | 1:43.889 |
| Duncan CAMERON | 1:46.472 | 1:48.102 | 1:48.535 | 1.814s | 1:46.099 |

Comparison note:

- My strongest dry race phase median: `1:45.003`
- David Perel race median: `1:44.704`
- Raw median gap: `+0.299s`
- This is not a direct skill equivalence claim because sim conditions, hardware, and real-world race variables differ. It is a useful endurance-pace reference showing that the dry Ferrari race phase was close to a real ELMS Ferrari LMGT3 race median.

### Weather Strategy Learning

Key race decisions:

- Stint 1 was short-stinted partly due to needing to save/pause the game, not because fuel required it. Full fuel could likely have reached roughly lap 28, but the stop occurred around lap 21.
- Drizzle arrived later, so the early stop accidentally created strategic flexibility.
- Stayed on dry tyres initially because AI also stayed out and the track was not yet wet enough to justify the crossover.
- Switched to wets at lap 42; AI switched later around laps 46-48 and lost roughly `5-7s/lap` during the delay.
- Finished 3 laps ahead of P2, mostly through better wet crossover timing and lower risk execution.

Drying-track strategy:

- Delayed switch from wets to mediums until lap 82 while AI began changing around laps 77-78.
- Rationale: track was still too damp/cold, so wets could be abused until approaching their overheat threshold (~75C) while waiting for the dry line to open.
- Early medium switch would likely have created 6-7 compromised laps on cold slicks and an incomplete dry line.
- Delayed lap 82 switch compressed the slick transition cost to roughly 2 laps, despite a cold-tyre spin on the out phase.

Core principle reinforced:

- The correct crossover is not when a tyre is theoretically faster; it is when the whole system is ready: tyre, track surface, dry line, temperature, and race-risk profile.

### Aston Vantage GT3 Imola Hotlap

Post-race hotlap result:

- Aston Martin Vantage GT3: `1:43.824`, `P6/213`
- Percentile: top `97.7%`
- Gap to P1: `+1.256s`
- Gap to P3: `+0.650s`
- Gap to P5: `+0.029s`
- Gap to P10: `-0.182s` (inside top 10)

Compression snapshot:

- `P10 = 1:44.006`
- `P50 = 1:45.531`
- `P99 = 1:46.904`
- `P10-P50 = 1.525s`
- `P50-P99 = 1.373s`
- `P10-P99 = 2.898s`

Interpretation:

- Aston board is much wider than Ferrari-style dense boards, so rank is easier to convert once pace is strong.
- Result still matters because `P6/213` after a long mixed-weather race indicates excellent post-race adaptation and front-engine compatibility.
- This weakens the hypothesis that Imola is generally limiting front-engine extraction. The issue appears more AMG-specific than front-engine-specific.

### What Changed in My Understanding Today

1. Ferrari race pace at Imola is close to a real ELMS Ferrari LMGT3 race reference in dry phase median, especially considering warmers OFF and mixed-weather conditions.
2. Mixed-weather strategy remains a core strength: wet crossover timing and delayed slick crossover both produced race-winning margin.
3. Distributed endurance execution is valid for current life constraints; repeated cold re-entry into race context is itself a useful skill.
4. Aston result proves front-engine cars can be extracted well at Imola; AMG remains the specific translation problem.
5. Imola continues to fit the driver archetype: technical flow, recoverable sequences, and high reward for rhythm plus strategic patience.

## 2026-05-23

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: post-`2026-05-21` leaderboard re-evaluation using a broader GT3 sample
- Cars analyzed: Ferrari 296 GT3, McLaren 720S GT3, Aston Martin Vantage GT3, Porsche 911 GT3R, Corvette Z06 GT3R, Mercedes AMG GT3 Evo, BMW M4 GT3
- Driver tag: `oldark.`
- Goal: replace the incomplete May 21 front-engine read with a full cross-car matrix and identify the real translation pattern

### Data Hygiene Notes

- Aston Martin board contains a garbage `0:55.930` entry and must be read as a cleaned board, not raw headline rank.
- Multiple boards still contain old split-format anomalies (`30xxx / 37xxx / 36xxx` style sectors), so sector percentile tables are less trustworthy than direct window comparison and cross-car self-comparison.

### Imola Multi-Car Matrix (Important, as of 2026-05-23)

| Car | Pool | My Time | Rank Used | Percentile | Gap to P1 | Gap to P10 | Sector Split | Important Read (Today) |
| --- | ---: | ---: | --- | ---: | ---: | ---: | --- | --- |
| McLaren 720S GT3 | 310 | 1:43.597 | P6 | Top 98.1% | +1.163s | -0.118s | 21.524 / 33.882 / 48.191 | Best complete result in the sample; strong board, real top-10 margin, best total extraction. |
| Ferrari 296 GT3 | 411 | 1:43.757 | P16 | Top 96.1% | +1.681s | +0.189s | 21.509 / 33.917 / 48.331 | Still the strongest dense-board benchmark; rank looks worse than the lap quality because the board is deeper and tighter. |
| Aston Martin Vantage GT3 | 208 raw / 207 cleaned | 1:43.824 | Clean P6 | Top 97.1%* | +1.256s** | -0.182s | 21.453 / 33.930 / 48.441 | Strong result, but the board is dirty and softer than Ferrari/McLaren; good evidence of compatibility, not a universal front-engine solution. |
| Corvette Z06 GT3R | 178 | 1:43.849 | P14 | Top 92.7% | +2.051s | +0.173s | 21.540 / 33.957 / 48.352 | One-lap pace is solid, but small-pool rank flatters the result compared with Ferrari/McLaren. |
| Mercedes AMG GT3 Evo | 429 | 1:44.066 | P31 | Top 92.8% | +1.844s | +0.409s | 21.474 / 34.169 / 48.423 | Not an isolated AMG problem anymore; heavy front-engine mid-lap loss remains unresolved. |
| BMW M4 GT3 | 528 | 1:44.084 | P32 | Top 93.9% | +1.490s | +0.259s | 21.575 / 34.035 / 48.474 | Same family problem as AMG: acceptable launch, then time lost through the middle and never recovered. |
| Porsche 911 GT3R | 602 | 1:44.294 | P40 | Top 93.4% | +1.836s | +0.575s | 21.734 / 33.968 / 48.592 | Separate issue from the front-engine cars; weakest sector 1 and weakest sector 3 in the sample. |

\* Aston percentile uses cleaned position logic after removing the garbage lap.

\** Aston `P1` gap uses the real GT3 benchmark lap, not the garbage entry.

### Cross-Car Sector Read

Own lap splits from the seven-car sample:

- Ferrari 296 GT3: `21.509 / 33.917 / 48.331`
- McLaren 720S GT3: `21.524 / 33.882 / 48.191`
- Aston Martin Vantage GT3: `21.453 / 33.930 / 48.441`
- Corvette Z06 GT3R: `21.540 / 33.957 / 48.352`
- Mercedes AMG GT3 Evo: `21.474 / 34.169 / 48.423`
- BMW M4 GT3: `21.575 / 34.035 / 48.474`
- Porsche 911 GT3R: `21.734 / 33.968 / 48.592`

Sector spread inside the sample:

- `S1` spread: `0.281s` (`21.453` Aston -> `21.734` Porsche)
- `S2` spread: `0.287s` (`33.882` McLaren -> `34.169` AMG)
- `S3` spread: `0.401s` (`48.191` McLaren -> `48.592` Porsche)

Direct read:

- Sector 3 remains the biggest shared weakness across the sample.
- The Porsche is the clearest failure to finish the lap: worst `S1` and worst `S3`.
- AMG and BMW do not fail in `S1`; both are still competitive there.
- AMG and BMW lose their time primarily in `S2`, then fail to recover enough in `S3`.

### Updated Reading

The May 21 Aston-only interpretation was incomplete.

Old reading:

- Aston suggested the front-engine problem might be AMG-specific.

Updated reading:

- That was too optimistic.
- Aston is the exception, not the general rule.
- AMG `1:44.066` and BMW `1:44.084` are essentially the same result on serious boards.
- That is not coincidence. That is a family-level pattern.

Corrected conclusion:

- The real issue is not generic front-engine incompetence.
- The real issue is heavier front-engine GT3 translation at Imola.
- More specifically: the limiting pattern is not planted rear in isolation, but cars that stay too front-safe and too slow to rotate through entry-to-mid phase even after brake bias is moved rearward into the preferred window.
- Aston remains important because it proves the original blanket theory was too crude.
- But the broader sample shows the unresolved weakness is real in the heavier front-engine cars, especially through the middle phase of the lap.

### Car-Family Interpretation

1. Mid-engine reference group: Ferrari, McLaren
   - Still the cleanest proof of level.
   - Fastest combined extraction and best total lap completion.
2. Light/friendlier front-engine exception: Aston Martin
   - Good compatibility.
   - Useful proof that front-engine alone is not the problem.
3. Heavy front-engine problem group: Mercedes AMG GT3 Evo, BMW M4 GT3
   - Both launch the lap well enough.
   - Both lose too much time in sector 2.
   - Neither recovers enough in sector 3.
   - Rear stability itself is not the problem; the problem is insufficient rotation authority before the rear support becomes useful.
4. Separate rear-engine issue: Porsche 911 GT3R
   - Different problem profile from AMG/BMW.
   - Loses immediately in `S1`, then also fails to cash out `S3`.

### Overlap-Group Percentile Check

Additional overlap sample reviewed across Vantage, AMG, and Ferrari leaderboards:

| Player | Vantage Pct. | AMG Pct. | Ferrari Pct. | Avg Pct. |
| --- | ---: | ---: | ---: | ---: |
| theero_58565 | 95.8% | 94.4% | 99.8% | 96.7% |
| oldark. | 97.7% | 92.1% | 96.6% | 95.5% |
| aneck | 95.3% | 97.2% | 76.5% | 89.7% |
| kaanuu46 | 56.8% | 97.0% | 99.5% | 84.4% |
| logieuk | 87.8% | 77.9% | 77.7% | 81.1% |
| sir_cedricar99 | 76.1% | 83.3% | 78.2% | 79.2% |
| shorty_m. | 73.2% | 81.4% | 82.3% | 79.0% |

Read:

- My cross-car percentile in this overlap group is second-best by average, behind only `theero_58565`.
- More important than average: the floor remains high. My weakest board in that sample is still `92.1%`.
- Several other drivers show one strong board and one collapse. I do not.
- This reinforces the earlier conclusion that cross-car one-lap transfer is real, not accidental.

Reference quality note:

- `theero_58565` is not anonymous leaderboard filler. SimGrid profile snapshot shows active organized racing with meaningful volume and race results.
- That makes finishing behind him in overlap-average less concerning and makes the comparison itself more credible.

### Convergence Cost Read

The strongest additional insight from today is not just final lap time, but the cost required to produce it.

McLaren 720S GT3 progression to `1:43.597`:

- Stint 1 representative sequence: `1:47.888 -> 1:44.656 -> 1:43.879`
- Stint 2 representative sequence: `1:43.976 / 1:43.984 / 1:43.904 / 1:43.597`
- Practical read: the car converged quickly. Competitive pace was available almost immediately and the final PB arrived within roughly ten real hotlap attempts.

Mercedes AMG GT3 Evo progression to `1:44.066`:

- Session tracker blocks reviewed today: `20 / 5 / 15`, `17 / 5 / 12`, `20 / 4 / 16`
- Interpreted total: roughly `57` laps, `14` valid, `43` invalid before reaching the PB.
- Practical read: the lap exists, but the extraction cost is massive. The valid operating window is narrow and the car demands repeated overreach before the final number appears.

BMW M4 GT3 progression to `1:44.084`:

- Session tracker block reviewed today: `16 / 7 / 9`
- Practical read: easier to access than AMG, but still much more expensive than McLaren. The lap comes with friction rather than fluency.

Operational takeaway:

- Final lap time alone is incomplete.
- Low-cost pace indicates natural fit and accessible extraction.
- High-cost pace indicates a forced lap, narrower window, and weaker repeatability.
- On this measure, McLaren is a natural Imola platform for me; AMG is a grind; BMW sits in between but still on the expensive side.

### Brake Bias Signature Clarification

Current hotlap BB ranges across the same Imola platform set:

- Ferrari 296 GT3: around `47%`
- McLaren 720S GT3: around `44-45%`
- Mercedes AMG GT3 Evo: around `45%`
- Aston Martin Vantage GT3: around `45-46%`
- BMW M4 GT3: around `45%`

Interpretation:

- This is a consistent signature, not random preference. I usually move BB roughly `2-3%` rearward from Coach Dave aggressive qualifying setups.
- The purpose is to unlock entry rotation during brake release, not to create instability for its own sake.
- Moving back toward a more forward BB setting makes entry feel uneasy and uncomfortable, which confirms that the rearward shift is a corrective tool rather than a flirtation with rear looseness.
- This also sharpens the platform-fit conclusion: the preferred car is one that rotates once BB is moved into this rearward window, then stays planted from apex onward. The bad-fit car is one that still feels inert after the BB correction.

### What Changed in My Understanding Today

1. The May 21 Aston result did not solve the front-engine question; it only proved the question had been framed too simply.
2. AMG is not an isolated translation problem at Imola; BMW reproduces the same heavier front-engine weakness.
3. The main heavy front-engine issue is not first-corner bravery but mid-lap rotation/repositioning loss.
4. Porsche remains a separate problem because its weakness starts earlier and ends worse.
5. McLaren now stands as the strongest single hotlap proof of current Imola extraction, with Ferrari still the strongest dense-board benchmark.
6. My overlap-group percentile floor is strong enough to confirm real cross-car hotlap competence, not just isolated car spikes.
7. Lap-count-to-PB is a useful secondary metric because it reveals whether pace was accessed naturally or dragged out through overpush.
8. The heavier front-engine cars are not just slower for me at Imola; they are more expensive to extract.
9. The better phrasing of the problem is now clear: I do not dislike planted rear cars in general; I dislike cars that lock the rear down before the car has finished rotating.

### Practical Rule Update

- For Imola hotlap self-diagnosis, use this decision tree:
  1. If `S1` is weak, suspect commitment/reference problem (most visible in Porsche).
  2. If `S1` is fine but `S2` inflates, suspect heavy front-engine rotation/repositioning loss (AMG/BMW pattern).
  3. If the lap is alive through `S2` but dies late, treat `S3` cash-out as the primary limiter (shared pattern across the whole sample).

### Next Analysis Step

1. Build a corner-phase map for heavy front-engine Imola loss, focusing on where AMG and BMW begin bleeding time versus Ferrari/McLaren.
2. Separate the heavy front-engine problem into entry rotation loss vs direction-change repositioning loss vs final-sector exit caution.

## 2026-05-24

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: correction pass on the May 23 hotlap interpretation using fresh BMW data plus short race-stint references
- Cars reviewed today: BMW M4 GT3, Mercedes AMG GT3 Evo, McLaren 720S GT3, Ferrari 296 GT3
- Goal: determine whether BMW really belongs with AMG in the same problem bucket, and separate raw lap delta from control-window quality

### BMW Re-Test: Immediate Read

Fresh BMW hotlap sequence posted today:

- Prep / junk laps not useful for pace read: `1:54.346`, `1:59.165`
- Usable attack laps: `1:44.604`, `1:48.584`, `1:44.635`, `1:43.972`

Leaderboard result:

- BMW M4 GT3: `1:43.972`, `P23/521`
- Percentile: top `95.8%`
- Gap to P1: `+1.378s`
- Gap to P10: `+0.231s`
- Gap to current top `2.5%` cut (`1:43.824`): `+0.148s`

Important read:

- This result is materially better than the earlier BMW interpretation suggested.
- The car re-entered the pace window immediately after a reset (`1:44.604` in run 1, `1:44.635` in run 2).
- The PB (`1:43.972`) arrived quickly, not after an AMG-style grind.
- That means BMW is not an AMG-level hostile platform at Imola.

### Correction to the May 23 Fit Map

The earlier BMW wording was too crude.

Old tendency:

- BMW was grouped too closely with AMG as part of one heavy front-engine extraction problem.

Corrected read:

- AMG remains the real high-cost outlier.
- BMW is more readable, more reacquirable, and more coachable than AMG.
- BMW may still be underexplored, but the current data no longer supports calling it simply dull or fundamentally capped.
- The honest label is: promising but not yet fully mapped.

Operational update:

- McLaren remains the lowest-cost natural fit.
- Ferrari remains the strongest dense-board benchmark.
- Aston remains cooperative with a strong ceiling.
- BMW now moves out of the AMG bucket and into the "viable, underexplored" bucket.
- AMG remains the expensive platform.

### Why BMW Feels Different from AMG

Subjective difference reported today is technically important.

BMW:

- Easy to trigger ABS, but the correction is obvious: reduce brake pressure and continue the trail phase.
- Mistakes are legible through the pedal.
- The car accepts a cleaner brake release and does not collapse the whole corner immediately.

AMG:

- Front axle feels loaded at first, then falls off abruptly when overloaded.
- Late turn-in, too much brake, or too much steering can make the front go light and push.
- The correction demand moves from the foot into the hands, which increases physical cost and confidence loss.

Blunt distinction:

- BMW punishes the pedal mistake in a readable way.
- AMG punishes the whole corner in a narrower and more expensive way.

### AMG Front-Axle Clarification

The palms-sore feedback after the AMG sessions is useful, not random.

What it likely indicates:

- The AMG front axle is not simply weak.
- It has a narrow peak: strong initial response, poor tolerance once overloaded.
- When the missing yaw is forced with additional steering input, self-aligning torque drops and the wheel goes light as the front saturates.
- Piratella exposes this especially hard because braking, turn-in timing, crest/unload, and front saturation stack together there.

Practical implication:

- AMG is not just slower by a few tenths.
- It is more physically expensive because it asks for more hand input to recover rotation the platform did not give early enough.

### Short Race-Sample Check: McLaren vs Ferrari

Two short opening-stint references were compared today. These samples are too short for tyre-degradation conclusions, but they are valid for opening-window race pace.

McLaren race sample (laps `2-8`, tyre warmers OFF, full ELMS grid):

- Best: `1:44.503`
- Median: `1:44.856`
- Avg: `1:44.865`
- Std dev: `0.28s`

Ferrari strongest race sample (laps `2-10` from strongest first 10 laps):

- Best: `1:44.529`
- Median: `1:44.967`
- Avg: `1:45.062`
- Std dev: `0.50s`

Read:

- McLaren was slightly stronger on repeatable opening-stint pace (`~0.11s` better on median).
- Best laps are effectively equal (`0.026s` difference).
- McLaren opening window was cleaner and required less effort to access.
- Ferrari sample remained strong, but this comparison does not support saying it clearly beat the McLaren in this short race window.

### Core Interpretation Shift

Today sharpened the real distinction between lap time and platform fit.

- A `0.1-0.2s` raw lap gap is small.
- A control-window gap is not small.
- The hands and feet are detecting how much work the platform requires to generate the same lap, not just the final time.

That is why Aston or BMW can feel much better than AMG even when the stopwatch gap is modest.

The better framing is now:

- raw lap time = output
- convergence cost = access to output
- control-window width = repeatability and confidence cost

AMG is the worst car in the current Imola sample on the last two metrics.

### BMW Race Follow-Up: Why the M4 Is Popular

After the hotlap re-test, a BMW M4 GT3 race stint was run at Imola against `95%` AI with a full WEC-style grid:

- `19` Hypercars
- `18` LMGT3

BMW race sample (laps `2-26`):

- Best: `1:44.449`
- Median: `1:44.985`
- Avg: `1:45.339`
- Std dev: `0.96s`

Raw interpretation:

- The raw average and sigma are inflated by traffic-contaminated laps (`1:46.526`, `1:48.489`, `1:47.390`, and other compromised laps in the second half of the stint).
- The real pace signal is the opening clean band before repeated traffic distortion.

BMW opening race window (laps `2-16`):

- Best: `1:44.449`
- Median: `1:44.835`
- Avg: `1:44.759`

Direct read:

- The BMW immediately produced a repeatable `1:44.4-1:44.9` race band.
- This is not one lucky lap. It is a stable operating window.
- The car is easy to place in traffic, easy to recover after minor brake errors, and does not demand heroics to stay near the pace floor.

This explains the popularity directly:

- not because the car is magical,
- but because it gives race pace cheaply.

In this context, "cheaply" means:

- wide operating window,
- low correction cost,
- easy pedal-led recovery,
- repeatable low-`1:44s` without constant overreach.

### Ferrari Comparison Correction: Traffic Difficulty Matters

The first BMW-vs-Ferrari race comparison was incomplete because the traffic environment was not equivalent.

Ferrari reference from `2026-05-21` dry-early phase:

- Best: `1:44.529`
- Median: `1:45.003`
- Avg: `1:44.991`
- Std dev: `0.216s`

But the traffic context was harder:

- Ferrari race: `24+` LMP2 + `13` LMGT3 (ELMS-style grid)
- BMW race: `19` Hypercars + `18` LMGT3 (WEC-style grid)

Practical implication:

- The Ferrari run had materially more faster-class blue-flag interruption pressure.
- That means the Ferrari median is likely slightly understated as a pure-car pace signal.
- Therefore the honest conclusion is not "BMW beat Ferrari."

Corrected conclusion:

- BMW race pace is clearly real.
- BMW race pace looks very accessible.
- Ferrari has not been cleanly beaten because the race contexts were not equally difficult.
- The strongest defensible claim is that BMW currently looks easier to race consistently, not definitively faster.

### Tyre Degradation Read: Ferrari vs BMW

Tyre degradation must be read in race-context windows, not from single-lap spikes.

Important contamination limits:

- Ferrari stint stayed dry only through lap `17`; drizzle began affecting the stint from lap `18` onward.
- BMW stint was heavily affected by multiclass traffic; several slower laps are race-traffic events, not pure tyre decline.

#### Ferrari dry-stint read

Usable dry windows:

- Opening dry window, laps `2-8`:
  - Best: `1:44.529`
  - Median: `1:44.865`
- Mid dry window, laps `9-13`:
  - Best: `1:44.967`
  - Median: `1:45.074`
- Late dry pre-drizzle window, laps `14-17`:
  - Best: `1:45.003`
  - Median: `1:45.213`

Ferrari fade before weather interference:

- Opening median -> late pre-drizzle median: `+0.348s`
- Opening best -> late pre-drizzle best: `+0.474s`

Read:

- This is clear but mild dry-stint degradation.
- There is no Barcelona-style cliff.
- The car remains healthy through the dry phase, but the sharp edge fades gradually.

#### BMW dry race-window read

Cleanest usable race windows inside the traffic-heavy stint:

- Opening clear window, laps `2-8`:
  - Best: `1:44.449`
  - Median: `1:44.537`
- Recovered clear window, laps `12-16`:
  - Best: `1:44.566`
  - Median: `1:44.835`

BMW fade across the clean windows:

- Opening median -> recovered median: `+0.298s`
- Opening best -> recovered best: `+0.117s`

Read:

- BMW also shows mild degradation, not a meaningful tyre cliff.
- The car stays in the low-`1:44` to high-`1:44` band very easily.
- Heavy traffic may understate true wear slightly because interrupted laps can also cool the tyres.

#### Direct comparison

Honest read:

- Ferrari mild dry fade: about `+0.35s` on median before drizzle.
- BMW mild clean-window fade: about `+0.30s` on median before traffic fully dominates the sample.

Conclusion:

- Both cars degrade lightly at Imola.
- Neither car shows a serious tyre-management weakness in these samples.
- The difference between Ferrari and BMW here is smaller in tyre wear than in driver workload.
- BMW's current advantage is not clearly better tyre life; it is easier access to repeatable pace.

### What Changed in My Understanding Today

1. The May 23 BMW conclusion was too harsh; the fresh BMW re-test shows fast reacquisition and real ceiling.
2. BMW does not belong in the same severity bucket as AMG at Imola.
3. BMW's failure mode is readable through the brake pedal and trail-brake correction, which makes it coachable.
4. AMG's problem is not just pace loss but a narrow, peaky front axle that becomes physically expensive when overloaded.
5. McLaren remains the cleanest proof of natural Imola fit in both hotlap extraction and short opening-stint race pace.
6. Ferrari remains a high-level benchmark, but the short race sample today did not beat the McLaren sample.
7. The correct comparison between cars is no longer just best-lap delta; it must include convergence cost and window width.
8. BMW now has race evidence behind the hotlap impression: the M4 is popular because it gives repeatable pace with low correction cost.
9. Ferrari vs BMW race comparison must be traffic-adjusted; the Ferrari ELMS sample lived under heavier blue-flag load.
10. Tyre degradation between Ferrari and BMW at Imola looks broadly similar; the meaningful difference is platform usability, not tyre collapse behavior.

### Practical Rule Update

- For future Imola car classification, judge each platform on three layers:
  1. valid best lap,
  2. number of meaningful flyers needed to access it,
  3. how quickly the pace window can be re-entered after a reset or mistake.
- For race-phase comparison across classes, add a fourth layer:
  4. faster-class traffic density before treating median pace as directly comparable.

### Next Analysis Step

1. Run a cleaner matched-context Ferrari vs BMW race comparison with similar multiclass density before declaring a true race-pace winner.
2. Build a corner-phase comparison for AMG vs BMW at Piratella, Acque Minerali, and the Rivazza complex to separate brake-limited loss from steering-overload loss.

## 2026-05-25

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Car focus: Lexus RCF GT3
- Driver tag: `oldark.`
- Goal: test whether Lexus is only generally competitive or actually capable of entering the dense top-end Imola cluster

### Leaderboard Result

Current Lexus Imola result:

- Lexus RCF GT3: `1:43.468`, `P21/488`
- Percentile: top `95.7%`
- Top `5%` cutoff from the board: approximately `1:43.509`
- Margin inside top `5%`: about `0.041s`

Important board hygiene note:

- The headline `P1` lap (`1:37.633`) is garbage and should not be used as a real benchmark.
- Old split-format anomalies still exist on this board, so nearby-window comparison is more trustworthy than the raw top row.

### Competitive-Zone Confirmation

The main result today is not the absolute rank number. The main result is where the lap sits inside the board structure.

Nearby competitive band:

- `P13 = 1:43.100`
- `P24 = 1:43.492`
- Only `0.392s` covers twelve positions

Direct read:

- This is not an empty leaderboard region.

- The Lexus lap sits inside a compressed, genuinely competitive cluster.
- At this level, each few hundredths can move several positions.

So the honest classification is:

- highly competitive on this board,
- not yet elite,
- but clearly operating in the serious zone rather than the fringe.

### Practice-Session Progression Read

Useful progression snapshots posted today:

- lap `15`: `1:44.005`
- lap `17`: `1:44.007`
- lap `18`: `1:43.799`
- lap `19`: `1:43.719`
- lap `45`: `1:43.584`
- lap `46`: `1:43.468`

Critical interpretation:

- If the target had been raw lap time only, the session was already successful by roughly lap `7` when the Lexus first reached the `1:43.8` zone.
- The long session length came from leaderboard optimization, not from basic platform discovery.

This sharply separates the Lexus session from the AMG grind.

Lexus grind:

- pace arrived early,
- the car was already working,
- the later laps were spent refining within a compressed board.

AMG grind:

- pace was harder to access,
- the platform itself resisted the preferred control loop,
- the later laps were still partly about making the car obey.

Blunt distinction:

- Lexus = competitive grind
- AMG = platform grind

They can consume similar lap counts, but they are not the same problem.

### Sector Read

Current Lexus lap split:

- `S1 = 21.492`
- `S2 = 33.802`
- `S3 = 48.174`

Reference against the current `P10` Lexus lap (`1:42.927`, `21.411 / 33.771 / 47.745`):

- `S1`: `+0.081s`
- `S2`: `+0.031s`
- `S3`: `+0.429s`

The meaning is obvious:

- Lexus pace is already competitive in sectors 1 and 2.
- Sector 3 is the real leak.
- This is not a general-lap weakness. It is a lap-completion weakness.

### Ceiling vs Cost

Today also changed the read relative to the McLaren.

- The Lexus was already quicker than the previous McLaren benchmark even with a sub-optimal sector 3.
- That means the Lexus ceiling is not hypothetical. It is already visible.

Corrected platform read:

- McLaren still looks lower-cost and easier to converge.
- Lexus may carry the higher one-lap ceiling at Imola if sector 3 is cleaned up without damaging sectors 1 and 2.

This is an important distinction:

- McLaren = easier speed
- Lexus = potentially bigger final reward

### What Changed in My Understanding Today

1. Lexus is not just another viable GT3 at Imola; it is a genuinely competitive board car in my hands.
2. The Lexus session proves that similar lap-count grinds can come from completely different causes: board compression versus bad platform fit.
3. Lexus pace arrived early, so the long session was not about unlocking the car; it was about optimizing rank.
4. Sector 3 is the real limiter on the Lexus, not overall car pace.
5. The Lexus may have a higher ultimate one-lap ceiling than McLaren at Imola, even if McLaren remains the easier car to exploit.
6. Top `5%` on this Lexus board is real, but only just cleared; the result is strong, not dominant.

### Practical Rule Update

- When a car reaches target lap pace early but still takes many more laps to improve rank, classify the session as board-compression grind, not extraction failure.
- For Lexus at Imola, treat sector 3 completion as the next priority before making broader car-fit conclusions.

### Next Analysis Step

1. Isolate the Lexus sector 3 loss corner-by-corner versus the McLaren and Ferrari references.
2. Check whether sector 3 cleanup can be achieved without sacrificing the already-competitive sectors 1 and 2.

## 2026-05-26

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Car focus: Ford Mustang GT3
- Driver tag: `oldark.`
- Goal: determine whether the Mustang behaves more like the expensive AMG-type front-engine problem or the more cooperative BMW/Lexus group

### Leaderboard Result

Current Mustang Imola result:

- Ford Mustang GT3: `1:43.541`, `P17/315`
- Percentile: top `94.6%`
- Top `10%` cutoff: `1:43.885`
- Top `5%` cutoff: `1:43.539`
- Missed top `5%` by only `0.002s`

Direct read:

- The car is already well inside the competitive zone.
- Missing top `5%` by `0.002s` is statistical noise, not a meaningful gap.
- This is a serious result, not a novelty lap.

### Board Compression Read

The local window around the lap is tightly packed:

- `P15 = 1:43.509`
- `P16 = 1:43.534`
- `P17 = 1:43.541`
- `P18 = 1:43.542`
- `P19 = 1:43.551`
- `P20 = 1:43.568`

Interpretation:

- The Mustang lap sits inside a dense competitive band.
- Multiple positions are covered by only a few hundredths.
- This is already the part of the board where minor execution changes have large rank consequences.

### Data Hygiene Note

The stored sector split attached to the leaderboard PB is clearly broken:

- `21.552 / 38.160 / 43.829`

That is not a usable GT3 Imola split and should be ignored.

Practical rule:

- For this Mustang session, trust the lap time, rank band, and percentile.
- Do not diagnose corner phases from the corrupted sector export.

### Practice-Session Read

Usable practice flyers posted today:

- `1:44.836`
- `1:44.376`
- `1:44.613`
- `1:43.786`
- `1:44.189`
- `1:43.788`
- `1:46.184`
- `1:43.541`

Session numbers:

- Best: `1:43.541`
- Median: `1:44.283`
- Avg: `1:44.414`

Important progression read:

- By lap `5`, the car had already produced `1:43.786`.
- The pace returned later at `1:43.788` and then improved to `1:43.541`.
- One miss (`1:46.184`) did not poison the rest of the session.

This is the key signal:

- the Mustang pace is reacquirable,
- the window is wide enough,
- and the PB did not require a platform-war session.

### Platform Classification

The Mustang now looks much closer to the BMW/Lexus side than to the AMG side.

Meaning:

- competitive pace exists almost immediately,
- the car does not require long obedience work before the lap appears,
- the remaining job is optimization, not survival.

Blunt comparison:

- AMG = hostile grind
- Lexus = compressed-board grind
- Mustang = quick-access competitive platform

That is a completely different behavioral class from the AMG.

### Updated Imola Fit Read

Current one-lap Imola map after the latest sessions:

1. McLaren 720S GT3
   - Lowest-cost access to front-running pace.
2. Ferrari 296 GT3
   - Strongest dense-board benchmark.
3. Lexus RCF GT3
   - High ceiling, but more board-compression grind.
4. Ford Mustang GT3
   - Immediate competitiveness and good reacquisition; clearly viable.
5. BMW M4 GT3
   - Readable and coachable; race-friendly and now clearly separate from AMG.
6. Mercedes AMG GT3 Evo
   - Still the expensive outlier at Imola.

This ordering is not absolute race truth. It is a current hotlap/platform-fit ordering based on pace access, window width, and cost.

### What Changed in My Understanding Today

1. The Mustang is not another heavy front-engine trap at Imola; it is immediately competitive.
2. The front-engine problem at Imola is no longer usefully described as a blanket category.
3. Mustang confirms that front-engine viability depends on whether the car enters the preferred control window quickly, not on engine location alone.
4. The PB structure and the reacquisition behavior matter more than one bad lap in judging platform fit.
5. Missing top `5%` by `0.002s` confirms the Mustang is already operating in the serious competitive band.

### Practical Rule Update

- For Imola front-engine classification, stop using weight distribution labels alone.
- The first filter should be: does the car reach the preferred brake-release rotation window within the first few meaningful flyers?

### Next Analysis Step

1. Compare Mustang race behavior against BMW and Ferrari to see whether the easy hotlap access also survives stint context.
2. Rebuild the heavy front-engine hypothesis using only the true outlier set rather than broad front-engine grouping.

## 2026-05-27

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Car focus: Ford Mustang GT3
- Driver tag: `oldark.`
- Goal: verify whether the May 26 near-miss was real pace or just a cutoff tease, and check where the remaining loss sits

### Updated Leaderboard Result

Current Mustang Imola result:

- Ford Mustang GT3: `1:43.478`, `P15/313`
- Percentile: top `95.2%`
- Top `5%` cutoff: `1:43.524`
- Margin inside top `5%`: `0.046s`
- Top `2.5%` cutoff: `1:43.067`
- Gap to top `2.5%`: `0.411s`

Direct read:

- The May 26 top-`5%` miss is gone.
- The car is now cleanly inside the target band, not hanging on the edge of it.
- Only `0.063s` was gained versus the prior `1:43.541`, but that was enough to convert a near-miss into a proper top-`5%` result.

### Valid Sector Read

Updated Mustang lap split:

- `S1 = 21.599`
- `S2 = 33.888`
- `S3 = 47.991`

Practical read:

- `S1` is already in the right competitive window.
- `S2` is also good enough.
- `S3` is still the weakest phase relative to the rest of the lap.

Blunt conclusion:

- This is not an entry problem.
- This is not an AMG-style obedience problem.
- The remaining time is in finishing the lap better.

### Progression Confirmation

Additional later-session competitive laps posted today:

- `1:43.937`
- `1:43.972`
- `1:43.757`
- `1:43.596`
- `1:43.478`

Read:

- The pace remained reacquirable after the May 26 session instead of collapsing into random overpush.
- The PB improved through normal refinement, not through a desperate hero lap.
- That confirms the Mustang is a cooperative platform with a usable control window.

### Updated Mustang Classification

The classification from May 26 holds and is now stronger.

- Mustang is not a heavy front-engine trap.
- Mustang is not giving AMG signals.
- Mustang is giving compressed-board competitive signals: pace is available, but the remaining gains are expensive because the board region is tight.

Corrected practical label:

- Mustang = quick-access competitive platform with a sector-3 completion leak

### AMG Comparison Correction

Later on the same day, the Mustang result was compared directly against a fresh AMG Imola leaderboard result:

- Mercedes AMG GT3 Evo: `1:43.911`, `P27/435`
- Percentile: top `93.8%`
- Top `5%` cutoff: `1:43.888`
- Miss to top `5%`: `0.023s`
- Top `2.5%` cutoff: `1:43.493`
- Gap to top `2.5%`: `0.418s`

Direct comparison versus Mustang:

- Mustang: `1:43.478`, `P15/313`, top `95.2%`
- AMG: `1:43.911`, `P27/435`, top `93.8%`
- Raw lap gap: `0.433s` in favor of Mustang

Critical leaderboard-relative correction:

- Mustang top-`2.5%` gap: `0.411s`
- AMG top-`2.5%` gap: `0.418s`
- Mustang top-`1%` gap: `0.694s`
- AMG top-`1%` gap: `0.692s`

Meaning:

- Relative to each board, the final competitive level is almost the same.
- The Mustang is not winning because I collapse in AMG relative to the field.
- The cleaner interpretation is that the AMG board itself is slower by roughly the same amount as my lap delta.
- Therefore the corrected statement is: the Mustang is faster at Imola, but the AMG is not a massive percentile collapse.

### AMG vs Mustang Sector Read

Best valid sectors:

- Mustang: `21.599 / 33.888 / 47.991`
- AMG: `21.590 / 33.850 / 48.471`

Direct delta (AMG minus Mustang):

- `S1`: `-0.009s`
- `S2`: `-0.038s`
- `S3`: `+0.480s`

Interpretation:

- AMG is no longer clearly losing the lap in the first half.
- In this comparison, AMG is actually slightly better in sectors 1 and 2.
- The whole difference appears in sector 3.
- At Imola, sector 3 here means the run from just before Acque Minerali to the finish line.
- In practical corner terms, that means Acque Minerali, Variante Alta, and the Rivazza complex are carrying the full late-lap tax.
- That means the new transferable-technique conclusion is stronger than expected: entry and early-mid phase discipline are now carrying over, but the AMG still fails to cash out the lap late.

### Error-Legibility Finding

The most important new subjective finding today is not raw pace. It is cockpit interpretability.

AMG subjective pattern:

- The car can produce a competitive final lap, but the source of time loss is often unclear while driving.
- A bad lap can feel non-deterministic: the delta turns against me without an obvious local mistake I can name confidently.
- This creates the feeling that the car is speaking, but in a language I do not parse cleanly.

Working term:

- AMG at Imola is a low-legibility platform.

What that means in practice:

- Mustang usually tells me exactly what I did wrong.
- AMG often makes me investigate after the fact.
- The stress cost comes not only from pace access, but from weak cause-and-effect clarity between input, platform response, and delta outcome.

Rivazza 2 was the clearest example reported today:

- delta was healthy on entry,
- line and apex looked correct,
- throttle pickup felt correct,
- no visible rear escape occurred,
- but the delta still flipped by roughly `0.10s` by exit,
- with only a small kerb/platform shake as the possible clue.

Operational interpretation:

- In better-fit cars, errors are legible in driver-input terms.
- In AMG, losses often arrive as platform-response consequences that are harder to decode in real time.
- That makes the car more tiring, more stressful, and more demotivating even when the final leaderboard result is still respectable.

### Mustang Race-Stint Follow-Up

The Mustang was then tested in an offline race at Imola against `95%` AI with a full WEC-style grid.

Mustang race sample (laps `2-26`):

- Best: `1:43.804`
- Median: `1:45.097`
- Avg: `1:45.956`

Raw interpretation:

- The full sample is too dirty to read as pure race pace.
- Traffic/contact contamination hit laps `9`, `18`, `23`, `25`, and `26`.
- Driver-overpush errors hit laps `6`, `7`, `10`, `11`, and `24`.
- So the stint felt messy because it was messy; traffic was a real problem, but it was not the only problem.

Cleaner usable race band:

- Laps used: `2`, `3`, `4`, `5`, `8`, `12`, `13`, `14`, `15`, `16`, `17`, `19`, `20`, `21`, `22`
- Best: `1:43.804`
- Median: `1:44.850`
- Avg: `1:44.729`

Settled race window:

- Laps used: `13`, `14`, `15`, `16`, `17`, `19`, `20`, `22`
- Best: `1:44.612`
- Median: `1:44.874`
- Avg: `1:44.864`

Direct read:

- The Mustang clearly has real race pace, not just hotlap pace.
- Once the stint stabilized, the car sat in a repeatable mid-`1:44` band.
- There is no meaningful tyre-cliff signal here; the main distortions were mistakes and traffic, not tyre collapse.
- The car remains competitive in race context, but it is easier to destabilize than BMW when overpushed through the chicanes.

### Mustang vs BMW and Ferrari in Race Context

Against the current Imola references:

- BMW opening race window (`2-16`): best `1:44.449`, median `1:44.835`, avg `1:44.759`
- Ferrari dry-early reference: best `1:44.529`, median `1:45.003`, avg `1:44.991`
- Mustang usable race band: best `1:43.804`, median `1:44.850`, avg `1:44.729`

Interpretation:

- Mustang and BMW are basically in the same real race-pace band at Imola.
- Mustang did not produce a clean median advantage over BMW; the two cars are effectively level on repeatable race pace here.
- Mustang showed a stronger single-lap peak, but BMW still looks calmer and cheaper when the race gets messy.
- Mustang looks slightly stronger than the current Ferrari dry-early median, but the Ferrari sample lived under harder ELMS-style faster-class traffic, so that is not clean proof of superiority.
- The strongest defensible claim is that Mustang belongs in the same serious race-pace group as BMW and Ferrari, not that it has definitively beaten both.

### What Changed in My Understanding Today

1. Mustang is now confirmed as a real top-`5%` Imola platform, not just a near-cutoff flirtation.
2. The small `0.063s` gain mattered because the local board is compressed; this was meaningful conversion, not cosmetic improvement.
3. The car's remaining weakness is late-lap completion, not basic pace access.
4. The Mustang continues to support the narrower interpretation that the true Imola outlier is AMG, not front-engine architecture in general.
5. The AMG-vs-Mustang comparison corrected an earlier overstatement: relative to each leaderboard, my final competitive level is much closer than the raw lap-time gap suggests.
6. The better description of AMG is no longer "far lower ceiling" but "similar percentile ceiling on a slower board, with much worse access cost."
7. The deepest AMG problem at Imola is now clearer: not just pace access, but low error legibility and weak real-time interpretability.
8. Mustang race testing confirms the car is not just hotlap-friendly; it carries real race pace in a repeatable mid-`1:44` band.
9. Mustang appears to match BMW closely in race pace while remaining more punishable if I overpush the chicanes.
10. The honest Mustang vs Ferrari race comparison remains traffic-adjusted; current data supports same-tier pace, not a clean superiority claim.

### Practical Rule Update

- For Mustang at Imola, stop spending attention on whether the car belongs in the viable group. It does.
- The next useful question is where sector 3 is being wasted and whether that loss comes from caution, line shape, or throttle timing.
- For difficult hotlap platforms, add a separate fit metric beyond raw pace and percentile: error legibility.
- A car that gives unclear loss signals can still be competitively viable, but it will carry extra physical, psychological, and learning cost.
- For Mustang in race trim, separate two failure types before judging the stint: traffic contamination versus self-inflicted chicane overpush.

### Next Analysis Step

1. Compare AMG sector-3 loss corner-by-corner against Mustang, Ferrari, and McLaren references across Acque Minerali, Variante Alta, and the Rivazza complex.
2. Separate AMG Imola evaluation into two layers: leaderboard-relative ceiling versus error-legibility / convergence cost.
3. Run a cleaner matched-context Mustang vs BMW race comparison before declaring a true race-pace winner between those two cars.

## 2026-05-30

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: control-model clarification plus matched-context dry race comparison
- Cars reviewed today: Mercedes AMG GT3 Evo, Ferrari 296 GT3, McLaren 720S GT3, BMW M4 GT3, Ford Mustang GT3
- Goal: identify the real missing cue in the AMG, and compare Ferrari vs McLaren race pace using the last clean pre-backmarker window

### Control-Model Clarification: The Missing AMG Cue

Today clarified the exact entry cue my driving model depends on.

Native rotation sequence:

- release the brake until only a small residual pressure remains,
- ask the car to begin rotating before needing much steering angle,
- hold that small brake pressure for a brief moment while the rear starts to yaw,
- if the rear begins rotating enough, release the brake quickly,
- then let steering take over a car that is already entering.

This is most obvious at:

- Tamburello
- Villeneuve
- Piratella

Critical subjective update:

- A year ago, rear movement under braking felt dangerous.
- Now, if the rear gives no small wiggle or rotation cue at all, the entry feels wrong and uncomfortable.

This sharpened the real AMG problem:

- even at very rearward hotlap brake bias (`44%`), the rear still feels planted and silent,
- the expected entry-rotation cue never arrives,
- so I wait for a cue that never comes,
- that delay causes either late turn-in or overbraking,
- and the corner is already compromised before steering has a fair chance to work.

Important workaround discovery:

- when I released the brake earlier in the AMG without waiting for the cue, the lap worked and produced the `1:43.911`,
- but it felt wrong because it bypassed my normal feedback-based release timing.

Corrected interpretation:

- my native model is feedback-triggered release,
- the AMG workaround is prediction-triggered release,
- that is why the car can still be competitive while feeling alien and expensive.

### Ferrari vs McLaren Race Comparison: Use Laps `2-20`

Today also clarified the correct comparison window for the Ferrari and McLaren dry races.

Reason for the cutoff:

- from lap `21` onward, LMGT3 backmarker overlap began,
- after that point, traffic timing and traffic location on the lap distort pace too heavily,
- overlapping on a straight versus right before Variante Alta can easily swing `0.5-0.7s`.

So the last mostly comparable dry-race window is:

- laps `2-20`

#### Ferrari 296 GT3 (`2-20`)

Raw:

- Best: `1:44.593`
- Median: `1:45.073`
- Avg: `1:45.731`

Removing the obvious junk lap `17` (`1:53.269`):

- Best: `1:44.593`
- Median: `1:45.066`
- Avg: `1:45.312`

#### McLaren 720S GT3 (`2-20`)

Raw:

- Best: `1:44.533`
- Median: `1:44.934`
- Avg: `1:45.200`

Removing the obvious junk lap `11` (`1:49.346`):

- Best: `1:44.533`
- Median: `1:44.933`
- Avg: `1:44.970`

Matched-window conclusion:

- McLaren beat Ferrari by about `0.133s` on median in the clean-ish pre-backmarker window.
- Best-lap difference was only `0.060s`, so the bigger separation is not peak pace but usable race-window pace.
- That makes the McLaren the strongest current matched-context race sample at Imola.

### Ferrari Late-Stint Traffic Clarification

The Ferrari late phase (`21+`) was examined with replay context.

Important traffic notes:

- lap `21`: rhythm broken by traffic
- lap `22`: Variante Alta queue and overlapping backmarkers
- lap `23`: Tamburello snap while trying to regain pace after the traffic interruption
- lap `24`: Piratella inside overlap plus LMP2 traffic
- lap `27`: Rivazza inside overlap

Operational read:

- the late Ferrari phase is too traffic-poisoned to use as a clean tyre-only sample,
- lap `23` was still a driver mistake, but best classified as traffic-triggered overpush rather than a standalone clean-air error,
- laps `25-26` (`1:45.123`, `1:45.110`) prove the baseline pace was still there once the traffic released.

Corrected Ferrari conclusion:

- the full-dry Ferrari did not show a major late-stint tyre collapse,
- the visible late drop was heavily inflated by traffic timing and rhythm disruption,
- the true late dry fade is probably modest rather than catastrophic.

### Updated Race-Pace Read

Current Imola race evidence now points to three separate strengths:

- McLaren = strongest matched clean race pace
- BMW = calmest and cheapest repeatable race platform
- Mustang = very close to BMW on race pace, but more punishable when overpushed through kerb-to-asphalt chicane transitions

Ferrari remains competitive, but in current full-dry race evidence:

- slower than McLaren in the comparable `2-20` window,
- and more timing-sensitive to traffic interruption than the simpler raw pace tables first suggested.

### What Changed in My Understanding Today

1. The AMG problem is now much more precise: the missing piece is not rear grip in general, but the missing rear-rotation cue during brake release.
2. My preferred entry model is not generic trail-braking; it is residual-brake yaw confirmation followed by a quick release handoff to steering.
3. The AMG fast-lap workaround exists, but it requires prediction-triggered release rather than my native feedback-triggered release.
4. Ferrari vs McLaren race pace should only be compared cleanly through laps `2-20`; after that, traffic timing makes the comparison too dirty.
5. In that matched window, McLaren currently beats Ferrari by about `0.13s` on median.
6. The Ferrari late-stint slowdown in the full-dry run was overstated by traffic timing and rhythm disruption.
7. Traffic timing is now a distinct comparison layer, separate from traffic density and separate from raw pace.

### Practical Rule Update

- For AMG, do not keep waiting for the native rear-rotation cue if it is not coming; that delay is itself the mistake.
- For race-stint comparison, separate traffic density from traffic timing and traffic location on the lap.
- After obstructed laps, the next lap should be a rhythm-rebuild lap, not an immediate recovery lap.

### Next Analysis Step

1. Re-run BMW and Mustang in a strict laps-`2-20` comparable dry window if possible.
2. Test whether the AMG prediction-triggered release model can be made repeatable without the same physical and psychological cost.

## 2026-06-05

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: cleanest Ferrari-vs-Mustang race comparison plus multiclass traffic-loss structure
- Cars reviewed today: Ferrari 296 GT3, Ford Mustang GT3
- Goal: compare peak clean race pace, understand Mustang tyre-carry cost, and classify the real cost of the Tosa traffic trap

### Ferrari 296 GT3: Fastest-Ever Clean Race Pace

Today produced the strongest Ferrari race-pace sample so far at Imola.

Raw sample (`2-27`):

- Best: `1:44.430`
- Median: `1:45.118`
- Avg: `1:46.427`

The raw sample is too dirty because of:

- lap `2` warm-up effect (`1:49.866`)
- lap `23` junk traffic event (`2:06.174`)
- several traffic-affected laps in the second half

Best usable Ferrari race window:

- laps `3-8`, `13-20`
- Best: `1:44.430`
- Median: `1:44.889`
- Avg: `1:44.860`

Conservative variant including lap `10` as still usable:

- Median: `1:44.916`
- Avg: `1:44.908`

Direct read:

- This is the strongest Ferrari race pace I have yet produced at Imola.
- The car held a stable high-`1:44.8` to low-`1:44.9` clean band.
- That is a serious race-pace result, not just a one-lap spike.

### Mustang GT3: Stint 1 Pace vs Stint 2 Carried Tyres

Fresh-tyre / first-stint race sample:

- Best usable window: laps `2-8`, `10`, `12-18`, `21`, `23-26`
- Best: `1:44.138`
- Median: `1:44.639`
- Avg: `1:44.696`

Direct comparison versus Ferrari clean race window:

- Ferrari median: `1:44.889`
- Mustang median: `1:44.639`
- Mustang advantage: about `0.250s`

Best-lap comparison:

- Ferrari best: `1:44.430`
- Mustang best: `1:44.138`
- Mustang advantage: `0.292s`

Important conclusion:

- In current clean race evidence, the Mustang still beats the Ferrari on both repeatable median pace and peak race lap.

Stint 2 on the same tyres (no tyre change):

- Ignoring the out-lap effects and the Variante Alta spin lap `52`
- Best: `1:45.162`
- Median: `1:45.620`
- Avg: `1:45.647`

Tyre-carry read:

- Mustang stint-2 median loss versus the best stint-1 window: about `+0.98s`
- That is a major drop, much worse than the light single-stint fade seen in Ferrari or BMW reference windows.
- So the Mustang is very fast on the good tyre window, but much more vulnerable once the set is carried forward.

### Tosa Traffic Trap: Sequence-Kill Loss

Today also clarified one of the worst multiclass scenarios at Imola.

Compression-trap structure:

- just overlapped one LMGT3,
- two more LMGT3 still ahead into Tosa,
- three LMP2 behind closing fast,
- braking point must move earlier for the GT3s ahead,
- but braking early increases prototype threat from behind.

This is not a normal local traffic loss.

Correct interpretation:

- a compromise at Tosa is not just a Tosa loss,
- it poisons Tosa exit speed,
- then hurts the run to Piratella,
- then removes clean overlap chance before Acque Minerali,
- then leaves Rivazza as the last desperate attack point.

Working term:

- sequence-kill traffic loss

Practical magnitude:

- one bad Tosa traffic concession can realistically become a `1.5-2.0s` chain loss across the whole Tosa -> Piratella -> Acque Minerali -> Rivazza sequence.

That means some late-race lap losses are not corner-local mistakes or simple tyre fade.
They are chain-propagation events.

### What Changed in My Understanding Today

1. My strongest-ever Ferrari Imola race pace now sits in a repeatable `1:44.89`-ish clean band, with a best of `1:44.430`.
2. Even against that best Ferrari race sample, the Mustang still comes out faster on clean repeatable race pace by about `0.25s`.
3. The Mustang's real weakness is not only chicane sensitivity; it is also severe pace loss once tyres are reused into a second stint.
4. A bad multiclass event at Tosa should not be treated as a one-corner loss; it can kill the entire middle-to-final sector sequence.
5. Some of the ugliest Imola race laps are better explained as sequence-kill traffic losses than as pure driver error or tyre collapse.

### Practical Rule Update

- For race comparisons, separate fresh-tyre peak pace from carried-tyre pace; some cars change category completely once stint 2 begins.
- At Imola, flag Tosa traffic traps separately from generic traffic because the downstream cost is disproportionately large.
- When Tosa is poisoned by multiclass compression, shift the target from pace to survival and sequence damage limitation.

### Next Analysis Step

1. Run a Ferrari second-stint carried-tyre sample at Imola for a direct tyre-carry comparison against the Mustang.
2. Rebuild the current Imola race map using two axes instead of one: fresh-tyre race pace and carried-tyre race pace.

## 2026-06-06

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: correction of the Ferrari vs Mustang race comparison using the same grid structure
- Cars reviewed today: Ferrari 296 GT3, Ford Mustang GT3
- Goal: replace the old ELMS-vs-WEC mismatch with a direct same-setup full-stint comparison

### Setup Correction

The earlier June 5 Ferrari-vs-Mustang comparison was not fully clean because the race formats were different:

- Ferrari sample: full ELMS-style grid (`21-22` LMP2, `11` LMP3, `13` LMGT3)
- Mustang sample: full WEC-style grid (`18` Hypercars, `18` LMGT3)

That meant the earlier conclusion overstated the Ferrari deficit.

Today a Ferrari 296 GT3 run was completed on the same WEC-style race setup used for the Mustang reference.

### Ferrari vs Mustang: Same-Setup Full-Stint Read

Ferrari full WEC-style first stint (`2-27`):

- Best: `1:44.370`
- Median: `1:44.979`
- Avg: `1:45.255`

Mustang WEC-style first stint (`2-26`):

- Best: `1:44.138`
- Median: `1:44.921`
- Avg: `1:45.067`

Raw full-stint comparison:

- Median gap to Mustang: `0.058s`
- Average gap to Mustang: `0.188s`
- Best-lap gap to Mustang: `0.232s`

Single-worst-lap-cleaned check:

- Ferrari without lap `23`: median `1:44.973`
- Mustang without lap `22`: median `1:44.850`
- Gap: `0.123s`

Corrected conclusion:

- Mustang still comes out ahead.
- But the advantage is now small, not large.
- The honest same-setup full-stint gap is roughly `0.06s` to `0.12s` on median, depending on how strictly the worst single-lap junk is removed.

### What Changed in My Understanding Today

1. The old June 5 Ferrari-vs-Mustang comparison was too harsh because it mixed ELMS and WEC traffic environments.
2. On the same WEC-style race setup, Ferrari and Mustang are much closer than the earlier `0.25s` clean-window comparison suggested.
3. Mustang still holds the edge, but only slightly on full-stint repeatable race pace.
4. Ferrari and Mustang now belong even more clearly in the same real race-pace tier at Imola.

### Practical Rule Update

- Do not promote a cross-car race conclusion to "real" unless the grid structure and faster-class traffic model are matched.
- Keep two separate Ferrari-vs-Mustang reads in mind: clean-window potential and same-setup full-stint race pace.

### Addendum: Stronger Field, Fewer Late Backmarkers

Another important context correction emerged after the same-setup Ferrari rerun.

ELMS-style Ferrari run:

- AI strength: `95%`
- Qualifying gap to the field: about `2.5s`

WEC-style Ferrari run:

- AI strength: `98%`
- Qualifying gap to the field: about `1.3s`

Interpretation:

- In the ELMS run, being much faster than the LMGT3 field meant reaching backmarkers earlier and in greater volume.
- In the WEC run, the stronger field stayed with me longer, so fewer backmarker interactions had accumulated by the late-stint phase.
- That means the WEC Ferrari sample may have had faster individual traffic, but less total late-stint traffic poison.

Corrected practical read:

- stronger field can sometimes produce a cleaner stint if it delays the onset and volume of backmarker overlap,
- so a higher AI percentage does not automatically mean dirtier lap-time context.

### Next Analysis Step

1. Revisit the current Imola race map with the corrected same-setup Ferrari result.
2. Add a same-setup McLaren vs BMW vs Ferrari vs Mustang comparison if matching runs become available.

## 2026-06-07

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: continuation of the June 6 Ferrari vs Mustang race comparison
- Cars reviewed today: Ferrari 296 GT3, Ford Mustang GT3
- Goal: compare both cars specifically on carried tyres in stint 2 with no tyre change

### Carried-Tyre Comparison: Ferrari vs Mustang

The June 6 read established that on the same WEC-style race setup, the Mustang still held a small edge over Ferrari in full first-stint pace.

Today extended that comparison into stint 2 with no tyre change.

#### Ferrari 296 GT3 stint 2

Raw stint 2:

- Best: `1:45.045`
- Median: `1:45.593`
- Avg: `1:46.427`

Removing the obvious spin/contact lap `42`:

- Median: `1:45.575`
- Avg: `1:45.741`

Clean-ish carried-tyre window:

- Best: `1:45.045`
- Median: `1:45.460`
- Avg: `1:45.545`

#### Ford Mustang GT3 stint 2

Raw stint 2:

- Best: `1:45.162`
- Median: `1:45.812`
- Avg: `1:46.481`

Removing the out-lap effect and the Variante Alta spin lap `52`:

- Median: `1:45.723`
- Avg: `1:46.075`

Clean-ish carried-tyre window:

- Best: `1:45.162`
- Median: `1:45.717`
- Avg: `1:46.043`

### Interpretation

Direct read:

- On used tyres, the Ferrari is the more survivable platform.
- Ferrari beats Mustang on best lap, median pace, and average pace in stint 2.
- The clean-ish median gap is about `0.26s` in Ferrari's favor.
- The clean-ish average gap is about `0.50s` in Ferrari's favor.

This creates an important phase split:

- fresh tyres / stint 1: Mustang has the higher race ceiling
- used tyres / stint 2: Ferrari becomes the safer and more sustainable race platform

Corrected model:

- Mustang wins on fresh-tyre pace access and outright race speed
- Ferrari wins once the tyres are carried and the margin for rear-transient mistakes gets smaller

### Why The Order Flips

The likely mechanism is not mysterious.

Ferrari on used tyres:

- still gives the familiar rotation model,
- remains readable in the brake-release phase,
- and lets the lap stay alive even when the peak edge has dulled.

Mustang on used tyres:

- loses more of its rear grip reserve,
- becomes more punishable over kerb-to-asphalt transitions,
- and charges a higher penalty for small chicane or transient mistakes.

That means the Mustang's weakness is not only absolute degradation, but degradation plus sensitivity.

### Electronics Context On Used Tyres

An important missing variable in the Ferrari used-tyre stints was the electronics change.

For stints `2` and `4`, the Ferrari maps were adjusted to:

- lateral TC: `5 -> 6`
- longitudinal TC: `3 -> 4`

Practical effect:

- more confidence to pick up throttle earlier,
- better rear trust in traction-sensitive exits,
- less hesitation in the exact corners where a tired rear would otherwise make the car feel brittle.

Most obvious examples:

- Villeneuve exit
- Piratella exit
- Rivazza exit

Corrected interpretation:

- Ferrari's used-tyre advantage is real,
- but it was not pure passive platform superiority alone,
- it was Ferrari plus the correct degraded-tyre electronics support.

That matters because it turns the result from a vague preference into an actionable rule:

- the Ferrari remains highly survivable on old tyres,
- and the right TC increase helps preserve that survivability by protecting throttle confidence.

### What Changed in My Understanding Today

1. Ferrari and Mustang should not be ranked on one single Imola race axis.
2. Mustang still leads on fresh-tyre race pace.
3. Ferrari clearly leads on carried-tyre survivability.
4. The phase of the stint changes which car is the better platform.
5. What looked like a simple Ferrari-vs-Mustang pace question is really a two-phase platform question.
6. Part of Ferrari's used-tyre success came from good in-stint electronics adaptation, not tyre behavior alone.

### Practical Rule Update

- For Imola race comparison, separate fresh-tyre pace from carried-tyre pace before declaring one car better overall.
- Treat Mustang's second-stint behavior as a specific weakness to monitor whenever tyres are reused.
- Treat Ferrari's used-tyre stability as a real strategic advantage, not just a consolation trait.
- On the Ferrari, consider small TC increases as a valid used-tyre survival tool rather than a defeatist compromise.

### Addendum: Attacking Car vs Enduring Car

An additional clarification emerged from comparing the subjective feel of both cars across the two stints.

Mustang on fresh tyres:

- can reach `1:44.1x` race laps much more naturally,
- gives a higher first-stint cashout,
- and accesses its peak race speed without needing Ferrari-level overreach.

Ferrari on fresh tyres:

- can still produce serious race pace,
- but the very fast laps feel more expensive and closer to quasi-quali effort even on race fuel.

Corrected shorthand:

- Mustang = attacking race car
- Ferrari = enduring race car

Meaning:

- Mustang is the better platform when the tyre is alive and the goal is to cash out first-stint pace.
- Ferrari is the better platform when the tyre is tired and the goal is to keep the stint alive without the platform turning brittle.

- Ferrari's enduring-car advantage is strongest when the electronics are also moved into the more protective used-tyre window.

### Continuation: Ferrari Stints 3 and 4

The race was then continued with:

- stint `3`: new tyres, but more sporadic traffic
- stint `4`: no tyre change, only refuel to about `66%` because the race was ending
- stints `3` and `4` were driven back-to-back, so fatigue became part of the read

#### Stint 3: Tyre Reset and Pace Reactivation

Raw stint `3` (`58-83`):

- Best: `1:44.377`
- Median: `1:45.171`
- Avg: `1:45.678`

Raw numbers are inflated by:

- out-lap effect at `58`
- major disruption/spin event at lap `65`
- additional sporadic traffic laps

Clean-ish stint-3 window:

- Best: `1:44.377`
- Median: `1:44.854`
- Avg: `1:45.092`

Late strong phase of stint `3`:

- laps `71-83`
- Median: `1:44.792`
- Avg: `1:44.854`

Important correction:

- lap `62` (`1:44.377`) already proved the pace was there early in the stint
- but the pace did not stay uninterrupted because laps `63-70` were broken by traffic and the lap `65` spin
- so lap `62` is better read as pace proof, while lap `71` is the real pace stabilization point

Lap `65` classification:

- attempted LMGT3 overlap around Rivazza 1 from the outside,
- LMGT3 defended inside,
- Hypercar pressure existed from behind,
- contact occurred and the Ferrari spun

Best label:

- high-risk overlap conflict under prototype pressure

Most important positive:

- after the spin, emotional recovery mode did not take over
- the stint was rejoined cleanly enough that pace later stabilized again

#### Stint 4: Used Tyres, Reduced Fuel, Still Stable

Raw stint `4` (`86-101`):

- Best: `1:44.938`
- Median: `1:45.393`
- Avg: `1:45.699`

Removing the worst obvious outlier:

- Median: `1:45.382`
- Avg: `1:45.517`

Clean-ish stint-4 window:

- Best: `1:44.938`
- Median: `1:45.336`
- Avg: `1:45.319`

Direct comparison versus stint `3` clean-ish pace:

- stint `3` median: `1:44.854`
- stint `4` median: `1:45.336`
- carried-tyre loss: about `+0.482s`

Interpretation:

- the Ferrari slowed, but in a very normal and survivable way
- this is a far smaller loss than the Mustang's carried-tyre second-stint drop
- reduced fuel and tyre age partially offset each other, while fatigue likely added back some cost

#### Training Value: Deliberate Tyre Constraint

This was the first time only `2` tyre sets were used for a `3h` race despite having about `4.5` sets available.

That means the session should be read not just as a race result, but as deliberate skill training in:

- carried-tyre platform management
- electronics adaptation
- strategic tyre-use math
- emotional containment after bad traffic events
- maintaining pace after a stint has already been compromised

Stint-4 strategic math:

- if the used-tyre pace loss is about `+0.3s/lap` over `16` laps, that is roughly `4.8s`
- if a tyre change costs about `12s`, staying out is still the correct strategic call

So the Ferrari was not just surviving stint `4`; it was making the reduced-tyre strategy mathematically correct.

### Next Analysis Step

1. Rebuild the current Imola race map using two separate rankings: fresh-tyre pace and carried-tyre pace.
2. Check whether McLaren behaves more like Ferrari or Mustang in a no-tyre-change second stint.

## 2026-06-08

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Scope: Mustang stint-2 reassessment after applying degraded-tyre setup corrections
- Car focus: Ford Mustang GT3
- Goal: determine why the second Mustang carried-tyre stint improved so much versus the earlier run

### New Mustang Result: Better Second-Stint Pace

The new Mustang run showed a large improvement in stint `2` pace retention.

Fresh-tyre stint `1` (clean-ish):

- Best: `1:44.348`
- Median: `1:44.630`
- Avg: `1:44.664`

Used-tyre stint `2` (clean-ish):

- Best: `1:44.632`
- Median: `1:45.335`
- Avg: `1:45.241`

Compared with the earlier Mustang carried-tyre reference:

- old clean-ish stint `2` median: `1:45.717`
- new clean-ish stint `2` median: `1:45.335`
- improvement: about `0.382s`

Direct read:

- the biggest gain was not on fresh tyres,
- the biggest gain was learning how to keep the Mustang alive once the tyres were already used.

### What Changed: BB and TC Corrections

Two important changes were made for the Mustang used-tyre phase:

- brake bias: `47 -> 46`
- lateral TC: `5 -> 7`

What the rearward BB did:

- restored entry rotation,
- reduced the aged-front reluctance,
- and helped prevent the car from becoming too front-safe as the stint aged.

What the higher lateral TC did:

- increased rear confidence on loaded exits,
- reduced hesitation in traction-sensitive sway/reload zones,
- and made earlier throttle pickup safer at:
  - Villeneuve exit
  - Piratella exit
  - Tamburello exit

### Why Higher TC Made The Car Faster

The important lesson is that higher TC did not make the car faster by magic.
It made the car faster by improving confidence.

In this case, lower TC may have been better on paper, but worse in practice because it caused:

- more hesitation,
- later throttle pickup,
- less trust in the rear on reload,
- and smaller exits.

So the real chain was:

- more support -> more trust -> earlier usable throttle -> faster exits -> better stint pace

Corrected interpretation:

- on aged Mustang tyres, the fastest map was not the least interventionist one,
- it was the map that gave enough rear support to stop the driver from second-guessing the car.

### Ferrari vs Mustang Used-Tyre Read: Updated

This newer Mustang stint `2` changes the old Ferrari advantage story.

Ferrari clean-ish carried-tyre median:

- `1:45.460`

New Mustang clean-ish carried-tyre median:

- `1:45.335`

Meaning:

- Ferrari still looks like the more naturally survivable used-tyre platform.
- But with the correct BB and TC corrections, the Mustang can now match that phase much more closely and may even edge it slightly on delivered pace.

So the refined split is:

- Ferrari = easier enduring platform
- Mustang = no longer clearly worse on used-tyre pace once managed correctly

### What Changed in My Understanding Today

1. The biggest recent Mustang development was not fresh-tyre pace, but second-stint management.
2. Rearward BB on worn tyres was a real entry-rotation fix, not just a feel preference.
3. Higher lateral TC can be faster when the limiting factor is confidence rather than raw intervention cost.
4. The Mustang's carried-tyre weakness is manageable if the platform is re-centered correctly.
5. Ferrari still feels more naturally survivable, but the delivered pace gap on used tyres is now much smaller than before.

### Practical Rule Update

- On aged tyres, do not assume lower TC is always faster; first ask whether hesitation is the real limiter.
- For front-engine cars on worn tyres, use BB and TC together: BB to restore entry rotation, TC to preserve exit trust.
- Separate "natural survivability" from "delivered pace after adaptation" when judging old-tyre platforms.

### Next Analysis Step

1. Test whether the same BB/TC logic also improves the Mustang late in stint `1`, not just in stint `2`.
2. Compare whether McLaren or BMW respond more like Ferrari or Mustang to this same worn-tyre support logic.

## 2026-06-10

### Session Context

- Track: Spa-Francorchamps
- Cars reviewed: Ford Mustang LMGT3, Ferrari 296 LMGT3
- Driver tag: `oldark.`
- Goal: re-anchor current Spa fit against the latest leaderboard state and the current LMU BOP

### Mustang Spa Read

Current Mustang leaderboard result:

- Ford Mustang LMGT3: `2:19.457`, `P23/592`
- Percentile: top `96.1%`
- Gap to top `5%`: about `0.150s`
- Gap to top `10%`: about `0.544s`

Sector read:

- `S1 37.946` is near top-`5%` pace
- `S2 62.473` is the main leak
- `S3 39.038` is excellent

Direct read:

- The Mustang is still a viable Spa platform.
- The loss is concentrated in the middle sector, not in the opening or finishing segments.
- This matches the earlier Spa note that the main work is in the loaded middle sequence after Kemmel, not at Blanchimont or the Bus Stop.

### Ferrari Spa Read

Current Ferrari leaderboard result:

- Ferrari 296 LMGT3: `2:19.635`, `P23/592`
- Percentile: top `96.1%`
- Gap to top `5%`: about `0.150s`
- Gap to top `10%`: about `0.544s`

Sector read:

- `S1 37.804` is strong
- `S2 62.444` is strong
- `S3 39.387` is the weak point in the final comparison

Direct read:

- Ferrari remains strong, but the Mustang currently has the edge.
- The gap is not a collapse; it is a small same-tier separation.

### Cross-Car Conclusion

Current Spa conclusion:

- Mustang is now the current Spa reference, not the old Ferrari hotlap.
- Ferrari is still competitive, but the old Spa Ferrari benchmark is historical only.
- The present gap is small enough to keep both cars in the same serious pace tier.

### BOP Context

Current Spa LMU BOP reinforces the shift:

- Mustang LMGT3: `1475 kg`, `711 MJ`, `0.0%` power delta, rear wing range `0.0-7.0`
- Ferrari 296 LMGT3: `1477 kg`, `672 MJ`, `0.0%` power delta, rear wing range `0.6-4.5`

Interpretation:

- The Mustang has a wider usable aero window and more energy allowance.
- Power curve staging is flat for both cars at Spa (`Stage 1` and `Stage 2` both at `200 kph`, `0.0%` delta on Mustang).
- This makes the Mustang the more adaptable current Spa package in my hands.

### Practice Signal

98% AI practice note:

- Augusto Farfus in the BMW M4 GT3 was only `0.3s` behind in a practice session.

Read:

- That is a strong pro-adjacent signal.
- It does not equal a direct leaderboard comparison, but it confirms the Mustang pace is real.

### BMW Spa Read

Current BMW leaderboard result:

- BMW M4 LMGT3: `2:19.745`, `P40/989`
- Percentile: top `~95%`

Sector read:

- `S1 37.685` is excellent
- `S2 62.930` is the main loss
- `S3 39.130` is not the main problem

Direct read:

- The BMW is not failing outright; it is losing the lap in the middle.
- That matches the feeling of the car wanting to go straight and resisting rotation.
- The lap is there, but it needs a more committed entry and more brake-led rotation than the Mustang.

### Baldwin Match

James Baldwin’s BMW vs McLaren description matches my experience:

- BMW = stable entry, understeery mid-corner, strong straight-line/high-speed/bump car
- BMW needs harder entry and more trail-brake rotation
- McLaren-style slow-in/rotate/coast is not the BMW’s natural solution

Interpretation for my driving:

- The BMW is not asking for patience in the middle of the corner.
- It is asking for a harder attack on entry and a shorter coasting phase.
- If I drive it like a mid-engine car, it will feel like it just wants to go straight.

### What Changed in My Understanding Today

1. The Mustang is now my current Spa reference car.
2. Ferrari used to be the Spa benchmark, but that comparison is historical now.
3. The Mustang’s Spa weakness is mainly middle-sector completion, not entry or finish.
4. Current BOP supports the Mustang as a strong, flexible Spa platform.
5. The pro-pace reference against Farfus suggests the current Mustang pace is legitimately serious, not a board artifact.
6. BMW’s Spa weakness is rotation authority, not raw stability, and Baldwin’s explanation matches my own feel.

## 2026-06-11

### Session Context

- Track: Spa-Francorchamps
- Cars reviewed: Aston Martin Vantage GT3, Mercedes-AMG GT3
- Driver tag: `oldark.`
- Goal: place the Aston and Mercedes against the current Mustang, Ferrari, and BMW Spa references

### Aston Spa Read

Current Aston leaderboard result:

- Aston Martin Vantage GT3: `2:19.850`, `P17/343`
- Percentile: top `~95%`

Sector read:

- `S1 37.887` is strong
- `S2 62.969` is the main leak
- `S3 38.994` is fine

Direct read:

- The Aston is genuinely competitive at Spa, but it is not the cleanest match for my current reference pace.
- It sits between the Mustang and BMW on my feel: better than the BMW for certainty, less complete than the Mustang in sector 2.
- It confirms the Spa picture is not just a single-car story.

### Mercedes Spa Read

Current Mercedes leaderboard result:

- Mercedes-AMG GT3: `2:19.901`, `P28/656`
- Percentile: top `~95.7%`
- Gap to top `5%`: about `0.152s`

Sector read:

- `S1 37.913` is right on the top-`5%` line
- `S2 62.637` is the main leak, but only slightly outside top `5%`
- `S3 39.351` is also basically top-`5%` pace

Direct read:

- The Mercedes is a balanced Spa car in my hands rather than a spiky one.
- It does not have a single disastrous sector; the whole lap sits near the top-`5%` cut.
- Compared with the Aston, it is slightly slower on raw time but stronger on board density context.

### What Changed in My Understanding Today

1. The Aston is viable at Spa and not just a niche alternative.
2. The Mercedes is also viable at Spa and reads as a balanced top-`5%` car rather than a volatile one.
3. Aston and Mercedes both support the idea that the current Spa picture is broader than a simple front-engine versus mid-engine split.
4. The Mustang still holds as my current reference because it remains the cleanest complete match, especially through the middle of the lap.

## 2026-06-12

### Session Context

- Track: Spa-Francorchamps
- Car: Ferrari 296 GT3
- Session type: race simulation against `98%` AI, full ELMS grid
- Grid mix: `21` LMP2, `10` LMP3, `13` LMGT3
- Driver tag: `oldark.`
- Goal: re-check Ferrari Spa race pace in a full multiclass context

### Main Result

The surprising part today was not one single lap. It was how often sub-`2:21` pace kept appearing in a real race run.

Current race sample:

- Stint `1` best: `2:20.289`
- Stint `1` median: `2:20.855`
- Stint `2` best: `2:20.768`
- Stint `2` median: `2:21.431`

Important race context:

- No tyre change between stints
- No meaningful rest between stints apart from pitlane time and the stop-go penalty

Direct read:

- Ferrari Spa race pace is stronger than I had mentally updated for.
- Sub-`2:21` is no longer a rare peak lap in race trim; it is part of the usable pace window.
- The pace survived traffic, used tyres, and continuous physical carryover.

### Comparison with the Previous Spa Ferrari Race

April reference using the same race setup:

- Tyres were changed between stint `1` and stint `2`
- Stint `1` cleaned median: `2:21.221`
- Stint `2` cleaned median: `2:21.197`

Today:

- Stint `1` median improved to `2:20.855`
- Stint `2` median was `2:21.431` despite no tyre change and no real reset

Interpretation:

- Current stint `1` is clearly stronger than the April reference.
- Current stint `2` is only slightly slower than the old tyre-changed reference, which is a very good sign.
- That makes today more meaningful than the older race, not less.

### What Changed in My Understanding Today

1. Ferrari is not just my Spa hotlap car; it is now a real Spa race platform for me.
2. My Ferrari Spa pace floor is stronger than I had assumed, because low-`2:21s` and sub-`2:21s` now appear repeatedly in race trim.
3. The current pace is durable: it survived used tyres, multiclass traffic, and no proper recovery break between stints.
4. The biggest surprise is not the best lap itself, but how normal that pace band has started to feel in the middle of a race run.

## 2026-06-16

### Session Context

- Track: Spa-Francorchamps
- Cars reviewed: Ferrari 296 GT3, Corvette Z06 GT3R, Mercedes-AMG GT3
- Session type: race simulations against `98%` AI, full ELMS grid
- Track temp: `21°C` (hotter than the June 12-13 `15°C` baseline)
- Driver tag: `oldark.`
- Goal: validate Ferrari race pace consistency, debut the Corvette in race trim, and confirm the AMG race-cost hypothesis

### Ferrari 296 GT3: Pace Still Climbing

Today's Ferrari result against the same race setup:

- Best: `2:20.288`
- Clean median (excluding LMP2 windows at laps `8-9`, `16-19`): `2:20.817`

Comparison against the June 12 reference:

- June 12 best: `2:20.289` — today's best is identical within `1 ms`
- June 12 median: `2:20.855` — today's median is `0.038s` faster

This happened on a `21°C` track vs the June 12 `15°C` baseline, with additional restraint because family was sleeping.

Direct read:

- The Ferrari Spa race ceiling is now locked in. Best laps across June 12 and today are essentially the same number.
- The median continues to improve even on a hotter, grippier track.
- Recovery after LMP2 windows was clean: laps `10` and `20` immediately after traffic were `2:20.536` and `2:20.594`.
- Three data points now confirm the climb: April `2:21.221` → June 12 `2:20.855` → today `2:20.817`. Gain of `0.404s` from April.

### Corvette Z06 GT3R: Fastest Spa Race Median Today

The Corvette is mid-engine, not front-engine as I had briefly misremembered. First serious Corvette Spa race stint:

- Best: `2:20.297`
- Clean median (excluding same LMP2 windows): `2:20.697`

Direct comparison against Ferrari today:

- Corvette is `0.120s` faster on clean median
- Best laps within `0.009s` of each other
- Recovery after traffic was strong: `2:20.536` and `2:20.594`

Direct read:

- The Corvette just produced my fastest Spa race median of the day.
- The mid-engine dance works in full race trim, not just in qualifying.
- The Corvette now belongs as a real second Spa race platform alongside the Ferrari.

### Mercedes-AMG GT3: The Race-Cost Hypothesis Confirmed

The AMG was tested in the same race format. The result validated every concern from the last two months.

Race stats:

- Best: `2:20.856`
- Clean median: `2:21.173`
- Only `4/13` race laps were under `2:21.000`

Comparison against Ferrari and Corvette today:

- AMG best is `0.568s` slower than Ferrari best
- AMG median is `0.356s` slower than Ferrari median, `0.476s` slower than Corvette median

But the stopwatch gap is not the real story.

Race-margin cost:

- In Ferrari and Corvette, the gap to P2 AI was `12-14s` after `10` laps.
- In the AMG, the gap was only `6-7s` by lap `9`.
- That is a `0.5-0.7s` handicap per lap in net race advantage compounding over a stint.

The chain that makes the AMG dangerous rather than just slower:

1. Natural race pace is `0.26s/lap` slower than Ferrari
2. AI starts pulling ahead — the gap shrinks from `12s` to `6s`
3. I feel pressure to match pace
4. Overpush narrows an already-narrow control window
5. LMP2 traffic arrives at exactly the wrong moment
6. The window collapses — crash or spin

I stopped the AMG race at lap `9` because overpushing during the LMP2 catch-up window sent me off.

### Spa S2: The Missing Sector

During the AMG race, I noticed:

- I never got a single purple sector in `S2`
- The `98%` AI caught me by `0.1-0.2s` from No Name to Stavelot exit
- This is the heart of the Les Combes → Pouhon → Fagnes → Stavelot chain

The specific problem is clearer now:

- Imola front-engine weakness is brake-phase (rotation married to deceleration)
- Spa front-engine weakness is coast-phase (rotation demanded long after brake release)
- Pouhon, Fagnes, and Stavelot are long-radius or flick corners where coasting kills the car
- James Baldwin was right: no time for coasting in front-engine cars

### Core Insight: Dance vs Brute Force

The feel distinction between car families is now precise:

- Ferrari and Corvette: I lead, the car follows, there is rhythm — a conversation
- AMG at Spa `S2`: I command, the car must obey, there is no rhythm — a monologue

The dance works because the car speaks back. Brute force works but is tiring, less repeatable, and feels unnatural to a rotation-led driver whose entire model depends on reading the car's response.

### Hotter Track Confirmation

Track `21°C` vs baseline `15°C` did not meaningfully hurt pace. Ferrari still improved its median. The Corvette produced its fastest race stint. This suggests my Spa pace is now robust across a usable temperature range, not fragile to small condition changes.

### What Changed in My Understanding Today

1. Ferrari Spa race pace is still climbing, not settling — the median improved again on a hotter track.
2. The Corvette Z06 GT3R is not just a qualifying car; it is a real Spa race platform that was actually faster than the Ferrari today.
3. The AMG race-cost hypothesis is no longer a theory: the car forces overpush, the overpush collides with traffic, and the stint ends in a crash.
4. The AMG's real problem is not just raw pace — it is that the car demands `100%` effort for a result that Ferrari gives at `95%`.
5. Baldwin's "no coasting" rule is correct and now confirmed by my own data: front-engine cars at Spa `S2` lose time the moment you wait for a rotation cue that never arrives.
6. The car-family split is now best described as dance (Ferrari, Corvette) vs brute force (AMG at Spa), with Mustang/BMW/Aston sitting in between.
7. Spa race pace is robust to track temperature variation within the `15-21°C` range.

## 2026-06-21

### Session Context

**Context:** Mercedes-AMG Motorsport Virtual Championship (AMG VC) Season 02 — LMU Path, Hot Lap qualification phase. Entered at wife's request (Mercedes-AMG fan). Target: Division 2 raffle slot.

**Track:** Circuit de Spa-Francorchamps
**Car:** Mercedes-AMG GT3 (LMGT3), fixed setup
**Condition:** High grip, ~31°C track temp
**Best lap:** 2:20.293 (improved from 2:20.436 previous session)
**Lap count:** 21+ laps across sessions

---

### Setup Adaptation — Fixed Setup Constraints

Default AMG VC fixed setup sat completely outside my natural operating window. Key compensations applied through in-race adjustable parameters only:

| Parameter | Default | My Setting | Reason |
|---|---|---|---|
| Brake Bias | 50.5% | 46.5% | Unlock entry rotation — default produces chronic understeer |
| Brake Pressure | ~95% | 92% | Manage front saturation with 45kg brake cap |
| TC | 5 | 1 | Car completing corners properly now, TC intervention unnecessary |
| TC Cut | 5 | 1 | Same as above |
| TC Slip Angle | 5 | 2 | Reduce intrusion during rotation phase |
| Wheel Range | 540° | 380° | Reduce physical lock requirement at Bruxelles, keep hands in control zone |

**Diff preload** is fixed at 90Nm vs my usual 40Nm open setup preference. Compensated via steering lock reduction — snappier ratio means less hand travel needed to generate yaw that the locked diff refuses to provide naturally. Net effect: front axle does the rotation work that diff assistance would normally contribute.

**Bruxelles specifically:** At 540° range, full lock entry required wrists near physical limit on Playseat Challenge against R9 FFB resistance. At 380°, same corner now sits at ~120-130° of hand travel. Combined with trail brake for yaw generation — car is pointed before max lock is needed.

**Exit behaviour:** Smooth throttle application from mid-engine background transfers cleanly. AMG's planted rear, which costs rotation on entry, becomes cooperative under power. The same rear stability that frustrates entry phase rewards clean progressive throttle on exit.

---

### Technique Translation Notes

The AMG inverts my natural technique loop almost entirely:

- **Mid-engine default:** Load brake → weight transfers forward → rear lightens → car rotates → release → rear settles → throttle
- **AMG reality:** Car doesn't rotate through brake release. Needs steering commitment first, then power to drive rear out. Front-heavy, stable platform by design.

Every corner entry requires fighting muscle memory built across Ferrari, McLaren, Corvette sessions. Not a skill gap — a translation problem. Translation problems are harder because they live below conscious thought level.

**Convergence cost:** High. Took many laps to find 0.143s improvement in final session. Consistent with AMG's pattern from Imola testing — narrow operating window means final tenths require disproportionate lap investment.

**Current assessment:** 2:20.293 feels like extractable ceiling on this platform given constraints (45kg brake cap, fixed setup, 90Nm diff, Playseat Challenge geometry).

---

### Field Context — AMG VC LMU Leaderboard (Snapshot: June 19, 2026)

**My position:** P25/49 valid entries — 2:20.436 at time of snapshot (since improved to 2:20.293, result pending update)

**Field structure:**
- Top 5 within 0.481s of each other (2:18.828–2:19.309) — elite cluster
- P6–P24: 18 drivers in 1.072s window — densest zone, I sit at bottom edge
- P36 cut (Division 1 boundary): 2:21.496 — 1.060s buffer below me
- Division 2 raffle: comfortably within range

**Confirmed esports professionals in field:**
- **P1 Mikhail Statsenko** — Virtus.pro, Logitech G Challenge 2021 champion, SRO Esports Sprint EU 2023 runner-up, 40 SimGrid starts
- **P3 Tobias Sievert** — 15 y/o esports driver for Referox/XClusive Esports, LFM Pro competitor, ONID ELMS participant
- **P12 Christ Tiansen** — Indonesian competitive sim racer, Toyota Gazoo Racing GT Cup Indonesia, active SimGrid/Studio-397

This is not a fan competition. Manufacturer-branded events attract professional and semi-professional esports drivers specifically. The 1.6s gap to P1 is a professional ceiling, not a training gap.

**Strategic target:** Division 2 raffle. No attempt to chase Division 1 — fixed setup removes key compensatory levers, and sprint format (Race Days 2, 3, 6 are 2x20min) partially neutralises tyre management advantage.

---

### Sim Cafe Session — June 20, 2026

**Venue:** Local sim racing cafe
**Hardware:** Simagic Alpha Mini 9Nm, Simagic GT Neo wheel, SimJack pedals (70-80kg brake), triple monitor, solid rig
**Duration:** ~1 hour
**Best lap:** 2:20.8

**Key finding:** Slower than home rig despite objectively superior hardware. Sub 2:21 achieved in under 1 hour on completely unfamiliar setup.

**Interpretation:** Deep hardware-specific adaptation to home rig (R9 FFB character, 45kg brake calibration, Playseat geometry) means transplanting to better hardware produces a regression in the short term. Muscle memory is calibrated to constraints, not to ideal hardware. Estimate 3-4 additional hours to optimise to 2:19.8–2:20.1 range on cafe hardware — consistent with standard convergence curve extended 1.5x for unfamiliar platform.

**Implication:** Transferable technique foundation is solid — the rapid sub-2:21 adaptation confirms this. Home rig ceiling is real and hardware-specific, not technique-limited.

---

### Hardware Notes

Current rig: Moza R9, SRP Lite load cell (45kg cap), Playseat Challenge, Moza KS wheel (primary), ultrawide + secondary monitor. Air-conditioned room.

Wheel collection: Moza KS, PXN GT One, DIY Arduino wheel (self-coded firmware, self-soldered, outsourced frame + 3D printed enclosures), second DIY (locally sourced), Moza ES with formula rim.

## 2026-06-29

**Context:** Mercedes-AMG Motorsport Virtual Championship (AMG VC) Season 02 — LMU Path, Hot Lap qualification phase. Continued practice despite "ceiling" assessment from June 21 session — driven by curiosity and educational purpose, not competitive necessity.

**Track:** Circuit de Spa-Francorchamps
**Car:** Mercedes-AMG GT3 (LMGT3), fixed setup
**Condition:** 0% rain, 28°C ambient, 33°C track temp
**Best lap:** 2:20.097 (improved from 2:20.294 — previous best)
**Total lap count to date:** 85+ laps across all AMG sessions

---

### Leaderboard Status (June 29, 2026)

**Position:** ~P57/127 valid entries (leaderboard delayed 1 day, actual position pending update)
**Division 1 cut:** P36 — Mikołaj Komasa at 2:19.594
**Buffer to Division 1:** +0.503s ✅ — safe, no hotlap anxiety required
**Strategic status:** Stop hotlapping. Stay in raffle pool. Confirm Discord by August 1st at 04:59 AM WIB.

**Field growth:** 127 valid entries (up from 95 nine days ago). Raffle pool now 91 drivers for 72 slots — approximately 78% draw probability per split. First time oversubscribed.

**Indonesian standings:**

| 🇮🇩 Rank | Global | Driver | Time |
|---|---|---|---|
| 1 | P6 | Christ Tiansen | 2:18.832 |
| 2 | ~P57 | Karol Danutama | 2:20.097 |
| 3 | P65 | Fathur Rahman | 2:20.533 |
| 4 | P100 | Joshua Ivan Mulyono | 2:22.238 |
| 5 | P104 | Ilham Al-Farisi | 2:22.623 |

---

### Key Discovery — No Name Corner: Gear Selection

**The finding:** Staying in 3rd gear through No Name (and not downshifting to 2nd at Pouhon) unlocked 0.150s+ in SQ5 alone. Simple gear selection change produced disproportionate time gain.

**Why it worked — the cascade mechanism:**

Downshifting to 2nd at No Name triggered a six-step cascade:

1. **RPM overshoot** — 6676 RPM vs reference 5657 RPM (+1019 RPM)
2. **Engine braking excess** — higher RPM = more engine braking resistance on N/A engine
3. **Diff amplification** — 90Nm locked diff transmits engine braking spike rigidly to both rear wheels with zero absorption
4. **Brake compensation** — foot reacts to unexpected deceleration with excess pressure (49.15% vs reference 3.06%)
5. **Entry speed loss** — combined deceleration scrubs 8 km/h (136 km/h vs reference 144 km/h)
6. **Line compromise** — 15% excess steering angle, late apex, exit 6m behind reference

**Staying in 3rd reversed the entire cascade simultaneously:**
- RPM matched reference (5292 vs 5657 — close, not perfect)
- Engine braking normalized
- Diff undisturbed
- Brake peak dropped to 26.75%
- Entry speed maintained at 136 km/h
- Steering angle reduced 15%
- Exit moved 4m earlier vs previous lap

**Telemetry confirmation (Coach Dave Delta+):**

| Metric | Previous (2:20.294) | Today (2:20.097) | Reference |
|---|---|---|---|
| SQ5 delta | +0.225s | +0.075s | 0.000s |
| Gear at No Name | 2nd | 3rd | 3rd |
| RPM | 6676 | 5292 | 5657 |
| Brake peak | 49.15% | 26.75% | 3.06% |
| Entry speed | 135.2 km/h | 136.0 km/h | 144.0 km/h |
| Steering vs ref | +13% | +15% | baseline |
| Exit position | 6m after ref | 2m before ref | baseline |

---

### Root Cause Analysis — Why This Was Masked on Ferrari

The lazy late downshift habit existed on Ferrari, McLaren, Corvette for months without consequence. Three simultaneous masking mechanisms:

**Mask 1 — Low diff preload (40Nm vs AMG 90Nm):**
Ferrari's diff partially slips internally to absorb the RPM overshoot torque spike. The spike is attenuated before reaching the contact patches. The cascade breaks at Step 2 — diff never amplifies it.

**Mask 2 — Twin turbo lag:**
Ferrari's twin turbo creates a brief window between clutch re-engagement and torque arrival. The drivetrain settles before boost builds. The AMG's N/A engine delivers torque instantly on clutch re-engagement — no settling window, no buffer.

**Mask 3 — Mid-engine weight distribution:**
Ferrari's balanced mass centroid means the rear doesn't lighten as dramatically under braking. More rear grip budget available. The diff spike is a smaller percentage of available traction and gets absorbed without overwhelming the contact patch.

**All three masks simultaneously active on Ferrari = cascade never gets past Step 2.**

**Implication for Ferrari pace:** The same lazy downshift habit is almost certainly present on Ferrari laps but invisible. Fixing downshift timing on Ferrari should unlock 0.2-0.3s that has been hidden by the car's forgiveness. CDA P24 (2:19.635) may not be the actual ceiling.

---

### Diff Preload vs Downshift — The Physics

High diff preload amplifies every drivetrain input and transmits it directly to contact patches with no internal absorption. The relationship:

- **Low preload (40Nm):** Diff slips partially under torque spike → energy absorbed internally → tyre sees attenuated impulse → chassis smooth
- **High preload (90Nm):** Diff rigid under torque spike → full energy transmitted → both tyres see full simultaneous impulse → chassis reacts harshly

Under lateral load (mid-corner), the tyre friction circle is already near capacity for cornering. Any additional longitudinal demand from a diff torque spike exceeds the available budget — either understeer or oversteer results depending on exact timing and load state.

**The downshift timing principle:**
Complete downshift while mostly straight (low lateral load) = full grip budget available to absorb longitudinal impulse = neutral chassis response.
Complete downshift mid-corner (high lateral load) = minimal grip budget remaining = impulse exceeds budget = chassis disturbance.

---

### Technique Habit Discovered — Late Downshift Pattern

Natural downshift timing derived from Ferrari/Corvette background: very late, close to apex, sometimes simultaneous with initial throttle application on exit.

This habit was **functionally correct on turbocharged mid-engine cars** because:
- Turbo lag buffered the exit torque spike
- Low diff preload absorbed the entry/mid-corner spike
- Mid-engine grip budget accommodated the residual disturbance

The same habit is **actively harmful on the AMG** because all three buffers are absent.

**Correction applied:** Stay in 3rd at No Name and Pouhon rather than downshifting to 2nd. Eliminates the problematic input entirely rather than attempting to retime it. Appropriate for current hardware and technique stage — Playseat Challenge geometry makes early heel-toe downshifts difficult to execute consistently.

**Future work:** When returning to Ferrari, test early downshift timing (complete before lateral load builds) vs current late habit. Expected gain: 0.2-0.3s based on cascade analysis.

---

### Remaining Gap Analysis — No Name

Current gap to reference at No Name:
- Entry speed: 136 km/h vs reference 144 km/h — **8 km/h deficit**
- Braking point: 7m earlier than reference
- Gear: matched ✅
- Brake pressure: normalized ✅

**Next target:** Brake 3-4m later, carry 2-3 km/h more entry speed. Estimated gain: ~0.05-0.075s in SQ5.

---

### Broader Insight — Forgiving Cars Hide Technique Ceilings

A forgiving car doesn't just help slow drivers go faster. It prevents fast drivers from discovering their technique ceiling.

Ferrari's combination of low diff preload, turbo lag, and mid-engine balance was masking a fundamental downshift timing flaw for months. The flaw was invisible because the car absorbed every consequence before it produced feedback.

The AMG removed all three masks simultaneously. Every imprecise downshift was immediately punished. The car was brutally honest where Ferrari was kindly dishonest.

**The AMG VC was not just a competition. It was the most effective diagnostic tool I've used in 14 years of sim racing — applied involuntarily, at midnight, against Virtus.pro professionals, because my wife likes the logo.**

---

### Current Ceiling Assessment (Revised)

Previous assessment (June 21): 2:20.294 felt like extractable ceiling.
Revised assessment (June 29): **2:20.097 — new ceiling, but wall has moved.**

The previous "ceiling" was the ceiling of the technique state at that time. The gear discovery moved the wall. Further walls likely exist — braking point at No Name, other corners with similar downshift cascade patterns not yet identified.

**Estimated remaining time in lap:** 0.1-0.2s from braking point optimization at No Name and potential similar discoveries at other corners. Sub-2:20 not ruled out but requires dedicated analysis.

---

### Hardware Note

45-lap hotlap session count now highest in visible AMG VC field (85+ total). Consistent with systematic methodology over raw pace extraction. The lap count reflects convergence investment not visible in the final time.

## 2026-07-02

**Context:** Post-diagnostic validation phase. Following the June 29 gear cascade discovery (No Name, Pouhon), shifted from pure hotlap diagnostics to race-pace validation under sustained conditions. Goal: test whether fixes hold under fatigue, tyre wear, and repeated attempts rather than single flying laps.

**AI Strength Note:** Sessions below run at **100% AI**, not the usual 95% AI standard used in prior journal entries (April Spa baselines, cross-car comparisons). Not directly comparable to earlier benchmarks without adjustment. Decision pending on whether 100% becomes new standard or reverts to 95% for continuity.

---

### AMG VC Leaderboard — Field Update (July 1 sync, N=144)

**Position:** P53/144 — 2:20.022 (unchanged, holding steady)
**Division 1 cut:** P36 — Marceau Williams 2:19.537
**Buffer:** +0.485s ✅ — stable, no action required

**Distribution re-test:** Ran bimodality check on updated field (N=144 vs N=139 nine days prior). Sarle's bimodality coefficient dropped to **0.431** (below 0.555 threshold) — the July 1 "M-shape" flattened into a right-skewed unimodal distribution as the remaining ~70 unposted registrants filled in the middle rather than adding a second discrete mode. **Correction to earlier hypothesis:** the apparent bimodality on the earlier snapshot was likely a timing/sampling artifact (competitive tier front-loads laps and finishes early; casual tier trickles in later), not evidence of two genuinely separate populations colliding.

**What survived the correction:** the *median* itself. AMG VC median (2:20.7, ~P72) crossed against two independent global populations:
- CDA AMG leaderboard: top 100 of ~700 = 2:20.8 → AMG VC median sits inside CDA's top 14%
- TrackTitan AMG leaderboard: top 100 of 1374 (Jakub Sehy Sehnal) = 2:20.281 → AMG VC median sits just outside TrackTitan's top 100, roughly top 8-10%

Conclusion: the *shape* argument for "two discrete tiers" is weaker than first thought, but the *median* argument for "this field is not a representative casual population" stands independently and is arguably the cleaner piece of evidence — it doesn't depend on curve-fitting or bin selection.

**Direct research corroboration (unaffected by distribution correction):** confirmed competitive/professional backgrounds for drivers clustered specifically in the P37–P65 zone — ACC Italia M2 champion (Nevi), esports team CEO/Twitch streamer (Sicuro), Odyssey Racing League podium (Emre), active LMU championship leader (Ponchiardi), LUMH esports driver (Franchi), signed Ventauri LMU professional age 17 (Rafter), LFM Simverse Pro Series top-10 finishers (Schuardt P9, Naskidashvili P6), LMU Le Mans 6H race winner (Butzin), full-time Mercedes-AMG content creator/podcast co-host (Clarkson). National flag census: Italy (19 declared) and Germany (18 declared) are the largest contingents, both with median field position around P52–P58 — dense concentration in the competitive-to-semi-professional zone, not spread evenly across the field.

**Indonesian contingent (10 total, 8 declared + 2 undeclared by research):**

| Rank 🇮🇩 | Global | Driver | Time |
|---|---|---|---|
| 1 | P6 | Christ Tiansen | 2:18.832 |
| 2 | P53 | Karol Danutama | 2:20.022 |
| 3 | P68 | Fathur Rahman | 2:20.533 |
| 4 | P89 | Fauzan Triyogi (undeclared flag) | 2:21.282 |
| 5 | P107 | Leonaldo Ferdinand (undeclared flag) | 2:21.977 |
| 6 | P115 | Joshua Ivan Mulyono | 2:22.238 |
| 7 | P117 | Dandy Maulana | 2:22.296 |
| 8 | P122 | Ilham Al-Farisi | 2:22.623 |
| 9 | P139 | Johanes Isaac | 2:25.297 |
| 10 | P144 | Teofilus Titan | 2:35.354 |

Fathur Rahman confirmed as regional champion of PALU (Pejuang Lingkar Utara — Indonesian rFactor2 community nickname for the Nordschleife). All three fastest Indonesians (Tiansen, self, Fathur) have genuine competitive backgrounds — no purely casual entry near the top of the national contingent, mirroring the global pattern at national scale.

**Field taxonomy (revised, evidence-based rather than distribution-shape-based):**
- Platinum — professional esports, full-time or team-contracted (P1–~P20)
- Gold     — semi-pro/league-competitive, 20-40hrs/week, team or league affiliation (~P20–P65)
- *** self-assessed position: bottom of Gold, on Silver/Bronze resources ***
- Silver   — serious community racers, no team infrastructure (~P65–P100)
- Bronze/Am — casual, fan entries, low lap count (P100+)

Cross-referenced against personal CDA position (P28/~700, top ~4%) and TrackTitan position (P60/1374, top ~4.4%) — two independent large-sample platforms agree closely on percentile, corroborating placement in Gold tier rather than platform-specific noise.

---

### Personal Context Note

First-ever online, human-competitive leaderboard entered in sim racing. 18 months of prior practice (documented in this journal) was entirely against AI opponents with zero external validation. AMG VC hotlap qualification was the first real-world check against a live population — result landed inside Gold tier on first attempt.

---

### AMG vs Ferrari — Fixed Setup Practice Session Comparison

**AMG quali-sim sessions (3 x 15min, attack laps only, cooldown laps excluded as intentional tyre-preservation, not mistakes):**

n=8 clean attack laps across 3 sessions
Mean: 2:20.499 | Best: 2:20.242 | Range: 0.885s | StdDev: 0.287

**Ferrari quali-sim sessions (2 sessions, fixed setup, not attacking laps hard — casual effort):**

n=3 clean attack laps
Mean: 2:20.109 | Best: 2:20.032 | Range: 0.131s | StdDev: 0.069

**Key finding — consistency gap dwarfs pace gap:**

Mean pace delta: 0.389s (consistent with prior fixed-setup penalty estimates of 0.2-0.4s)
**Variance delta: ~4x higher standard deviation on AMG (0.287 vs 0.069)**

Ferrari's three attempts across two separate sessions landed within 0.131s of each other — near machine-repeatable. AMG's eight attempts spread across 0.885s despite no single lap being a clear mistake. This is the sharper and more actionable finding than the mean gap: the AMG's narrow operating window (documented extensively in prior entries — diff preload, downshift timing, brake trace sensitivity) doesn't just cost average pace, it makes outcome unpredictable on a lap-by-lap basis even under nominally consistent inputs.

**Implication for Race Day 1 (45min, mandatory pit stop, ~18-20 laps):** consistency, not peak pace, is the leverage point remaining. A driver with AMG's variance profile racing 20 laps is more exposed to a bad-variance lap costing real positions than a driver with Ferrari-like repeatability running the same average pace.

**Fuel-adjusted cross-car sanity check:** Ferrari race-sim lap (2:20.199, lap 2, ~79L fuel, used tyres, not attacking) essentially matched AMG's best deliberate qualifying attack lap of the day (2:20.242, ~20L fuel, dedicated push). Ferrari carrying ~4x fuel mass, on a lap not being pushed, still matched AMG's best effort. Confirms — via yet another independent method — that the AMG's technique/car mismatch cost is real and substantial, not an artifact of any single measurement approach.

---

### Race Simulation — 45min AMG, Mandatory Pit, No Tyre Change

First full race-length simulation. Pit stop taken per regulation (Article 9.1) but tyres NOT changed — same physical set used for entire 45 minutes, allowing isolation of pure tyre-age effect independent of compound change.

**Stint 1 (Laps 1–11, pre-pit):**
Clean racing laps (2–10): mean 2:21.283, best 2:20.763 (lap 2), worst 2:22.300 (lap 10)
Degradation: +1.537s over laps 2→10 (~0.192s/lap average), but lap-to-lap deltas noisy/non-monotonic (+0.322, +0.168, −0.114, +0.613, −0.334, −0.356, +1.236) — no clean tyre-cliff signature like the Ferrari FL thermal cliff documented in April testing. Looks more like the same lap-to-lap variance problem found in quali-sim sessions, layered on top of mild degradation, than a discrete cliff event.
Track temp: 32.0°C → 33.3°C (+1.3°C)

**Stint 2 (Laps 14–19, post-pit, same tyres):**
Mean 2:21.960, best 2:21.705 (lap 15), worst 2:22.524 (lap 19)
Track temp: 33.9°C → 35.0°C (+1.1°C)

**Cross-stint finding:** Stint 2 mean is **0.677s slower** than Stint 1 mean, despite lighter fuel load in stint 2 (which should partially offset wear/temp effects in the opposite direction). This is a step-change between stints, not a continuation of the gradual within-stint degradation curve — suggests the pit stop itself (tyre cooldown while stationary) may cost more than the raw lap-count on the tyre would predict.

**Open question flagged for further testing:** does a fresh tyre change at the mandatory stop recover most of the 0.677s step-change? If yes, the mandatory pit stop is a genuine strategic lever (worth taking tyres even though not required) rather than a pure compliance formality. Next race-sim session should test tyre-change-at-stop directly against this no-change baseline for a clean comparison.

---

### Ferrari Race Simulation — Abandoned After 2 Laps

Lap 1: 2:23.278 (out-lap, 78.9L fuel)
Lap 2: 2:20.199 (used tyres, 36.0°C track temp)

Session voluntarily ended after 2 laps. Reason: stepping from AMG sessions directly into Ferrari made the contrast in required conscious effort immediately and viscerally obvious — Ferrari felt close to effortless by comparison, to the point that continuing felt pointless relative to returning to AMG work. Not a data point about lap time (though notably: 2:20.199 not-attacking beat 2:20.242 AMG-attacking, on ~4x the fuel load) — a data point about cognitive load accumulation. Confirms the earlier hypothesis directly: AMG requires active conscious override of instinct at every corner due to narrow operating window; Ferrari does not. The fear that AMG grinding would damage or overwrite Ferrari instinct was tested directly and disproven — instinct was fully intact and immediately available, no reacquisition period needed. What AMG work has evidently changed is the *sense* of what effortful driving costs, making the effortless car feel almost jarring by contrast.

---

### Summary — Where Things Stand

- AMG VC qualifying locked at 2:20.022, buffer to Division 1 healthy (+0.485s) and stable across two leaderboard syncs
- Distribution analysis corrected: bimodality was likely a snapshot-timing artifact, not a true two-population split — but median-based evidence for a competitive-skewed field stands independently and is stronger
- Field research + national flag census provide direct, non-statistical corroboration of "Gold-tier-adjacent" field composition, unaffected by the distribution correction
- Personal calibration cross-checked against two independent large-sample leaderboards (CDA, TrackTitan) — both agree on ~top 4% global percentile
- AMG technique fixes (gear discipline, brake trace) hold up within 0.22s of hotlap PB under race-sim attack conditions — good sign for race day
- **New priority target: reduce AMG lap-to-lap variance (currently ~4x Ferrari's), not chase further peak pace** — this is the more consequential lever for a 20-lap race than qualifying pace
- Pit-stop-without-tyre-change costs ~0.677s per lap in the following stint — worth testing tyre change directly before Race Day 1
- AI strength inconsistency (100% today vs 95% standard) flagged — needs resolution before further race-sim data is treated as comparable to historical baselines

## 2026-07-10

### Session Context

- Track: Spa-Francorchamps
- Car: Mercedes-AMG GT3 (LMGT3), fixed setup (AMG VC)
- Scope: final leaderboard snapshot (qualification closed)
- Goal: place final result in field context and validate the competitive-field hypothesis

### Leaderboard Snapshot (July 10, 2026 — Final)

- Position: **P69/180** — down from P53 as field grew from 144 to 180 entries
- Best lap: `2:20.022` (unchanged since June 29 gear discovery)
- Lap count: **113** — highest in visible top-100
- Division 1 cut: `2:19.305` (Marceau Williams) — hardened `0.232s` from July 2 snapshot
- Buffer to D1: `+0.717s` — comfortable, no action required

### Distribution Analysis

Bracket count (0.5s granularity, N=180):

| Bracket | Count | Pct |
|---|---|---|
| 2:18.0–2:18.4 | 1 | 0.6% |
| 2:18.5–2:18.9 | 21 | 11.7% |
| 2:19.0–2:19.4 | 20 | 11.1% |
| 2:19.5–2:19.9 | 23 | 12.8% |
| **2:20.0–2:20.4** | **27** | **15.0%** ← self |
| 2:20.5–2:20.9 | 17 | 9.4% |
| 2:21.0–2:21.4 | 19 | 10.6% |
| 2:21.5–2:21.9 | 12 | 6.7% |
| 2:22.0–2:22.4 | 14 | 7.8% |
| 2:22.5–2:22.9 | 5 | 2.8% |
| 2:23.0–2:23.4 | 7 | 3.9% |
| 2:23.5–2:23.9 | 4 | 2.2% |
| 2:24.0–2:24.4 | 2 | 1.1% |
| 2:25.0–2:25.4 | 4 | 2.2% |
| 2:25.5+ | 3 | 1.7% |

**Shape characteristic:** right-skewed unimodal — not Gaussian, not bimodal. Classic Pareto-like / lognormal competitive leaderboard signature.

- **Left side:** compressed hard against an asymptotic performance wall. Only 1 driver in `2:18.0–2:18.4`, then 21 immediately appear in `2:18.5–2:18.9`. This is the "elite compression zone" — where each hundredth costs exponentially more.
- **Mode/plateau:** `2:18.5` through `2:20.4` holds **92 of 180 drivers (51%)**. The serious competitive band.
- **Right side:** long sparse tail to `2:35`. No hard floor — casual entries drop in wherever.
- **Self-position:** P69, dead center of the modal bracket (`2:20.0–2:20.4`), sitting at the back edge of the competitive plateau.

### Competitive-Field Hypothesis: Confirmed

The July 2 bimodality correction was about whether two separate populations were colliding. The July 10 data provides the cleanest possible answer: **one distribution, three zones.** The bimodality was a snapshot-timing artifact. The corrected conclusion — "the field is skewed competitive, not two-tier" — is actually strengthened by the full dataset.

Critical evidence:

1. The **mode** at `2:20.0–2:20.4` maps to ~top 4% on both CDA and TrackTitan. A genuinely casual population would have its mode much further right (~2:22–2:24).
2. The **left tail** is compressed against a hard performance ceiling, not a gradual taper. Signature of a field where the slowest entrants are still trying — no gentle slope of casual effort.
3. The **right tail** is sparse and stretched, not a second mode. Casual drivers exist but they are the minority distributed across a wide range, not a distinct population cluster.

**Conclusion:** this is a self-selected, manufacturer-branded competitive field. The median driver here would be top ~10–14% on a public leaderboard. The July 2 finding stands unchallenged — the AMG VC is not a representative sample of the general LMU player base.

### Indonesian Standings (Final, 14 of 180)

| 🇮🇩 Rank | Global | Driver | Time |
|---|---|---|---|
| 1 | P9 | Christ Tiansen | 2:18.832 |
| 2 | P57 | Ahmad Jusmin | 2:19.763 |
| **3** | **P69** | **Karol Danutama** | **2:20.022** |
| 4 | P74 | Rafi Rahadyan | 2:20.109 |
| 5 | P81 | Andhito Rayhan | 2:20.264 |
| 6 | P95 | Fathur Rahman | 2:20.533 |
| 7 | P102 | Muhammad Raziq Aqilla | 2:20.766 |
| 8 | P121 | Fauzan Triyogi | 2:21.282 |
| 9 | P140 | Leonaldo Ferdinand | 2:21.977 |
| 10 | P149 | Joshua Ivan Mulyono | 2:22.238 |
| 11 | P150 | Ilham Al-Farisi | 2:22.266 |
| 12 | P152 | Dandy Maulana | 2:22.296 |
| 13 | P176 | Johanes Isaac | 2:25.297 |
| 14 | P180 | Teofilus Titan | 2:35.354 |

**Read:** Christ Tiansen is a full tier ahead — 1.19s gap, in the `2:18.8` band where only 10 drivers live. Gap to P2 (Jusmin) is `0.259s` — contestable. P3 position on the national board is solid but not secure without improvement. Three new Indonesian entries since July 2 (Jusmin, Rahadyan, Rayhan) shifted the national ranking.

### What Changed in My Understanding Today

1. The final AMG VC field (N=180) is unequivocally a competitive-skewed population, not a casual one. The distribution shape itself is the proof.
2. The July 2 bimodality correction is vindicated: one right-skewed unimodal distribution with three functional zones, not two colliding populations.
3. The modal bracket (2:20.0–2:20.4) holds 27 drivers — the densest competitive cluster in the entire field. Sitting inside it is itself a signal.
4. Rank slippage from P53 to P69 is expected field-growth dilution, not a decline. Time held constant while the field grew 25%.
5. Indonesian #3 still stands, but the gap from P2 to P4 is narrow enough that this could shift with marginal improvement from any of the three nearest drivers.
6. The 113-lap investment remains the highest in the visible top-100 — consistent with the Imola-era finding: lap-count-to-PB is a cost metric, not a pace metric.

## 2026-07-10 (Addendum — Sebring)

### Session Context

- Track: Sebring International Raceway
- Cars: Ferrari 296 GT3, BMW M4 GT3
- Driver tag: `oldark.`
- Scope: CDA leaderboard hotlap session — boredom-driven track switch after AMG VC lock-in
- Goal: re-anchor Sebring pace after months away, and compare plateau position across two different population types

### Ferrari 296 GT3

Current leaderboard result:

- Ferrari 296 GT3: `2:02.149`, **P13/233**
- Percentile: top `5.6%`
- Sectors: `45.775 / 32.687 / 43.687`
- Top 5% cutoff: `2:02.137` — missed by `0.012s`
- Gap to P1 (lwhitehead_, `2:00.208`): `+1.941s`
- Gap to P10: `+0.109s`

**Correction — not a decay, a leaderboard reset:** the earlier `2:02.050` (P7/346) was clocked on March 9, pre-LMU v1.3 patch. Coach Dave reset the Sebring leaderboard post-patch. Research into the v1.3 notes confirms multiple changes affecting Sebring GT3 lap times:

- Ferrari 296 at Sebring: **-15kg** weight penalty (v1.3.0.0) — favorable, should make the car faster
- Global: real road grip profiles changed (v1.3.0.0), default grip increased (v1.3.0.0), curb grip reviewed (v1.3.0.0), track RRBIN surface profiles updated (v1.3.0.0)
- Global: ride height/BoP weight interaction fixed (v1.3.2.0), tyre thermal temperatures revised (v1.3.3), GT3 BOP rebalanced across all tracks (v1.3.3), fuel consumption revised (v1.3.3)
- CDA setups updated (v1.3.2.0, v1.3.3)

Sector comparison against the archived pre-reset lap:

| Sector | Pre-reset (Mar 9) | Post-reset (Today) | Delta |
|---|---|---|---|
| S1 | 45.773 | 45.775 | +0.002 |
| S2 | 32.619 | 32.687 | **+0.068** |
| S3 | 43.658 | 43.687 | +0.029 |
| **Total** | **2:02.050** | **2:02.149** | **+0.099** |

S1 is identical, S3 is close. The `0.068s` loss is in S2 — but the Ferrari is 15kg *lighter* now, so the direction makes the physics explanation harder, not easier. The net effect of multiple simultaneous changes (weight, grip, surface, tyres, BOP) is ambiguous. The only solid conclusion: cross-version comparison is invalid, and the two laps sit on different populations.

### BMW M4 GT3

Current leaderboard result:

- BMW M4 GT3: `2:02.256`, **P13/404**
- Percentile: top `3.2%`
- Sectors: `45.911 / 32.528 / 43.817`
- Top 5% cutoff: `2:02.505` — comfortably inside with `0.249s` buffer
- Gap to P1 (seven070382, `2:00.683`): `+1.573s`
- Gap to P10: `+0.158s`

First Sebring entry on BMW. Immediate P13 on a deeper board (N=404) is the stronger percentile result of the two despite the slightly slower raw lap.

### Sector Comparison

| Sector | Ferrari | BMW | Delta | Winner |
|---|---|---|---|---|
| S1 | 45.775 | 45.911 | +0.136 | Ferrari |
| S2 | 32.687 | 32.528 | **-0.159** | BMW |
| S3 | 43.687 | 43.817 | +0.130 | Ferrari |

BMW loses everywhere except S2 — and wins S2 decisively. S2 at Sebring is the technical middle sector (Hairpin through to Tower Turn), the exact zone where front-engine "heavy rotation" problems should theoretically be worst. Instead, BMW is `0.159s` faster through it. This continues the pattern from Imola (May/June): the front-engine problem is track-specific and car-specific, not universal. The BMW's strengths at Sebring — bump absorption, flow continuity — override the rotation penalty in the middle sector.

### Distribution Analysis

Both leaderboards share the same right-skewed lognormal shape seen in the AMG VC, but with different compression profiles:

**Ferrari 296 GT3 (N=233):**

| Bracket | Count | Pct | |
|---|---|---|---|
| 121.5–122.0 | 5 | 2.1% | |
| **122.0–122.5** | **15** | **6.4%** | ← self |
| 122.5–123.0 | 16 | 6.9% | |
| 123.0–123.5 | 18 | 7.7% | |
| 123.5–124.0 | 23 | 9.9% | ← mode |
| 124.0–124.5 | 26 | 11.2% | ← mode |

**BMW M4 GT3 (N=404):**

| Bracket | Count | Pct | |
|---|---|---|---|
| 121.5–122.0 | 3 | 0.7% | |
| **122.0–122.5** | **13** | **3.2%** | ← self |
| 122.5–123.0 | 34 | 8.4% | |
| 123.0–123.5 | 37 | 9.2% | |
| 123.5–124.0 | 49 | 12.1% | ← mode |
| 124.0–124.5 | 43 | 10.6% | |

### TrackTitan Cross-Platform Verification

The same laps were also submitted to TrackTitan (username: `crazy.youngster`):

**BMW M4 GT3 — TrackTitan:**
- P46/1,139 — top 4.0% raw
- P1: `2:00.683` (identical to CDA's P1 — same driver)

**Ferrari 296 GT3 — TrackTitan:**
- P11/~527 — top 2.1% raw
- P1: `2:01.314` (1.106s slower than CDA P1)

TrackTitan's pools are 2-3x larger than CDA's, but the extra entries are concentrated in the tail. TT's Ferrari P1 is 1.1s slower than CDA's — TT's Ferrari front pack hasn't fully re-populated after the v1.3 leaderboard reset.

### Methodology: The 105% Rule

**This entry marks the adoption of a new analysis standard.** From this point forward, all leaderboard percentiles are reported against the 105%-qualified pool, not the raw entry count.

Rationale: real motorsport uses the 105% rule (Formula 1, WEC, ELMS) to distinguish *competitors* from *entries*. A driver who posts a lap slower than 105% of P1 would not qualify for a race. At the current skill level, the tail is noise — comparing against someone who installed the game, did one lap, and quit is not meaningful. The meaningful pool is the people who can actually drive the car within a qualifying window.

The 105% cut is computed as `P1_lap_time × 1.05`. Every entry above this threshold is a "competitor"; everything below is excluded from the denominator. This produces a cleaner, more honest percentile grounded in the same standard used in real competition.

### Cross-Platform 105%-Qualified Comparison

| | Ferrari 296 | BMW M4 GT3 |
|---|---|---|
| **CDA** | | |
| P1 | 2:00.208 | 2:00.683 |
| 105% cut | 2:06.218 | 2:06.717 |
| Qualified pool | ~163 of 233 | ~309 of 404 |
| My position | P13 | P13 |
| **≤105% percentile** | **top 8.0%** | **top 4.2%** |
| **TrackTitan** | | |
| P1 | 2:01.314 | 2:00.683 |
| 105% cut | 2:07.380 | 2:06.717 |
| Qualified pool | 427 of ~527 | 915 of 1,139 |
| My position | P11 | P46 |
| **≤105% percentile** | **top 2.6%** | **top 5.0%** |

### Why the 105% Filter Matters

Before filtering, Ferrari percentiles ranged from 2.1% to 5.6% — a 3.5pp spread. BMW ranged from 3.2% to 4.0% — a 0.8pp spread. After filtering:

- **BMW:** CDA (4.2%) and TrackTitan (5.0%) converge to within 0.8pp. Two independent platforms, two different populations, two different filtering rules — same answer. This is the strongest validation possible: the pace is real, not a board artifact.

- **Ferrari:** CDA (8.0%) and TrackTitan (2.6%) diverge to a 5.4pp spread. The CDA Ferrari board is unusually sharp (P1 at `2:00.208` — aliens), raising the 105% bar and cutting harder. The TT Ferrari board is softer post-reset (P1 at `2:01.314` — 1.1s slower), lowering the bar and inflating the percentile. The truth is probably between them, but the gap is too wide to trust without a third reference.

### BMW as the Calibration Anchor

BMW is the cleanest cross-platform benchmark because:
1. Both platforms agree on P1 (`2:00.683` on CD**A** ← identical driver, `seven070382`)
2. The 105% cuts are nearly identical (`2:06.717`), so filtering doesn't distort the denominator
3. TrackTitan adds ~700 casuals below the cut, while CDA keeps the pool tight — but filtering removes them from both
4. Two independent platforms converge to the same ~top 5% answer

Ferrari is currently the weakest benchmark post-reset because the 1.1s P1 gap between platforms cascades through every percentile calculation.

### Meta vs Popular: The New Distinction

Same driver, same track, identical P13 rank — but different percentile stories:

- **Meta car** (Ferrari): attracts the performance-chaser minority. Small pool (N=233), sharp front pack (P1 `2:00.208`), tighter tail (no entry worse than ~`2:10`). Everyone who submits is trying.
- **Popular car** (BMW): attracts the masses. Large pool (N=404 CDA, 1,139 TrackTitan), softer top end (P1 `2:00.683` — same driver would be only P2+ on Ferrari), long casual tail (`4:01` on TrackTitan).

Concrete proof: `2:02.500` on BMW is solidly inside top 5%. The same time on Ferrari lands around P18–20 — roughly top 8%. The meta car tax is `0.368s` at the top 5% cutoff.

### Plateau Position Across Populations

The session crystallized an earlier insight through direct comparison:

- On **CDA** (Ferrari and BMW): I sit at the **front edge** of the competitive plateau. Only 12-13 qualified competitors ahead.
- On **AMG VC**: I sit at the **back edge** of the same plateau. 68 qualified competitors ahead in a self-selected championship field.

This is not a contradiction. CDA inflates the raw percentile because the denominator includes casuals — which is why the 105% cut is now mandatory. AMG VC deflates it because the denominator is 180 people who all submitted qualifying laps. Same driver, same hands — different reference groups produce different numbers from the same underlying pace. The 105% filter closes the gap by removing non-competitors from both.

### Practical Rule Update (Major)

From this entry forward, all leaderboard evaluation uses the 105%-qualified pool as the primary metric:

1. **Compute P1 * 1.05** — establish the qualifying threshold.
2. **Count qualified entries** — this is the real denominator.
3. **Compute percentile against qualified pool only.**
4. **Cross-validate against a second platform when available.**

The raw "top X%" number against all entries is no longer considered a meaningful performance signal. It measures mixture ratio of competitors and tourists, not driving quality. The 105%-qualified percentile measures actual competitive standing.

### What Changed in My Understanding Today

1. Meta and popular are distinct forces, not synonyms. A car can be one, both, or neither in a given leaderboard.
2. The Ferrari Sebring board is meta-sharp: smaller pool, harder front pack, less forgiving at the margins.
3. The BMW Sebring board is popular-broad: larger pool, softer top end, easier percentile conversion.
4. Sebring S2 continues to challenge the blanket "front-engine = rotation problem" hypothesis. BMW won S2 by 0.159s through the most technical section of the lap.
5. My CDA plateau position (front edge) vs AMG VC plateau position (back edge) is explained entirely by population selection, not by skill variance between the two sessions.
6. The "same time, different percentile" pattern (Ferrari faster but lower percentile, BMW slower but higher percentile) is the meta-tax effect.
7. The Barcelona-era insight about Ferrari's "high adoption + tight density" profile generalizes beyond Barcelona and beyond Imola. It's a structural property of the car across tracks.
8. The apparent Ferrari Sebring "drop" (2:02.050 → 2:02.149) coincides with a leaderboard reset after LMU v1.3. Multiple physics-relevant changes confirmed. S1 identical, S3 close — all loss in S2 but the -15kg weight change makes the direction ambiguous. Cross-version comparison invalid.
9. **The 105%-qualified percentile is now the standard metric.** Raw percentile against all entries mixes competitors with tourists and is not a meaningful performance signal at the current skill level. BMW proves the approach works: CDA and TrackTitan converge to the same answer (~top 4-5%) after filtering, confirming the pace is real, not noise.

## 2026-07-12

### Session Context

- Track: Sebring International Raceway
- Cars: Ferrari 296 GT3, Mercedes-AMG GT3
- Session type: concentrated ~1hr practice block on each car
- Driver tag: `oldark.`
- Goal: push Ferrari beyond the Jul 10 benchmark, then test the archnemesis (AMG) on the same track immediately after

### Ferrari 296 GT3 — Updated Result

One hour of concentrated practice produced a breakthrough:

- Ferrari 296 GT3: `2:01.927`, **P7/219** — up from P13
- Sectors: `45.780 / 32.625 / 43.522`
- Gain vs Jul 10: **-0.222s** (from `2:02.149`)
- 105% cut: `2:06.218`, qualified pool ~153 of 219
- **≤105% percentile: top 4.6%** (was 8.0% on Jul 10)

Sector delta vs Jul 10:

| Sector | Jul 10 | Jul 12 | Delta |
|---|---|---|---|
| S1 | 45.775 | 45.780 | +0.005 |
| S2 | 32.687 | 32.625 | **-0.062** |
| S3 | 43.687 | 43.522 | **-0.165** |
| **Total** | **2:02.149** | **2:01.927** | **-0.222** |

The `0.165s` S3 gain is 74% of the total lap improvement. This lap is now faster than the archived pre-v1.3 March lap (`2:02.050`), and the S3 delta flipped from `+0.029` slower to `-0.136` faster. S3 went from a relative weakness to a strength in two days.

**Why S3 improved:** Gendebien and Sunset Bend are long, loaded, constant-radius sweepers. The Ferrari's rotation model — brake once, rear lightens and rotates at entry, then steer and squeeze — maps perfectly onto these corners. On Jul 10, the S3 was simply under-driven. One session of committing to the entry rotation unlocked `0.165s` because the car does the work once you trust it.

### Mercedes-AMG GT3 — The Archnemesis Test

Immediately after the Ferrari session, jumped into the AMG on the same track:

- Mercedes-AMG GT3: `2:02.038`, **P8/237**
- Sectors: `45.729 / 32.571 / 43.738`
- 105% cut: `2:06.393`, qualified pool ~161 of 237
- **≤105% percentile: top 5.0%**

First-ever Sebring entry on AMG and it lands P8 — only `0.111s` behind the Ferrari PB set minutes earlier. At Imola in May, the AMG was a `0.309s` deficit to Ferrari and ranked P31. At Sebring, same driver, same day, it's in the same competitive bracket.

### Three-Car Sebring Comparison (CDA, Jul 12)

| Car | Time | S1 | S2 | S3 | Rank | ≤105% |
|---|---|---|---|---|---|---|
| Ferrari 296 | 2:01.927 | 45.780 | 32.625 | 43.522 | P7/219 | 4.6% |
| AMG GT3 | 2:02.038 | **45.729** | 32.571 | 43.738 | P8/237 | 5.0% |
| BMW M4 (Jul 10) | 2:02.256 | 45.911 | **32.528** | 43.817 | P13/404 | 4.2% |

Each car wins a different sector: Ferrari S3, AMG S1, BMW S2. Total spread: **0.329s** across three cars. No car is clearly faster — they all arrive at the same lap through different mechanisms.

The updated Ferrari CDA (4.6%) now sits between the BMW CDA (4.2%) and BMW TrackTitan (5.0%). The cross-platform Ferrari gap collapsed from 5.4pp on Jul 10 to a projected ~2.0pp (assuming similar TT movement). The post-reset divergence is resolving.

### Why the AMG Works at Sebring

Three track-specific mechanisms explain why Sebring neutralizes the AMG's weaknesses:

**1. Bumps force early braking, which removes the entry rotation decision point.**

The AMG's core weakness is rotation through brake release — it won't give the rear-wiggle confirmation cue that the native driving model depends on. At Imola and Spa, smooth surfaces allow deep trail-braking into corners, waiting for a rotation signal that never arrives. At Sebring, the bumps won't let you trail-brake that deep anyway. You brake earlier, settle the car, turn in. By the time the missing rotation cue would normally be the problem, the track has already forced you past that phase. The track removes the decision point the AMG punishes.

**2. The peaky front axle never gets compound-loaded.**

At Imola, Piratella stacks braking + turn-in timing + crest/unload + front saturation all at once — exactly the recipe for the AMG's narrow front-axle peak to fall off a cliff. Sebring's corners don't compound those demands. They are bumpy and technical, but the load transitions are flatter and the crests aren't dramatic. The front axle stays in its window because the window never gets pushed from multiple directions simultaneously.

**3. Exit traction rewards what the AMG does best.**

The same planted rear that refuses to rotate on entry becomes cooperative under power. Sebring has long acceleration zones out of T1, Hairpin, and Tower Turn where the AMG's rear stability allows earlier, harder throttle application. At Spa and Imola, the exits are either too short or too tightly linked to the preceding rotation phase to cash out this advantage. Sebring separates entry from exit cleanly enough that the AMG's natural strength actually pays.

### The Rotation Model Tax in S3

The S3 deficit between Ferrari and the front-engine cars is now explained by a specific mechanism:

- **Ferrari** at Gendebien and Sunset Bend: brake once, turn in, rear lightens and rotates, settle, steer and squeeze. The corner *is* the rotation phase. One invoice, paid at entry.

- **AMG/BMW** at the same corners: the car won't rotate naturally. Driver must brush the brake mid-corner to artificially induce the yaw the Ferrari gives for free at entry. This is the prediction-triggered intervention — same pattern as the AMG Spa No Name fix — not a feedback-triggered release. It works, but it costs time and adds variance: `+0.216s` (AMG), `+0.295s` (BMW) through S3 alone.

The Ferrari S3 gain (`-0.165s`) between Jul 10 and Jul 12 wasn't "driving faster" — it was driving the corners the way the car wants to be driven, without fighting it. The AMG/BMW S3 deficit isn't about lack of pace. It's about paying for every degree of rotation that Ferrari invoices only once at entry.

### The Front-Engine Problem: Track-Specific, Not Universal

The Imola-era conclusion was that "heavy front-engine cars are expensive to extract." Sebring refines this:

- At Imola, S2 is the front-engine killer — Piratella and Acque Minerali stack crest/stunload/brake-phase demands that the rotation model needs but the car won't give.
- At Sebring, S2 is where BMW *wins* — bumps, Tower Turn, technical sweepers reward bump absorption and platform stability, not rotation authority.
- "S2 weakness" was never about sector numbering. It was about whether the sector contains rotation-married, crest-stacked, brake-release-dependent corners. Sebring S2 doesn't.

The refined rule: the front-engine problem is a *corner type* problem, not a *sector label* or *car label* problem. The AMG is hostile when the corner asks for brake-release rotation on a smooth crest. It's cooperative when the corner asks for bump management and exit traction. Same car, same driver — the track decides which personality the car shows.

### What Changed in My Understanding Today

1. Ferrari Sebring S3 is now a strength (43.522), not a weakness. One session of commitment unlocked 0.165s because the rotation model fits Gendebien/Sunset perfectly.
2. The AMG is not a universal problem platform. At Sebring it was P8, 0.111s behind Ferrari — same competitive bracket, not a grind. The track alters the car's personality.
3. Three independent mechanisms explain AMG compatibility at Sebring: bump-forced early braking removes the decision point, flatter load transitions keep the front axle in its window, and long exit zones monetize the AMG's rear stability.
4. The rotation model tax in S3 is now precisely identified: Ferrari pays once at entry for rotation; AMG/BMW pay per corner through mid-corner brake-brushing. The tax is `+0.2-0.3s` through S3 alone.
5. Each car wins a different sector at Sebring — Ferrari S3, AMG S1, BMW S2. No platform is dominant; they all arrive at the same lap by different routes.
6. The front-engine problem is a corner-type problem, not a sector-label or car-label problem. The AMG fails at Piratella-type corners (brake-release rotation on smooth crests) and succeeds at Sebring-type corners (bump management, separated entry/exit phases).
7. The Ferrari cross-platform percentile gap collapsed from 5.4pp to ~2pp in two days. The post-reset divergence is a settling artifact, not a structural discrepancy.
8. BMW S2 dominance at Sebring is not a fluke — the bumps and flow of T3–T7 are the exact terrain where a planted, bump-eating front-engine platform is the fastest tool, not the slowest one.

## 2026-07-13

### Session Context

- Track: Sebring International Raceway
- Cars: BMW M4 GT3 (hotlap), Mercedes-AMG GT3 (race)
- Session type: BMW re-test to close the three-car comparison, then 45-minute offline race on AMG against 98% AI with full ELMS grid (21 LMP2, 13 LMGT3)
- Driver tag: `oldark.`
- Goal: close BMW pace gap to Ferrari/AMG, then validate AMG race performance

### BMW M4 GT3 — Re-Test

Curiosity-driven re-run produced a breakthrough:

- BMW M4 GT3: `2:02.037`, **P6/317** — up from P13/404
- Sectors: `45.784 / 32.559 / 43.694`
- Gain vs Jul 10: **-0.219s** — nearly identical to Ferrari's `-0.222s` on Jul 12
- Board shrunk from 404 to 317 (entries dropped between days)
- 105% cut: `2:06.717`, qualified pool ~261 of 317
- **≤105% percentile: top 2.3%**

Sector delta vs Jul 10:

| Sector | Jul 10 | Jul 13 | Delta |
|---|---|---|---|
| S1 | 45.911 | 45.784 | **-0.127** |
| S2 | 32.528 | 32.559 | +0.031 |
| S3 | 43.817 | 43.694 | **-0.123** |

S1 and S3 did all the work (combined `-0.250s`). S2 actually got slightly worse — but it was already BMW's weapon. The car gave back `0.031s` in its strongest sector and still won the overall war because the other two sectors finally showed up.

### Final Three-Car Sebring Comparison (CDA, Jul 12-13)

| Car | Time | S1 | S2 | S3 | Rank | ≤105% |
|---|---|---|---|---|---|---|
| Ferrari 296 | 2:01.927 | 45.780 | 32.625 | **43.522** | P7/219 | 4.6% |
| **BMW M4** | **2:02.037** | 45.784 | **32.559** | 43.694 | **P6/317** | **2.3%** |
| AMG GT3 | 2:02.038 | **45.729** | 32.571 | 43.738 | P8/237 | 5.0% |

Three cars, three sessions, within **0.111s**. BMW leapfrogged both to the highest rank (P6) and the strongest 105% percentile (2.3%). Each car wins a different sector: Ferrari S3, AMG S1, BMW S2 — they all arrive at the same lap by different mechanisms.

BMW S2 (`32.559`) is still fastest even after regressing — `0.012s` better than AMG's S2. The BMW's S2 baseline is so far ahead of the other cars that a worse version of itself still clears the field.

### AMG GT3 Race Stint

Immediately after the BMW hotlap, jumped into a 45-minute AMG race on the same track. 98% AI, full ELMS grid (21 LMP2, 13 LMGT3), lift-and-coast throughout.

**AMG race stint 1 (fair clean set — 16 laps, excluding only LMP2 blue-flag laps and the Tower overshoot):**

| | Time |
|---|---|
| Best | 2:02.902 |
| Median | 2:03.276 |
| Worst* | 2:04.575 |
| StDev | 0.609s |
| Range | 1.673s |

*excluding traffic, off-track, and incident laps

*Correction from initial analysis:* the earlier `0.262s` stdev and `0.964s` range excluded lap 8 (`2:04.575`) without evidence of traffic contamination. The fair numbers are consistent with historical Ferrari (0.435–0.511s) and Aston (0.657s), not a different category. The AMG's consistency is competitive, not god-tier.

Comparison against historical Sebring race stint 1 (all pre-v1.3, Feb/Mar 2026):

| Car | Best | Median | Worst* | StDev | Range | Δ Med vs AMG |
|---|---|---|---|---|---|---|
| Lexus RCF | 2:03.140 | 2:03.787 | 2:05.080 | 0.493s | 1.940s | +511ms |
| Aston Vantage | 2:02.580 | 2:03.480 | 2:05.576 | 0.657s | 2.996s | +204ms |
| Ferrari 296 | 2:03.286 | 2:03.791 | 2:05.143 | 0.435s | 1.857s | +515ms |
| **AMG GT3** | **2:02.902** | **2:03.276** | **2:04.575** | **0.609s** | **1.673s** | — |

The AMG wins on best and median — the fastest and most repeatable race pace ever recorded at Sebring. The Aston holds the best raw lap (historically the sharpest single-lap race car at Sebring), but the AMG's combination of peak pace and manageable consistency makes it the strongest all-around race platform.

**Strategic note:** AI burned through virtual energy on the final lap and was forced to pit. The pre-pit gap was only `-23s`; post-pit it became `-1:07s`. Lift-and-coast paid out exactly as designed — staying close enough to inherit the gap when the AI blinked.

**Brake fade note:** By lap 21, the AMG's front-heavy platform showed thermal strain — T7 Hairpin became harder to hit, leading to overshoots on laps 22-23 during LMP2 battles. Something to monitor for longer races or hotter ambient conditions.

### The Gendebien Problem — One Corner, That's It

After three months of "AMG is the expensive platform," the entire problem narrows to a single corner: Gendebien 1 entry. The rest of the Sebring lap the car just eats.

- **Imola:** Piratella's crest-stacked compound loading made the AMG feel like a grind every lap.
- **Spa:** Les Combes through Pouhon coast-phase rotation loss forced prediction-triggered release all through S2.
- **Sebring:** Gendebien 1 is the only corner that asks for brake-release rotation on a smooth surface — and it's followed immediately by Gendebien 2 and Le Mans corner, traction zones where the AMG shines. The cost is front-loaded on one corner and the payout arrives immediately after. That's a trade worth making every lap.

### The AMG Duality: Bronze-Friendly Weapon

The AMG is bronze-friendly not because it's slow — a `2:03.276` median just beat every previous Sebring race stint. It's bronze-friendly because it removes an entire failure mode: you cannot lose the rear on exit. Period.

- **Entry:** The car demands a complete translation of the native rotation model. Gendebien 1 is the toll booth.
- **Mid-corner to exit:** Once past apex, it's the safest car on the grid. Stomp the throttle, the rear stays planted. No snap, no hesitation, no correction workload.
- **Net effect:** For a driver whose entire technique is built on brake-release yaw confirmation, the AMG asks for a complete adaptation at entry — but once you're past that phase, it's a sledgehammer you can't break. The trade is entry precision for exit trust, and at Sebring the track geometry makes that trade profitable.

### What Changed in My Understanding Today

1. BMW S2 at Sebring is not just fast — it's so far ahead that even a regressed version still beats Ferrari and AMG through the same sector. The M4's bump absorption advantage is a competitive weapon, not a consolation trait.
2. BMW caught up to Ferrari and AMG in raw pace (`-0.219s` gain) and surpassed both in rank (P6) and 105% percentile (2.3%). The three-car spread is now `0.111s` — essentially identical pace by three different sector routes.
3. The AMG delivered the fastest race stint median ever recorded at Sebring (`2:03.276`), beating all historical sessions across all cars. Consistency is competitive (`0.609s` stdev) but not in a separate category — in the same ballpark as Ferrari and Aston.
4. The AMG's "expensive platform" reputation is entirely track-dependent. At Imola it's a grind. At Spa it's expensive. At Sebring it's the strongest all-around race platform.
5. The AMG's entire Sebring difficulty collapses to one corner: Gendebien 1 entry. Every other corner on the lap either neutralizes its weakness (bumps force early braking) or rewards its strength (exit traction).
6. The AMG is fundamentally a bronze-friendly car: it removes rear instability as a failure mode, making it the safest car on the grid once past apex. The trade is entry rotation, which at Sebring is a single-corner problem followed by immediate payout.
7. The Gendebien 1 → Gendebien 2 → Le Mans sequence perfectly captures the AMG duality: pay the rotation tax once at entry, collect exit traction reward immediately after. At Sebring, that's a winning trade.

## 2026-07-14

### Session Context

- Track: Sebring International Raceway
- Car: Ferrari 296 GT3
- Session type: 45-minute offline race against 98% AI, full ELMS grid (21 LMP2, 13 LMGT3)
- Driver tag: `oldark.`
- Goal: match the AMG's Jul 13 race pace on Ferrari, complete the paired race comparison

### Ferrari 296 GT3 Race Stint

Same race format as the Jul 13 AMG stint. Lift-and-coast throughout.

**Ferrari race stint 1 (17 clean laps, excluding LMP2 blue-flag laps and the Gendebien overshoot):**

| | Time |
|---|---|
| Best | 2:02.443 |
| Median | 2:03.044 |
| Worst* | 2:04.716 |
| StDev | 0.638s |
| Range | 2.273s |

*excluding traffic and incident laps

### Ferrari vs AMG: Paired Race Comparison

Same track, same race format, same AI, consecutive days:

| | Ferrari 296 (Jul 14) | AMG GT3 (Jul 13) | Δ |
|---|---|---|---|
| Best | 2:02.443 | 2:02.902 | -0.459s |
| Median | 2:03.044 | 2:03.276 | **-0.232s** |
| Worst* | 2:04.716 | 2:04.575 | +0.141s |
| StDev | 0.638s | 0.609s | +0.029s |
| Range | 2.273s | 1.673s | +0.600s |

Ferrari wins on peak pace (`-0.459s` on best lap) and median (`-0.232s`). The AMG is marginally tighter on standard deviation (`0.609s` vs `0.638s`) and significantly better on worst-lap containment (`2:04.575` vs `2:04.716`). The pattern echoes the April Imola findings: Ferrari is the attacking car — faster peak, higher variance. AMG is the enduring car — slightly slower, slightly tighter. At Sebring, the Ferrari's pace advantage is decisive enough to make it the faster race platform, even accounting for the wider variance. The April Spa gap (`~0.32s` in AMG's favor on consistency) has narrowed to near-parity.

The combined conclusion from the Jul 12-14 Sebring block: Ferrari is the fastest race car, AMG is the most consistent race car, and BMW has the highest hotlap ceiling — but all three cars are within a credible window of each other, and car choice depends on what the race demands (peak pace vs. error containment).

## 2026-07-15

### Session Context

- Track: Sebring International Raceway
- Car: Porsche 911 GT3R
- Session type: 1.5-hour concentrated hotlap session, 87 laps across 24 stints
- Driver tag: `oldark.`
- Goal: complete the four-car Sebring hotlap sweep and test the Imola whipping boy on a different track

### Porsche 911 GT3R — Result

- Porsche 911 GT3R: `2:01.866`, **P13/383**
- Sectors: `45.641 / 32.614 / 43.611`
- 105% cut: `2:06.768`, qualified pool ~262 of 383
- **≤105% percentile: top 5.0%**

The Imola P40 (worst S1, worst S3) just posted the fastest lap of the entire Sebring block across four platforms. The car that couldn't launch or finish a lap at Imola now wins S1 by `0.088s` over the nearest competitor.

### Updated Four-Car Sebring Comparison (CDA, Jul 12-15)

| Car | Time | S1 | S2 | S3 | Rank | Δ to best |
|---|---|---|---|---|---|---|
| **Porsche 911** | **2:01.866** | **45.641** | 32.614 | 43.611 | P13/383 | — |
| Ferrari 296 | 2:01.927 | 45.780 | 32.625 | **43.522** | P7/219 | +0.061s |
| BMW M4 | 2:02.037 | 45.784 | **32.559** | 43.694 | P6/317 | +0.171s |
| AMG GT3 | 2:02.038 | 45.729 | 32.571 | 43.738 | P8/237 | +0.172s |

Four cars, four sessions, within **0.172s**. The Porsche doesn't win any single sector outright — Ferrari has S3, BMW has S2 — but it's second-best in all three. No weakness. The zero-compromise car at Sebring. The rear-engine platform thrives where the front-engine cars struggle: it rotates *into* the bumps, not against them.

### Convergence Analysis: Refinement, Not Grind

Session progression across 24 stints:

| Milestone | Stint | Time |
|---|---|---|
| First competitive pace | Stint 1 | 2:02.432 |
| Broke into 2:02.0xx | Stint 3 | 2:02.094 |
| Exceeded AMG's best | Stint 7 | 2:02.094 |
| Hit 2:01.9xx | Stint 17 | 2:01.959 |
| Regressed | Stints 22-23 | — |
| Final PB | Stint 24 | 2:01.866 |

The Porsche gave competitive pace immediately — `2:02.432` on stint 1 was already faster than the AMG's best. But the ceiling required 87 laps across 24 separate pit cycles. Each stint reset costs time to find the window again, and the final hundredths didn't appear until the car's rotation model became muscle memory.

Compare convergence patterns at Sebring:

| Car | Early pace (<10 laps) | Final PB | Laps to PB | Session cost |
|---|---|---|---|---|
| Porsche 911 | 2:02.432 | 2:01.866 | 87 | High (refinement) |
| Ferrari 296 | 2:02.149 | 2:01.927 | ~30 over 2 days | Low |
| BMW M4 | 2:02.256 | 2:02.037 | ~30 over 2 days | Low |
| AMG GT3 | 2:02.038 | 2:02.038 | Session unknown | Unknown |

The Porsche is not the AMG. The AMG at Imola was grind — 57 laps for a mediocre P31. The Porsche at Sebring is refinement — 87 laps for the fastest lap of the week. Same lap count, opposite quality of result. The Porsche gives the pace window almost immediately (stint 1) but demands patience to extract the final 0.566s.

### The Imola Reversal

At Imola in May, the Porsche was P40 with the worst S1 (`21.734`) and worst S3 (`48.592`) in a seven-car sample. It was dismissed as "separate rear-engine issue — loses immediately in S1, then fails to cash out S3."

At Sebring, the same car wins S1 (`45.641`, `+0.088s` over AMG), is P2 in S3 (`43.611`), and posts the fastest overall lap. The rear-engine rotation that kills it at Piratella makes it fast at Sebring from lap 1. At Imola, the crest-stacked corners demand rotation the rear-engine car over-delivers — the tail steps out, the driver catches it, the lap dies. At Sebring, the bumps want the car to rotate, and the rear-engine platform gives exactly what the track asks for.

### What This Says About the Driver

Four cars, four winners, all within 0.172s. The truth was never car-limited — the three months of "AMG is the expensive platform" and "heavy front-engine translation problems" and "rotation model mismatch" were identifying *cost*, not *capability*. The question was never "which car can I drive?" It was always "which car costs less to drive — physically, mentally, lap-count-wise?"

The Porsche proved it: a car that was dead last at Imola in May just posted the fastest lap across four platforms at Sebring. Not because the car changed. Because the driver learned enough about his own rotation model, between Imola and now, to extract pace from any platform on any track. The remaining variable is cost — and cost varies by track, not by car.

### What Changed in My Understanding Today

1. The Porsche 911 GT3R at Sebring is not an Imola whale — it's the fastest GT3 platform I've driven on this track, winning S1 and posting the overall best lap.
2. The Imola P40 result was a track-fit problem, not a car problem. Same car, different track, opposite result.
3. The Porsche's convergence pattern is refinement (87 laps for a winning result), not grind (57 laps for a mediocre result like the AMG at Imola). Same lap count, opposite relationship with the car.
4. "Car A is bad" is a fundamentally incomplete statement. Every conclusion from the Imola era needs the suffix "...at Imola." Every car works somewhere. The driver's job is to find where.
5. Four cars, four different sector winners, all within 0.172s — the driver is not car-limited. The three months of analysis identified cost, not capability.
6. The rear-engine platform's rotation model is exactly what Sebring's bumps want — the car rotates *into* the surface, not against it. At Imola, Piratella over-rotates it. Track decides the personality.

## 2026-07-18

### Session Context

- Track: Sebring International Raceway
- Car: Porsche 911 GT3R
- Session type: 45-minute offline race against 98% AI, full ELMS grid (21 LMP2, 13 LMGT3)
- Driver tag: `oldark.`
- Goal: complete the four-car Sebring race comparison, test whether the hotlap pace translates to race conditions

### Porsche 911 GT3R Race Stint

Same race format as the Jul 13 (AMG), Jul 14 (Ferrari) sessions. Lift-and-coast throughout. Session ended prematurely on lap 23 after clipping Sunset corner, breaking the front-right suspension.

**Porsche race stint 1 (15 clean laps, excluding blue flags and broken suspension):**

| | Time |
|---|---|
| Best | 2:02.635 |
| Median | 2:03.035 |
| Worst* | 2:04.583 |
| StDev | 0.456s |
| Range | 1.948s |

*excluding traffic, incident, and broken suspension laps

### Three-Car Race Comparison (Sebring, Jul 13-18)

Same track, same race format, same AI:

| | Porsche 911 | Ferrari 296 | AMG GT3 |
|---|---|---|---|
| Best | 2:02.635 | 2:02.443 | 2:02.902 |
| Median | **2:03.035** | 2:03.044 | 2:03.276 |
| Worst* | 2:04.583 | 2:04.716 | 2:04.575 |
| StDev | **0.456s** | 0.638s | 0.609s |
| Range | 1.948s | 2.273s | 1.673s |

The Porsche wins on median (by `-0.009s` over Ferrari) and consistency (`0.456s` — the tightest of all three cars). Ferrari has the best raw lap. AMG has the best worst-lap containment. Each car wins a different metric — no platform is dominant across all categories.

Hotlap-to-race conversion:

| | Hotlap PB | Race Best | Race Median | Best Δ | Median Δ |
|---|---|---|---|---|---|
| Ferrari | 2:01.927 | 2:02.443 | 2:03.044 | +0.516s | +1.117s |
| Porsche | 2:01.866 | 2:02.635 | 2:03.035 | +0.769s | +1.169s |
| AMG | 2:02.038 | 2:02.902 | 2:03.276 | +0.864s | +1.238s |

Ferrari carries hotlap pace into race trim most efficiently on both best and median delta.

### Why the Porsche Is Popular in Endurance

The `0.456s` standard deviation explains the 911's endurance reputation. That's quali-sim consistency in race trim — set cruise control and the car just repeats. The rear-engine platform rewards discipline: mid-corner rotation feels satisfying through the apex, the rear squats under power on exit, and the lap times stay in a tight band. But push past the edge once — the Sunset corner clip on lap 21 — and the pendulum swings hard. Broken suspension, three hobbled laps, session over.

The AMG is safer but slower — `0.609s` stdev, `2:03.276` median. The Ferrari is faster but looser — `0.638s` stdev, `2:03.044` median. The Porsche threads the needle: fastest repeatable pace, tightest consistency, but charges interest on mistakes. Metronomic until it's not, with a repair bill when you forget.

### What Changed in My Understanding Today

1. The Porsche 911 GT3R delivered the fastest median AND tightest consistency across all three Sebring race comparisons. The hotlap ceiling translated cleanly to race conditions.
2. The Porsche's endurance character is now explained: `0.456s` stdev means metronomic repeatability, but the rear-engine pendulum means mistakes are proportionally expensive. The car rewards discipline and punishes overreach.
3. No single car dominates across all race metrics — Ferrari wins peak pace, Porsche wins consistency and median, AMG wins worst-lap containment. Car choice depends on race demand.
4. The Sunset corner suspension break is the same rear-engine pendulum that makes Piratella hostile at Imola — the rotation that helps in flow corners becomes a weapon against you when you exceed the window.

## 2026-07-19

### Session Context

- Track: Silverstone — two layouts exist
  - **ELMS:** old layout, start/finish before Copse (S1 = start→Copse→Maggotts/Becketts/Chapel, S2 = Hangar→Stowe→Vale→Club, S3 = Hamilton Straight→Abbey→Village→Wellington→Brooklands→Luffield)
  - **WEC:** new layout, start/finish on Hamilton Straight (S1 = Hamilton Straight→Copse/Maggotts, S2 = Becketts/Chapel/Hangar, S3 = Stowe→finish)
- Cars: Ferrari 296 GT3 (both layouts), Mercedes-AMG GT3 (ELMS)
- Driver tag: `oldark.`
- Last visit: December 2025
- Goal: explore new track, cross-check Ferrari vs AMG on ELMS layout, and see whether 7 months of training transferred

### Historical Context

Last Silverstone visits (December 2025):
- Ferrari 296 GT3 ELMS: `2:00.866`
- Mercedes-AMG GT3 ELMS: `2:01.835`

Today's results after 7 months with no Silverstone practice:
- Ferrari 296 GT3 ELMS: `2:00.698` (−0.168s, 22 laps)
- Ferrari 296 GT3 WEC: `2:00.357` (7 laps)
- Mercedes-AMG GT3 ELMS: `2:00.659` (−1.176s, 69 laps)

### Silverstone ELMS — Ferrari 296 GT3

- **Ferrari 296 GT3:** `2:00.698`, **P20/135** (raw) / P19/134 cleaned (excluding bugged `subaris` 1:11.165)
- P1 (real): `lwhitehead_` `1:57.668` (CDA)
- Sectors: `29.147 / 35.018 / 56.533`
- Gap to P1: `+3.030s`
- 105% cut: `2:03.551` — estimated qualified pool ~85-90

Raw percentile: ~14.8% (between 10th and 20th percentile). Weakest result of the three — likely first-session exploration rather than an optimized benchmark.

### Silverstone WEC — Ferrari 296 GT3

- **Ferrari 296 GT3:** `2:00.357`, **P13/196**
- P1: `lwhitehead_` `1:57.875` (CDA)
- Sectors: `35.512 / 49.824 / 35.021`
- Gap to P1: `+2.482s`

| Percentile | Time |
|---|---|
| 1% | 1:59.627 |
| 5% | 2:00.283 |
| 10% | 2:00.881 |
| 50% | 2:04.438 |

Raw percentile: ~6.6% (between 5th and 10th). Strongest result of the day — just 0.074s from top 5%. Achieved in only 7 laps after the ELMS session.

Note: sector times differ between layouts because sectors are divided differently. Total lap time should converge for the same driven line — the 0.341s gap between WEC and ELMS Ferrari laps is session variance, not a layout artifact. But the start/finish position matters psychologically: WEC layout starts at ~260 km/h on Hamilton Straight with a free straight to settle, while ELMS starts approaching Copse braking zone immediately.

### Silverstone ELMS — Mercedes-AMG GT3

- **AMG GT3:** `2:00.659`, **P6/81**
- P1: `lwhitehead_` `1:58.033` (CDA)
- Sectors: `29.180 / 34.883 / 56.596`
- Gap to P1: `+2.626s`

| Percentile | Time |
|---|---|
| 1% | 1:59.669 |
| 5% | 2:00.504 |
| 10% | 2:01.311 |
| 50% | 2:03.515 |

Raw percentile: ~7.4% (between 5th and 10th). Pool is small (81 entries) — one of the thinnest boards observed — so percentile interpretation carries lower confidence. Direct Ferrari-vs-AMG comparison is valid regardless.

**Convergence cost:** 69 laps to produce `2:00.659` vs 22 laps for Ferrari's `2:00.698`. The AMG beat Ferrari by 0.039s — a margin smaller than statistical noise — at a 3:1 lap-count ratio. Same Imola-era pattern: the lap exists, but the platform demands disproportionate investment to access it.

The AMG session was driven by curiosity: can the AMG beat the 296 at Silverstone? Answer: technically yes, but at unsustainable cost. A projected 2:00.3xx felt achievable with more grinding but was abandoned in favor of the WEC layout Ferrari session (which produced a better result in 7 laps anyway).

### Ferrari vs AMG Direct Comparison (ELMS)

| Car | Time | S1 | S2 | S3 | Gap |
|---|---|---|---|---|---|
| AMG GT3 | 2:00.659 | 29.180 | **34.883** | 56.596 | — |
| Ferrari 296 | 2:00.698 | **29.147** | 35.018 | **56.533** | +0.039s |

- S1: Ferrari +0.033s
- S2: **AMG +0.135s** (decisive)
- S3: Ferrari +0.063s

AMG wins the middle sector by a commanding margin and posts the faster lap despite losing both S1 and S3. S2 at Silverstone ELMS contains Hangar Straight → Stowe → Vale → Club — loaded sweepers and traction zones where the AMG's planted rear allows early, committed throttle application on exit. This is the same mechanism observed at Sebring: once past the rotation phase, the AMG's rear stability becomes a weapon rather than a liability.

This continues the Sebring Jul 12 finding: the AMG problem is a **corner-type problem** (brake-release rotation on smooth crests), not a universal platform flaw. Silverstone S2 rewards exit traction — exactly where the AMG's design is an asset, not a liability.

### Transfer Validation

7 months of zero Silverstone practice. The gain from December 2025:
- Ferrari: −0.168s (from `2:00.866`)
- AMG: −1.176s (from `2:01.835`)

The Ferrari delta is pure general development — everything learned at Imola, Spa, and Sebring between April and July transferred without track-specific practice. The AMG delta is even larger because the December 2025 AMG lap predated the entire journal's technique evolution (rotation model, downshift timing, diff preload understanding, prediction-triggered release workaround).

### Physical Cost of Silverstone

Silverstone causes sustained isometric load against the FFB motor with minimal recovery windows. Maggotts/Becketts/Chapel is a continuous ~15-second load cycle — pinned sideways under alternating direction with no straight long enough to fully release tension. The load cell means braking foot pushes against fixed resistance lap after lap with no float.

Result: arms sore from steering torque, throttle and braking foot sore from sustained pedal pressure. 69 AMG laps compounded the cost because the AMG demands additional hand input to compensate for missing rotation cues. Somatic fatigue — body soreness and sleepiness — was the reason Silverstone was abandoned in December 2025 in favor of Sebring. Today confirmed the same pattern.

Silverstone is not a slow track — it's an expensive track, and the currency is your body.

### What Changed in My Understanding Today

1. Silverstone is a new track in the journal — no prior baseline exists.
2. 7 months of training transferred cleanly: Ferrari improved 0.168s without a single lap of Silverstone practice in between.
3. The AMG is faster than Ferrari at Silverstone ELMS (by 0.039s), with the margin coming entirely from S2 flow-corner stability. This continues the pattern that the AMG is not universally hostile — only on corner types that demand brake-release rotation.
4. Silverstone S2 (Hangar/Stowe/Vale/Club) is the AMG's best sector — consistent with the finding that loaded sweepers with strong exit traction zones favor the front-engine planted-rear architecture.
5. The ELMS layout pools are thin (81-135 entries), suggesting WEC-layout leaderboards are preferred for robust percentile analysis.
6. The AMG convergence tax reappeared at Silverstone: 69 laps for a result Ferrari gave in 22. Same pattern as Imola, now replicated on a fourth track.
7. Silverstone is a physically expensive track due to sustained isometric load with few recovery windows. The AMG's additional hand-input cost makes it even more punishing.
8. The December 2025 abandonment of Silverstone was not a pace decision — it was a sustainability decision. The journal's entire trajectory (Spa → Imola → Sebring) was shaped by which tracks allowed training volume without wrecking the body.
9. Even without gravity, sustained FFB tension + load cell pressure + no float windows = real physical fatigue. Sim rig soreness is a legitimate training constraint, not just discomfort.

## 2026-07-20

### Session Context

- Track: Silverstone (ELMS layout)
- Same-day sessions:
  - Ferrari 296 GT3: `16 / 6 / 10`, best `2:00.216`
  - Mercedes-AMG GT3 Evo session 1: `18 / 3 / 15`, best `2:00.660`
  - Mercedes-AMG GT3 Evo session 2: `15 / 4 / 11`, best `2:00.532`
  - Porsche 911 GT3R: `46 / 15 / 31`, best `2:00.446`
- Driver tag: `oldark.`
- Goal: continue Jul 19 Silverstone work and test whether pace survives repeated same-day platform jumps with rest breaks in between

### Progression

| Stint | Laps | Best |
|---|---|---|
| Stint 1 | 5 | 2:00.812 |
| Stint 2 | 7 | 2:00.557 |
| Stint 3 | 1 | — |
| Stint 4 | 3 | **2:00.216** |

Clean descending staircase: `2:00.812` → `2:00.557` → `2:00.216`. No regression between stints. The Ferrari was teachable from lap 1.

### Leaderboard Result

- **Ferrari 296 GT3:** `2:00.216`, **P12/132** (P11 cleaned, excluding bugged `subaris` 1:11.165)
- P1 (real): `lwhitehead_` `1:57.668` (CDA)
- Sectors: `29.110 / 35.032 / 56.074`
- Gap to P1: `+2.548s`

### Day-over-Day Delta

| | Jul 19 | Jul 20 | Delta |
|---|---|---|---|
| Time | 2:00.698 | 2:00.216 | **−0.482s** |
| Rank | P20 | **P12** | +8 |
| S1 | 29.147 | 29.110 | −0.037 |
| S2 | 35.018 | 35.032 | +0.014 |
| S3 | 56.533 | 56.074 | **−0.459** |
| Laps | 22 | 16 | — |

S3 is 95% of the entire improvement. The Ferrari's rotation model activated in S3 — the Abbey/Village/Wellington/Brooklands/Luffield sequence. The car pays the rotation invoice once at entry and the driver cashes out through the exit phase. S1 ticked up slightly, S2 bled a negligible 0.014s.

### Transfer Validation — Part 2

The opening flyer of the session (`2:00.812`, stint 1) was already 0.054s faster than the December 2025 PB (`2:00.866`), which required grinding to reach. The first flying lap of a fresh session cleared a 7-month-old benchmark. Strictly speaking, there was one isolated Ferrari return on `2026-01-12` (`2:01.280`), so Jul 19-20 should be read as the first sustained return since December rather than the literal first visit. That correction does not change the main point: the journal's cumulative effect — everything from Imola, Spa, Sebring, and the AMG VC diagnostic — transferred cleanly back to Silverstone.

### Same-Day Platform Switch Test

Jul 20 functioned as a controlled platform-switch experiment:

1. Ferrari first at noon
2. about 30 minutes rest, then straight into AMG
3. longer break, then back to AMG
4. about 3 hours away plus a nap, then straight into Porsche

Same-day Silverstone ELMS bests:

| Car | Session Totals (Total / Valid / Invalid) | Best |
|---|---:|---:|
| Ferrari 296 GT3 | `16 / 6 / 10` | **2:00.216** |
| Porsche 911 GT3R | `46 / 15 / 31` | **2:00.446** |
| Mercedes-AMG GT3 Evo | `33 / 7 / 26` | **2:00.532** |

Spread from fastest to slowest across the three main platforms: only `0.316s`.

This is the real revelation of the last two days: Silverstone still feels physically expensive, but the old idea that it is a core weak circuit is no longer supported by the stopwatch. The pace now transfers across multiple architectures on the same day, even with long interruptions.

### AMG Follow-Up

AMG session 1 immediately after Ferrari:

- Session totals: `18 / 3 / 15`
- Best: `2:00.660`
- Read: survival problem rather than fluent progression. Too many one-lap aborts from spins/flat-spotted tyres and immediate pit returns.

AMG session 2 after a longer break:

- Session totals: `15 / 4 / 11`
- Best: `2:00.532`
- Stint progression: `2:01.260` → `2:00.677` → `2:00.532`

Important read:

- sub-`2:01` is now a real AMG Silverstone baseline
- but the valid-rate remains terrible (`21.2%` across both AMG sessions)
- the car can reach the number, but it still does not give the number cheaply

This confirms a sharper distinction:

- Ferrari baseline arrives
- AMG baseline is extracted

The gap between Ferrari and AMG on delivered best lap (`0.316s`) is small. The gap in cost of residency inside the pace window is large.

### Porsche Return Shock

After about 3 hours away from the rig, a nap, and a straight jump into a fourth platform, the Porsche produced:

- Session totals: `46 / 15 / 31`
- Best: `2:00.446`, **P9/131**
- Sectors: `29.045 / 35.032 / 56.369`

Historical Porsche Silverstone ELMS PB from 2025:

- `2:01.347`

Improvement:

- `−0.901s`

The strongest signal was not the final lap, but the early re-entry pace:

- Stint 2 already produced `2:01.178`

In 2025, `2:01.3xx` Porsche was a peak event that did not reliably repeat. On Jul 20, `2:01.178` became opening-price pace and the session later reached `2:00.446`.

This means last year's Porsche ceiling became this year's warm-up band.

An additional consistency surprise:

- Porsche hotlap valid-rate in Dec 2025: `104 / 34 / 70` = `32.7%`
- Porsche Jul 20 valid-rate: `46 / 15 / 31` = `32.6%`

So the Porsche did not become easier. The chaos rate stayed the same. The ceiling moved by almost a full second. That points to driver development much more than track familiarity or patch effect.

### Pool Decay Note

The board shrank from 135 (Jul 19) to 132 (Jul 20) — 3 entries dropped between days. Consistent with a board where submissions are sparse and entries can expire. Further evidence that the ELMS layout is not actively maintained by the community.

### What Changed in My Understanding Today

1. The Ferrari took only one session of familiarization before delivering serious pace. Day 2 improvement was large (−0.482s) and concentrated in S3 — the corner type that rewards the native rotation model.
2. The opening flyer beating a 7-month-old PB confirms that the transfer from other tracks is genuine, not session-specific luck.
3. Jul 20 is better read as one continuous same-day platform-switch experiment than as separate isolated sessions. Ferrari, AMG, and Porsche all landed inside a `0.316s` window despite rest breaks, fatigue, and even a nap.
4. Silverstone still carries a real physical toll, but the stopwatch no longer supports calling it a weak circuit. The old subjective read survives; the old performance read does not.
5. The AMG now has a real sub-`2:01` baseline at Silverstone, but it still demands pit-reset-heavy grind to stay there. Ferrari remains the cheapest resident of the pace window.
6. The Porsche result is one of the strongest transfer proofs in the whole journal: after a long break and same-day car swapping, it still produced `2:00.446`, almost a full second faster than the 2025 PB.
7. The Porsche valid-rate staying almost identical to 2025 while the lap time improved by `0.901s` proves the platform did not become easier; the driver became faster.
8. The ELMS board is not just small — it's actively decaying. 132 entries and shrinking reinforces that this layout is a graveyard.

## 2026-07-22

### Session Context

- Track: Silverstone (ELMS layout)
- Car: Porsche 911 GT3R
- Session type: 45-minute offline race simulation against `98%` AI
- Grid: full ELMS field (`LMP2`, `LMP3`, `LMGT3`)
- Driver tag: `oldark.`
- Goal: test whether the Jul 20 Porsche hotlap breakthrough translates into real race pace, and compare against the 2025 Porsche Silverstone race baseline

### Race Stint Read

Lap sample:

- Out-lap: `2:12.578`
- Early clean pace repeatedly appeared in the low-`2:01s` to low-`2:02s`
- Major contamination points:
  - laps `7-9`: LMP2 blue-flag sequence
  - laps `16-17`: more LMP2 blue-flag interruption
  - lap `19`: LMP2 crashes at Maggotts blocked the track

#### Clean-ish race window

Using laps `2, 3, 4, 5, 6, 10, 11, 12, 13, 14, 15, 18, 20, 21, 22`:

- Best: `2:01.482`
- Median: `2:02.061`
- Avg: `2:02.227`

Direct read:

- The Porsche translated hotlap pace into race trim cleanly.
- The car was immediately race-usable; lap `2` was already `2:01.482`.
- Once settled, the stint repeatedly returned to a low-`2:02` operating window.

### Comparison With 2025 Porsche Silverstone Race Pace

Reference 2025 Porsche race sample (same track, older physics/BOP generation):

- Best clean race lap: `2:02.298`
- Clean-ish median: approximately `2:03.2x`

2026 delta:

- Best-lap gain: about `−0.816s`
- Median gain: about `−1.1s`

This is far too large to explain by patch effect alone. The changelog can justify leaderboard reset and some absolute movement, but not a full-second race-median jump on its own. The dominant variable is driver development.

### Late-Stint Read: Tyres, Traffic, or Body?

Subjectively, the Porsche felt like Silverstone tyre degradation started leaning on the car around lap `15`. But the objective late-stint sample is contaminated by three overlapping factors:

1. multiclass traffic and blue flags,
2. the lap-`19` LMP2 crash blockage,
3. driver fatigue.

Most important subjective note:

- from about lap `18` onward, full-body fatigue was obvious and sweating increased significantly.

Correct interpretation:

- tyre-age onset is plausible,
- but this stint does **not** isolate tyre degradation cleanly,
- so the late-stint slowdown should be classified as a whole-system phase (traffic + body + possible tyre fade), not as pure tyre evidence.

### Porsche Race Character at Silverstone

What the stint reinforced:

- Porsche is hard to tame at Silverstone,
- but once inside the window it gives a special kind of comfort and stability,
- race pace and subjective ease are unusually strong while the tyres are alive.

This sharpens the Porsche read relative to AMG and Ferrari:

- Ferrari gives pace cheapest,
- AMG makes pace expensive to access,
- Porsche is hard to unlock, but once unlocked it gives a very stable and confidence-rich race window.

### Additional Silverstone Technique Learning

The strongest additional learning from the Silverstone block is not car-specific setup, but a cleaner control model for the circuit itself.

1. Load-cell foot-force ceiling increased: `45 kg -> 55 kg`
   - Old mapping: `45 kg` foot force = `100%` brake input.
   - New mapping: `55 kg` foot force = `100%` brake input.
   - This gives more modulation headroom near the top of the brake trace and reduces accidental brake spikes.
   - The result is cleaner platform preparation instead of over-braking and compensating with rushed steering.

2. Stop being heroic into Maggotts/Becketts/Chapel
   - Old instinct: late brake, throw the car quickly, protect entry speed.
   - New solution: brake earlier, arrive organized, hold the apex sequence, and launch out.

   This matters because Silverstone punishes ego-braking more than it rewards it. The complex is not won by one brave input; it is won by not poisoning the next several seconds of the lap.

3. Once the rear is settled, commit harder
   - Earlier braking and cleaner platform preparation create a more stable rear.
   - That stability then supports much stronger throttle commitment through and out of the sequence.

4. Do not over-downshift
   - A major hidden habit carried over from older driving patterns was dropping too far down the box because lower RPM sounded and felt sluggish.
   - The real correction learned from the AMG VC work is that lower gear only helps if it does not disturb the platform first.

   Silverstone example:
   - accidental 2nd-gear downshift into Chapel immediately flipped the delta from green to about `+0.2s` red on exit,
   - proving that extra RPM and engine urgency can be fake speed if they cost minimum speed, platform calm, and throttle confidence.

5. The Maggotts fear was backwards
   - The old fear was entering Maggotts too slow, which encouraged late braking and fast hands.
   - That created rear grip loss, messy Becketts entry, and sometimes a spin.
   - The better solution turned out to be earlier braking, earlier throttle, apex ownership, and letting power plant the rear.

   The sequence repair is:
   - organize Maggotts,
   - shape Becketts,
   - place Chapel,
   - catapult onto Hangar.

This is why Silverstone now reads as a deeply technical track rather than just a bravery circuit. It rewards:

- platform preparation,
- apex ownership,
- downshift discipline,
- and commitment only after settlement.

### What Changed in My Understanding Today

1. The Jul 20 Porsche hotlap result was real; the pace converted into race trim immediately.
2. Silverstone Porsche race pace improved by roughly a full second on median versus the 2025 baseline, which strongly supports genuine driver growth rather than patch-only explanation.
3. The Porsche's race comfort at Silverstone is exceptional once the car is inside its window; subjective stability and repeatability are a major strength.
4. The late-stint slowdown in this run cannot be cleanly assigned to tyre degradation because traffic, blocked track, and driver fatigue all overlapped.
5. Silverstone remains physically expensive enough that fatigue itself is now a meaningful analytical variable, not just background discomfort.
6. The biggest Silverstone-specific driving upgrade is conceptual: stop treating the fast complexes as hero-corner opportunities and start treating them as platform-sequence problems.
7. The AMG VC downshift lesson generalized beyond Spa: over-downshifting is not aggressive driving, it is often hidden sabotage.
8. The old Silverstone weakness was partly technical misunderstanding, not just lack of track time or physical discomfort.

## 2026-07-23

### Session Context

- Track: Silverstone (ELMS layout)
- Car: Ferrari 296 GT3
- Session type: 45-minute offline race simulation against `98%` AI
- Grid: full ELMS field (`LMP2`, `LMP3`, `LMGT3`)
- Driver tag: `oldark.`
- Goal: re-run the same race format used on Jul 22 with the Porsche and test whether the Ferrari still carries the best overall Silverstone race package

### Race Stint Read

Lap sample:

- Out-lap: `2:11.804`
- Major contamination points:
  - laps `9-11`: LMP2 blue flags
  - laps `16-18`: more LMP2 blue flags
  - lap `23`: LMP2 blue flags plus catching LMGT3 backmarkers

#### Clean-ish race window

Using laps `2, 3, 4, 5, 6, 7, 8, 12, 13, 14, 15, 19, 20, 21, 22`:

- Best: `2:00.922`
- Median: `2:01.524`
- Avg: `2:01.541`

Direct read:

- The Ferrari immediately produced serious race pace; lap `3` was already `2:00.922`.
- Laps `3-8` sat in a very strong low-`2:01.0-2:01.2` band.
- After traffic disruptions, the car repeatedly returned to low-`2:01.5-2:01.7` pace.

### Comparison With 2025 Ferrari Silverstone Race Pace

Reference 2025 Ferrari race sample:

- Best clean race lap: `2:02.105`
- Clean-ish median: approximately `2:02.6x`

2026 delta:

- Best-lap gain: about `−1.183s`
- Median gain: about `−1.1s`

Another clean calibration point:

- 2025 Ferrari Silverstone qualifying peak: `2:00.866`
- 2026 Ferrari Silverstone race best: `2:00.922`

Meaning:

- current race pace is essentially sitting on top of last year's qualifying ceiling,
- which strongly rejects the old assumption that Silverstone Ferrari pace would inevitably collapse mid-stint from tyre abuse.

### Ferrari vs Porsche (Silverstone Race Trim)

Using the Jul 22 Porsche clean-ish race window:

| | Ferrari 296 | Porsche 911 | Delta |
|---|---:|---:|---:|
| Best | 2:00.922 | 2:01.482 | **−0.560s** |
| Median | 2:01.524 | 2:02.061 | **−0.537s** |
| Avg | 2:01.541 | 2:02.227 | **−0.686s** |

This is important because the Porsche felt exceptional on Jul 22. Despite that, the Ferrari still comes out clearly faster in race trim here while remaining easier to access than AMG.

### Tyre Behavior Re-Read

An old prejudice going into Silverstone was that the Ferrari would struggle badly from mid-stint onward because it would overheat and eat the tyres. The Jul 23 race and the tyre screenshot argue against that old read.

Observed tyre temperatures at the end of the Ferrari run:

- FL `84C`
- FR `74C`
- RL `84C`
- RR `77C`

For comparison, the Jul 22 Porsche tyre snapshot showed:

- FL `86C`
- FR `78C`
- RL `90C`
- RR `83C`

Ambient/track conditions were close enough to compare meaningfully:

- Ferrari: `20C` ambient / `28C` track
- Porsche: `23C` ambient / `31C` track

Interpretation:

- the Porsche session was slightly warmer,
- but the shape of the tyre distribution still matters,
- and the Porsche loaded the outside rear much harder than the Ferrari did.

Important correction:

- the hottest Porsche tyre was **rear-left**, not rear-right.

That makes physical sense at clockwise Silverstone: the long fast right-handers load the left-side tyres, and the Porsche's rear-engine platform concentrates more of that work into the loaded rear tyre once the car is leaned on.

Corrected Ferrari conclusion:

- the old Ferrari Silverstone tyre-fear was probably exaggerated by the old driving model,
- not just by the car itself.

The current technique package:

- more load-cell headroom,
- less heroic late-braking,
- cleaner apex ownership,
- less over-downshifting,
- more commitment after settlement,

appears to have turned the Ferrari from a tyre-hostile Silverstone car into a very balanced race platform.

### Physical Cost Note

The physical demand remained consistent with Jul 22:

- sweating,
- sore right leg,
- sore left upper arm.

So the Silverstone pace story changed dramatically over the last year, but the bodily tax did not. The track is still physically expensive even when the numbers are now strong.

### What Changed in My Understanding Today

1. The Ferrari is currently the fastest Silverstone race platform in my hands, not just the cheapest one.
2. The old belief that Ferrari would inevitably overheat its tyres mid-stint at Silverstone is now much weaker; the current race and tyre data do not support that prejudice strongly.
3. Current Ferrari Silverstone race pace is essentially equal to last year's Ferrari qualifying peak, which is one of the clearest markers of overall development in this whole journal.
4. The Porsche's excellent Jul 22 comfort and stability remain real, but the Ferrari still beats it clearly on delivered race pace.
5. Silverstone still charges a heavy physical toll, but it is now a strong circuit rather than a weak one by the stopwatch.

## 2026-07-26

### Session Context

- Track: Autódromo José Carlos Pace (Interlagos)
- Car: Ferrari 296 GT3 2023
- Driver tag: `oldark.`
- Session type: practice hotlap, 7 stints
- Last visit: January 26, 2026 (~6 months absence)
- Goal: test cross-track transfer after Silverstone/Sebring/Spa block, and validate whether the Ferrari can immediately clear the old Interlagos PB

### Session Summary

Overall session:

- Laps (all / valid / invalid): `29 / 17 / 12`
- Average: `1:36.513`
- Best: **`1:34.942`**
- Valid rate: `58.6%`

Stint progression:

| Stint | Laps | Best |
| --- | ---: | ---: |
| Stint 3 | 4 | 1:36.813 |
| Stint 4 | 7 | 1:35.249 |
| Stint 5 | 7 | 1:35.072 |
| Stint 6 | 3 | 1:35.287 |
| Stint 7 | 6 | **1:34.942** |

Direct read:

- The session produced a clean staircase from `1:36.8` down to `1:34.9`.
- The final breakthrough came in Stint 7, after a new setup baseline was established in Stint 5.
- The 1.871 s progression within one session shows the ceiling was not yet mapped, not that the driver was out of shape.

### Setup IQ Intervention (Stint 5)

The starting point was the Coach Dave aggressive qualifying setup, which included a very high diff preload (`110 Nm`). Mid-session, Coach Dave Setup IQ suggested two changes:

| Parameter | Before | After | Reason |
| --- | --- | --- | --- |
| Diff preload | `110 Nm` | `50 Nm` | Reduce locked-diff amplification of drivetrain inputs; restore rear compliance and rotation |
| Brake bias | `~49%` | `50.5%` | Move forward to give front axle authority under Interlagos's heavy braking zones |

The diff preload change was not contradictory — it moved the car back toward my preferred low-preload Ferrari baseline. The surprise was that I had already beaten the 6-month-old PB while still on the aggressive `110 Nm` setup. That means the raw driver level had risen underneath the setup; lowering preload just made the car easier to extract.

The truly counter-intuitive change was brake bias. I had generalized rearward BB as the rotation solution, but Interlagos wanted the opposite.

The effect was immediate. After Stint 5 the car became more predictable under braking, more willing to rotate without requiring rear yaw confirmation, and easier to place through the infield.

### Leaderboard Result

- **Ferrari 296 GT3:** `1:34.942`, **P10/236**
- Gap to P1 (`shoyopride`, `1:33.872`): `+1.070s`
- Gap to P2–P5 cluster: `+0.248s` to `+0.270s`
- Gap to P9 (`vvaco`, `1:34.920`): `+0.022s`
- Gap to P11 (`macko0624`, `1:34.948`): `−0.006s`
- CDA percentile: between top `2.5%` (`1:34.865`) and top `5%` (`1:35.008`)

Field context:

- P1 sits in a separate `1:33.8` band; the realistic front pack is P2–P5 at `1:34.67–1:34.69`.
- The local window around P10 is compressed: P9–P11 are separated by only `0.028s`.

### 105%-Qualified Analysis

Applying the 105% rule adopted on 2026-07-10:

- **P1 time:** `1:33.872` = `93.872 s`
- **105% threshold:** `93.872 × 1.05` = `98.566 s` = **`1:38.566`**
- **My lap as % of P1:** `94.942 / 93.872` = **101.14%** — comfortably inside the qualifying window

The board has `236` total entries. The 105% cutoff sits between the 70th percentile (`1:38.342`) and the 80th percentile (`1:38.992`), which means roughly **26–27% of entries are excluded** and the qualified pool is approximately **172–175 entries**.

| Metric | Raw | 105%-qualified |
|---|---|---|
| Position | P10 / 236 | P10 / ~174 |
| Percentile | **~top 4.2%** | **~top 5.7%** |

The raw percentile was slightly inflated by the board's tail. The 105%-qualified correction is modest (~1.5 percentage points), but it is the more honest competitive signal.

### TrackTitan Cross-Platform Verification

Same lap submitted to TrackTitan:

| Metric | Value |
|---|---|
| Position | **P21 / 545** |
| Raw percentile | **~top 3.8%** |
| Entry at ~105% cutoff (`1:38.5x`) | **P397** |
| Estimated qualified pool | **~397 / 545** |
| 105%-qualified percentile | **~top 5.3%** |

Cross-platform summary:

| Platform | Raw pct. | 105%-qualified pct. |
|---|---|---|
| CDA | ~4.2% | **~5.7%** |
| TrackTitan | ~3.8% | **~5.3%** |

After filtering, both platforms converge to **~top 5.5%**. The raw percentiles diverge because TrackTitan has a much longer casual tail, but the 105% cutoff removes that distortion. P397 on TrackTitan sitting almost exactly at the `1:38.566` threshold confirms the CDA standing is real, not a board artifact.

The key context does not change: P2–P5 remain the realistic target at ~0.25 s ahead, and P9–P11 are within hundredths.

### Sector Breakdown

Own sectors: `25.375 / 47.829 / 21.738`

| Sector | Time | CDA 5% cutoff | CDA 2.5% cutoff | Relative read |
| --- | ---: | ---: | ---: | --- |
| S1 | 25.375 | 25.424 | 25.374 | Strongest sector; just outside top 2.5% |
| S2 | 47.829 | 47.845 | 47.670 | Weakest sector; just inside top 5% |
| S3 | 21.738 | 21.702 | 21.678 | Solid; inside top 5%, near top 10% edge |

Versus the realistic front pack (P2–P5):

| vs | S1 delta | S2 delta | S3 delta | Total delta |
| --- | ---: | ---: | ---: | ---: |
| P2 ramster42 | +0.118 | +0.095 | +0.057 | +0.270 |
| P3 .sebastyx | +0.035 | +0.205 | +0.029 | +0.269 |
| P4 ._gargamel._ | −0.168 | +0.303 | +0.133 | +0.268 |
| P5 baen_10 | +0.005 | +0.254 | −0.011 | +0.248 |

Read:

- S1 is competitive against everyone except P2.
- S2 is the variable sector; sometimes close, sometimes 0.2–0.3 s off.
- S3 is generally competitive but not a strength.
- The infield (S2) is the remaining ceiling.

### Historical Context

Previous Interlagos PBs:

- All-car PB: `1:35.260` (Ford Mustang GT3, Jan 26, 2026)
- Previous Ferrari PB: `1:35.438` (Dec 23, 2025)

Today's result:

- Beat the old all-car PB by `0.318 s`.
- Beat the old Ferrari PB by `0.496 s`.
- Did it in 29 laps after 6 months away from the track.

### What Changed in My Understanding Today

1. Cross-track transfer is now a reliable pattern: months away from Interlagos, and the first serious session clears the old benchmark.
2. The aggressive qualifying setup's `110 Nm` diff preload was hiding driver-level gains. I beat the old PB despite that preload, not because of it. Moving to `50 Nm` aligned with my preferred low-preload baseline and made the car easier to extract.
3. The general rearward-BB rule is not universal. Interlagos's heavy braking zones want a more forward bias to keep the rear planted under braking and let the front axle drive rotation.
4. Low diff preload is not just a Ferrari preference; it is a forgiveness tool that absorbs drivetrain impulses and makes the rear more compliant.
5. The Ferrari 296 GT3 remains the strongest dense-board benchmark car in my hands, even at a track where the Mustang previously held the outright PB.
6. The gap to the realistic front pack (~0.25 s to P2–P5) is much smaller than the gap to P1 (1.07 s). shoyopride's `1:33.872` may be an outlier alien lap; P2–P5 should be the near-term target.
7. At this level, hundredths move multiple positions. P9–P11 are separated by less than 0.03 s.
8. S2 (the infield) is the only sector still leaving meaningful time on the table relative to the front pack.

### Practical Rule Update

- For Interlagos Ferrari baseline, use `50 Nm` diff preload and `50.5%` brake bias as the starting point.
- Stop assuming rearward BB is always the rotation solution. On tracks with heavy braking zones and traction-limited exits, a forward bias can be faster.
- Diff preload is a damping/forgiveness tool, not a "more is better" parameter. When the car feels locked-in and unwilling to rotate on power, reduce preload first.
- For compressed elite windows, treat rank as a hundredths game rather than a tenths game.

### Next Analysis Step

1. Lock in the Stint 5 setup as the Interlagos Ferrari baseline.
2. Use Delta+ to identify which corners in S2 are bleeding time versus the P2–P5 front pack.
3. Test the same setup logic on the Mustang and Lexus at Interlagos; both could potentially dip into the `1:34.6–1:34.7` range.
4. Ignore the gap to P1 for now; chase the ~0.25 s gap to P2–P5.

## 2026-07-27

### Session Context

- Track: Silverstone (ELMS layout)
- Cars: Mercedes-AMG GT3 Evo, Ferrari 296 GT3
- Session type: AMG Virtual Championship Division 2 fixed-setup preparation
- Driver tag: `oldark.`
- Goal: assess open-vs-fixed-setup penalty for AMG VC, and compare against Ferrari as a reference

AMG VC Div 2 schedule: Spa, Silverstone, Imola — all with fixed setup. Silverstone was chosen because the open-setup AMG baseline was established on July 20.

### AMG GT3 — Open vs Fixed Setup

Open setup practice (July 20):

| Stint | Laps | Best |
| --- | ---: | ---: |
| Stint 1 | 5 | 2:01.260 |
| Stint 2 | 2 | — |
| Stint 3 | 4 | 2:00.677 |
| Stint 4 | 4 | **2:00.532** |

Fixed setup practice (July 27):

| Lap | Time | Note |
| --- | ---: | --- |
| 1 | 2:06.867 | Relearning fixed package |
| 2 | 2:02.276 | Window appearing |
| 3 | 2:01.617 | Best fixed lap |
| 4 | 2:02.245 | Regression |
| 5 | 2:01.617 | Repeated best |
| 6 | 2:02.245 | Repeated regression |
| 7 | 0:16.521 | Returned to pits |

Fixed-setup settings used:

- Brake bias: `44.5%`
- TC / TC Cut / TC Slip Angle: `1 / 1 / 1`
- Wheel range: default (reduced range induced understeer)

Penalty: **+1.085 s** vs open-setup PB (`2:00.532 → 2:01.617`).

### Ferrari 296 GT3 — Open vs Fixed Setup

Open setup practice (July 20):

| Stint | Laps | Best |
| --- | ---: | ---: |
| Stint 1 | 5 | 2:00.812 |
| Stint 2 | 7 | 2:00.557 |
| Stint 3 | 1 | — |
| Stint 4 | 3 | **2:00.216** |

Fixed setup practice (July 27):

| Lap | Time | Note |
| --- | ---: | --- |
| 1 | 2:14.557 | Relearning fixed package |
| 2 | 2:01.900 | Window appearing |
| 3 | 2:12.079 | Variance |
| 4 | 2:05.948 | Variance |
| 5 | 2:01.518 | Converging |
| 6 | 2:00.953 | Best fixed lap |
| 7 | 0:20.777 | Returned to pits |

Penalty: **+0.737 s** vs open-setup PB (`2:00.216 → 2:00.953`).

### Cross-Car Fixed-Setup Comparison

| Car | Open PB | Fixed best | Fixed penalty |
|---|---|---:|---:|
| Ferrari 296 GT3 | 2:00.216 | 2:00.953 | **+0.737 s** |
| Mercedes-AMG GT3 | 2:00.532 | 2:01.617 | **+1.085 s** |

Read:

- Ferrari pays a manageable fixed-setup tax and converges within 6 laps.
- AMG pays a much larger tax and does not converge cleanly — the fixed window is narrower and less repeatable.
- The difference is not driver condition; it is platform cost under fixed rules.

### AMG VC Implication

The default AMG fixed package has a locked rear and high diff preload that fight my native rotation model. In-race adjustments can compensate partially, but the control window is smaller than with open setup.

The Div 2 goal is not to match open-setup PBs. It is to find a repeatable fixed-setup band and avoid mistakes across 20-minute races.

### AMG GT3 — 30-Minute Fixed-Setup Race Simulation (Silverstone)

Later the same day, a 30-minute race simulation was run against `98%` AI with the AMG fixed setup. LMP2 and LMP3 classes were accidentally enabled, creating extra traffic, but the race pace signal is still readable.

| Lap | Time | Remark |
| --- | ---: | --- |
| 1 | 2:13.289 | Out lap |
| 2 | 2:02.721 | |
| 3 | 2:02.691 | Corrected from tracking error |
| 4 | 2:02.557 | |
| 5 | 2:02.645 | |
| 6 | 2:02.476 | **Best** |
| 7 | 2:02.693 | LMP2 Blue Flags |
| 8 | 2:05.059 | LMP2 Blue Flags |
| 9 | 2:02.501 | |
| 10 | 2:02.950 | |
| 11 | 2:03.876 | |
| 12 | 2:02.876 | |
| 13 | 2:03.519 | LMP2 Blue Flags |
| 14 | 2:02.633 | LMP2 Blue Flags |
| 15 | 2:02.904 | |

Clean race window (excluding out lap and blue-flag laps 7, 8, 13, 14):

| Metric | Time |
|---|---|
| Laps counted | 10 |
| Best | **2:02.476** |
| Median | **2:02.706** |
| Average | **2:02.320** |
| Range | 1.400 s |

All racing laps (2–15):

| Metric | Time |
|---|---|
| Laps counted | 14 |
| Best | **2:02.476** |
| Median | **2:02.707** |
| Average | **2:02.813** |

Race conversion from fixed hotlap:

| Metric | Fixed hotlap | Fixed race | Cost |
|---|---|---:|---:|
| Best | 2:01.617 | 2:02.476 | **+0.859 s** |
| Median | — | 2:02.707 | — |

Read:

- The race sim changed the fixed-AMG picture significantly. Without the tracking error, lap 3 was a normal `2:02.691`, and the entire race sat in a tight `2:02.4–2:03.0` band.
- Less than `1.0 s` from fixed hotlap to race median is strong conversion.
- The AMG fixed setup is not broken in race trim — it is capped lower than open setup, but the race window is accessible and repeatable.
- Blue flags cost roughly `0.2–0.4 s` per lap, which is normal.
- Lap 11 (`2:03.876`) was the only real outlier in clean air, and still only `1.4 s` off the best.

### What Changed in My Understanding Today

1. Interlagos proved driver condition is high; Silverstone fixed setup proved the AMG VC barrier is platform-specific, not condition-specific.
2. Ferrari suffers less under fixed setup than AMG. The AMG fixed-setup penalty at Silverstone is roughly **0.35 s larger** than the Ferrari penalty.
3. The default AMG fixed setup's locked rear and high diff preload fight my native rotation model. In-race adjustments can compensate only partially.
4. For Div 2, the AMG target is not the open-setup PB. It is a repeatable fixed-setup band roughly `0.8–1.0 s` slower than the open PB.
5. The 30-minute race sim corrected the fixed-AMG read: the car is not inconsistent or crash-prone. It ran a tight `2:02.4–2:03.0` band for 15 laps. The fixed AMG is raceable at Silverstone; it is just capped lower than the open setup.
6. Race trim conversion from fixed AMG hotlap to race median is less than `1.0 s`. That is acceptable for Div 2.
7. Reducing wheel range induced understeer on this fixed package, so default range is required and compensation must come from BB or driving style instead.

### Practical Rule Update

- For AMG VC fixed setup, do not chase open-setup PBs. Set a fixed-setup ceiling target and prioritize repeatable laps inside a safe band.
- For Silverstone fixed AMG, the current settings (BB `44.5%`, TC `1/1/1`, default wheel range) produce a usable race band. Only adjust them if a clearer improvement appears in a head-to-head test.
- Keep default wheel range if reducing it induces understeer; compensate with BB or technique instead.

### Next Analysis Step

1. Run similar fixed-setup race sims at Spa and Imola to confirm whether the same raceability holds on those tracks.
2. For AMG VC Div 2, the Silverstone race sim confirmed a repeatable `2:02.7` median is achievable. The priority is now mistake avoidance and blue-flag discipline, not finding more raw pace.
3. Test whether slightly higher TC / TC Slip (e.g. `2 / 2`) or slightly more forward BB (e.g. `45.0%`) tightens the race band, but only if the current window starts feeling unstable.

## 2026-07-29

### Session Context

- Track: Autódromo José Carlos Pace (Interlagos), Circuit de Spa-Francorchamps
- Cars: Ferrari 296 GT3 2023, Mercedes-AMG GT3 Evo 2025
- Driver tag: `oldark.`
- Session type: first practice sessions after LMU v1.4 patch (released 2026-07-28)
- Goal: assess post‑patch pace and re‑validate AMG VC Div 2 preparation

LMU v1.4 introduced updated gear ratios for the AMG GT3 and Ferrari 296 GT3, a brake thermal physics overhaul, updated CDA setups, and tyre damping changes. All previous journal baselines are pre‑v1.4.

### Interlagos Post-Patch

Two short sessions at Interlagos as a post‑patch calibration check.

Ferrari 296 GT3:

- Total: `25 / 14 / 11`
- Best: `1:34.723` — top 2.5% on CDA

Mercedes-AMG GT3:

- Total: `17 / 7 / 10`
- Best: `1:34.727` — **top 1%** on CDA

The AMG matched the Ferrari within `0.004 s` and landed top 1%. However, both boards are likely soft post‑patch (CDA resets leaderboards after major updates). The raw lap time gains (`1:34.942 → 1:34.723`, −0.219 s on Ferrari) are real. The percentiles are probably transient.

### Spa Francorchamps — AMG Fixed Setup

The more meaningful post‑patch test. The June AMG VC Spa leaderboard was a known quantity (180 entries, competitive field), so fixed‑setup improvements are directly comparable to a pre‑patch baseline.

AMG fixed setup practice (High Grip track condition):

| Lap | Time | Read |
| --- | ---: | --- |
| 1 | 2:37.189 | Out lap |
| 2 | 2:20.918 | Immediate sub‑2:21 |
| 3 | 2:20.864 | Converging |
| 4 | 2:19.996 | Broke 2:20 |
| 5 | 2:19.841 | Staying in the window |
| 6 | 1:55.383 | Invalid |
| 12 | 2:35.609 | Cooldown / reset |
| 13 | **2:19.705** | **New PB** |
| 14 | 1:35.027 | Invalid |

Session totals: `24 / 7 / 17`, plus a second short session of `5 / 2 / 3`.

AMG open setup practice (Saturated Grip track condition):

- Second session: `5 / 2 / 3`
- Best: `2:19.489`

### Context vs AMG VC Qualifying

| Session | Setup | Condition | Best |
|---|---|---|---|
| AMG VC qualifying (Jun 29) | Fixed | Standard | **2:20.022** (113 laps) |
| Today | Fixed | High Grip | **2:19.705** (9 valid push laps) |
| Today | Open | Saturated Grip | **2:19.489** |

The fixed‑setup gap: pre‑patch `2:20.022` after 113 laps → post‑patch `2:19.705` in 9 valid laps. That is **−0.317 s** with dramatically less convergence cost.

If the June AMG VC leaderboard were the benchmark, `2:19.705` would have sat around P15–P20 out of 180 — comfortably inside the Division 1 cut. For Div 2, it is front‑pack pace.

Both sessions used the same in‑race compensations as the July 27 Silverstone session (BB `44.5%`, TC `1/1/1`, default wheel range).

### Interpretation

The v1.4 changes appear to move the AMG closer to my operating window. The updated gear ratios and brake thermal overhaul likely reduce the AMG's "expensive platform" tax — the car is converging faster and producing pace with less grind. At Spa specifically, this is the best AMG fixed‑setup result in the journal by a clear margin.

The Interlagos post‑patch percentiles should be treated as soft until the boards re‑fill. The Spa results are the stronger signal because the pre‑patch AMG VC Spa baseline was well‑characterized.

### What Changed in My Understanding Today

1. LMU v1.4 moves the AMG toward my operating window. The fixed‑setup tax is smaller post‑patch.
2. The Spa fixed AMG progression was a clean convergence, not a grind — breaking 2:20 on lap 4 and holding it. This is a totally different AMG experience than the 113‑lap June qualifying grind.
3. The AMG is no longer the "expensive platform" it was pre‑patch. The gear ratio update and brake thermal changes may have widened its control window.
4. Post‑patch leaderboards are soft; raw lap time deltas are the honest metric for now. Percentiles will correct as the boards fill.

### Practical Rule Update

- All pre‑v1.4 AMG baselines are historical. New post‑patch baselines must be established for Spa, Silverstone, and Imola.
- For AMG VC Div 2, the post‑patch Spa fixed‑setup target is `2:19.7–2:20.0` rather than the pre‑patch `2:20.0–2:20.5`.

### Next Analysis Step

1. Re‑run Silverstone and Imola AMG fixed‑setup sessions post‑patch to establish new baselines.
2. Wait for post‑patch leaderboards to stabilize before drawing conclusions from Interlagos percentiles.
3. If the AMG VC Div 2 uses the v1.4 patch, the Spa preparation window is wider than expected.

## 2026-07-31

### Session Context

- Track: Daytona International Speedway Road Course
- Car: Ferrari 296 GT3 2023
- Driver tag: `oldark.`
- Session type: practice hotlap, 7 sessions across 3 days
- First visit: never driven Daytona in any sim before
- Goal: explore the track and test learning rate on completely unfamiliar circuit

### Session Progression

| Session | Date | Laps (all / valid / invalid) | Best |
|---|---|---|---|
| Stint 1 | Jul 29 a.m. | 62 / 21 / 41 | 1:46.860 |
| Stint 2 | Jul 29 p.m. | 56 / 22 / 34 | 1:46.795 |
| Stint 3 | Jul 29 evening | 43 / 16 / 27 | 1:46.889 |
| Stint 4 | Jul 30 | 61 / 27 / 34 | 1:46.709 |
| Stint 5 | Jul 30 | 17 / 7 / 10 | 1:46.690 |
| Stint 6 | Jul 30 | 40 / 19 / 21 | 1:46.860 |
| Stint 7 | Jul 31 | 35 / 16 / 19 | **1:46.521** |

Total: `314 / 128 / 186` laps. Valid rate: ~41%.

The progression is a clean learning curve — `1:46.889` down to `1:46.521` across two days, with the biggest single‑day gain of `0.169 s` on Jul 31. The regressions between stints are normal for an unfamiliar track.

### Leaderboard Result

- **Ferrari 296 GT3:** `1:46.521`, **P8/116**
- P1: `cuzz.y` (`1:46.116`)
- Gap to P1: `+0.405 s`
- Gap to P7 (`glider22`): `+0.019 s`
- Gap to P9 (`gabs_gg`): `−0.001 s`
- Pool: 116 entries (board is small — new DLC track, post‑v1.4 reset)

### Sector Breakdown

Own sectors: `27.164 / 47.113 / 32.244`

| Sector | Time | CDA 5% | CDA 10% | Read |
|---|---|---|---|---|
| S1 (oval T1 → dogleg) | 27.164 | 27.131 | 27.184 | Competitive; inside top 10% |
| S2 (dogleg → before bus stop) | 47.113 | 47.171 | 47.304 | **Strongest sector — inside top 5%** |
| S3 (bus stop → finish) | 32.244 | 32.129 | 32.197 | **Weakest sector — outside top 10%** |

S2 is the infield technical section: the dogleg kink on the oval into the technical flow corners. This is the same corner type that works at Sebring (S2 bump/flow dominance) and Interlagos (infield). The rotation‑led technique maps cleanly onto this sequence.

S3 is the bus stop chicane and the banking exit run to the finish line. This is where time is being left.

### Downshift Timing Discovery — Bus Stop

The jump from `1:46.69` to `1:46.521` came from a specific technique correction at the bus stop.

The old pattern: downshift aggressively to 3rd gear before the bus stop entry. This bled speed through engine braking, making the car feel safe. But the cost was excessive deceleration, a compromised minimum speed, and a weaker exit.

The correction: downshift to 3rd only after speed has already been bled away through braking. Let the brakes do the slowing; let the gearbox serve the exit.

This is the same pattern documented at Spa No Name (June 29) and Silverstone Chapel (July 22):

| Session | Corner | Habit | Cost | Fix |
|---|---|---|---|---|
| Spa No Name | No Name | Downshift to 2nd | +0.225 s lost (SQ5) | Stay in 3rd |
| Silverstone | Chapel | Accidental 2nd‑gear downshift | +0.2 s red delta | Stay in higher gear |
| **Daytona** | **Bus stop** | **Downshift to 3rd before entry** | **~0.17 s (whole lap)** | **Downshift only after speed bleeds** |

The habit is still active. At Daytona, I still had to consciously tell myself not to downshift prematurely. It is not automated yet. But the pattern is now clear: three tracks, three corners, same root cause — using engine braking as a substitute for braking confidence.

### What Changed in My Understanding Today

1. Daytona is a strong fit — P8 on a new track within two days of first seeing it. The S2 infield rewards the rotation‑led style just as Sebring and Interlagos do.
2. The premature downshift habit is not a one‑track anomaly. It repeats on any corner where the entry asks for clean speed maintenance rather than brute deceleration.
3. The habit is still conscious, not automatic. Catching it requires active mental overhead.
4. Bus stop is the primary remaining S3 ceiling. Once downshift timing is locked in, the next priority is braking precision and throttle commitment onto the banking.

### Practical Rule Update

- Premature downshifts are a general technique flaw, not a per‑corner quirk. The fix is universal: downshift only when the car has already lost enough speed that the RPM spike will not disturb the platform.
- Engine braking is not a braking tool. It is a consequence of gear selection, and using it to slow the car hides weak braking and costs entry speed.

### Next Analysis Step

1. Automate the bus stop downshift timing so it no longer requires conscious self‑talk.
2. Isolate the remaining S3 loss — after downshift timing, what is still costing time at bus stop entry and banking exit?
3. Monitor whether the premature‑downshift habit appears on new tracks before letting it cost lap time.

## 2026-08-01

### Session Context

- Track: Daytona International Speedway Road Course
- Car: Porsche 911 GT3R 2024
- Driver tag: `oldark.`
- Session type: single practice hotlap stint — curiosity test
- Goal: see whether the Porsche matches the Ferrari Daytona pace immediately, or reproduces its Imola‑style translation problem

### Session Summary

- Laps (all / valid / invalid): `21 / 10 / 11`
- Average: `1:48.922`
- Best: **`1:46.535`**

One session, 21 laps. No prior Porsche laps at Daytona.

### Leaderboard Result

- **Porsche 911 GT3R:** `1:46.535`, **P19/251**
- P1: `slayerpower` (`1:45.836`)
- Gap to P1: `+0.699 s`
- Gap to top 5% cut (`1:46.385`): `+0.150 s`
- Pool: 251 entries (more than 2× the Ferrari Daytona board)

### Ferrari vs Porsche at Daytona

| | Ferrari 296 GT3 | Porsche 911 GT3R |
|---|---|---|
| Best | 1:46.521 | 1:46.535 |
| Delta | — | **+0.014 s** |
| Time on track | 7 sessions, 314 laps | **1 session, 21 laps** |
| Rank | P8 / 116 | P19 / 251 |
| S1 | 27.164 | 27.106 |
| S2 | 47.113 | **47.078** |
| S3 | 32.244 | 32.351 |

The Porsche matched the Ferrari within `0.014 s` on raw lap time — and arrived there in **21 laps** instead of 314. The Ferrari required days of discovery; the Porsche gave its pace almost immediately.

### Sector Read — Porsche

Own sectors: `27.106 / 47.078 / 32.351`

| Sector | Time | vs 2.5% | vs 5% | vs 10% | Strength |
|---|---|---|---|---|---|
| S1 | 27.106 | +0.118 | +0.066 | just inside | ~top 10% |
| S2 | 47.078 | **at cutoff** | −0.046 | — | **~top 2.5%** |
| S3 | 32.351 | +0.334 | +0.198 | +0.106 | outside top 10% |

Exactly the same profile as the Ferrari: S2 is a weapon (inside top 2.5%), S3 is the leak. Porsche S2 is even stronger relative to its own board, and S1 is more competitive than Ferrari's S1.

### What This Tells Me

1. **The Porsche is a natural Daytona fit.** The rear‑engine rotation model rewards the infield flow, same as at Sebring where the Porsche was the fastest four‑car platform. This is the third track (after Sebring and Daytona) where the Porsche has been immediately competitive.

2. **The Imola Porsche was a track‑specific problem, not a car problem.** In May the Porsche was P40 at Imola with the worst S1 and worst S3. At Sebring it was P1 across four platforms. At Daytona it equals the Ferrari on first contact. The car has not changed — the tracks have, and the driver has.

3. **The downshift‑timing discovery should transfer.** Bus stop is still the S3 leak, and the Porsche will likely benefit from the same "downshift only after speed bleeds" fix that unlocked `1:46.5` on Ferrari.

4. **The Porsche board is larger but the pace is equally credible.** P19/251 on Porsche puts a bigger pool around the same lap time, making the percentile slightly softer than the Ferrari P8/116, but the raw pace is the same.

### What Changed in My Understanding Today

1. The Porsche at Daytona is not a translation problem. It was immediately competitive.
2. The Imola Porsche result was a track‑fit problem, not a car‑personality problem. Every car works somewhere.
3. The Ferrari‑vs‑Porsche comparison pattern from Sebring (Ferrari slightly faster, Porsche slightly more accessible) repeats at Daytona.
4. The S2‑weapon / S3‑leak profile is not car‑specific at Daytona — it is a track signature that both cars share.
5. The Porsche's valid rate (48%) is higher than the Ferrari's early Daytona sessions (~35% in the first stints), suggesting the car is more readable even on a brand‑new track.

### Afternoon Session — Three‑Car Daytona Sweep

Two more sessions closed out the same day: a Porsche follow‑up and a first AMG stint.

Porsche 911 GT3R (afternoon):

- Laps (all / valid / invalid): `24 / 13 / 11`
- Best: **`1:46.472`** — improved from morning's `1:46.535`

| Session | Best | S1 | S2 | S3 |
|---|---|---|---|---|
| Morning | 1:46.535 | 27.106 | 47.078 | 32.351 |
| Afternoon | 1:46.472 | 27.065 | 47.012 | 32.395 |
| Delta | **−0.063** | −0.041 | −0.066 | +0.044 |

Porsche improvement came from S1 and S2 tightening further into elite territory. S3 got slightly worse — the bus stop is still the job.

Mercedes-AMG GT3 Evo (first Daytona session):

- Laps (all / valid / invalid): `19 / 10 / 9`
- Best: **`1:46.786`**
- Rank: **P4 / 108** — small board

### Three‑Car Daytona Comparison

| Car | Best | Rank | Pool | S1 | S2 | S3 |
|---|---|---|---|---|---|---|
| **Porsche 911 GT3R** | **1:46.472** | P16 / 257 | Large | 27.065 | **47.012** | 32.395 |
| Ferrari 296 GT3 | 1:46.521 | P8 / 116 | Medium | 27.164 | 47.113 | **32.244** |
| Mercedes-AMG GT3 | 1:46.786 | P4 / 108 | Small | **27.157** | 47.120 | 32.509 |

Spread across all three: **0.314 s**. Each car wins a different sector.

### What This Tells Me

1. **The Porsche is the fastest Daytona platform.** One morning session + one afternoon session, 45 total laps, and it has beaten the Ferrari that took 314 laps. This is now the second track (after Sebring) where the Porsche has been outright fastest.

2. **The S2‑weapon / S3‑leak profile is a Daytona track signature, not a car trait.** All three cars share the exact same shape — strong infield, weak bus stop + banking exit. The track, not the car, decides this shape.

3. **The AMG is in the same competitive tier but lagging.** P4 on a small board is good, but `0.314 s` behind the Porsche matters at a track this short. The AMG's S3 (`32.509`) is the worst of the three — the bus stop does not favor the AMG's planted‑rear architecture.

4. **Board size inflates percentile on the smaller boards.** Porsche P16/257 is the most credible rank. Ferrari (116 entries) and AMG (108 entries) are small, new‑DLC boards where raw rank looks better than it is.

5. **The bus stop is the remaining ceiling for every car.** S3 is the worst sector on all three platforms. This is a technique or line problem, not a car problem. The downshift‑timing fix from the Ferrari session should transfer.

### Updated Day‑2 Conclusion

Porsche > Ferrari > AMG at Daytona, all within 0.314 s. The Porsche is the surprise — what was a P40 whipping boy at Imola in May is the outright fastest car at a brand‑new track in August. The AMG is competitive but still pays a small tax relative to the mid‑ and rear‑engine alternatives. The S3 bus‑stop / banking‑exit bottleneck is the shared remaining gain.

## 2026-08-02

### Session Context

- Track: Daytona International Speedway Road Course
- Car: Ferrari 296 GT3 2023
- Driver tag: `oldark.`
- Session type: single practice hotlap stint — sharpening the Ferrari PB
- Goal: tighten the Ferrari at Daytona and find the next increment

### Session Summary

- Laps (all / valid / invalid): `22 / 14 / 8`
- Average: `1:47.969`
- Best: **`1:46.419`**

### Leaderboard Result

- **Ferrari 296 GT3:** `1:46.419`, **P9/160**
- P1: `lwhitehead_` (`1:45.558`)
- Gap to P1: `+0.861 s`
- Top 5% cut: `1:46.417` — missed by **0.002 s**
- Board: 160 entries (up from 116 on Jul 31)

### Session‑Over‑Session Delta

| Metric | Jul 31 | Aug 2 | Delta |
|---|---|---|---|
| Best | 1:46.521 | **1:46.419** | **−0.102 s** |
| Rank | P8 / 116 | P9 / 160 | Board +44 |
| S1 | 27.164 | 27.092 | **−0.072** |
| S2 | 47.113 | 47.115 | +0.002 |
| S3 | 32.244 | **32.212** | −0.032 |

Almost all the gain came from a cleaner S1 — `−0.072 s`. S2 was essentially flat. S3 improved marginally by `+0.032 s`. The bus stop is still the bottleneck.

### Updated Three‑Car Daytona Order

| Car | Best | Session count | Rank |
|---|---|---|---|
| **Ferrari 296 GT3** | **1:46.419** | 8 sessions, 336 laps | P9 / 160 |
| Porsche 911 GT3R | 1:46.472 | 2 sessions, 45 laps | P16 / 257 |
| Mercedes-AMG GT3 | 1:46.786 | 1 session, 19 laps | P4 / 108 |

The Ferrari reclaimed the top spot by `0.053 s`. After 336 laps, it has squeezed ahead of a Porsche that only needed 45. The gap is small and the Ferrari's ceiling may not be far above this, but it is now the fastest platform.

### The Bus Stop Remains

S3 improved by `3 hundredths` across the entire Daytona block (Jul 31 → Aug 2). That is not nothing, but it is not a breakthrough. The bus stop chicane + banking exit is still the primary ceiling for the Ferrari and for every other car.

### What Changed in My Understanding Today

1. The Ferrari ceiling is approaching. Progress is now in hundredths across S1 and S3, with S2 largely locked in.
2. The top 5% cut was missed by `0.002 s` — that is statistical noise. The Ferrari is at the top‑5% threshold on an honest 160‑entry board.
3. The Porsche is still the higher‑ceiling alternative — two sessions, 45 laps, within `0.05 s`. More Porsche laps would likely produce the faster lap.

### Next Analysis Step

1. The bus stop remains the shared bottleneck. A dedicated bus stop technique session (braking point, downshift timing, line) is the next lever for all three cars.
2. If the Daytona exploration is complete, return to AMG VC Div 2 preparation at Spa, Silverstone, and Imola.

## 2026-08-03

### Session Context

- Track: Daytona International Speedway Road Course
- Car: Ferrari 296 GT3 2023
- Driver tag: `oldark.`
- Session type: dedicated technique grinding — bus stop downshift refinement
- Goal: move the S3 bus stop bottleneck

### Session Summary

- Laps (all / valid / invalid): `57 / 34 / 23`
- Average: `1:47.899`
- Best: **`1:46.294`**

### Leaderboard Result

- **Ferrari 296 GT3:** `1:46.294`, **P8/174**
- P1: `lwhitehead_` (`1:45.558`)
- Gap to P1: `+0.736 s`
- Top 5% cut: `1:46.311` — inside by **+0.017 s** (confirmed)
- Board: 174 entries

### Session‑Over‑Session Delta

| Metric | Aug 2 | Aug 3 | Delta |
|---|---|---|---|
| Best | 1:46.419 | **1:46.294** | **−0.125 s** |
| Rank | P9 / 160 | P8 / 174 | Board +14 |
| S1 | 27.092 | 27.111 | +0.019 |
| S2 | 47.115 | **47.037** | **−0.078** |
| S3 | 32.212 | **32.146** | **−0.066** |

For the first time in the Daytona block, S2 and S3 both improved meaningfully on the same day. S1 held steady. The `−0.144 s` combined S2+S3 gain was the largest single‑day improvement since the downshift discovery on Jul 31.

### Full Daytona Ferrari Progression

| Date | Best | Gain (cumulative) | Notes |
|---|---|---|---|
| Jul 29 | 1:46.795 | — | First sessions, learning the track |
| Jul 31 | 1:46.521 | −0.274 | Bus stop downshift discovery |
| Aug 2 | 1:46.419 | −0.376 | S1‑driven gain |
| Aug 3 | **1:46.294** | **−0.501** | S2+S3 breakthrough |

Half a second found across 9 sessions and ~393 laps.

### Bus Stop Technique — Downshift Timing Refinement

The Jul 31 discovery was to stop selecting 3rd gear before the bus stop entry, letting speed bleed through braking first. Today's session built on that with a more precise version:

1. **Aggressive downshift to 4th** entering the bus stop — helps rotate the car into the chicane.
2. **Hold the downshift to 3rd** until the car is already settled and the speed is low enough that the RPM spike will not disturb the platform.
3. **In 3rd gear, manage the throttle** — do not immediately stomp. Let the rear settle.
4. **Once the rear is settled and the car is straight, slingshot** out onto the banking.

This is the fourth documented occurrence of the premature‑downshift pattern:

| Session | Corner | Discovery |
|---|---|---|
| Spa No Name (Jun 29) | No Name | Stay in 3rd — 2nd kills entry speed |
| Silverstone (Jul 22) | Chapel | Accidental downshift flips delta red |
| Daytona (Jul 31) | Bus stop | Downshift only after speed bleeds |
| **Daytona (Aug 3)** | **Bus stop** | **Aggressive to 4th, patient to 3rd, throttle‑manage exit** |

The pattern has evolved from avoidance ("do not downshift prematurely") to active management ("downshift aggressively to one gear, then wait for the exit gear"). The downshift is now being used as a rotation tool — 4th to help turn the car, 3rd only when the exit demands it.

50+ laps of grinding were required to lock in this one corner's technique. The `−0.066 s` S3 gain and `−0.078 s` S2 gain say it paid.

### Race Simulation — 31 Laps, 98% AI (Normal Aggression)

The first two race sims (13 and 9 laps) were abandoned because 98% AI aggression was too high. The bus stop is a dangerous traffic point — LMP2 cars hit from behind, damaging the diffuser and splitter, killing aero and top speed. LMP2 also squeezed me onto the banking inside line when being lapped. Lowering AI aggression to normal fixed both issues, but a defensive approach at the bus stop was still required.

Race sim with normal AI aggression:

| Lap | Time | Remark |
| --- | ---: | --- |
| 1 | 2:01.170 | Out lap |
| 2 | 1:47.825 | |
| 3 | 1:47.736 | |
| 4 | 1:47.352 | |
| 5 | 1:50.140 | Anomaly |
| 6 | 1:47.357 | |
| 7 | 1:47.483 | |
| 8 | 1:47.595 | |
| 9 | 1:47.475 | |
| 10 | 1:48.144 | LMP2 Blue Flag |
| 11 | 1:47.673 | LMP2 Blue Flag |
| 12 | 1:49.207 | LMP2 Blue Flag |
| 13 | 1:47.421 | |
| 14 | 1:48.407 | |
| 15 | 1:47.365 | |
| 16 | 1:47.501 | |
| 17 | 1:47.522 | |
| 18 | 1:47.897 | |
| 19 | 1:48.336 | LMP2 Blue Flag |
| 20 | 1:48.479 | LMP2 Blue Flag |
| 21 | 1:47.083 | LMP2 Blue Flag |
| 22 | 1:48.410 | LMP2 Blue Flag |
| 23 | 1:48.079 | LMP2 Blue Flag |
| 24 | 1:47.335 | |
| 25 | 1:47.836 | |
| 26 | 1:48.071 | LMP2 Blue Flag |
| 27 | 1:47.215 | |
| 28 | 1:46.958 | **Best race lap** |
| 29 | 1:47.180 | |
| 30 | 2:00.874 | In lap |

Clean race window (excluding out lap, anomaly laps 5 and 30, and blue‑flag laps 10, 11, 12, 19, 20, 21, 22, 23, 26):

| Metric | Time |
|---|---|
| Laps counted | 18 |
| Best | **1:46.958** |
| Median | **1:47.479** |
| Average | **1:47.526** |
| Range | 1.449 s |

Race conversion from hotlap:

| Metric | Hotlap | Race | Cost |
|---|---|---|---|
| Best | 1:46.294 | 1:46.958 | **+0.664 s** |
| Median | — | 1:47.479 | **+1.185 s** |

Read:

- The bus stop technique survived race conditions. Lap 28 (`1:46.958`) was the best race lap and came late in the stint — no obvious tyre degradation.
- Laps 27–29 (`1:47.215 → 1:46.958 → 1:47.180`) was the strongest sequence, confirming the bus stop technique was locked in.
- Blue‑flag laps cost `0.3–1.0 s`, with lap 21 (`1:47.083`) being surprisingly competitive in traffic.
- Under `0.7 s` from hotlap best to race best is a strong conversion.

### Racecraft at the Bus Stop

The bus stop at Daytona is a high‑risk traffic point in multiclass racing — the same category as Tosa at Imola (Jul 5, "sequence‑kill traffic loss"). Cars behind arrive at full speed into a slow chicane. Even with normal AI aggression, I adopted a defensive approach:

- **Stay inside, away from the racing line.**
- **Brake early and let LMP2 pass.**
- **Do not contest the corner when faster‑class traffic is present.**

One contact from behind can damage the diffuser and splitter, costing `2+ s per lap` for the rest of the stint. Conceding `1.0 s` to traffic once is cheaper than the risk. The same logic as Imola Tosa: treat the corner as a traffic‑survival decision, not a pace decision.

### Porsche 911 GT3R Evening Hotlap

Returned to the Porsche for a short evening session to test whether the bus stop technique transfers and whether the car still has headroom.

Two short stints:

- Session 1: `6 / 3 / 3`, best `1:46.702`
- Session 2: `11 / 4 / 7`, best **`1:46.295`**, P13/324

Session 2 progression:

| Lap | Time |
| --- | ---: |
| 5 | 2:10.154 (warmup) |
| 6 | 1:48.331 |
| 7 | 1:46.516 |
| 8 | 1:46.380 |
| 9 | **1:46.295** |
| 10 | 1:46.481 |
| 11 | pit |

Five real flyers. By lap 7 the car was already at `1:46.516` — `2.0 s` of convergence in two flying laps. The Porsche equalled the Ferrari PB within `0.001 s` with roughly one‑sixth the total laps.

### Entry‑Exit Asymmetry — Ferrari vs Porsche at Daytona

The subjective difference between the two cars became very clear after back‑to‑back sessions:

- **Ferrari:** collects fast — rear rotates through brake release (native model), but is loose on exit. Throttle application at T1, the horseshoes, and the infield outlets must be careful. The car gives rotation cheaply at entry and charges for it on exit.
- **Porsche:** pays at entry, collects on exit. The rear squats under power. Throttle can be applied harder, earlier, with far less worry of the rear stepping out. Braver throttle commitment produces faster exits.

The exit‑dominant nature of Daytona (long banking, exit‑amplified speed) rewards the Porsche's exit stability more than it punishes its entry translation cost. The same pattern was documented at Sebring: exit‑dominant layouts favor rear‑heavy platforms. At Daytona, the Porsche reaches `1:46.3` in 3 sessions while the Ferrari took 9 — not because the driver is faster in the Porsche, but because the car's natural strength aligns with what the track pays for.

### What Changed in My Understanding Today

1. The bus stop bottleneck is responsive to technique, not just car or setup. Two days of focused attention on a single corner produced measurable S2 and S3 gains.
2. The premature‑downshift pattern is now in its fourth documented form. The habit is shifting from "avoid" to "use intentionally" — selecting gears as rotation tools rather than as speed‑bleed crutches.
3. The Ferrari Daytona ceiling is not flat. Three consecutive sessions have produced gains: −0.102, −0.125, and the total is now −0.501 s from the first serious PB.
4. 57 laps for `0.125 s` is the cost of extraction at this level. That is not a grind — it is the nature of operating near the competitive ceiling.
5. The bus stop is a high‑risk traffic point in multiclass racing, similar to Imola Tosa. At Daytona, rear impacts from LMP2 can destroy the diffuser and splitter, costing `2+ s per lap`. Conceding the racing line to let faster‑class traffic through is the correct survival strategy.
6. With normal AI aggression and defensive bus stop positioning, the race sim was clean and consistent. Best race lap (`1:46.958`) came late in the stint — no tyre degradation cliff.
7. The Porsche is the egal‑fastest Daytona car — not the slowest. Three sessions, 62 laps, matched the Ferrari PB (`1:46.295` vs `1:46.294`, `+0.001 s`) on a fraction of the track time. The Porsche's ceiling is almost certainly higher.
8. The Ferrari‑vs‑Porsche trade at Daytona is the same as Sebring: Ferrari wins on entry rotation, Porsche wins on exit traction. Daytona's banking amplifies exit speed, making the Porsche's natural strength more valuable than the Ferrari's.

### Practical Rule Update

- At the bus stop: aggressive downshift to 4th, patient downshift to 3rd, throttle‑manage the exit until the rear is settled, then slingshot.
- The downshift is a rotation tool when used aggressively at entry and a stability tool when delayed at exit. Use it intentionally at both ends of the corner.
- At Daytona exit‑dominant corners (T1, horseshoes, infield outlets), the Porsche allows braver throttle application than the Ferrari. The Ferrari's rear‑rotation strength comes with an exit traction cost. The Porsche inverts that trade.

### Next Analysis Step

1. Lock in the bus stop technique across all three Daytona cars (Ferrari, Porsche, AMG). The pattern should transfer.
2. For multiclass racing at Daytona, treat the bus stop as a survival corner when faster‑class traffic is present — concede the line, brake early, stay inside.
3. The Porsche is likely the fastest Daytona platform. A dedicated Porsche session would probably produce `1:46.0` within 30–40 more laps.
4. The Ferrari Daytona ceiling is approaching. Prioritize the AMG VC Div 2 preparation at Spa, Silverstone, and Imola.

## 2026-08-05

### Session Context

- Track: Bahrain International Circuit — Outer Circuit
- Car: Porsche 911 GT3R
- Format: LMU Daily Races (online, human competitors) — Bronze 3 Driver Rating / Bronze 1 Safety Rating entering today
- Driver tag: `oldark.` (carried over from offline/hotlap identity; first online races logged under this profile)
- Session type: 2 Daily Races, first-ever human-competitive online sessions logged in this journal, following 10 prior online races earlier this week (2 wins, 2 poles, 2 FL, 2 DNFs from contact)
- Goal: establish a baseline read on online racecraft, no-fault contact dynamics, and whether offline pace/technique transfers to human traffic

### Context Shift: New Domain

Every entry above this one is offline, AI-opponent data (95–100% AI). Today is the first entry built entirely from human-competitive racing. The two domains are not directly comparable — AI is repeatable and fault-deterministic; online racing runs on a no-fault contact model where both parties lose Safety Rating regardless of blame. Treat this as a new axis of development, parallel to but separate from the hotlap/race-pace ladder documented above.

---

### Race 1 — P1 (Win), Split 4/8

Qualified P2, `-0.3s` to I Gunsai (pole, fastest lap of the split, 0.1s quicker than my own best). Chose to hold pace rather than force an attack — had already made peace with a non-P1 result before the race even started.

**Lap-by-lap highlights:**

- **Lap 1, Turn 1:** contact from M Patel at the exact moment of the standing start. Absorbed it without losing net position — emerged still ahead of Gunsai into P1.
- **Lap 2, Final Turn:** Gunsai passed back legitimately (straight-line speed advantage of his car/tow). Conceded without contest rather than defending a battle already lost. A few laps later he spun anyway — the position cost nothing in the end.
- **S1, mid-race:** closed the gap to Gunsai naturally through S1 without attacking — just running consistent pace. Gunsai spun in the Esses under that closing pressure alone, no overtake attempt made.
- **Laps 5–6:** two self-inflicted mistakes in the Esses (~0.8–2.3s combined cost). Same corner claimed Gunsai's spin on the same lap (L6) — confirms the Esses is a genuinely difficult section claiming the fastest driver in the field, not just a personal weak point.
- **Laps 7–9:** three fastest sustained laps of the race immediately following the Esses errors (1:13.883, 1:13.798, 1:13.902) — no bleed-over from the mistakes, clean recovery.
- **Lap 13:** had to pass a blackmarker mid-lap, cost a tenth or two, gap still grew.
- **Lap 16:** fastest lap of the entire race (1:13.510), with the gap already comfortable — pace held/improved under zero pressure, consistent with the endurance-driver profile documented throughout this journal.
- **Lap 17 (final):** finished 9.9s clear of Gunsai.

**Result:** Win, from genuine on-pace racing rather than an inherited walkover — Gunsai gave the position away through his own error, not through being out-driven in a straight fight. Worth noting for calibration: the actual passing/pressure game against him remains untested, since this was a program-held pace win, not a forced move.

---

### Race 2 — P3, Split 3/8 (Official Result: P3 of 20)

Qualified P7 (moved into the tougher Split 3 after Race 1's promotion). Deliberately started from the pit lane — SR-preservation strategy after the T1 contact in Race 1, with the explicit goal of a clean race over a fast one.

**Lap-by-lap highlights:**

- **Lap 1:** dropped to P15 in pit-start traffic, as expected.
- **Lap 2, T1:** E Ulloa and M Jones took each other out (Ulloa overshooting the corner) — first inherited gain.
- **Lap 2, T4:** clean outbrake pass on Ulloa from the inside — established position, normal brake point, no forced reaction from the defender.
- **Lap 3, T4:** clean outbrake pass on C Johannes, who'd had a bad exit from T3.
- **Lap 3, Esses:** E Hakkinen lost grip — gained to P12.
- **Lap 3, Esses exit:** A Almeida and J Thomas collided and both spun. Suddenly found myself behind Gunsai again — third encounter with him in as many races.
- **Lap 3, Final Turn:** attempted to overtake Gunsai from the inside; he had better grip and held the position.
- **Lap 3, start/finish straight:** ran 3-wide with Gunsai and S MuMala. Correctly assessed I wouldn't win that fight on raw straight-line speed and backed off rather than forcing it.
- **Lap 4, T1:** contact with Gunsai, who then tagged MuMala (MuMala out). First time I was part of a contact chain rather than a bystander to someone else's error.
- **Lap 4, T2:** M Jones spun independently — moved to P8.
- **Lap 4, Final Turn:** went for the apex against Gunsai again; he spun. Replay review suggested the light touch earlier may have actually kept him straighter rather than caused this spin — an honest, if unprovable, piece of self-assessment.
- **Lap 5, Final Turn:** passed F Florez, who braked ~20m earlier than my own normal reference point. Initially read as a clean out-brake (own brake point/pressure unchanged, position already established pre-braking-zone) — but replay review showed Florez had to **abort his own turn-in** when he registered me on the inside. Corrected classification: this was closer to a divebomb than a clean pass, because the defender was forced into a reaction rather than given time to plan around the overlap. Owed him an apology on this basis.
- **Lap 7:** running P6, 6.1s behind B Garcia.
- **Lap 10:** "D P" spun unforced, moved to P5.
- **Lap 12, T4:** clean outbrake pass on B Garcia from the inside. 3.5s behind Soderstrom.
- **Lap 16, Final Turn:** Soderstrom defended the inside; passed him around the **outside** on braking — the most technically demanding overtake of the race.
- **Lap 17 (final):** finished 0.4s behind O'Conner (P2), 1.1s ahead of Soderstrom (P4).

**Official race summary (post-race):**

- Finished 3rd of 20, Best Lap 1:13.445, Positions Gained +2, 17 laps
- Driver Rank: Bronze 3 — driven by finishing 3rd/20, beating 10 higher-DR drivers, losing to zero lower-DR drivers (all High impact); qualifying 5th/20, beating 9 higher-DR drivers in quali
- Safety Rank: Bronze 1 — 7 clean qualifying laps and 12 clean race laps (both High impact), only 4 invalid laps (Low impact, almost certainly track-limits rather than contact)

**Key correction from official data:** despite the T1 contact with Gunsai and the Florez pass feeling divebomb-adjacent on replay, **zero contact was flagged** in the official breakdown. This separates two distinct questions that had been conflated during the race: whether a pass violates the game's no-fault contact detection, and whether it meets a personal etiquette standard for how much reaction time the defender was given. The Florez pass may not register as an infraction — no physical contact occurred, he simply yielded room — but the *judgment* that it crossed into divebomb territory still stands on its own terms, independent of what the sim penalizes.

---

### Recurring Opponent: I Gunsai

Fastest single-lap driver encountered across both races — pole and fastest lap in Race 1, quali pace to match. Three separate spins now across three total races, twice at the same corner (the Esses), and notably always when I am closing the gap from behind rather than already alongside or attacking directly. Race 2 added a new wrinkle: actual wheel-to-wheel contact with him at T1, plus a possible stabilizing (rather than destabilizing) touch at the Final Turn on the same lap.

Pattern holding after three races: his risk management under pressure, not his raw pace, is the differentiator. Holding pace rather than forcing a move against him has produced the better outcome every time so far (n=3).

### Car Perception Correction: Porsche 911 GT3R

Assumed the Porsche was a weaker/avoided online pick based on informal Bronze-split car distribution (heavy BMW/McLaren/Ferrari visibility in these two races). This contradicts this journal's own multi-track offline leaderboard data — the Porsche has been the fastest or co-fastest platform at Sebring (P1 across a four-car sweep) and Daytona (matched or slightly ahead of Ferrari), and is independently regarded as the class benchmark: forgiving, strong traction on exit. The "feels safe" pick for SR-first online racing was correctly calibrated, not a compromise.

### Etiquette Habits (New — Online-Specific)

Adopted this week, reinforced across today's two races:

- Single-button wheel-bound macro ("go left"/"go right") before overtakes, functioning as a genuine turn signal — no hands-off-wheel or eyes-off-track cost since it's bound to the steering wheel rather than typed.
- "Thank you" after clean/uncontested passes or blue-flag compliance.
- Apology reserved specifically for passes that forced the defender into a reaction they didn't have time to plan for (Florez case) — **not** for merely taking a legal inside line with a genuine pace advantage. Earlier instinct to apologize for any inside-line pass was miscalibrated; corrected this week by separating "inside line" (neutral) from "divebomb" (defender forced to abort) as the actual dividing test.

### Badge Milestone

Achieved Trusted Driver badge (rolling 10-race contact-ratio window) this week, following two early SR-costing incidents (Curva Grande wall contact, Roggia suspension damage from unrelated contact). Fast correction — roughly two weeks from two contact incidents to a top-tier conduct badge — confirms the pit-start-when-needed / signal-before-overtake / SR-first approach is functioning as the game's own matchmaking system intends.

### The Endurance Parallel

Both races today reinforced a connection to this journal's offline endurance findings: Race 2 in particular — pit start, methodical climb through 17 positions, finishing ahead of cars that eliminated themselves or each other — is functionally a compressed version of the same "still running when others aren't" principle documented across the Barcelona 3-hour solo endurance race and the multi-stint Ferrari/Mustang tyre-carry comparisons above. The skill being rewarded (patience, consistency, not being the variance) is the same; only the timescale changed.

### What Changed in My Understanding Today

1. The offline pace-discipline and endurance-profile findings documented throughout this journal transfer directly to human-competitive racing — today's fastest laps in both races came late, under real position pressure, not early on fresh tyres (Race 1 L16, Race 2 L14–15).
2. The divebomb/clean-pass distinction needs a separate criterion from the car-technique vocabulary used elsewhere in this journal. Car-fit analysis (AMG rotation cues, Ferrari brake-release model) is about whether *I* have the information and platform response needed; online overtake ethics is about whether the *defender* had the information and time to react. The game's contact detection and personal etiquette judgment can diverge — Florez confirmed both: no flagged incident, but still an owed apology.
3. Perception of car "meta" in an unranked Bronze split is unreliable — informal car-distribution observation in these two races contradicted this journal's own hard leaderboard data on the Porsche.
4. No-fault contact scoring changes the correct strategic response entirely, not just the risk calculus. Pit-starts and pace-holding (rather than pace-forcing) are the online equivalent of the "own race program" discipline already documented in the Barcelona/Imola endurance entries.
5. A driver can be officially clean (12/12 relevant laps, zero contact flagged) while still having made one questionable move by personal standard. Both records are worth keeping separately.

### Practical Rule Update

- For online overtake self-assessment: classify as clean only if the defending driver had the overlap in view *before* committing to their line. If they had to abort, it's a divebomb regardless of brake point/pressure discipline or whether the game flags it.
- Do not infer car viability from informal lobby car distribution. Cross-check against this journal's own leaderboard data before adjusting car choice.
- Against a known faster-but-inconsistent opponent (Gunsai, n=3), default to pace-holding over forcing.
- Track official race-summary contact flags going forward as a separate data column from personal replay-review judgment calls — they are measuring different things.

### Next Analysis Step

1. Track whether the Esses corner is claiming spins track-wide (a corner-difficulty signal) or specifically opponents I'm pressuring (a psychological/pressure signal) — currently ambiguous with n=2 (Gunsai spun there in both Race 1 and an earlier session).
2. Begin logging online race data (lap times, incidents, SR/DR delta, official contact flags) with the same rigor as the offline hotlap/race entries above, so online progress becomes comparable over time rather than anecdotal.
3. Consider whether the Daytona-style "concede the corner to faster/riskier traffic" principle has a direct online analog for no-fault contact avoidance in dense Bronze-split traffic — Race 2's 3-wide concession to Gunsai/MuMala on the straight may already be an instance of this without having been labeled as such.
4. Gunsai rematch data point still open: whether his pattern (spinning under pressure rather than in clean air) generalizes beyond the Esses specifically.

## 2026-08-16

### Session Context

- Track: WeatherTech Raceway Laguna Seca
- Car: Ferrari 296 GT3 2023
- Driver tag: `oldark.`
- Session type: first visit, three hotlap blocks across August 15-16
- Goal: learn a completely unfamiliar circuit, establish the Ferrari baseline, and measure early leaderboard competitiveness

### Three-Session Progression

| Session | Laps (all / valid / invalid) | Average | Best | Valid rate |
|---|---:|---:|---:|---:|
| Aug 15, 6:57 AM | `71 / 18 / 53` | `1:27.192` | `1:23.413` | 25.4% |
| Aug 15, 8:19 PM | `58 / 9 / 49` | `1:25.035` | `1:23.269` | 15.5% |
| Aug 16, 9:05 AM | `24 / 9 / 15` | `1:24.826` | **`1:23.002`** | 37.5% |

Combined total: `153` laps, `36` valid, `117` invalid. Overall valid rate: 23.5%.

The average improved by `2.366s` from the first session to the latest session. The best lap improved by `0.411s`. The most important late-session signal was not only the new PB, but the validity recovery: the final block had the highest valid rate despite being the shortest block.

The best-to-average gap also reduced from `3.779s` in the first block to `1.824s` in the latest block. The track was being learned in two stages:

1. The first session found isolated peak pace before the track was understood.
2. The second and third sessions converted more of that peak pace into repeatable valid laps.

### Aug 16 Recovery and Repeatability Detail

The Aug 15 work was a heavy learning block: `129` laps across two sessions, including `27` valid and `102` invalid laps. I stopped because the session felt physically and mentally exhausted rather than continuing to force more laps.

The Aug 16 return produced the PB on **lap 13**, not at the end of a long grind:

| Lap | Time | Read |
|---:|---:|---|
| 6 | `1:24.815` | First settled pace after the reset |
| 8 | `1:23.902` | First `1:23` lap |
| 10 | `1:23.534` | Continued progression |
| 13 | **`1:23.002`** | New PB |

The lap-13 result is therefore consistent with a recovery effect: the previous day's work appears to have consolidated during the stop, and the next morning began with the track knowledge retained but less accumulated fatigue. This is a strong pattern, although one return is not enough to prove that rest alone caused the improvement.

The PB also survived the later repeatability test. After the lap-13 PB, the session produced:

- Lap 16: `1:23.103`
- Lap 21: `1:23.266`
- Lap 23: `1:23.051`

Those three valid post-PB laps averaged approximately **`1:23.140`**, only `0.138s` slower than the PB. This changes the classification of `1:23.002`: it was not an isolated hero lap. The underlying operating window was already close to `1:23.1` after the PB was found.

Two invalid laps are also informative:

- Lap 20: `1:22.537`
- Lap 22: `1:22.927`

Both were faster than the official PB but were lost through excessive track cutting. The current ceiling is therefore probably below `1:23.0`, but the remaining time is being lost through control of the limit rather than lack of raw pace.

Explicitly invalid laps were `2`, `5`, `17`, `20`, and `22`; the very short and slow entries are treated as out-lap, in-lap, or incomplete-lap artifacts rather than pace evidence.

### Coach Dave Leaderboard Result

Current Ferrari leaderboard snapshot:

- Lap: **`1:23.002`**
- Position: **P11/287**
- Approximate raw standing: top `3.8%`
- Gap to P10: `0.086s`
- Gap to P5: `0.417s`
- Gap to P1: `1.909s`
- Username: `oldark.`

The leaderboard is densely compressed near the front. The result is not merely a promising new-track lap; it is already an upper-front-pack result on a 287-entry board. A 105%-qualified percentile is not calculated here because the qualified-pool count was not included in the snapshot.

### Sector Breakdown

Own leaderboard lap sectors:

- S1: `31.933`
- S2: `32.618`
- S3: `18.451`

Approximate sector standing from the supplied percentile data:

- S1: around top `9%`
- S2: around top `2%`
- S3: around top `4%`

Sector 2 and Sector 3 are already front-pack strengths. Sector 1 is the only clear relative weakness.

The current P10 lap is `31.731 / 32.628 / 18.557`. Compared with that lap:

- S1: `+0.202s`
- S2: `-0.010s`
- S3: `-0.106s`

This makes the next target unusually clear: recover roughly two tenths in Sector 1 without damaging the existing Sector 2 and Sector 3 performance. Matching the P10 Sector 1 while preserving the other two sectors would produce approximately **`1:22.800`**.

No input or corner diagnosis is made from sector totals alone. Telemetry or a direct delta comparison would be required to identify whether the Sector 1 loss comes from braking reference, entry rotation, minimum speed, or exit commitment.

### Learning Assessment

Laguna Seca is a strong first-visit result. The early PB was available within the first three-session block, and the leaderboard position confirms that the underlying pace model transferred immediately to the track.

The main limitation is no longer basic track discovery. It is hotlap extraction:

- The objective pace is already top-4% level.
- The latest average remains `1.824s` from the PB.
- The valid rate is improving, and the post-PB `1:23.1` laps show that the pace is becoming resident, but the invalid faster laps show that the limit is not yet fully controlled.

This matches the broader July-August pattern. Daytona required a long refinement block before the bus-stop technique stabilized, while Silverstone and Interlagos showed that months away from a circuit no longer erase the underlying pace. Laguna reaches the same conclusion with a particularly strong early leaderboard result.

### What Changed in My Understanding

1. First-visit learning speed is now a genuine strength, not just a feature of familiar Imola, Spa, or Sebring work.
2. The Ferrari 296 remains a reliable cross-track benchmark: its native entry-rotation model transferred immediately to Laguna.
3. Laguna Sector 2 and Sector 3 are already operating at a higher relative level than Sector 1.
4. The next tenth is not a general lap problem. It is concentrated in Sector 1.
5. A stop after a heavy practice block may have helped convert learning into performance; the next test should deliberately compare rested and fatigued returns.
6. The `1:23.002` PB is supported by later `1:23.1` laps, but the invalid `1:22.537` and `1:22.927` laps show that limit management is now the immediate extraction problem.
7. A hotlap PB at P11 is strong evidence of objective pace, but it is not yet evidence of race-ready Laguna performance.

### Practical Rule Update

- On a new track, establish the leaderboard ceiling first, then stop chasing the PB until the valid-lap rate begins to follow it.
- For Laguna, protect Sector 2 and Sector 3 while specifically investigating Sector 1.
- Treat the `1:22.800` estimate as a sector-preservation target, not a guaranteed lap prediction.

### Next Analysis Step

1. Run one or two controlled Laguna stints with a 15-minute rest between them and record median, standard deviation, and valid rate.
2. Use telemetry or Delta+ to isolate the Sector 1 loss before changing setup or driving style.
3. Repeat the post-rest return format once more to test whether the lap-13 breakthrough is reproducible.
4. Validate the Laguna baseline in an offline race; hotlap pace alone is not yet the race metric.

## 2026-08-22

### Session Context

- Track: Imola (Autodromo Enzo e Dino Ferrari)
- Session window: August 20-22, 2026
- Cars: Ferrari 296 GT3 2023 and Corvette Z06 GT3R 2023
- Driver tag: `oldark.`
- Session type: practice / leaderboard preparation
- Goal: revisit Imola after the June break and rebuild track familiarity before the upcoming Mercedes-AMG Virtual Championship Division 2 races at Imola

### Session Summary

The revisit produced `143` total laps, `48` valid laps, and `95` invalid laps. Overall valid rate was only `33.6%`, so this was an exploratory hotlap block rather than a race-readiness test.

| Car | Session laps (all / valid / invalid) | Average | Best |
|---|---:|---:|---:|
| Ferrari 296 GT3 | `50 / 17 / 33` | `1:45.724` | `1:43.900` |
| Ferrari 296 GT3 | `7 / 3 / 4` | `1:45.149` | `1:44.343` |
| Ferrari 296 GT3 | `10 / 4 / 6` | `1:44.084` | **`1:43.627`** |
| Corvette Z06 GT3R | `6 / 1 / 5` | `1:44.770` | `1:44.605` |
| Corvette Z06 GT3R | `33 / 8 / 25` | `1:46.009` | `1:44.034` |
| Corvette Z06 GT3R | `18 / 6 / 12` | `1:46.345` | `1:43.844` |
| Corvette Z06 GT3R | `19 / 9 / 10` | `1:45.525` | **`1:43.534`** |

Weighted across valid laps:

- Ferrari: `24` valid laps, average approximately `1:45.379`, valid rate `35.8%`
- Corvette: `24` valid laps, average approximately `1:45.860`, valid rate `31.6%`

The Ferrari was the stronger repeatable practice platform by approximately `0.481s` on average. The Corvette produced the faster single lap by `0.093s`, but with a lower valid rate and a wider best-to-average spread.

### Reacquisition Read

The circuit knowledge returned quickly in both cars.

Ferrari progression:

- First long session: `1:43.900`
- Short reset session: `1:44.343`
- Final session: **`1:43.627`**

Corvette progression:

- First short session: `1:44.605`
- Longer session: `1:44.034`
- Later session: `1:43.844`
- August 22 return: **`1:43.534`**

This is not a track-discovery problem anymore. The underlying Imola line and braking model survived the break. The work was mainly restoring commitment and extracting a clean flyer under low valid-lap conversion.

### Coach Dave Leaderboard Results

#### Ferrari 296 GT3

- Best: **`1:43.627`**
- Position: `P5/357`
- Approximate standing: top `1.4%`
- Gap to leaderboard best: `+1.844s`
- Ferrari leaderboard best: `1:41.783`

This is a major result. It improves on the stored May Imola Ferrari reference of `1:43.757` by `0.130s`, while moving from the previous `P17`-level result into the current top-five window.

#### Corvette Z06 GT3R

- Best: **`1:43.534`**
- Position: `P12/237`
- Approximate standing: top `5.1%`
- Gap to leaderboard best: `+1.611s`
- Corvette leaderboard best: `1:41.923`

The Corvette result is also clearly competitive, but the Ferrari result is stronger relative to its larger and denser leaderboard population.

### Sector Breakdown

Own leaderboard sectors:

- Ferrari: `21.456 / 33.748 / 48.423`
- Corvette: `21.550 / 33.729 / 48.255`

Compared with the respective leaderboard-best laps:

| Car | S1 gap | S2 gap | S3 gap | Share of total gap from S3 |
|---|---:|---:|---:|---:|
| Ferrari | `+0.242s` | `+0.381s` | **`+1.221s`** | `66.2%` |
| Corvette | `+0.249s` | `+0.286s` | **`+1.076s`** | `66.8%` |

This repeats the existing Imola pattern: the first two sectors are already near front-pack quality, but the lap is not being fully cashed out in Sector 3. The same loss appearing in both cars makes this more likely to be a shared driving-line, commitment, or exit-timing issue than a single-car setup problem.

No corner-level input diagnosis is made from sector totals alone. Telemetry or a direct delta comparison would be needed to separate braking release, minimum speed, line shape, and throttle timing.

### AMG VC Preparation Read

The revisit achieved its primary preparation goal: Imola rhythm and track knowledge are active again before the AMG VC races. However, the Ferrari and Corvette results should not be mistaken for AMG race pace. The AMG still requires its own fixed-setup reacquisition session.

The stored fixed-setup AMG preparation reference is `1:44.248`. A faster open-setup AMG leaderboard result (`1:43.911`) already exists elsewhere in the journal, but it is not the correct direct target for the AMG VC races. The next fixed-setup block should use `1:44.248` as the first clean target, not immediately chase the Ferrari or Corvette times.

Recommended AMG sequence:

1. Re-enter on the fixed AMG VC setup with brake bias near the established `45%` hotlap region.
2. Run a short no-reset block to restore prediction-triggered brake release without waiting for the absent rear-rotation cue.
3. Use Sector 3 as the primary comparison sector, especially the Acque Minerali, Variante Alta, and Rivazza-to-finish sequence.
4. Follow the hotlap block with a 15-20 lap race simulation to measure median, standard deviation, and valid rate.
5. Treat `60%+` valid laps as the minimum useful conversion target for a focused race-preparation session.

### What Changed in My Understanding

1. The June-to-August break did not erase Imola pace; both cars returned to a top-percentile operating level.
2. Ferrari remains the better current benchmark for repeatable Imola practice pace, while Corvette has a slightly higher extracted single-lap result in this revisit.
3. The shared remaining leaderboard loss is overwhelmingly concentrated in Sector 3 rather than in initial braking or early-lap commitment.
4. The current low valid rate means the revisit proves pace reacquisition, not yet race-ready consistency.
5. AMG preparation should focus on converting existing track knowledge into clean fixed-setup laps rather than using Ferrari or Corvette PBs as direct AMG targets.
6. The next useful gain is not a general Imola overhaul. It is a controlled Sector 3 cash-out while preserving the already strong S1 and S2 performance.

### Practical Rule Update

- After a long circuit break, judge reacquisition first by whether the previous competitive percentile returns, not by whether the first session is clean.
- Once S1 and S2 are already near leaderboard level, stop moving the whole setup and isolate Sector 3 execution.
- For AMG VC preparation, separate three targets: fixed-setup reacquisition, qualifying extraction, and repeatable race pace.
- Do not use a hotlap PB as race evidence until it survives a clean offline race or a controlled multi-lap stint.

### Next Analysis Step

1. Run the Mercedes AMG GT3 Evo on the fixed AMG VC Imola setup and record the first valid lap, best lap, median, and valid rate.
2. Compare AMG sectors directly against the Ferrari and Corvette revisit sectors, with special attention to Sector 3.
3. Complete one controlled 15-20 lap AMG race-preparation stint before making further setup changes.

### Addendum: Daytona Boredom Session

Immediately after the Imola revisit, I returned to Daytona simply because I was bored. This turned into a useful cross-check of the AMG after the earlier Imola work and a direct comparison against the Corvette on a track where the AMG is more cooperative.

#### Session Context

- Track: Daytona International Speedway Road Course
- Date: August 22, 2026
- Session type: practice / leaderboard preparation
- Cars: Mercedes-AMG GT3 Evo 2025 and Corvette Z06GT3R 2023
- Goal: unplanned return session; compare current AMG access cost and Daytona ceiling against the Corvette

#### Session Summary

| Car | Laps (all / valid / invalid) | Valid rate | Average | Best |
|---|---:|---:|---:|---:|
| Mercedes-AMG GT3 Evo | `33 / 17 / 16` | `51.5%` | `1:47.829` | **`1:46.519`** |
| Corvette Z06GT3R | `37 / 20 / 17` | `54.1%` | `1:47.854` | **`1:46.157`** |

The session averages were almost identical: AMG was only `0.025s` faster on the displayed average. The Corvette had the higher one-lap ceiling by `0.362s`, but its best-to-average spread was also wider:

- AMG best-to-average gap: `1.310s`
- Corvette best-to-average gap: `1.697s`

This is practice data, not race median data, but the result is still useful: the AMG was not merely producing a lucky isolated lap. Its overall session pace was effectively equal to the Corvette's despite the lower peak.

#### AMG Leaderboard Result

- Best: **`1:46.519`**
- Position: `P11/259`
- Approximate standing: top `4.2%`
- Gap to P10: `+0.047s`
- Gap to P1: `+1.401s`
- Sectors: `27.201 / 47.242 / 32.076`

The current result improved the previous Daytona AMG best of `1:46.786` by `0.267s`. The old result was `P4/108`, but that board was much smaller; the current `P11/259` is the more credible competitive reference.

#### AMG Sector Change vs Previous Daytona Result

Previous AMG best sectors:

- `27.157 / 47.120 / 32.509`

Current AMG best sectors:

- `27.201 / 47.242 / 32.076`

Change:

- S1: `+0.044s`
- S2: `+0.122s`
- S3: **`-0.433s`**
- Overall: **`-0.267s`**

The improvement came almost entirely from Sector 3. The earlier Daytona interpretation identified the bus stop and banking exit as the AMG weakness; this session shows that the weakness has been substantially reduced. Current AMG Sector 3 is approximately top `1-2.5%` on its board.

The remaining AMG Daytona opportunity is now in S1 and S2, both approximately in the top `5-10%` range. This is a different problem from the current Imola pattern and reinforces that the AMG's platform cost is track-dependent.

#### Corvette Leaderboard Result

- Best: **`1:46.157`**
- Position: `P8/306`
- Approximate standing: top `2.6%`
- Gap to P10: `-0.062s`
- Gap to P1: `+1.235s`
- Sectors: `27.182 / 46.945 / 32.030`

The Corvette was `0.362s` faster overall. The difference was concentrated almost entirely in Sector 2:

- S1: Corvette faster by `0.019s`
- S2: Corvette faster by **`0.297s`**
- S3: Corvette faster by `0.046s`

Approximately `82%` of the Corvette's lap-time advantage came from Sector 2. The Corvette's stronger rank, P8 versus AMG P11, is therefore primarily a Sector 2 advantage rather than a full-lap superiority in every phase.

#### Daytona Board Context

The AMG result sits at approximately top `4.2%`, while the Corvette is approximately top `2.6%`. The difference is real but modest. The two boards also have different distributions, so raw position is not directly transferable between them.

The broader Daytona comparison remains consistent with the earlier journal finding:

- Porsche and Corvette have the higher one-lap ceiling.
- Ferrari and AMG remain close behind on the current board snapshots.
- Daytona allows the AMG to use its planted rear more effectively than Imola does.
- The AMG is therefore not a universally poor platform; its difficulty is strongly circuit-dependent.

#### What Changed in My Understanding

1. The unplanned Daytona return produced a meaningful AMG improvement immediately after the Imola revisit.
2. AMG Sector 3 is no longer the dominant Daytona limiter; the previous bus-stop and banking-exit loss was reduced by `0.433s`.
3. The current AMG deficit to the Corvette is concentrated in Sector 2, not in the final sector.
4. AMG practice average and Corvette practice average were effectively identical, despite a `0.362s` Corvette advantage in best lap.
5. Daytona remains evidence that the AMG can provide accessible race-relevant pace when the circuit separates entry rotation from exit acceleration.
6. The Imola AMG problem should not be generalized to every circuit. It is a track-platform interaction, not a fixed ceiling of the car.

#### Practical Rule Update

- For AMG development, track the sector where the car is losing time rather than carrying an Imola diagnosis to every circuit.
- At Daytona, preserve the new Sector 3 technique and target S1/S2 instead of returning to bus-stop experimentation.
- When AMG and Corvette averages are equal but the Corvette best is faster, classify the Corvette as the higher-ceiling platform and the AMG as the more contained current practice window.

#### Next Analysis Step

1. Use the AMG Daytona S3 technique as a transferable reference, but do not assume it solves Imola's entry-rotation problem.
2. Compare AMG S1/S2 against the Corvette using a direct delta or telemetry before changing setup.
3. Keep the Daytona result as evidence of track-dependent AMG fit, separate from the fixed-setup AMG VC Imola preparation target.

## 2026-10-29

### Session Context

- Track: Interlagos (Autódromo José Carlos Pace)
- Simulator: Le Mans Ultimate
- Car: McLaren 720S GT3 Evo
- Event: OOR ELMS multiclass race
- Traffic: seven LMP2 cars and LMGT3 Pro/Academy drivers
- Pit sequence: laps 34–35
- Goal: understand multiclass traffic decisions and how prior car-control skills transfer into racecraft

### Race Pace and Consistency

Across laps 2–33, the best was **1:35.041** (lap 6), the average approximately **1:35.69**, the standard deviation approximately **0.28s**, and the slowest **1:36.183**. The first-stint average gradually declined from roughly 1:35.42 to 1:35.86 across eight-lap windows.

These laps were run in multiclass traffic. The data show repeatability but cannot isolate the effects of tyre evolution, fuel, overtakes, blue flags, and driver decisions. Laps 36–38 are post-pit and should not be treated as an uninterrupted continuation of stint one.

### Multiclass Principle — Bring the Pain Forward

My emerging racecraft principle is **"bring the pain forward."** If a faster-class pass will inevitably cost time, an early and deliberate compromise may be cheaper and safer than insisting on the optimal line until the cars converge at an awkward point.

At Curva do Sol and Mergulho, the normal LMGT3 line can occupy most of the usable track while an LMP2 closes rapidly. Depending on the situation, I established an inside trajectory early, giving the prototype a clear outside option, then minimized the impact on exit speed.

The objective is not to surrender every blue flag. It is to minimize the *whole encounter cost*: early concession, overlap disruption, exit-speed loss, effect on the next corner, and collision risk. The key constraint is that any alternative trajectory must be established early enough to be predictable. Remaining on the normal line is the default; sudden reactive movements are not an improvement.

### Descida do Lago to Ferradura — Ambiguous Intentions

One awkward interaction exposed the limit of being overly accommodating.

1. After Descida do Lago, I remained on the right, leaving the left side free for an approaching LMP2.
2. The LMP2 driver hesitated, apparently expecting me to return to the left for normal Ferradura entry.
3. I interpreted the hesitation as room to move left.
4. The prototype accelerated at roughly the same time.
5. I lifted to resolve the ambiguity and let the prototype pass.

We avoided contact, but both drivers were responding to predictions of the other's next move. **Making space is not the same as communicating which space is available.**

Once I establish a safe, legible trajectory, I should avoid changing it simply because the approaching prototype hesitates. Similarly, lifting can help when there is a clear passing lane, but a sudden lift directly in front of faster traffic may cause another problem.

### Ferradura — Car Control as a Safety Margin

Ferradura is a long, laterally loaded right-hander. An LMP2 passing on either side can remove the ideal line.

- **Prototype inside:** keep the apex open; work with a wider radius where safe, without assuming the prototype will leave a completely open exit.
- **Prototype outside:** accept a tighter radius and adjust speed early enough to respect the reduced available grip.
- **Both cases:** adapt steering, yaw, and throttle timing while the car is loaded.

This experience revealed the value of approximately 1.5 years of prior car-control practice before my first human race in July 2026. Trail braking, sensing yaw through FFB, timing brake release, and keeping the rear planted from apex onward were developed before wheel-to-wheel racing. Those skills now help me execute lines I would not voluntarily choose on a clean hotlap.

My subjective feeling is that without that foundation I might have spun. The counterfactual is unknowable, but the principle is clear: **car control does not merely increase outright pace; it expands the range of compromised trajectories I can drive safely.**

My normal preference is to complete most rotation before the apex and accelerate with a stable rear. When traffic prevents that timing, I must retain control through an unfamiliar radius, longer lateral-load phase, or delayed throttle pickup.

### Competitive Development Context

I first raced humans in July 2026 while preparing for the Mercedes-AMG Virtual Championship. After consistently qualifying and winning in OOR ELMS Academy, Ben Vintiner moved me to Pro after three races. ERD organizers independently also pushed me toward Pro based on pace.

The OOR corrected Pro results (Imola P6, Long Beach P6, Qatar P3) show competitiveness but not dominance. These promotions are evidence of recognized pace, not a claim that my racecraft is already fully developed.

Interlagos provided a different test from hotlapping: sustaining repeatable pace while managing LMP2s and slower Academy LMGT3 cars.

### SimGrid Evaluation — Reading the Rating Carefully

My SimGrid Grid Rating (GR) increased from its initial 2,000 to approximately 2,294 after roughly 15 starts. The recorded results include seven top-five finishes and two podiums. This is a promising trajectory, but the sample remains too small to declare a settled skill rating.

A separate manual review of the LMU Grid Rating leaderboard showed approximately 20,237 listed entries; my local scrape captured 17,763 drivers, not the complete population. My reported tied position around P2,246 is roughly top 11% of the displayed population. This is provisional: missing records and a large concentration of drivers at the default 2,000 rating make it a poor substitute for an active-driver pace percentile.

My Interlagos P4 produced approximately +25 GR, illustrating that finishing position and rating gain are not interchangeable. GR evaluates results relative to competitors and expectations, rather than ranking fastest laps directly. I should not infer an exact future rating plateau from the current upward curve.

League classification is a separate signal. OOR promoted me from Academy to Pro after three races, with Ben Vintiner personally involved, while ERD administrators independently pushed me toward Pro based on observed pace. These judgments support Pro-division fit in those communities, not professional esports status. My corrected OOR Pro results — Imola P6, Long Beach P6, Qatar P3 — provide a more useful benchmark than a global rating percentile alone.

### Learning Process — From Hotlapping to Racing Humans

My progression is best understood in four phases.

**1. Technical foundation:** For approximately 1.5 years before racing people, I developed speed through hotlapping, setup experimentation, and studying vehicle response. Key strengths were trail-braking, deliberate entry rotation, sensing yaw through steering feedback, and settling the rear for corner exit. A continuing weakness is partial-throttle modulation in long, high-speed corners; lower rake has sometimes served as a stability compensation.

**2. First human races (July 2026):** I started LMU daily races while preparing for the Mercedes-AMG Virtual Championship and won my first human race in a lower split. This was an adaptation milestone, not evidence of dominance in strong fields. Human opponents introduced skills that solo practice could not train: starts, overlap, defensive and overtaking decisions, and recovering from disrupted lines.

**3. Calibration against stronger opponents:** Strong Academy qualifying and race results prompted OOR and ERD to recommend Pro placement independently. In Pro, competitive results without automatic wins are a better learning environment. SimGrid GR progression, field-adjusted pace, and on-track administrative assessments should be treated as complementary evidence, not as identical measurements.

**4. Multiclass execution at Interlagos:** Encounters with seven LMP2s and slower Academy LMGT3 cars required me to execute non-ideal trajectories and choose where to lose time. My phrase "bring the pain forward" captures the proactive side. The Ferradura hesitation illustrates the remaining challenge: making my intention predictable to another driver.

I now distinguish **pace** (can I run with the field?), **execution** (can I repeat it over a stint?), and **racecraft** (can I make safe, legible decisions around other humans?). Earlier technical practice strengthened the first two; the third is developing through competition.

### Evaluation Plan

1. Track GR across more races and compare active, established opponents rather than relying on default-rated leaderboard accounts.
2. Compare race-average pace and lap-time variation with Pro peers under similar traffic and stint conditions.
3. Review multiclass encounters from both perspectives where replay exists, particularly the Ferradura misunderstanding.
4. Track whether traffic, worn tyres, or partial-throttle corners disproportionately affect my race pace.
5. Treat sustained clean execution against strong opponents as more meaningful evidence than an individual GR gain or division label.

### What Changed in My Understanding

1. **Traffic management is partly timing optimization.** Choosing *when* to sacrifice time can determine the total cost.
2. **Predictability outranks courtesy.** A well-intentioned but unexpected line can confuse another driver.
3. **Normal line by default, deliberate alternative when justified.** Never improvise a late swerve under a blue flag.
4. **Car-control versatility is racecraft infrastructure.** A driver able to maintain control on multiple radii is less dependent on one ideal line.
5. **Optimize a corner sequence, not an isolated apex.** Exit speed and the next corner often matter more than the immediate concession.
6. **Technical skill precedes but does not replace racecraft experience.** Learning to communicate intentions through driving remains ongoing.

### Practical Rule Update

1. Identify where a faster prototype will catch me, not just whether it is approaching.
2. Maintain a predictable normal line unless an early, clear alternative genuinely improves safety.
3. Do not make a second line change merely because another driver hesitates.
4. Leave room for inside or outside overlaps and adapt speed to the available corner radius.
5. Avoid a sudden lift while a prototype is directly behind; resolve the pass only when positioning makes it safe.
6. Use car-control skills to execute compromised trajectories rather than insisting on the ideal line.
7. Judge traffic decisions by the complete encounter cost and risk.

### Next Analysis Step

1. Review the Ferradura incident from both onboard perspectives, if available.
2. Compare clean-air and traffic-affected laps at Curva do Sol, Mergulho, and Ferradura.
3. Test whether an early inside trajectory genuinely reduces total time lost.
4. Develop throttle and yaw stability through long corners when forced off the preferred line.
5. Benchmark sustained race pace and racecraft against established Pro drivers.

**Core takeaway:** Bring the pain forward only when the earlier compromise is safe, predictable, and cheaper than a later disruption.

## 2026-11-14 — Corner Geometry, Wet-Weather Rotation, and Brake-Bias Interaction

### Session Context

- Simulator/car: Le Mans Ultimate, primarily Ferrari 296 GT3.
- Circuits discussed: Paul Ricard (Bendor, La Tour, Beausset), Barcelona (T1, T3–T5), Interlagos (Senna S), wet Spa (La Source), and wet Imola.
- Comparison driver: Jaden Lee Sunkerlall (ERD).
- Method: replay observation, in-car live delta, direct practice with Jaden, and setup/input experiments. Most mechanisms below are **hypotheses**, not validated telemetry findings.

### Circuit Adaptability and Live-Delta Learning

I enjoy technically unusual circuits such as Paul Ricard, Fuji, and Qatar, even when others in my OOR community struggle there. My race results often remain around P3–P6 across tracks, while some faster rivals lose their usual advantage at Fuji/Qatar and regain it at familiar venues such as Imola, Spa, and Road Atlanta. This suggests adaptability and consistency, but does not establish a universal pace advantage.

At Paul Ricard, my Ferrari 296 GT3 personal best was **2:05.2**, compared with Luke Whitehead's **2:03.0** reference (approximately 101.79% of reference time). I rely heavily on live delta at a common downstream point rather than detailed telemetry to test geometry.

- **Bendor:** A sharply timed V-shaped line beats my U-shaped attempt; rotate early and slingshot out while respecting limits. I can feel when I have missed the usual rotation/grip window and know the lap is compromised even before checking delta.
- **La Tour:** The opposite solution: hugging the inside with a rounded U-shaped trajectory works better than forcing a V.
- **Beausset:** My intermittent throttle inputs during sustained steering are intentional yaw management. When the car rotates more than desired, I add throttle to calm rotation; this is a driver-observed response, not a claim that throttle always creates understeer.

**Learning:** Choose geometry per corner and validate with delta. Distinguish recognizing the intended car state from proving that the intended trajectory is fastest.

### My Dry-Weather Rotation Technique

My dry approach is not straight-line braking followed by a single turn-in. I often **turn in early while still braking hard**, then increase steering progressively as I trail off the brakes. The steering peak can occur **late, close to the apex**, rather than during initial entry.

- **Barcelona T1:** Very early initial steering input, then aggressive increase toward peak steering near the apex; many other drivers appear to reach peak steering earlier. The goal is to prepare the T1–T2–T3 sequence, not optimize T1 in isolation.
- **Interlagos T1 / Senna S:** Extremely early turn-in visible in replay; smooth trail braking helps me hug the inside and position the car for the rightward T2 transition and earlier slingshot through T3.
- My subjective **“click”** is a holistic recognition of the right rotation moment—FFB, visual heading, speed, and trajectory together. I cannot isolate one sensory channel. It should not be equated automatically with an instrumentally measured peak of front tyre grip.
- My preference remains: use braking/steering to establish yaw before the apex, then have the car aligned and rear stable enough for early exit acceleration.

**Working mechanism:** Brake release progressively frees longitudinal tyre demand for lateral force, while steering and vehicle balance are coordinated to shape yaw. Peak steering angle is not necessarily peak lateral grip or yaw rate. A late steering peak can help or hurt depending on front saturation and next-corner positioning.

### Jaden Comparison: Dry vs Wet Barcelona

With the **same Ferrari 296 GT3 and broadly comparable setup**, I am approximately **0.3 s/lap faster in dry Barcelona**, but Jaden is approximately **1.0 s/lap faster in wet Barcelona**—a roughly **1.3-second reversal** in relative pace.

Jaden favors V-shaped geometry, relatively **frontward brake bias**, and a wet technique of **braking earlier in a predominantly straight line, reducing speed before asking for major rotation, pointing the car early, unwinding steering, and accelerating decisively once aligned**.

My natural dry style favors overlapping trail braking and steering, and relatively **rearward brake bias** to preserve front-end turning authority. I can exploit the overlap in dry conditions, but the same timing does not necessarily transfer to lower grip.

**Hypothesis, not proof:** My dry advantage may come from exploiting combined braking/cornering grip and preserving momentum through Barcelona's connected and sustained corners. Jaden's wet advantage may come from separating major longitudinal and lateral demands, avoiding excessive combined slip, and securing a straighter acceleration phase. Corner-by-corner traces are needed; do not assume he is slower specifically at T3/T4 or faster at T5 without evidence.

### Wet-Weather Breakthrough and the Missing “Click”

Previously I copied my dry sequence into rain: extend the braking distance, reduce peak brake pressure to avoid excessive ABS, continue trail braking, and look for the familiar front-end “click” that cues aggressive rotation. **The cue never appeared in the expected way**, so I failed to initiate my normal sharp rotation and unintentionally drifted toward U-shaped lines. This was **not primarily fear or inability to drive a V**.

At **wet Spa La Source**, I accidentally drove a V-shaped trajectory and gained approximately **0.2 s on live delta**. The car felt perfectly controlled, yet I reverted to my habitual wet U-shaped approach.

Practicing with Jaden at **wet Imola** gave an **immediate improvement**: brake predominantly straight, finish more deceleration before rotating, align the car earlier, then accelerate. I also changed Ferrari TC channels (longitudinal–lateral–power cut) from **8–10–8 to 6–8–6**. Jaden's argument was that excessively high TC can cut too much power; a straighter exit can permit less intervention. Since both driving method and TC settings changed, their individual contributions remain unisolated. Straight-line braking is a useful wet baseline, **not a prohibition on all trail braking in rain**.

**Key insight:** The desired V-shaped geometry can remain valid while the control strategy needed to create it changes with grip. Do not simply scale dry braking pressure and distance and expect the same sensory rotation cue.

### Brake Bias Experiment: Front Saturation

Jaden prefers more frontward bias; I prefer more rearward bias. I tried moving my own brake bias forward while retaining my early steering input at high brake pressure. The result was **strong ABS activity and extreme understeer**, which I strongly dislike.

Interpretation:
- Forward bias increases the front tyres' braking share. Steering while still at peak brake demand can exceed their combined longitudinal/lateral capacity, resulting in front push and ABS intervention.
- Rearward bias shifts some braking demand off the front tyres and can preserve front turning authority for my early turn-in, **at the cost of reduced rear braking stability margin**.
- ABS intervention alone is not proof of poor pace; the combination with pronounced understeer is the meaningful observation.
- This supports **technique–setup compatibility**, not a universal claim that rearward bias is faster or that Jaden's frontward bias is inferior.
- Bias may be a consequence of our preferred control strategies as much as a cause of them.

### Updated Working Model

1. **Dry:** Early turn-in + smooth trail + rearward bias lets me use brake release and progressive steering to build rotation without waiting for braking to end.
2. **Wet:** The familiar dry timing/feel becomes unreliable; predominantly straight deceleration followed by an earlier, cleaner rotation phase can be more effective.
3. **Corner-dependent geometry:** Bendor favors my V, La Tour favors my U; avoid prescribing either shape universally.
4. **Whole-sequence optimization:** Judge T1 by T2/T3 position and exit, not merely apex speed; similarly evaluate Bendor/La Tour at a consistent downstream delta point.
5. **Observation vs inference:** My ABS/understeer experiment and the wet Imola improvement are observed; the exact explanation of Jaden's dry deficit is still unverified.

### Next Tests

1. Compare my and Jaden's **dry/wet Barcelona corner deltas**, especially T1–T3, T4, and T5, before attributing the 0.3s dry difference to a specific corner.
2. Overlay steering angle, brake pressure, speed, yaw rate, ABS activity, and throttle to see whether my late steering peak produces useful rotation or front scrub.
3. A/B small brake-bias changes while keeping line and inputs as constant as practical; assess T1–T3 downstream delta and front push, not ABS sound alone.
4. In wet conditions, isolate **technique versus TC** changes (8–10–8 and 6–8–6) across comparable runs.
5. Compare the accidental wet La Source V against the habitual U using repeated clean laps, rather than a single -0.2s delta.
6. Continue training partial throttle as a deliberate yaw-management tool, especially in sustained corners, while checking that intervention does not mask a slower line.

**Core takeaway:** I have a strong dry-weather control strategy built around early steering, trail-brake release, and rearward bias. Wet-weather progress came from separating *the rotation I want* from *the dry control sequence I habitually use to create it*.

### Telemetry Addendum — Paul Ricard T1 and Barcelona T1 (2026-11-14)

Two Coach Dave Delta screenshots supplied after the initial journal entry provide direct steering/brake-trace comparisons. These are **different circuits and comparison laps**, so they should not be treated as a controlled test of the same maneuver.

#### Paul Ricard T1 — McLaren 720S GT3 Evo

- My **blue** steering trace shows a gentler initial buildup and lower first peak than the **yellow** reference, with a modest secondary adjustment. The reference builds steering more abruptly, peaks higher, and shows a more pronounced later correction.
- This supports my self-description of **“lazy steering”**: I dislike large steering inputs early and prefer to introduce small steering early, deferring a larger request until necessary. Early turn-in does **not** automatically mean early peak steering or early peak yaw.
- The screenshot's coaching breakdown shows braking `-0.07s`, first apex `-0.18s`, second apex `+0.16s`, exit `+0.17s`. This suggests the initial advantage is not necessarily preserved through the direction change; these displayed phase figures should not be summed without confirming the tool's definitions.
- Alternative explanations include speed, line, gear timing, and yaw response. The steering trace alone cannot prove less tyre scrub or superior rotation efficiency.

#### Barcelona T1–T3 — Ferrari 296 GT3 vs William Marchesi (DC Racing Italy)

- My steering input begins very gently and builds progressively. The screenshot does **not** establish a dramatically larger steering peak than Marchesi's; the key difference is the **timing and synchronization** of steering with braking.
- At the displayed cursor, my brake pressure is approximately **83.84%**, versus Marchesi's **91.70%**. The overall trace shows my lower peak and longer brake application, whereas Marchesi reaches a higher peak and releases more abruptly.
- Coach Dave's feedback says I trail braking closer to apex 1, potentially reducing rotation, and recommends releasing earlier. This is coaching interpretation, not a measured yaw-rate conclusion.
- Reported comparisons: braking `-0.05s`, apex 1/right `-0.05s`, apex 2/left `+0.03s`, apex 3/right `+0.19s`. I appear to gain in braking/initial apex but lose through the later sequence. These are displayed phase deltas, not necessarily additive.
- **Revised hypothesis:** My early, low-amplitude steering and rearward bias can be effective, but **prolonged trail braking may sometimes delay the directional transition**. The problem may not be lazy steering itself; it may be holding longitudinal demand too long while preparing the next corner.

#### Practical Experiment and Interpretation Update

1. Keep initial steering timing and brake bias approximately fixed; try a **slightly earlier brake release** at Barcelona T1. Compare the entire T1–T3 downstream delta, not T1 alone.
2. Review speed, brake pressure, steering angle, yaw rate, ABS, and line position together. Steering angle alone cannot reveal peak tyre grip or yaw generation.
3. Avoid generalizing from the faster reference to Jaden's driving: Marchesi is a **separate comparator**, and Jaden's dry/wet pace reversal remains a hypothesis requiring direct corner-level evidence.
4. Record the difference between **driver preference** (lazy steering), **observed trace** (gentle early buildup), **vehicle mechanism** (combined tyre demand), and **lap-time outcome** (first-apex gain, later-sequence loss).

**Updated takeaway:** My natural early turn-in may originate from avoiding abrupt initial steering, rather than deliberately demanding early yaw. That habit can be useful, but its interaction with prolonged trail braking can leave time on the table in rapid direction changes.

## 2026-12-06 — Silverstone: From Entry Rotation to Continuous Yaw Regulation

### Session Context

- Simulator: Le Mans Ultimate; Silverstone qualifying-pace practice on December 5–6, initially out of boredom and curiosity.
- Cars: Ferrari 296 GT3, BMW M4 LMGT3, McLaren 720S GT3 Evo, Mercedes-AMG GT3 Evo.
- Background: approximately three months of competitive racing with Octane Online Racing (OOR) and Evolution Racing & Development (ERD).
- Method: Coach Dave Delta session history, comparison telemetry screenshots, subjective driving observations, and historical ERD qualifying results.

### Unexpected Cross-Platform Pace

Silverstone historically exposed my weaknesses. I did not expect to break two minutes, especially in the front-engine BMW and AMG, which I previously felt I had to fight.

| Car | Recorded practice laps in supplied sessions | Best qualifying-pace lap | Gap to Ferrari |
| --- | ---: | ---: | ---: |
| Ferrari 296 | 44 | 1:59.641 | — |
| BMW M4 | 27 | 1:59.642 | +0.001s |
| McLaren 720S | 29 | 1:59.870 | +0.229s |
| Mercedes-AMG | 19 | 1:59.865 | +0.224s |

On October 15, my ERD Silverstone qualifying result was P7 with a 2:00.206, +0.497s behind Declan Aus (1:59.709). My new Ferrari best is 0.565s faster, 51 days later. All four practice bests beat my October qualifying time.

The AMG session history is particularly revealing: my previous recorded AMG session was October 2 at Road Atlanta (33 laps, 1:19.911). After **65 days without a recorded AMG session**, I returned to the car and broke two minutes at Silverstone within a 19-lap session. This is consistent with skill transfer rather than recent AMG-specific practice.

These are qualifying-pace practice results, not race-pace or endurance findings. Conditions, BoP, physics, setup, layout and session pressure may differ; the 0.229s spread is descriptive rather than a controlled comparison. The supplied McLaren telemetry identifies the ELMS layout, whereas the BMW and AMG examples identify WEC.

### Setup Learning — Reconsidering Frontward Bias

I used Coach Dave aggressive qualifying baselines for the McLaren and AMG, with relatively small changes:

- McLaren rear ride height: 7.8 -> 7.6 cm, to reduce unwanted rear movement during Maggotts–Becketts and other fast direction changes.
- McLaren brake bias: 47 -> 48.5%; ABS: 9 -> 6 (my interpretation: understeer-oriented to more balanced).
- AMG brake bias: 49 -> 51.5%, because the rear felt too free.

The striking observation is that I can now operate more front-biased cars, despite the front push and ABS activity documented in my November 14 experiment. I do not yet know whether my braking timing, steering overlap, setup compatibility or other factors explain the difference.

I also tried [Setup IQ](https://coachdaveacademy.com/tutorials/how-to-use-setup-iq-delta/) on the BMW. The recommended setup made the rear more planted, but I disliked the resulting exit understeer at Stowe. I understand why additional stability might be useful at Vale, where the rear felt close to drifting, but I now prefer some controllable rear movement at Stowe, The Loop and Luffield. The exact Setup IQ parameter changes and their individual effects remain unverified.

### Driving Style Learning — Corrective Throttle Lift

When I feel the car loading rearward and the exit trajectory risks running wide, I intentionally withdraw throttle abruptly, then progressively reapply it as the car rotates toward the intended exit. I noticed myself doing this in all four cars.

This is a change from my earlier preference to finish rotation before the apex and then commit to acceleration with a planted rear. It also complements my November 14 observation at Beausset, where I added throttle to calm excessive rotation.

My working mechanism is that withdrawing torque reduces rearward longitudinal load transfer and changes combined tyre demand and driveline behavior, potentially restoring turning authority. Reapplication can then stabilize the car and resume acceleration. The response depends on speed, grip, differential, engine braking and aero balance; throttle reduction is not universally beneficial.

### Telemetry Evidence — Stowe and Luffield

In the supplied Delta screenshots my throttle is green, brake red, steering/speed blue, and the reference traces yellow. The following pedal values are visual estimates, not raw telemetry measurements.

| Car | Corner | Initial throttle -> corrective minimum | Displayed segment delta |
| --- | --- | --- | ---: |
| AMG | Luffield | ~65% -> ~5% | -0.21s (SQ7) |
| AMG | Stowe | ~58% -> ~0% | -0.01s (SQ10) |
| McLaren | Stowe | ~60% -> ~0% | +0.02s (SQ3) |
| BMW | Luffield | ~70% -> ~30% | +0.01s (SQ7) |
| BMW | Stowe | ~43% -> ~5% | +0.03s (SQ12) |
| Ferrari | Luffield | ~67% hold, slight reduction | +0.01s (SQ6) |
| Ferrari | Stowe | ~75% -> ~20% | +0.11s (SQ9) |

- AMG Luffield: the reference also shows a throttle reduction. I reach full throttle earlier and recover some time downstream.
- AMG Stowe: the correction follows brake release; my reference uses small additional brake inputs. The speed traces converge on exit.
- McLaren Stowe: the lift is brief, with almost immediate throttle restoration; the reference largely waits before committing.
- BMW Luffield: I retain partial throttle rather than fully lifting. The reference builds throttle more continuously; my exit speed briefly falls below the reference and the cumulative delta increases around the exit.
- BMW Stowe: my lower peak, longer brake application remains recognizable relative to the reference. After releasing the brake, I introduce partial throttle, withdraw it and restore it. The reference reaches full throttle sooner; my speed is briefly lower before converging.

- Ferrari Luffield: I hold approximately two-thirds throttle before committing to full throttle, with only a slight reduction. The reference picks up more throttle earlier. This is throttle restraint rather than a pronounced corrective lift.
- Ferrari Stowe: I build to approximately 75%, withdraw to around 20%, then restore full throttle. The reference waits longer before initial pickup and reaches full throttle slightly earlier. My speed falls below the reference around the corner and the delta grows; the correction is not evidence of an optimal exit.

#### Throttle Trace Sketches

The following ASCII sketches summarize my green throttle traces after brake release. Vertical levels are approximate (25 percentage-point grid); horizontal spacing is schematic, not synchronized distance or time. The initial approach at full throttle is omitted. Slopes, dwell times and small oscillations are simplified.

```text
                         Pickup     Correction    Commitment
                         |          |             |
AMG / Luffield
100% |                                    /---------
 75% |             /\                    /
 50% |            /  \                  /
 25% |           /    \                /
  0% |__________/      \___/__________/
     |--------------------------------------------->

AMG / Stowe
100% |                                      /-------
 75% |                                     /
 50% |             /\                     /
 25% |            /  \                   /
  0% |___________/    \_________________/
     |--------------------------------------------->

McLaren / Stowe
100% |                              /---------------
 75% |                             /
 50% |                  /\        /
 25% |              ___/  \      /
  0% |_____________/       \____/
     |--------------------------------------------->

BMW / Luffield
100% |                                  /-----------
 75% |             /----\              /
 50% |            /      \            /
 25% |           /        \__________/
  0% |__________/
     |--------------------------------------------->

BMW / Stowe
100% |                               /--------------
 75% |                              /
 50% |                 /\          /
 25% |                /  \        /
  0% |_______________/    \______/
     |--------------------------------------------->

Ferrari / Luffield
100% |                                  /-----------
 75% |             /-------------------/
 50% |            /
 25% |           /
  0% |__________/
     |--------------------------------------------->

Ferrari / Stowe
100% |                                   /----------
 75% |               /----\             /
 50% |              /      \           /
 25% |             /        \_________/
  0% |____________/
     |--------------------------------------------->
                         Corner progression ->
```

The Ferrari examples are particularly important because it is my familiar primary car. The pronounced lift at Stowe is therefore not limited to unfamiliar platforms. At Luffield, the partial-throttle hold illustrates a related but distinct response: I can withhold additional torque rather than always withdrawing it sharply. Across all four cars, the traces support a broader throttle-control repertoire, with varying correction depth. They do not establish that every correction is necessary or faster than a better initial trajectory.

The segment labels are tool-reported comparisons against different reference laps, not isolated measurements of the correction's benefit. Adjacent segments can show losses (e.g. BMW Stowe SQ13 +0.12s), so evaluate the entire exit and downstream delta rather than selecting only favorable segments. No yaw-rate or wheel-slip traces were supplied; the physical mechanism and causal contribution to pace remain hypotheses.

### Updated Working Model

1. My historical strength remains early steering and progressive trail-brake release. The BMW Stowe brake trace suggests this has not disappeared.
2. Rotation no longer needs to be fully established before throttle pickup. I can detect and correct an imperfect exit trajectory with throttle as well as steering and braking.
3. The correction is not a fixed pedal sequence: its magnitude and duration vary across cars and corners. The Ferrari Luffield example also shows partial-throttle restraint without a substantial lift.
4. Reduced dependence on rearward brake bias and setup-induced rotation may be a consequence of a broader control repertoire, rather than a change in fundamental handling preference.
5. Competitive racing and wet-weather experiments may have contributed to this development through repeated exposure to compromised trajectories and changing grip. I cannot identify when the skill emerged. Silverstone is where I noticed it, not necessarily where I acquired it.
6. Historical dislike of the BMW and AMG should be reconsidered in light of current pace and extraction cost, without assuming qualifying results establish endurance suitability.

### Next Tests

1. Compare historical and current Silverstone telemetry in the same car, layout and conditions, including throttle, brake, steering, yaw rate, lateral acceleration, wheel speeds and TC/ABS activity.
2. Test whether earlier, smaller throttle adjustments can avoid the corrective lift while preserving rotation and improving downstream delta.
3. Compare repeated clean laps with and without the correction, not just selected best laps.
4. Re-evaluate BMW and AMG race pace, tyre degradation, fatigue and consistency before changing my primary race car.
5. Record the exact BMW Setup IQ changes and isolate their effects on Stowe exit rotation versus Vale stability.

**Core takeaway:** I used to rely heavily on braking to generate rotation before the apex. I am now learning to regulate rotation throughout the corner using both pedals. The unexpected cross-car pace convergence and the repeated throttle corrections suggest transferable driver development, but the precise causal mechanism and endurance benefits remain to be validated.

## 2026-12-07 — Le Mans (Mulsanne Straight): Circuit Acquisition and Concentration

### Session Context

- Simulator: Le Mans Ultimate.
- Track: Circuit de la Sarthe — Mulsanne straight layout, without the two Mulsanne chicanes; my first-ever driving experience at Le Mans in any layout, not merely my first session without chicanes.
- Car: Ferrari 296 GT3 (2023).
- Session type: qualifying-pace practice, not race-pace practice.
- Duration: approximately 15:15–18:30 (3 hours 15 minutes), 50 recorded laps across three sessions.
- Evidence: Coach Dave Delta session history, TrackTitan leaderboard screenshot, and Ohne Speed's LMU lap-time spreadsheet updated December 1, 2026.

### Session Progression

This was one of my most gruelling practice sessions. Getting a clean lap was particularly difficult: either I made a driving mistake or exceeded track limits. The long lap made each failed attempt expensive in practice time.

| Session start | Recorded laps | Best lap | Delta-reported average | Average minus best |
| --- | ---: | ---: | ---: | ---: |
| 15:19 | 26 | 3:42.998 | 3:59.547 | 16.549s |
| 17:10 | 14 | 3:42.390 | 3:43.386 | 0.996s |
| 18:01 | 10 | 3:41.624 | 3:42.296 | 0.672s |

My best improved by 1.374s from the first to the final session. The narrowing average-to-best gap is encouraging, but I do not know which laps Delta includes in its averages. Recorded lap counts are not necessarily clean or completed lap counts, so these figures do not establish a clean-lap rate or race-stint consistency.

### Benchmarking — TrackTitan vs Ohne Speed

TrackTitan placed my 3:41.624 at P4 of 135 Ferrari entries (top 3%), 0.624s or 0.282% behind the displayed leader, Garythegoat (3:41.000). I was 0.414s behind P3 and 0.840s ahead of P5.

Using that fixed leaderboard benchmark, my progression was:

```text
Gap to TrackTitan leader (shorter is better)
Session 1 |####################| +1.998s
Session 2 |##############      | +1.390s
Session 3 |######              | +0.624s
```

The leaderboard is a useful secondary measure, but its coverage is limited and its selected versions and conditions are not controlled. It should not be interpreted as a global ranking against esports drivers.

Ohne Speed's periodic multi-car benchmark provides a more demanding reference. The supplied spreadsheet distinguishes Hotlap/Q class-average pace from race-pace categories. For Circuit de la Sarthe (straight), patch 1.4+:

| Benchmark | Lap time | My qualifying PB minus benchmark |
| --- | ---: | ---: |
| Fastest qualifying car — AMG (v1.43) | 3:37.910 | +3.714s |
| Class-average Hotlap/Q | 3:38.200 | +3.424s |
| Alien race pace (~100%) | 3:39.290 | +2.334s |
| Competitive race pace (101%) | 3:41.490 | +0.134s |
| Good race pace (102%) | 3:43.680 | -2.056s |

My qualifying PB is **101.57% of the class-average qualifying benchmark**. I cannot classify my race pace from this session: fuel load, tyre degradation and sustained execution under race conditions have not been tested. The benchmark is multi-car rather than Ferrari-specific, and conditions and versions may differ.

### Connection to December 6 — Transferable Performance

Using Ohne Speed's Silverstone class-average Hotlap/Q benchmark of 1:57.660, yesterday's four-car results were:

| Track / car | Qualifying PB | Relative to class-average Hotlap/Q |
| --- | ---: | ---: |
| Silverstone / Ferrari | 1:59.641 | 101.68% |
| Silverstone / BMW | 1:59.642 | 101.68% |
| Silverstone / AMG | 1:59.865 | 101.87% |
| Silverstone / McLaren | 1:59.870 | 101.88% |
| Le Mans straight / Ferrari | 3:41.624 | 101.57% |

Yesterday I discovered comparable pace across different vehicle platforms at a familiar, historically difficult circuit. Today I reached a similar relative pace envelope at an entirely unfamiliar circuit after one afternoon, with no prior driving experience on any Le Mans layout. This is consistent with transferable driving skill, but does not isolate the contribution of the throttle-based balance regulation documented yesterday; no corner telemetry from today's session was supplied.

### Braking — Open Hardware Question

Reviewing yesterday's Silverstone brake traces, I noticed that my initial pressure buildup is slower than the reference drivers'. My brake is calibrated to approximately 65 kgf for 100% input, which feels demanding. I do not yet know whether the slower buildup is caused by calibration, physical effort, technique, or deliberate braking strategy. Today's long session reinforces the value of investigating fatigue, but I have no evidence that brake force caused today's mistakes.

### Endurance Learning — Different Forms of Difficulty

The session gave me a better appreciation of why Le Mans, Sebring and Daytona form the endurance Triple Crown.

- Le Mans: I can underdrive Indianapolis, treat Arnage as a straightforward low-speed corner and take a safer approach through the Porsche Curves. The primary challenge for me is sustaining concentration and respecting track limits across long laps.
- Daytona: the Bus Stop demands repeated precision. Errors compromise the following banking and straight, and several consecutive mistakes can be competitively expensive. The short, closely contested infield feels like close-quarters combat.
- Sebring: the surface and bumps introduce mechanical disturbances that demand continuous adaptation.
- Spa 24 (honorable mention): unlike the multiclass Triple Crown races, it is a GT3 event. In stable dry conditions, a safer approach can still be fast, particularly in long loaded corners. Changing weather is what makes it especially challenging.

These are my subjective circuit assessments, not measured comparative race results. Le Mans practice used the no-chicane layout, unlike the modern 24-hour race layout.

### Next Tests

1. Return after rest and measure how quickly I can reproduce today's pace, rather than relying on another three-hour practice block.
2. Track clean completed laps, invalidations and driving mistakes separately from best lap and session average.
3. Run a representative race-fuel stint and compare sustained pace with Ohne Speed's race-pace benchmarks.
4. Test a lower brake-force calibration (e.g. 55 kgf versus 65 kgf) under comparable conditions, measuring time to reach 90% input, braking consistency and trail-brake precision before deciding whether to change it.
5. Review Le Mans telemetry to identify whether throttle-based balance corrections and initial braking behavior transfer to this layout.

**Core takeaway:** Yesterday's Silverstone session showed that my performance was becoming less car-dependent. Today's Le Mans session suggests it may also be becoming less circuit-dependent. The next challenge is not simply finding a faster lap, but delivering competitive pace repeatedly with sufficient concentration, clean execution and sustainable effort.
## 2026-12-08 — Le Mans: Modern Layout and Repeatability

### Session Context

- Simulator: Le Mans Ultimate; Ferrari 296 GT3 (2023), standard Circuit de la Sarthe layout with both Mulsanne chicanes.
- Evidence: Coach Dave Delta session history and my driving observations.
- The previous day's no-chicane practice established circuit familiarity, but the new braking zones and their exits required additional adaptation.

| Car | Recorded laps | Best lap | Delta-reported average |
| --- | ---: | ---: | ---: |
| Ferrari 296 GT3 | 40 | 3:57.952 | 4:01.143 |
| Garage 56 Camaro ZL1 | 8 | 4:09.059 | 4:05.103 |

### Concentration and Repeatability

I was stuck near the 3:58.9 mark before breaking through to 3:57.952. I also recorded an approximately 3:57.5 attempt that was invalidated at Corvette Curve. It is evidence of potential, not a valid personal best.

The difficult part was repeating the execution. On some laps I improved the delta before the Porsche Curves, then made a mistake or exceeded track limits. A failed attempt on this circuit costs nearly four minutes, and repeated failures affected my mood and concentration. By the end I was too tired to keep chasing the improvement productively.

The Delta averages are descriptive only: I do not know how incomplete or invalid laps are treated (the Camaro average is even faster than its displayed best). I cannot infer a clean-lap rate from these figures.

### Garage 56 — Straight-Line Speed versus Stopping Distance

The newly released Camaro was an interesting contrast. I saw approximately 315 km/h before the first Mulsanne chicane, and the Porsche Curves felt surprisingly manageable. The braking distance, however, felt disproportionately long. Lockup was manageable; stopping was the problem.

This was a subjective eight-lap exploration, not an objective brake-performance comparison. Approach speed alone increases the required energy dissipation and can lengthen stopping distance despite capable brakes. Tyres, aero, brake balance and technique could also contribute; no braking telemetry was supplied.

### Next Tests

1. Return to the standard layout when fresh and measure clean-lap repeatability rather than chasing another isolated PB.
2. Compare braking and minimum-speed traces at the Mulsanne chicanes and Porsche Curves.
3. Separate invalidations, spins and incomplete laps from valid-lap statistics.

**Core takeaway:** Learning the layout and setting a competitive lap are not the same as executing that lap repeatedly. Le Mans exposes the cost of concentration lapses, while Garage 56 illustrates why braking references must be recalibrated for each vehicle.

## 2026-12-09 — Watkins Glen: First Exploration of Hypercars

### Session Context

- Simulator: Le Mans Ultimate; Watkins Glen International, newly released in v1.5.
- First experience driving Hypercars, as well as first experience at Watkins Glen.
- Cars: Ferrari 499P (2023) and Aston Martin Valkyrie (2025).
- Evidence: Coach Dave Delta session history, my observations, TrackTitan ideal-lap estimate, and a reported HYMO 499P benchmark of 1:31.500.

| Session start | Car | Recorded laps | Best lap | Delta-reported average |
| --- | --- | ---: | ---: | ---: |
| 15:01 | Ferrari 499P | 49 | 1:34.920 | 1:37.478 |
| 16:28 | Aston Martin Valkyrie | 17 | 1:35.494 | 1:36.691 |
| 16:57 | Ferrari 499P | 45 | 1:34.197 | 1:35.761 |

### Adaptation — Trusting Aero and Recalibrating Braking

I anticipated lockups from the absence of ABS, but found them manageable. Instead, I needed to brake earlier than expected and overcome my reluctance to carry high lateral loads and accelerate under them.

The Outer Loop was especially revealing: I could brake briefly, coast briefly, then commit aggressively to throttle after the apex while still cornering. This felt unlike the cautious throttle application I am accustomed to in GT3.

My working model is that the larger aerodynamic grip envelope permits greater combined tyre demand at speed. Downforce increases approximately with speed squared at fixed aero coefficients, but cornering demand also rises with speed; faster is not automatically safer. The 499P's speed-dependent front hybrid deployment may contribute to exit traction, although I have no deployment or wheel-slip traces to establish its role.

### Benchmarking

| Reference | Lap time | Relative to HYMO |
| --- | ---: | ---: |
| HYMO benchmark (reported) | 1:31.500 | 100.00% |
| 102% target | 1:33.330 | 102.00% |
| TrackTitan ideal lap (reported) | 1:33.700 | 102.40% |
| First 499P session | 1:34.920 | 103.74% |
| Second 499P session | 1:34.197 | 102.95% |

I improved by 0.723s between the two 499P sessions. The ideal lap suggests approximately half a second of unrealized potential, but is not a completed lap. Benchmark conditions, setup and fuel are not controlled; the Valkyrie has no equivalent reference here.

### Physical Workload

The steering felt markedly heavier and more tiring than GT3 at Silverstone, even though Watkins Glen felt flowing rather than dominated by rapid direction changes. This reinforced my previous impression that prototypes are physically demanding. The simulator's FFB scaling, steering geometry and actual simulated loads have not been separated, so the experience cannot establish real-world steering torque.

### Next Tests

1. Repeat a shorter 499P session when fresh and measure consecutive clean laps.
2. Compare corner speed, throttle timing, steering load and hybrid deployment against the reference if telemetry is available.
3. Assess whether an appropriate FFB adjustment reduces fatigue without sacrificing useful feedback.

**Core takeaway:** My braking and general vehicle-control skills transfer to Hypercars, but trusting aerodynamic grip and sustaining the physical workload require additional adaptation. Peak pace alone does not establish endurance suitability.

## 2026-12-10 — Watkins Glen: Transferable Skills and Decisive Throttle Commitment

### Session Context

- Simulator: Le Mans Ultimate.
- Ferrari 296 GT3 at Watkins Glen (practice, qualifying and race), a return to Le Mans, and a second day exploring the Ferrari 499P.
- Evidence: Coach Dave Delta session history, TrackTitan dry/medium Ferrari leaderboard, and my driving observations.

| Session start | Circuit / car | Type | Recorded laps | Best lap | Delta-reported average |
| --- | --- | --- | ---: | ---: | ---: |
| 08:55 | Watkins Glen / 296 | Practice | 34 | 1:46.487 | 1:47.118 |
| 12:13 | Watkins Glen / 296 | Practice | 25 | 1:46.159 | 1:47.752 |
| 13:09 | Watkins Glen / 296 | Qualifying | 6 | 1:46.477 | 1:47.157 |
| 13:23 | Watkins Glen / 296 | Race | 11 | 1:47.331 | 1:37.763 |
| 15:22 | Le Mans / 296 | Practice | 19 | 4:03.932 | 4:13.232 |
| 18:17 | Watkins Glen / 499P | Practice | 33 | 1:33.867 | 1:37.940 |

The race average is anomalously faster than the displayed best; it should not be used to evaluate race pace without understanding Delta's aggregation. The Le Mans session conditions are unspecified, so its slower PB is not evidence of regression.

### Benchmarking — Andrew McWilliam rather than Percentile

My preferred Watkins Glen GT3 reference is Andrew McWilliam (AndrewMcW), whose 1:44.435 on TrackTitan I consider comparable in standard to Ohne Speed's table. I care more about the gap to a credible esports benchmark than my percentile in a new and evolving leaderboard.

| Reference | Lap time | Gap to Andrew | Relative pace |
| --- | ---: | ---: | ---: |
| Andrew McWilliam | 1:44.435 | — | 100.00% |
| 101.5% threshold | 1:46.002 | +1.567s | 101.50% |
| First GT3 practice | 1:46.487 | +2.052s | 101.96% |
| Second GT3 practice | 1:46.159 | +1.724s | 101.65% |
| 102% threshold | 1:46.524 | +2.089s | 102.00% |

I reached my usual 102% target in the first 34 GT3 laps and improved by 0.328s in the second session. I had already recorded 111 Hypercar laps at Watkins Glen the previous day, so this was my first GT3 practice there, not my first circuit exposure. The benchmark is car-specific, unlike Ohne's class-average qualifying reference used earlier in the journal. Their equivalence is my working assessment rather than a verified calibration; conditions are not controlled.

### Why Watkins Glen Feels Like Lusail

Watkins Glen felt far easier to acquire than Daytona, Laguna Seca or Road Atlanta. ERD colleagues described Watkins Glen as the best circuit in LMU but rejected my comparison with Lusail, which they consider mundane, bland and flat.

My comparison concerns control inputs rather than geography. Both circuits reward managing weight transfer and rotation using throttle, then committing decisively once the desired rotation is achieved. Watkins Glen adds banking and elevation, and its corner sequences feel more visually distinctive.

The lesson extends December 6's corrective throttle lift: at Silverstone I noticed I could withdraw torque to regulate yaw after initial throttle pickup. Here I noticed that being too cautious about restoring throttle after rotation can cost several tenths. I need to distinguish the balance-management phase from the acceleration phase.

```text
                 Balance / rotation       Commitment
100% |                                    /---------
 75% |              /\                  /
 50% |             /  \                /
 25% |            /    \______________/
  0% |___________/
     |---------------------------------------------->
                      Corner progression
```

This is a schematic of the idea, not measured Watkins Glen telemetry. It does not prescribe an obligatory lift or abrupt throttle application at every exit. The right moment depends on trajectory, remaining steering demand, tyre grip and TC intervention. Aggressive application before the car is ready can cost time or cause instability.

### Hypercar Reattempt — Peak Pace versus Sustainable Pace

I improved the 499P PB from 1:34.197 to 1:33.867 (102.59% of the reported HYMO benchmark), only 0.167s slower than yesterday's ideal lap and 0.537s away from 102%.

The PB came on lap 13. After that I experienced crashes, spins or track-limit invalidations. I had already recorded 95 laps across five sessions before this 33-lap Hypercar session. Cumulative concentration and physical fatigue are plausible contributors, as is overdriving while chasing additional time, but there is insufficient evidence to isolate the cause.

After 127 recorded laps in the 499P and 17 in the Valkyrie across two days, I find Hypercars tempting to explore but not the category I want to compete in. I enjoy my 296 GT3 sessions substantially more. The prototype experience remains useful as a way to explore aerodynamic grip and broaden my driving understanding without changing my competitive platform.

### Next Tests

1. Compare throttle pickup, corrective lifts, steering unwind, exit speed and TC activity against Andrew's lap where available.
2. Test earlier decisive commitment only when the trajectory and combined grip allow it; judge the downstream delta rather than pedal aggression itself.
3. Revisit a historically difficult circuit and compare time to regain competitive pace, accounting for prior familiarity and version changes.
4. Separate clean-lap rate, valid-lap pace and fatigue indicators from PBs in both classes.
5. Retain the 296 GT3 as my competition car and use shorter Hypercar sessions for exploration.

**Core takeaway:** My throttle-control repertoire is expanding from correcting rotation to recognizing when to stop correcting and commit to acceleration. Watkins Glen's suitability and prior Hypercar exposure helped my learning, while the rapid return to competitive GT3 pace is consistent with transferable skill. The 499P experience also clarified the distinction between a car I enjoy exploring and a car I enjoy racing.

## 2026-12-10 — Weekly Retrospective: From Circuit Mastery to Transferable Vehicle Control

### Training Volume — December 5–10

The supplied session-history screenshot shows the following recorded activity. This is the visible subset, not necessarily the complete week's training; the December 6 journal includes additional Ferrari laps not shown in this screenshot.

| Date | Focus | Visible sessions | Recorded laps |
| --- | --- | ---: | ---: |
| Dec 5 | Silverstone GT3 | 1 | 10 |
| Dec 6 | Silverstone multi-car GT3 | 6 | 82 |
| Dec 7 | Le Mans straight layout | 3 | 50 |
| Dec 8 | Le Mans standard layout / Garage 56 | 2 | 48 |
| Dec 9 | Watkins Glen Hypercars | 3 | 111 |
| Dec 10 | Watkins Glen / Le Mans | 6 | 128 |
| Total | Seven cars, three circuits | 21 | 429 |

The visible activity comprises 92 Silverstone laps, 117 Le Mans laps and 220 Watkins Glen laps. Recorded laps are not necessarily valid or complete. Actual seat time cannot be reliably reconstructed from the displayed averages alone.

### Learning Progression

| Date | Main learning |
| --- | --- |
| Dec 6 | Continuous yaw regulation using throttle across GT3 architectures. |
| Dec 7 | Circuit acquisition, long-lap concentration and benchmark transfer. |
| Dec 8 | Repeatability at the modern Le Mans layout; braking-distance adaptation in Garage 56. |
| Dec 9 | Trusting aerodynamic grip, adapting braking references and experiencing prototype workload. |
| Dec 10 | Decisive throttle commitment, rapid GT3 adaptation and preference for sustainable competition pace. |

The December 6–7 entries already document the cross-car Silverstone and first Le Mans breakthroughs. The subsequent sessions extend those lessons rather than replacing them. My best relative GT3 qualifying pace at Silverstone (101.68% against Ohne's class-average reference), Le Mans straight (101.57%) and Watkins Glen (101.65% against Andrew's Ferrari-specific reference) falls within a similar range, though the benchmarks and conditions differ.

The question is no longer solely whether I can reach 102%, but how quickly I can reach it, how consistently I can reproduce it, and how much effort it requires. My rapid Watkins Glen adaptation may reflect both driver development and a circuit that suits my style. These observations do not isolate either factor.

I also recognize that curiosity about faster machinery does not require a change of competitive category. The Ferrari 296 remains my preferred endurance platform. Hypercar sessions can broaden my understanding of vehicle dynamics without becoming my competitive focus.

**Core takeaway:** This week I practiced several distinct forms of vehicle control and concentration. The most valuable outcome is the growing ability to transfer techniques between cars and circuits, while recognizing that sustainable performance and enjoyment matter more to my racing than an isolated faster lap.


## 2026-12-11 — Auditing My Relative Pace

After reviewing TrackTitan results across multiple circuits, I realized that my subjective assessment of circuit strengths and weaknesses may not reflect my recorded competitive pace. My twelve exact Ferrari-specific comparisons average 101.60% of their respective references, with eleven within 102%. These are historical PB comparisons, not controlled current race-pace measurements.

I have established a separate [performance dataset](performance/README.md) and [initial quantitative assessment](performance/assessments/2026-12-11.md) to track this longitudinally. Monza uses Dennis Schoeniger's 1:48.354 as an adjusted TrackTitan reference based on community confirmation of original P1 before special-event contamination. My exact PB is 1:49.824; Ohne Speed's 1:48.330 is a secondary cross-check. Lusail's McLaren result is also kept separate.

## 2026-12-12 — Watkins Glen: Cross-Platform Rotation and Sensory Recalibration

I tested Ferrari 296 (1:46.159), McLaren 720S (1:46.343) and BMW M4 (1:46.351). Against Andrew McWilliam in the same cars I was at 101.65%, 101.74% and 101.80%; Luke Whitehead's Coach Dave references independently give a similar picture. Removing the onboard-video filter did not change those reference times. See the [cross-platform assessment](performance/assessments/2026-12-14-watkins-glen.md) for the comparisons.

S2, from after the Bus Stop to before the Heel, consists of three winding corners of the kind I used to struggle with at Silverstone. I now accept rotation while applying throttle. Feeling the car rotate with the steering nearly straight used to trigger a strong alarm response; now I recognize controlled rotation as useful feedback, and in these corners its absence can signal that I have lost the rotation I wanted. This is subjective feedback, not measured yaw or sideslip, and neutral steering is not universally optimal.

I use the abrupt throttle lift from Stowe at the Outer Loop, although it feels harder to induce rotation there. My hypothesis is that banking provides additional support; tyre loading, speed, differential and aero may also matter. An inside-kerb tuck sometimes helps the car tighten its line, reminiscent of Takumi's gutter technique in Initial D. It is a bonus, not a mandatory or fully repeatable technique. I can also use a small brake brush, particularly in the BMW. I used to regard braking mid-corner as intrinsically slower, but waiting passively for rotation can cost more than a brief speed sacrifice followed by earlier acceleration.

Coach Dave's earlier Luke comparison flagged approximately 0.68s in the Bus Stop complex (SQ2), with early brake releases and delayed throttle commitment. I need to distinguish active rotation from excessive braking and validate the suggested mechanism with telemetry. Daytona's Bus Stop remains a useful parallel, not proof of a common cause.

**Core takeaway:** I am targeting a vehicle state rather than a prescribed input. Throttle lift, brake brush and opportunistic kerb use are alternative ways to seek controlled rotation; the repeatable baseline matters more than forcing a particular trick.

## 2026-12-14 — Watkins Glen: Reproducing Improvement Across Cars

December 13 Ferrari practice: 50 recorded laps, PB 1:46.110, reported average 1:46.745; qualifying 3 laps, PB 1:46.123; race 21 laps, best 1:47.315. The race average displayed as 1:44.580 is anomalous and should not be used as race-pace evidence.

Today I drove eight Ferrari laps (PB 1:45.961, displayed average 1:46.188), then immediately switched to the BMW to test whether the improvement was car-dependent. After twelve BMW laps I recorded 1:46.002 (average 1:46.919). Both are approximately 101.46% of Andrew's respective references, with BMW only 0.041s slower in absolute time. Compared with December 12, both gained roughly two tenths in S1 (Ferrari 0.215s; BMW 0.234s).

The [assessment](performance/assessments/2026-12-14-watkins-glen.md) preserves sector splits, reference laps, mini-sector deltas and limitations. The Bus Stop remains the most prominent displayed Ferrari mini-sector opportunity. Today I carried more fuel than yesterday and the reference was substantially warmer; the blank current telemetry trace prevents a direct pedal-input comparison. The shorter sessions also limit claims about repeatability.

**Core takeaway:** The gains appear transferable between front- and mid-engined GT3s, but this is an observational experiment, not a controlled causal test. I can continue to improve rapid directional transitions while retaining the sustained-load rotation techniques that have become more intuitive.


## 2026-12-15 — Recalibrating the Driver: Setup, Engine Layout and Load Transfer

Today was driven by curiosity rather than a specific lap-time target. I started with the Garage 56 Camaro at Monza's Curva Grande layout, then tested the newly released Coach Dave aggressive qualifying setup for the Ferrari at Watkins Glen, and finally switched to the Porsche 911 GT3 R.

| Car | Circuit | Recorded laps | PB | Reference | Relative pace |
| --- | --- | ---: | ---: | --- | ---: |
| Camaro ZL1 (Garage 56) | Monza Curva Grande | 18 | 1:38.221 | timabernethy 1:37.290 (TrackTitan P1) | 100.96% |
| Ferrari 296 GT3 | Watkins Glen | 28 | 1:45.687 | Luke Whitehead 1:44.504 | 101.13% |
| Porsche 911 GT3 R | Watkins Glen | 20 | 1:46.404 | Luke Whitehead 1:44.624 | 101.70% |

66 recorded laps in total. The Camaro leaderboard contains only eight entries (P2), and the reference driver's esports credentials are not established. Its result must not be pooled with the GT3 esports comparisons. The displayed Camaro session average of 4:13.432 is not representative of clean-lap pace.

### Ferrari: From Driver-Generated Rotation to Chassis-Assisted Rotation

Yesterday I used the Coach Dave balanced qualifying setup, which originally had 140 Nm differential preload. I had personally reduced it to 70 Nm to make the car more compliant to my rotation demands. The new aggressive qualifying setup surprised me because it retains 140 Nm while feeling considerably easier to rotate. I fight the steering wheel much less.

Key differences discussed from the balanced v0.9 (my modified copy) and aggressive v1 setup comparison:

| Parameter | Modified Balanced | Aggressive |
| --- | --- | --- |
| Front ARB | P7 | P6 |
| Rear ARB | P1 | P3 |
| Front spring | P5 | P1 |
| Front packers | 0 mm | 10 mm |
| Rear toe | +0.188 degrees | -0.063 degrees |
| Differential preload | 70 Nm | 140 Nm |
| Front/rear ride height | 52/60 mm | 51/59 mm |
| Rear slow bump | 6 | 11 |
| Rear slow rebound | 11 | 9 |

These are selected settings from the earlier setup comparison, not a new raw-file audit. My working interpretation is that softer front and stiffer rear roll stiffness, softer front springs and rear toe-out produce a more rotation-oriented chassis, while the higher preload may moderate its response. I cannot isolate individual effects or establish the setup author's intent. Tyre load sensitivity explains why transferring a smaller share of lateral load through the front axle generally improves its relative cornering capacity: the inside tyre retains load and the outside tyre is less overloaded. This is not necessarily a matter of a tyre lifting off the ground. The spring/packer combination also changes dynamic platform behaviour even with the same static rake.

I noticed a more pronounced "boink boink" sensation entering corners. Greater suspension movement or earlier bump-stop engagement is plausible, but without suspension telemetry I cannot establish the source. I also realized my balanced-setup muscle memory was conservative: at T1 I could rotate comfortably without using the exit kerb or approaching track limits. That suggested unused performance, although unused track width alone does not prove underdriving.

By lap 3 I had already recorded 1:46.141, just 0.180s from yesterday's PB. I then explored the limits and recalibrated my inputs over several stints, reaching 1:45.973 in stint 6 and 1:45.687 on lap 27 in stint 9. The session contains 28 recorded laps and a displayed average of 1:46.451. The screenshot does not establish why each interrupted stint ended.

| Sector | Dec 14 Balanced | Dec 15 Aggressive | Gain |
| --- | ---: | ---: | ---: |
| S1 | 36.606 | 36.588 | 0.018 |
| S2 | 28.736 | 28.528 | 0.208 |
| S3 | 40.619 | 40.571 | 0.048 |
| Total | 1:45.961 | 1:45.687 | 0.274 |

S2 contributed 75.9% of the improvement, consistent with my subjective feeling that sustained rotation requires less effort. My latest Ferrari PB is P6/191 on Coach Dave (current-patch practice), 101.13% of Luke and 101.20% of Andrew McWilliam's previously recorded 1:44.435. I gained 0.454s from the early aggressive-setup lap. The Bus Stop remains an open question: S1 barely improved, but without today's mini-sector traces I cannot distinguish Bus Stop losses from gains elsewhere. This is an observational comparison, not an isolated setup A/B test.

### Porsche: Traction Confidence in an Unfamiliar Car

I had not driven the Porsche since October 24, 52 days earlier. The visible prior history contains 23 laps at Lusail on October 19 and 78 at Road Atlanta on October 24. There is no earlier Watkins Glen Porsche session in that displayed history. I returned to it for 20 recorded laps and reached 1:46.404, with a displayed average of 1:47.587 and Coach Dave P10/317.

The Porsche feels remarkably rear-planted when exiting the winding corners. Once I have it pointed, I can commit very aggressively to throttle. This is consistent with rearward mass distribution and acceleration load transfer, though I have not measured rear slip or TC torque cuts. I still feel I am underdriving it and have not fully recalibrated my limits.

| Car / latest captured PB | S1 | S2 | S3 |
| --- | ---: | ---: | ---: |
| Ferrari Aggressive (Dec 15) | 36.588 | 28.528 | 40.571 |
| Porsche (Dec 15) | 36.905 | 28.646 | 40.853 |
| BMW (Dec 14) | 36.568 | 28.763 | 40.671 |

The Porsche was already very competitive in S2 (Coach Dave top 2.5%), despite its unfamiliarity. Its exit-traction confidence and the aggressive Ferrari's turning authority offer different routes to pace. My latest Watkins Glen PBs against Luke's corresponding car references are Ferrari 101.13%, BMW 101.21%, McLaren 101.52% and Porsche 101.70%. All are inside 102%, across front-, mid- and rear-engine layouts. These are different sessions and setup conditions, not a controlled car comparison.

### Garage 56: Braking as a Balance Input Rather Than a Speed Input

At Monza the Camaro feels like it needs an airport to stop. I joked in Discord that I needed to download the Garage 56 Brake Disc DLC. Yet a tiny brake touch while cornering can change the car's rotation dramatically, far more than I perceive in GT3s. Interestingly, I do not see pronounced nose dive.

This helped me distinguish three phenomena: visible chassis pitch, longitudinal tyre-load transfer and yaw response. Load transfer exists even with a rigid suspension: in a simplified quasi-static model, longitudinal load transfer is mass times deceleration times CG height divided by wheelbase. Relative transfer depends on deceleration and the CG-height/wheelbase ratio, not mass alone. Geometry can resist pitch without eliminating load transfer. Front loading and rear unloading can change the yaw balance substantially even if the absolute front grip increase is modest; braking also consumes some tyre friction capacity. The Camaro's exact response could additionally reflect tyres, differential, brake distribution or aero. I have not measured these, so I cannot attribute the sensation to a particular mechanism.

The brake brush I learned in the BMW is therefore not a fixed pedal command I should reproduce across cars. The amount of input required to create the desired rotation depends on the car. The Camaro makes that sensitivity particularly apparent.

**Core takeaway:** I am learning to separate the desired vehicle state from the inputs used to reach it. A familiar car with a different setup, an unfamiliar rear-engine GT3 and a heavier non-ABS race car each require different input magnitudes. My task is to recalibrate to their response, not impose Ferrari muscle memory on all of them. Curiosity is becoming a method for testing and refining my mental model of vehicle dynamics. Next I want to compare brake traces, steering demand, throttle commitment, yaw and suspension travel under comparable conditions, rather than infer the mechanism from lap time or feel alone.

## 2026-12-18 — Cross-platform convergence and diminishing returns

### Objective

Following my December 15 Ferrari experiment, I tested the newly released Coach Dave aggressive qualifying setups for the BMW M4, Porsche 911 GT3 R and McLaren 720S at Watkins Glen.

| Car | Previous PB | New PB | Gain | Recorded laps |
| --- | ---: | ---: | ---: | ---: |
| BMW M4 | 1:46.002 | 1:45.958 | 0.044s | 47 |
| Porsche 911 | 1:46.404 | 1:46.175 | 0.229s | 31 |
| McLaren 720S | 1:46.343 | 1:45.827 | 0.516s | 12 |

Total: 90 laps; the dashboard displayed 2h 20m.

### BMW — Plateau at an already competitive pace

Despite 47 laps exploring the aggressive setup, I gained only 0.044s. Yet the resulting lap placed me P2/253 on Coach Dave Delta, behind Luke Whitehead, with an A+ rating. I may already have been extracting much of the performance accessible to me with the previous setup. My existing technique of using small brake applications to induce rotation may have compensated for some of the balanced setup's limitations. This remains a hypothesis, not a demonstrated setup effect.

### McLaren — Rapid adaptation

Within just 12 laps I improved my PB by 0.516s to 1:45.827, P3/163 on Coach Dave (A). The displayed session average of 1:46.207 was only 0.380s away from the PB. Relative to Luke's 1:44.748, I am at 101.03%, approximately 0.032s away from the 101% threshold. The McLaren is not my primary competition car.

### Porsche — Continued exploration of rear-engine dynamics

I improved by 0.229s to 1:46.175, P11/392 on Coach Dave (A-). S1 improved by 0.102s, S2 regressed by 0.041s and S3 improved by 0.168s (73.4% of the net gain). This is consistent with my subjective confidence exploiting the Porsche's planted rear and exit traction, although telemetry is needed to establish causality. I had not driven the Porsche between October 24 and December 15.

### Cross-platform performance assessment

Using Luke Whitehead's car-specific qualifying references and Ohne Speed's LMGT3 Hotlap/Q class benchmark of 1:44.370:

| Car | PB | Luke reference | vs Luke | vs Ohne Q |
| --- | ---: | ---: | ---: | ---: |
| Ferrari | 1:45.687 | 1:44.504 | 101.13% | 101.26% |
| McLaren | 1:45.827 | 1:44.748 | 101.03% | 101.40% |
| BMW | 1:45.958 | 1:44.735 | 101.17% | 101.52% |
| Porsche | 1:46.175 | 1:44.624 | 101.48% | 101.73% |

Mean normalized performance against Luke is 101.20%, with population standard deviation approximately 0.17 percentage points. All four cars are within 101.5% of the same professional driver's car-specific references. The original 102% qualifying target is no longer my immediate ceiling at Watkins Glen.

### Sustained cornering as a transferable skill

| Car | Engine layout | S1 | S2 | S3 |
| --- | --- | ---: | ---: | ---: |
| Ferrari | MR | 36.588 | 28.528 | 40.571 |
| McLaren | MR | 36.610 | 28.606 | 40.611 |
| BMW | FR | 36.585 | 28.623 | 40.750 |
| Porsche | RR | 36.803 | 28.687 | 40.685 |

Only 0.159s separates all four cars in S2. This is particularly meaningful given my previous difficulties with sustained high-speed rotation at Silverstone, Spa and Barcelona. Previously, feeling the car continue to rotate while the steering wheel was nearly straight triggered an instinctive corrective response. I now actively seek controlled rotation where appropriate.

The inputs required differ between cars:

- Abrupt throttle lifts to initiate rotation.
- Small brake applications when passive rotation is insufficient.
- Decisive throttle application once the car is sufficiently pointed.
- Exploiting inside kerbs when available, without making them a prerequisite.

I am increasingly driving towards a desired vehicle state rather than reproducing a memorized sequence of inputs.

### Leaderboard percentile is not a reliable absolute metric

| Platform (BMW) | Entries | Standing | Relative pace |
| --- | ---: | --- | ---: |
| TrackTitan | 185 | Top 6% | 101.42% |
| Coach Dave | 253 | P2, Top 1% | 101.17% |

Neither leaderboard is necessarily wrong. They represent different populations and potentially different filtering criteria. This reinforces my preference for established esports drivers as performance references rather than leaderboard percentile alone. For Ohne Speed comparisons, qualifying PBs must be compared against Hotlap/Q, not race-pace classifications.

### Reflection

The most valuable outcome is not the individual PBs or leaderboard positions, but the increasingly narrow distribution of my performance across fundamentally different vehicle architectures. I am becoming less dependent on familiarity with a particular car.

The BMW plateau also taught me that the magnitude of improvement must be interpreted relative to the starting point. A small gain at an already competitive pace does not necessarily indicate poor adaptation. My next challenge is to establish whether this level of performance transfers to other circuits and whether I can sustain it in endurance race conditions.

### Limitations

These sessions were not controlled A/B experiments. Track conditions, fuel loads, accumulated practice, fatigue and setup characteristics may influence the results. The Ferrari reference lap and leaderboard snapshot are from December 15. The results support transferable driving skill, but do not establish the isolated performance contribution of the aggressive setups. Leaderboard standings are snapshots, and displayed session averages need not include every recorded lap.

### Follow-up — SQ3/SQ4 telemetry and a possible rig-imposed braking ceiling

After reviewing the four-car results, I compared my Coach Dave Delta traces against Luke Whitehead's car-specific references. I zoomed in on SQ3 (the Chute complex) and SQ4 (the Toe complex), which together cover essentially the sustained-cornering portion of S2, then zoomed out to compare the brake traces over each PB lap.

| Car | SQ3 loss | SQ4 loss | Combined loss | Whole-lap PB gap to Luke | Combined / whole-lap gap |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ferrari 296 | 0.10s | 0.12s | 0.22s | 1.183s | ~19% |
| McLaren 720S | 0.15s | 0.14s | 0.29s | 1.079s | ~27% |
| BMW M4 | 0.08s | 0.16s | 0.24s | 1.223s | ~20% |
| Porsche 911 | 0.08s | 0.26s | 0.34s | 1.551s | ~22% |

The SQ values use the bottom mini-sector tabs consistently. The coaching-panel headline sometimes differs by a few hundredths (e.g. Ferrari SQ3 +0.11s rather than +0.10s); these are approximate comparisons, not an independent reconstruction of the official S2 split. The Porsche close-up also shows partial timing readouts rather than full-lap PB labels, so its combined/whole-lap ratio is contextual, not an exact attribution.

Despite different engine layouts and handling characteristics, the combined loss remains narrowly distributed: 0.22–0.34s. That reinforces my earlier observation that sustained cornering and rotation have become relative strengths across platforms at Watkins Glen. It does not mean there is no room for improvement there.

Delta's coaching observations (interpretations to test, rather than measured yaw or tyre-slip evidence):

- **Ferrari:** finish downshifting before turning into SQ3 and trail closer to its later apex; increase initial braking in SQ4 to help prepare rotation instead of carrying too much entry speed and waiting for throttle.
- **McLaren:** reduce coasting in SQ3; retain some brake into the SQ4 apexes and finish rotation earlier before committing to throttle.
- **BMW:** reduce coasting between SQ3 apexes; retain brake deeper into the first SQ4 apex and through the second turn-in.
- **Porsche:** preserve throttle commitment between SQ3 apexes; SQ4 is the biggest remaining loss of the four cars, with premature brake release and delayed exit throttle highlighted by Delta.

#### The new paradox: from overbraking to underbraking

Looking at the complete brake traces across all four cars, I noticed a recurring pattern: Luke frequently reaches or approaches 100% brake input with a relatively sharp initial rise, whereas my trace commonly peaks lower (roughly 70–90% by visual inspection) and builds more gradually, often with a rounded or extended application. There are exceptions, so this is not a prescription to hit 100% at every corner. The SQ close-ups also show cases where carrying low brake pressure closer to the apex, rather than simply increasing the peak, may be the more relevant improvement.

This is particularly ironic because my July 22 Silverstone entry records increasing the load-cell calibration from 45 to 55 kgf for 100% input to reduce accidental spikes and overbraking. By December 7 I had documented approximately 65 kgf for 100%, a demanding pedal and a slower initial brake buildup compared with reference drivers. The precise date of the 55-to-65 kgf increase is not recorded.

Today I realized that pressing hard enough to reach 65 kgf is physically uncomfortable: my seat starts lifting or sliding. I might have subconsciously adapted my braking to avoid that movement. The recurrence across different cars suggests a shared driver or hardware constraint worth investigating rather than assuming each car independently requires more setup work.

**Calibration correction (December 19):** I subsequently checked the actual controller setting: the December 18 baseline was 60%, not a verified 65 kgf. I changed it to 54%. The earlier kilogram-force figures reflect my historical recollection/estimates; the table below is illustrative, not a measured conversion from the controller percentage to foot force. See the December 19 follow-up for the measured lap results.

For a linear calibration (ignoring dead zones), the mapping illustrates the size of the change:

| Foot force | 45 kgf full scale | 55 kgf full scale | 65 kgf full scale |
| --- | ---: | ---: | ---: |
| 45 kgf | 100% | 82% | 69% |
| 50 kgf | 100% | 91% | 77% |
| 55 kgf | 100% | 100% | 85% |

These are illustrative pedal-input percentages, not measured foot forces from the laps. The 65 kgf load-cell calibration is also distinct from the in-game brake setting and actual pad force, wheel braking torque, ABS activity or vehicle deceleration.

My working hypothesis is that the intervention which originally helped me avoid overbraking has overshot its useful operating range on my current rig. A moving seat may cause me to brace differently or limit my initial pedal force, reducing both peak input and rate of application. The screenshots establish the input pattern, and I have directly experienced the seat movement; they do not prove the physical mechanism or establish how much lap time it costs. Brake bias, ABS settings, tyre conditions, braking points and technique remain alternative explanations.

#### Next experiment — isolate the driver/rig interface

1. Check and secure the seat/pedal mounting. Do not intentionally reproduce seat lift or sliding under heavy braking.
2. Test a comfortable, repeatable calibration, starting at 55 kgf (or lower if the rig still moves). Keep the car, setup, fuel, tyre and track conditions as comparable as possible; use the Ferrari first.
3. Compare several clean laps per setting against the current baseline. Measure peak input, time/distance to reach a high brake input where appropriate, brake-release shape, coasting, minimum speed, throttle pickup, mini-sector times and variability. Record perceived physical effort and seat stability as separate observations.
4. Check whether a lower full-scale force lets me brake more decisively without bringing back accidental spikes or sacrificing trail-brake modulation. Validate the result in the other cars and eventually over a race stint. Do not treat matching Luke's pedal percentages alone as the objective.

**Core takeaway:** My current braking ceiling may be partly an interface problem rather than a lack of driving knowledge. The goal is not to brake harder everywhere, but to retain immediate access to the braking force the car needs, with a stable seat and enough modulation to control rotation. Having previously solved overbraking, I now need to establish whether the solution itself has contributed to underbraking.

## 2026-12-19 — Restoring braking range: first calibration experiment

### Cross-check outside GT3 — Garage 56 at Monza

Before changing the calibration, I compared my Camaro ZL1 Garage 56 lap at Monza (approximately 1:37.9) against another driver running approximately 1:36.5, a gap of roughly 1.4s (101.45% of the reference). The reference driver's identity and esports credentials were not established, so this is a telemetry comparison rather than an esports benchmark. The lap times were reported to one decimal place.

The five major applications in the full-lap brake overlay show the same recurring discrepancy seen at Watkins Glen: the reference (yellow) repeatedly approaches or reaches 100% input, whereas my red trace generally peaks below it and releases earlier from peak. In several zones my initial application is quite sharp; the main difference is peak magnitude and how long I sustain it. My earlier subjective impression that the Camaro needs an airport to stop may therefore reflect both the car and my own braking input.

The non-ABS Camaro is a particularly useful cross-check: a strong initial application followed by release as the available longitudinal grip changes is important, but 100% input is not automatically the lockup threshold or the optimum. In GT3s I may have been partly compensating for insufficient initial braking by beginning earlier or sustaining lower input longer. The overlays alone do not establish ABS intervention, tyre lockup, stopping distance or the causal effect of peak input.

The pattern now spans five cars, two circuits and different reference drivers, consistent with a common driver/rig constraint rather than a single car's setup. It remains an observational pattern.

### Corrected calibration and McLaren test at Watkins Glen

My actual previous controller calibration setting was **60%**, not a verified 65 kgf. I lowered it to **54%** (six percentage points, or a 10% relative reduction in the setting). The mapping between the controller percentage and actual foot force has not been independently measured. This corrects yesterday's assumed force ceiling without changing the historical July journal record.

I returned to the McLaren 720S GT3 Evo at Watkins Glen. By lap 19 I recorded 1:45.875, and on lap 45 I improved to 1:45.695. The Delta screenshot shows Record P3.

| Metric | Dec 18 (60%) | Dec 19 (54%) |
| --- | ---: | ---: |
| PB | 1:45.827 | 1:45.695 |
| Luke Whitehead reference | 1:44.748 | 1:44.748 |
| Gap to Luke | 1.079s | 0.947s |
| Relative pace | 101.03% | 100.90% |
| SQ3 loss (mini-sector tab) | 0.15s | 0.07s |
| SQ4 loss (mini-sector tab) | 0.14s | 0.17s |
| SQ3 + SQ4 | 0.29s | 0.24s |

The PB improved by 0.132s and crossed the 101% threshold against the same car-specific Luke reference. This is the first experimental result consistent with the brake-calibration hypothesis; it is not a controlled demonstration of causality. I accumulated additional practice, and the new PB overlay showed 18°C air, 23°C track and 11.54 L of fuel at the selected point, compared with the reference's 20°C air, 42°C track and 9.84 L. The earlier PB was also shown at 18°C air and 23°C track; fuel, exact track state and other conditions have not been held constant or fully verified.

### Improved peak access, but not repeatable peak control

I compared the brake-only overlays of lap 19 (1:45.875) and lap 45 (1:45.695) with Luke's trace.

- Lap 19: I reached and briefly sustained the top of the input scale in the first two major braking applications and reached it again around the fifth. The subsequent applications were mixed: some close to peak, others visibly lower.
- Lap 45: peaks generally lie closer to Luke's than in yesterday's four-car overlays, with at least one reaching the top of the scale. Several other applications still fall short and start releasing sooner than Luke's high-input plateau.
- The new traces retain a modulated release; the correction has not obviously brought back the old accidental spikes, but it has not eliminated the peak or duration discrepancy either.

My subjective experience is that a physical barrier remains. On lap 19 I felt able to hit peak in the first two braking zones, then became less inclined to do so. I initially described this as laziness, but effort regulation, learned habits, physical discomfort and rig motion are all plausible. The later peak on the same lap cautions against interpreting the pattern as a simple monotonic decline in leg strength. Nor should I infer that every lower peak is an error.

For endurance racing, I need to distinguish maximum possible force, comfortably repeatable force and the force actually required at a given point in a braking zone. The first being adequate does not guarantee the second.

### Hardware hypothesis — modified SR-P Lite and possible degradation

My pedal set is a MOZA SR-P Lite retrofitted with an industrial load cell in a 3D-printed casing. The sensor is approximately one year old. The rig is a foldable Playseat Challenge, which I have experienced lifting or sliding under high pedal effort.

I now suspect mechanical or sensor degradation as an additional possibility, separate from calibration and driver adaptation. The printed casing, load-cell mounting, fasteners, pedal mechanism and wiring may introduce compliance, play, changing load paths or inconsistent readings. Sensor drift or hysteresis is also possible. Age alone does not establish failure, and I have not measured any of these effects.

Before attributing the remaining deficit to hardware fatigue, I want to:

1. Inspect the casing and mounting for cracks, deformation, looseness, flex and changes in pedal travel; check seat and pedal stability. Stop using a visibly damaged or unstable assembly rather than deliberately loading it harder.
2. Check raw pedal readings for return to zero, repeatability under safe known loads, drift under constant load, and differences between loading and unloading at the same force. Instrumented known-force measurements are preferable to relying on subjective foot pressure.
3. Compare 54% against a more comfortable setting (e.g. 50%, provided the rig is stable) using multiple clean laps and comparable conditions. Record peak, buildup, release and repeatability, not merely PBs. Retest the non-ABS Camaro without chasing 100% if that causes lockup.
4. Evaluate a purpose-built load-cell pedal and a stable mounting system if the retrofit or rig is limiting repeatability. A higher rated maximum force alone is not the objective.

### Reflection — constraint-based learning

Increasing brake resistance originally felt like a way to eliminate overbraking. Looking back, it feels as if an invisible mentor imposed a constraint: I learned to extract performance through trail-brake modulation, rotation, momentum and throttle timing while having less comfortable access to maximum brake input. That is a personal interpretation of the learning process, not proof that the higher calibration caused the other skills to develop.

Reaching roughly 101–101.5% across the four GT3s yesterday, and 100.90% in the McLaren today, on this modified pedal and foldable rig is encouraging. It also means the next step is not indiscriminately braking harder or buying equipment in the expectation of an automatic lap-time gain. It is to restore comfortable, reliable access to the full usable input range while preserving the modulation I have learned.

**Core takeaway:** The lower calibration has provided preliminary evidence that my braking limitation is at least partly related to the driver/pedal interface. The traces confirm improved access but also show a remaining discrepancy. I need to separate calibration, residual muscle memory, physical effort, mechanical integrity and the actual tyre grip threshold before drawing a causal conclusion.

## 2026-12-21 — Just because I can, doesn't mean I should

### Objective: close the braking investigation and explore prototypes (December 19–21)

Having reached competitive pace across all four GT3 architectures at Watkins Glen, I wanted to understand whether my skills transferred to non-ABS prototypes, whether my pedal hardware was still constraining me, and whether single-lap competence in another class would translate into race readiness.

### Calibration is only part of the problem

Following the December 19 McLaren test, I moved the modified SR-P Lite calibration from 54% to 56% because I felt ABS was intervening too easily at 54%. I subsequently settled at 55% for the initial ELMS LMP2 experiment on December 20.

| Controller setting (modified SR-P Lite) | Observation |
| --- | --- |
| 60% | Recurring underbraking and rounded peaks |
| 54% | Improved access to peak input, but ABS felt too easy to trigger |
| 56% | Better subjective GT3 control; tested the 296 and 499P |
| 55% | Further refinement; initial ELMS LMP2 experiment |

These percentages refer to the old pedal's controller calibration, not measured kgf or the new pedal's settings.

At the same 56% setting, the Ferrari 296 GT3 brake trace repeatedly reached or approached 100%, while the 499P trace generally peaked substantially below the reference. This is an important counterexample to a universal hardware saturation problem. My foot was capable of commanding full-scale input in the GT3; in the non-ABS prototype I was more conservative. The psychological safety net of ABS, uncertainty about the lockup threshold and car-specific muscle memory may have contributed alongside physical effort and pedal mechanics. I also suspect my tendency to move brake bias rearward may have partly compensated for rotation I was not getting through braking; this remains untested.

### Ferrari 499P — transferable pace, different technique (December 19)

| Session | Recorded laps | Best lap |
| --- | ---: | ---: |
| Dec 9–11, prior practice | 205 across five sessions | 1:33.813 |
| Dec 19, practice | 61 in timed session | 1:33.629 |
| Dec 19, qualifying | 4 | 1:33.258 |

The practice gain was 0.184s, and the qualifying PB was 0.555s faster than my prior practice PB. The qualifying/practice comparison is not controlled. TrackTitan showed top 12% of 78 entries, 1.96% off the fastest Ferrari 499P lap (dry, hard tyres). This is a car-specific leaderboard result, not an assertion about the entire Hypercar class.

At the Toe, I found that I could hold intermediate throttle (roughly 30–60%) while retaining front bite, then transition to full power as steering opened. The 499P throttle trace resembled a staircase, in contrast to my more binary GT3 approach. In the 296 I tried early throttle at the same complex, felt the front lose bite and had to lift again. Stomping the throttle in the 499P was more likely to unsettle the rear, and my attempt to use the inside kerb at the Chute as I do in GT3 was particularly unpleasant.

At the approximately 130–150 km/h speeds I was observing, the 499P's front power deployment threshold was not met, so I should not simply attribute the maintenance-throttle behaviour to powered front wheels. Torque mapping, differential, TC, tyre loads, aerodynamics and suspension platform may all contribute. I did not measure axle torque, slip or yaw.

### Graduating from the modified SR-P Lite (December 20)

I already owned a factory MOZA SR-P load-cell pedal but had avoided using it because the original spring arrangement felt too soft and the travel too long. I fitted the MOZA stiffer spring and elastomer accessory kit and moved from the modified SR-P Lite (industrial load cell in a 3D-printed housing) to the factory pedal assembly.

| Ferrari 296 at Watkins Glen | Best lap | Recorded laps |
| --- | ---: | ---: |
| Dec 18, previous WEC GT3 PB | 1:45.687 | — |
| Dec 19, old pedal, 56% | 1:45.719 | 21 |
| Dec 20, first SR-P test | 1:45.811 | 3 |
| Dec 21, SR-P, ELMS 296 | 1:45.563 | 19 (plus preceding 2-lap session) |

The first test was only 0.124s away from my previous Ferrari PB after three recorded laps. The brake overlay shows sharper initial applications and several accessible full-scale peaks, with distinct application and release phases. Some releases remain irregular, but the overall trace subjectively looks healthier. The following evening I recorded 1:45.563 in the ELMS-labelled 296; this is 0.248s faster than the initial SR-P test, not a controlled same-spec PB comparison. I also drove the Corvette Z06 GT3.R to 1:46.244 in ten recorded laps.

The new pedal did not require me to completely relearn braking before returning to near-PB pace. It is consistent with better execution of an already acquired skill, but does not establish that the old sensor was defective or quantify an isolated hardware benefit. Rig stability, pedal force mapping, practice, car specification and session conditions remain confounders. I want to retain the discipline I learned while restoring comfortable, repeatable access to the input range.


#### Follow-up — rediscovering braking-induced oversteer at the Heel (December 21)

During the evening Ferrari 296 and Corvette Z06 GT3.R tests, I rediscovered a phenomenon I had not experienced with the modified SR-P Lite: losing the rear under braking rather than under throttle. This happened multiple times at the Heel. Power-on oversteer has always been relatively easy for me to provoke; braking-induced rotation requires a more delicate combination of front lateral authority, reduced rear grip margin and lateral load transfer while the car is turning.

My subjective impression is that the factory SR-P makes sub-20% brake applications easier to control. My current SR-P sensor blend is configured at **10% positional sensor and 90% load-cell (force/pressure) sensor**. The position contribution, together with the stiffer spring and elastomer, may provide a more useful physical reference for small brake inputs and releases. These percentages are sensor weighting settings, not a separate 0–10% travel-only input region or a measured force mapping. I have not isolated the effect of the blend from the mechanical changes.

During trail braking, longitudinal load transfer can reduce the rear axle's available grip while steering introduces lateral demand. A small residual brake input can help establish the balance I want for entry rotation, but excessive combined braking and cornering demand can saturate either axle. A rear slide is not proof of maximum front grip, and I have not measured tyre slip, axle loads, yaw rate or ABS intervention to determine the exact cause of these spins. The repeated occurrence in both the 296 and Corvette is an observation worth following up, not evidence that spins themselves represent an improvement.

This broadens my hardware investigation: I was initially concerned about accessing the upper end of the brake range, but the lower end may be equally important for my technique. I want to compare 0–20% application and release repeatability, entry yaw, steering, minimum speed and stability at the Heel in comparable conditions, and assess the sensor blend independently where possible. The objective is to command and arrest rotation predictably, not to deliberately induce spins or sacrifice race consistency.

**Refined takeaway:** A better pedal is not merely one that allows me to reach peak braking more decisively. It should also let me control the last few percent of brake input precisely enough to manage the transition from deceleration to rotation.

### ELMS LMP2 — surprisingly approachable (December 20)

In my first 11 recorded laps (17 minutes) I reached 1:33.924 in the Oreca 07 ELMS using the Coach Dave balanced qualifying setup. I recall only one accidental lockup at the Chute due to excessive brake application. I was surprised that hitting the Chute kerbs did not spin me and that aggressive uphill throttle at the Toe did not destabilize the rear in the same way as the 499P.

The evening session after the pedal change improved the result considerably:

| Metric | Initial session | Later session |
| --- | ---: | ---: |
| Recorded laps | 11 | 101 |
| Drive time | 17m | 2h 19m |
| PB | 1:33.924 | 1:32.886 |
| Optimal lap | 1:33.924 | 1:32.683 |
| Displayed average lap | 1:35.232 | 1:33.935 |
| Gap to Dawid Mroczek (1:31.127) | 2.797s (3.07%) | 1.759s (1.93%) |
| Gap to Luke Whitehead (1:32.700) | 1.224s (1.32%) | 0.186s (0.20%) |
| TrackTitan standing | P66/183, top 37% | P29/183, top 16% |

The lap improved by 1.038s. The displayed optimal lap was 0.017s quicker than Luke's captured Delta practice reference; an optimal lap is not an actually completed lap, and the references were not necessarily recorded under equal conditions. Delta's completion panel also displayed top 10% of 280 entries, a different population from TrackTitan. Additional seat time is a major confounder in assigning the improvement to the new pedal.

Subjectively, the Oreca was much more forgiving than the 499P at the Chute and Toe, and its braking response was easier to calibrate intuitively. I could carry my existing GT3 entry-rotation and decisive exit-throttle habits further without having to reinvent them. This is a comparison of my experience in these cars and setups, not evidence that all LMP2s are objectively easier than every Hypercar.

The ELMS Oreca's fastest captured TrackTitan lap (1:31.127) was even quicker than the approximately 1:31.465 inferred from my 499P leaderboard deficit. A nominally lower class can be comparably fast; the ELMS specification is not the restricted WEC LMP2 specification. This comparison is between individual car leaderboards, not a claim about the fastest lap of every Hypercar or identical conditions.

### WEC LMP2 — temperature and the limits of telemetry coaching (December 21)

| Practice session | Recorded laps | Best lap |
| --- | ---: | ---: |
| Morning 1 | 22 | 1:35.966 |
| Morning 2 | 6 | 1:36.137 |
| Later 1 | 3 | 1:35.872 |
| Later 2 | 3 | 1:35.738 |

After 34 recorded laps, my TrackTitan PB was P32/197 (top 17%, dry, medium tyres), 1.378s or 1.46% behind the leader (1:34.360) and 1.371s or 1.45% behind Dawid Mroczek (1:34.367).

I had initially estimated morning track temperatures at 28–30°C and later ones at 40–45°C, but the actual Delta captures for two selected laps showed 23°C and 48°C. Delta flagged my 23°C lap as not like for like against Kovacs Barni's 1:35.313 at 40°C (17°C difference). Air temperature and fuel also differed: 18°C air and 7.51 L at the selected point versus 28°C and 5.93 L in the reference.

The LMP2 mini-sector numbering differs from the earlier GT3 analysis: SQ2 is the Esses, SQ3 the Bus Stop, SQ4 the Chute and SQ5 the Toe. I must not equate GT3 SQ3–SQ4 with LMP2 SQ3–SQ4.

| Toe (SQ5), same Kovacs Barni reference | Cold lap (23°C) | Hot lap (48°C) |
| --- | ---: | ---: |
| Lap time | 1:35.966 | 1:35.872 |
| Peak brake input (visual estimate) | ~75% | ~65% |
| Release character | Higher sustained input, abrupt release and small reapplication | More progressive taper |
| Apex loss (coaching panel) | +0.24s | +0.17s |
| Exit loss (coaching panel) | +0.03s | +0.05s |
| Total SQ5 deficit (coaching panel) | +0.25s | +0.20s |
| Approximate apex speed deficit reported by Delta | 8 km/h | 8 km/h |

The coaching panel and bottom mini-sector tabs differ slightly in reported deficits; I use the coaching panel consistently here. In the colder lap I felt the front losing bite through FFB, so I braked more and delayed steering commitment. I also felt rear traction was insufficient at the Toe. Although I subjectively felt delayed throttle, the overlay actually shows broadly similar pickup and slightly earlier full throttle in distance; most of the loss accrues before acceleration. The warmer lap has a more progressive release while the steering-angle and minimum-speed discrepancy persists.

Delta suggested copying the reference racing line. The line may be part of the issue, but it may also be a consequence of my response to available grip. Temperature plausibly influenced my inputs, particularly during short stints, but the two laps do not isolate its effect: 48°C is eight degrees hotter than the reference and the tyre state, fuel and learning effect are not controlled. Neither the trace nor FFB alone establishes the tyre's friction limit. A matched-temperature comparison at approximately 40°C, including tyre temperature, pressure, line, braking, speed and TC activity, is a better next step.

### Cross-class benchmark snapshot

| Car | PB | TrackTitan leader deficit |
| --- | ---: | ---: |
| BMW M4 GT3 | 1:45.958 | 1.42% |
| Oreca 07 WEC | 1:35.738 | 1.46% |
| Oreca 07 ELMS | 1:32.886 | 1.93% |
| Ferrari 499P | 1:33.258 | 1.96% |

All four combinations are inside 102% of their respective captured leaderboards. These are different car-specific populations, tyre compounds and session/version filters, not a controlled comparison, and the 499P leader is not identified. This complements rather than replaces my usual car-specific professional qualifying references.

### Just because I can, doesn't mean I should

I attempted to race the WEC LMP2 against AI in the afternoon. Despite the respectable solo PB, I restarted approximately four or five times and finished none of them. The failures were a mixture of spinning, overshooting braking zones and traffic fiascos.

The five visible TrackTitan race-attempt sessions show 1, 7, 3, 21 and 4 recorded laps; the best displayed lap was 1:37.434, 1.696s slower than my solo PB. This is not a controlled race/qualifying pace comparison (fuel, traffic and tyre conditions differ). The significant result is not the absolute deficit but the failure to complete a race. My ability to extract a single lap is ahead of my ability to do so while managing traffic and unexpected situations.

In GT3 I have already developed an endurance racing repertoire: fuel saving, tyre conservation, blue-flag management, strategic awareness and managing my own risk relative to competitors. In the prototypes I still spend considerable conscious effort on the basic task of controlling the car. That reduces the attention available for racecraft. The LMP2 may be easier for me than the Hypercar in solo practice, but that does not make me race-ready.

### Reflection — competitive discipline versus training discipline

The prototype experiments demonstrated that my driving skills transfer beyond GT3. I achieved the 102% target against the captured leaderboards in both LMP2 specifications and the Ferrari 499P. Yet competitive single-lap pace does not automatically translate into competitive race performance.

Returning to the Ferrari 296 felt like returning to a familiar language in which I no longer need to consciously construct every sentence.

I am choosing to remain a GT3 driver, not because I am incapable of driving prototypes, but because GT3 is where my driving technique, racecraft and endurance skills currently come together most effectively. Prototypes can remain valuable educational tools: their demands on threshold braking, throttle finesse and vehicle balance expose weaknesses that GT3 may allow me to compensate for. I do not need to race them competitively to benefit from those lessons.

The pedal upgrade represents a similar transition. I have not outgrown the need to learn; I may simply have outgrown a hardware constraint that once helped me learn.

**Core takeaway:** Breadth of competence does not require breadth of specialization. Just because I can drive a car competitively does not mean I should race it competitively.

## 2026-12-23 — From hardware limitations to tyre limitations

### Follow-up to the SR-P upgrade — phantom braking and the missing lower range (December 21)

After changing to the factory SR-P with the stiffer spring and elastomer, I realized that I had apparently been experiencing what I call "phantom braking" with the modified SR-P Lite: I could feel myself pressing the pedal, but no brake input seemed to register. When input did register, I often found myself jumping straight to approximately 20%, rather than being able to sustain very low values. This is a retrospective observation, not an instrumented measurement of the old pedal's signal.

On December 21 my new SR-P was configured with a 10% angle (positional) sensor / 90% load-cell sensor blend. At that setting I could access the sub-20% range much more intuitively, in addition to the improved peak-braking accessibility documented in the December 21 entry. The position contribution and spring/elastomer arrangement may both help, but I have not isolated their effects.

| Input range | Previous subjective difficulty | New learning objective |
| --- | --- | --- |
| 0–20% | Perceived pressure without input; apparent jump to ~20% | Sustain and release small trail-brake commands predictably |
| 20–80% | Modulation within the accessible range | Co-ordinate release with steering and grip |
| 80–100% | High effort, rounded or incomplete peaks | Access the required peak without exceeding the tyre limit |

The old behaviour is consistent with an effective dead zone or a nonlinear initial response. I do not yet know whether this was caused by the calibration, mechanical compliance or play, sensor or amplifier behaviour, software mapping, or the way I applied force. The old pedal's signal response has not been measured against known inputs; I cannot conclude that it was defective.

### Rethinking brake bias and entry rotation

The most revealing consequence has been the return of braking-induced oversteer. In the 296 and Corvette I experienced it repeatedly at the Heel, and in GT3 I even spun under braking at the positively cambered T1. I also rediscovered the same phenomenon in LMP2, especially at the Toe and T9, where residual brake input combined with rapid steering application made the onset particularly apparent. These incidents are observations of the newly accessible behaviour, not a technique to deliberately repeat in racing.

When I retained **51% brake bias** in my recent GT3 driving, I no longer felt the usual need to move the bias rearward, even at the Heel and T9, where I had often fought understeer. Instead, I sometimes experienced excessive rotation. This is a particularly interesting contrast with my earlier setup preferences.

| Aspect | Modified SR-P Lite | Factory SR-P |
| --- | --- | --- |
| Small residual brake input | Perceived but sometimes seemingly unregistered | Easier to access and sustain |
| Entry rotation | Often insufficient; compensated through other inputs or setup | Occasionally excessive |
| Rearward brake bias preference | Often used to seek rotation | Not felt necessary in the recent 51% test |

The working hypothesis is that some of my rearward bias adjustments compensated for insufficient effective trail braking. If I thought I was maintaining a small brake input while the simulator actually received zero, my intended entry balance and the car's response could diverge. A more rearward bias could still change rotation during the part of the braking event that was registered, masking some of the underlying difficulty. This does not prove that my historical setups were wrong; bias is also a legitimate adjustment for vehicle balance, tyre state and driving style.

Longitudinal load transfer during deceleration, lateral demand and the distribution of combined braking/cornering grip can reduce the rear axle's reserve. However, a spin—even at a positively cambered corner—does not establish that the rear axle was heavily unloaded or that front grip was at its absolute peak. I have not measured axle loads, slip or yaw in these incidents.

I also noticed a difference between classes: GT3 is relatively forgiving when I miss the trail-braking phase, and I can often recover the desired rotation through another input. In LMP2 it feels much more consequential: miss the entry balance and the car just does not want to turn. This is my experience in the tested cars and setups, not a universal rule about either class. The prototype experiments may have exposed a weakness that my GT3 compensatory techniques had made less obvious.

For now, I want to retain a stable baseline bias where appropriate and learn to control the restored low-input range rather than immediately change every setup. I can compare old and new pedals in their calibration software with slow application/release and repeated attempts to hold 2%, 5%, 10%, 15% and 20% output, while checking for return to zero and repeatability. Any force-response test should use safe, stable mounting and known loads rather than deliberately stressing the rig. Changing the sensor blend on the new pedal with its mechanics held constant would help separate electronic mapping from pedal feel.

### Returning to GT3 — muscle memory is not as fragile as I feared

I returned to GT3 on the evening of December 21 because I was worried that spending time in prototypes would erode my GT3 muscle memory. Instead, I recorded 1:45.563 in the ELMS-labelled 296 and 1:46.244 in the Corvette, as documented in the previous entry. The Ferrari result is not a controlled same-spec comparison with my previous WEC PB, but it shows that I could return to competitive pace without a substantial readaptation period.

This reinforces the December 18 observation that I am increasingly driving towards a desired vehicle state rather than reproducing a memorized sequence of pedal and steering commands. I can retain a GT3 mental model while developing additional prototype-specific models. This does not change my previous decision to specialize competitively in GT3.

### LMP3 — completing the modern class exploration (December 23)

On December 23 I changed the SR-P sensor blend to **4% angle sensor / 96% load-cell sensor**, a six-percentage-point reduction in the positional weighting from December 21. This is a sensor blend adjustment, not a change to maximum pedal force calibration or the in-car brake-pressure setting. I have not isolated its effect on lap time or low-input control.

I also increased the factory SR-P's brake response-curve full-output endpoint (what I refer to as brake resistance) from **52% to 55%**. The December 23 Pit House screenshot confirms a linear input curve ending at x = 55%, y = 100%, together with the 4% angle / 96% load-cell ratio. The previous 52% setting is my reported baseline. This is a three-percentage-point increase in the input required to reach full output, or approximately 5.8% relative to the former endpoint; it is not a measured increase in foot force or mechanical spring stiffness. The change in sensor weighting also means that physical force at a given input cannot be inferred from these percentages alone. These factory SR-P settings are distinct from the earlier modified SR-P Lite calibration history and the Ginetta's in-car brake-pressure change.

I tried the Ligier JS P325 at Watkins Glen in the morning with the balanced setup, then the Ginetta G61-LT-P325 EVO with the aggressive setup.

| Metric | Ligier JS P325 | Ginetta G61-LT-P325 EVO |
| --- | ---: | ---: |
| Setup | Balanced | Aggressive |
| Recorded laps | 13 | 19 |
| PB | 1:40.374 | 1:39.565 |
| Marin Bessiere reference | 1:38.819 | 1:38.538 |
| Gap to Marin | 1.555s | 1.027s |
| Relative pace vs Marin | 101.57% | 101.04% |
| Relative pace vs Ohne Hotlap/Q | 102.06% | 101.24% |
| TrackTitan standing | P2/7 (top 29%) | P2/12 (top 17%) |

The absolute lap improved by 0.809s across cars. Marin's reference also improved by 0.281s between these cars, while my deficit to his car-specific lap narrowed by 0.528s. The session order, different cars and setup, accumulated learning and track conditions prevent a causal attribution to the Ginetta or aggressive setup alone. The 32 recorded laps across both cars demonstrate rapid adaptation, but the small TrackTitan populations make percentile rankings less informative than the normalized reference gaps. Both boards were dry/medium tyre snapshots.

#### Ginetta professional and Ohne Speed benchmarks

Using my 1:39.565 PB and Ohne Speed's supplied Watkins Glen LMP3 row (patch 1.5+):

| Reference | Lap time | Gap | Relative pace |
| --- | ---: | ---: | ---: |
| Ohne — fastest listed LMP3 (Duqueine D09, v1.5) | 1:38.030 | 1.535s | 101.57% |
| Ohne — LMP3 Hotlap/Q | 1:38.350 | 1.215s | 101.24% |
| Luke Whitehead — Ginetta (Coach Dave Delta) | 1:38.341 | 1.224s | 101.24% |
| Marin Bessiere — Ginetta (TrackTitan) | 1:38.538 | 1.027s | 101.04% |
| My Ginetta PB | 1:39.565 | — | — |

I was P2 on the displayed Delta leaderboard, behind Luke. All four references place the Ginetta inside my 102% target. Ohne's table does not supply an individual Ginetta lap at Watkins Glen; his Hotlap/Q and fastest listed car are class-wide comparisons, not Ginetta-specific references. I use the Hotlap/Q column rather than the separate race-pace bands for the single-lap goal. In the Ligier I was only 0.057s short of 102% against the same Hotlap/Q benchmark (1:40.317), despite already being inside 102% of Marin's Ligier reference. Exact session conditions and setup parity with the references are not established.

### From underbraking to threshold braking

In the Ginetta I was locking the wheels too often at a 91% in-car brake-pressure setting. Reducing this to **89%** (two percentage points) restored my subjective confidence. This is an in-game brake-pressure adjustment, not the controller calibration or the sensor blend. Assuming linear scaling of the setting, it would reduce maximum commanded pressure by about 2.2%; actual brake torque and lockup threshold still depend on the car and tyres.

This is a reversal of the problem that began the hardware investigation. Previously I struggled to access sufficient peak brake output; now I am managing the usable stopping force and avoiding overbraking in a non-ABS car.

The LMP3 also feels sensitive to low tyre temperature. In the opening two or three laps of a hotlap stint, I need to brake earlier and more gently before I can push confidently. This echoes the temperature-awareness lessons of the WEC LMP2 experiment. The absence of ABS makes errors around the changing lockup threshold more apparent than I am accustomed to in GT3, though actual tyre temperatures and grip have not been isolated in a controlled test. The lesson is to adapt my braking to the available grip rather than apply the same command from the first flying lap onward.

### Cross-class benchmark snapshot — Watkins Glen

| Car / specification | PB | TrackTitan leader deficit |
| --- | ---: | ---: |
| Ginetta LMP3 | 1:39.565 | 1.04% |
| BMW M4 GT3 | 1:45.958 | 1.42% |
| Oreca 07 WEC | 1:35.738 | 1.46% |
| Ligier LMP3 | 1:40.374 | 1.57% |
| Oreca 07 ELMS | 1:32.886 | 1.93% |
| Ferrari 499P | 1:33.258 | 1.96% |

All six combinations, spanning four modern classes, are now inside 102% of their respective captured leaderboard leaders. The simple mean of the six displayed deficits is 1.56 percentage points (101.56% relative pace). This is a descriptive snapshot, not an equally weighted measure of class difficulty or a controlled performance ranking: LMP3 has two small car-specific populations, session conditions and practice volumes differ, and the GT3 and other prototype benchmarks are retained from different dates.

### Reflection — the invisible coach, revisited

Looking back, my old pedal may have acted as an invisible coach. Its limitations may have encouraged me to develop alternative techniques for generating rotation, preserving momentum and managing vehicle balance. I may have spent months compensating for braking inputs that I believed I was applying but which the simulator was not registering adequately.

With the new pedal, I am rediscovering braking-induced oversteer, reconsidering my brake bias preferences and learning to manage thresholds that were previously difficult to access. The LMP3 experiment reinforces the transition: instead of struggling to generate sufficient braking input, I am adjusting the car's braking capacity and adapting my technique to changing tyre grip.

This interpretation is consistent with my recent experience but does not prove that the hardware limitations caused those earlier skills to develop. I still need repeatable measurements and clean race stints, not simply faster PBs or more easily provoked rotation.

**Core takeaway:** The next stage of my development is to preserve the skills acquired under hardware constraints while learning to exploit the full control range that is now available to me. GT3 remains my competitive discipline; prototypes remain valuable training tools.

### Evening follow-up — LMP3 race survivability and transfer to Monza (December 23)

#### Watkins Glen: from hotlapping to endurance driving

After the morning LMP3 hotlaps, I tried racing the Ginetta against AI. My subjective conclusion is that LMP3 is far more survivable and forgiving than the LMP2 and Hypercar combinations I have tried. This was a qualitative improvement in my ability to manage the car in a race environment compared with the unsuccessful WEC LMP2 race attempts on December 21.

| Ginetta session | Recorded laps | Best lap |
| --- | ---: | ---: |
| Solo practice (aggressive setup) | 19 | 1:39.565 |
| AI race session, 16:14 | 21 | 1:41.097 |
| AI race session, 16:54 | 15 | 1:41.401 |

The best race-session lap was 1.532s slower than my solo PB. Crucially, I was deliberately lifting and coasting in the race, not pushing for maximum pace. I could devote attention to fuel conservation and risk management rather than concentrating exclusively on keeping the car under control.

Using Ohne Speed's supplied Watkins Glen LMP3 benchmarks (patch 1.5+):

| Comparison | My lap | Appropriate reference | Gap | Relative pace |
| --- | ---: | ---: | ---: | ---: |
| Solo hotlap | 1:39.565 | Hotlap/Q: 1:38.350 | 1.215s | 101.24% |
| AI race session 1 | 1:41.097 | Race pace: 1:38.840 | 2.257s | 102.28% |
| AI race session 2 | 1:41.401 | Race pace: 1:38.840 | 2.561s | 102.59% |

The two best race-session laps fall between the 102% and 103% bands, labelled Good in Ohne's race-pace table. This compares best recorded race laps with a race-pace benchmark; it is not a measurement of average stint pace or consistency. I did not record fuel saved, stint averages, finishing positions or race completion status, so I cannot quantify conservation effectiveness or claim proven race readiness.

The more important finding is the apparent reduction in mental workload. Unlike the WEC LMP2 attempts, I felt sufficiently comfortable in the Ginetta to manage an endurance-style pace and employ lift-and-coast. This is consistent with the transfer of my GT3 racecraft into LMP3. It makes LMP3 an encouraging secondary racing option, without changing my decision to specialize competitively in GT3.

#### Monza — fixed-setup cross-check

To see whether the LMP3 pace transferred beyond Watkins Glen, I tried Monza with fixed setups, first in the Ginetta and then the Duqueine D09. I did not use the aggressive Watkins Glen setup for this test.

| Metric | Ginetta G61-LT-P325 EVO | Duqueine D09 LMP3 |
| --- | ---: | ---: |
| Setup | Fixed | Fixed |
| Recorded laps | 17 | 5 |
| PB | 1:44.564 | 1:45.091 |
| Marin Bessiere reference | 1:42.892 | 1:42.751 |
| Gap to Marin | 1.672s | 2.340s |
| Relative pace vs Marin | 101.63% | 102.28% |
| TrackTitan standing | P18/759 (top 3%) | P90/314 (top 29%) |

The Ginetta's Monza leaderboard has a substantially larger population than its Watkins Glen board (759 versus 12 entries in the respective snapshots). The top-3% result is therefore a useful additional data point, although percentile remains dependent on the population and filters. My Ginetta time was 0.527s quicker than my Duqueine time, even though Marin's Duqueine reference was 0.141s quicker than his Ginetta reference. The shorter Duqueine session and differing car characteristics, conditions and unknown reference setups prevent a controlled comparison of car performance or personal fit.

Using Ohne Speed's supplied Monza LMP3 row (patch 1.4+), the Hotlap/Q reference is 1:42.810 and the fastest listed lap is 1:42.700 in the Duqueine D09 (v1.43):

| Reference | Ginetta gap | Ginetta relative pace | Duqueine gap | Duqueine relative pace |
| --- | ---: | ---: | ---: | ---: |
| Ohne — Hotlap/Q (1:42.810) | 1.754s | 101.71% | 2.281s | 102.22% |
| Ohne — fastest listed LMP3 (1:42.700) | 1.864s | 101.81% | 2.391s | 102.33% |

The Ginetta is inside my 102% target against both Ohne benchmarks and Marin's car-specific reference at a second circuit, using a fixed setup. The Duqueine remains slightly outside the target after five recorded laps. Ohne's references are class-wide, not Ginetta-specific; the Monza row is from an earlier patch range than the Watkins Glen row. The leaderboard and Ohne comparisons do not establish fixed-setup parity, equal fuel or tyre state, or identical weather.


#### Cockpit ergonomics — another variable in the Monza comparison

The cockpit views revealed an important difference that I had not accounted for in the lap-time comparison. The Ginetta is left-hand drive, with an A-pillar that obstructs my sightline to a lesser extent. The Duqueine is right-hand drive, and its large right-side A-pillar occupies a noticeable part of my forward-right view in the supplied cockpit capture. I found this particularly intrusive on my current single 34-inch ultrawide display.

| Cockpit observation | Ginetta | Duqueine |
| --- | --- | --- |
| Driving position | Left-hand drive | Right-hand drive |
| A-pillar as perceived from my current view | Less intrusive | Large obstruction on the right |
| Visual reference familiarity | Closer to my accustomed GT3 viewpoint | Requires recalibration |
| FOV and virtual seat position | Not yet optimized | Not yet optimized |

Monza's right-hand corner entries and apexes make the forward-right sightline relevant. An obscured or unfamiliar visual reference could plausibly affect my turn-in timing and confidence, but I have not established that this caused any specific time loss. The two cockpit screenshots are not a matched camera-position or field-of-view comparison; apparent pillar size depends on seating position and perspective as well as cockpit geometry. The Duqueine's five-lap session is also too short to establish a settled pace.

Before drawing a conclusion about the Duqueine's handling or suitability, I want to establish a physically appropriate FOV for my display and viewing distance, optimize the virtual seat position for each car, and retest under comparable conditions. I should not assume that simply widening FOV will solve the obstruction. Cockpit visibility and the mental effort needed to acquire braking, apex and traffic references are legitimate considerations for endurance car selection, separate from theoretical lap-time potential.

**Follow-up takeaway:** LMP3 has demonstrated more than single-lap skill transfer. I found the Ginetta sufficiently forgiving in an AI race environment to practise fuel conservation instead of pushing continuously, and the fixed-setup Monza result shows that the competitive solo pace is not confined to Watkins Glen. I still need sustained clean race stints and more evidence before treating LMP3 as a competitive secondary discipline.

### Retrospective follow-up — retesting the original prototype reluctance

#### Historical seat time before December 2026

Reviewing my Coach Dave Delta session history revealed just how little prototype practice I had accumulated before this week's experiments. The dates below use my recollection of the years, since the session-history view displays month and day rather than year.

| Date | Car | Track | Session type | Recorded laps | Best lap |
| --- | --- | --- | --- | ---: | ---: |
| 2025-10-02 | Ligier JS P325 | Imola | Race | 24 | 1:41.042 |
| 2025-10-05 | Ligier JS P325 | Imola | Practice | 49 | 1:40.483 |
| 2026-06-19 | Ligier JS P325 | Spa | Practice | 7 | 2:17.171 |
| 2025-10-14 | Oreca 07 ELMS | Spa | Race | 43 | 2:06.582 |
| 2025-10-14 | Oreca 07 ELMS | Spa | Race | 36 | 2:06.431 |
| 2025-10-15 | Oreca 07 ELMS | Spa | Race | 12 | 2:06.503 |
| 2025-10-15 | Oreca 07 ELMS | Spa | Race | 20 | 2:06.244 |

The visible pre-December history amounts to 80 recorded Ligier laps (73 in October 2025 and a brief seven-lap curiosity test in June 2026) and 111 Oreca ELMS laps, all in October 2025. These are recorded session laps, not necessarily valid flying laps, and are limited to the history provided. Excluding the brief June return to LMP3, I had largely left both classes alone for over a year. The December 20–23 tests were therefore not first-ever prototype drives, but a reassessment of my earlier reluctance after substantial intervening GT3 development.

#### A previously overlooked confounder — class-specific pedal presets

In October 2025 I was using the modified MOZA SR-P Lite with the DIY load cell, and I maintained two separate Pit House brake presets depending on the class. The GT3 preset was 45%, while for prototypes I recall using approximately 60–70% resistance. These are historical controller-setting recollections, not independently measured pedal forces.

| Historical controller preset | Full-output input threshold | Relative to 45% GT3 threshold |
| --- | ---: | ---: |
| GT3 | 45% | Baseline |
| Prototype (lower recalled setting) | 60% | 33.3% higher |
| Prototype (upper recalled setting) | 70% | 55.6% higher |

If the response was linear with no dead zone, a higher endpoint would have required more normalized sensor input for the same virtual brake command. For example:

| Normalized sensor input | 45% endpoint | 60% endpoint | 70% endpoint |
| --- | ---: | ---: | ---: |
| 10% | 22% output | 17% output | 14% output |
| 30% | 67% output | 50% output | 43% output |
| 45% | 100% output | 75% output | 64% output |

This table is illustrative, not a reconstructed measurement of the old DIY pedal. The actual response curve, dead zone, sensor condition, mounting and physical foot force are not known for those historical sessions. I also cannot establish that the later-discovered phantom braking and low-input issues were already present in October 2025. A higher controller threshold does not itself prove a higher mechanical spring stiffness or a particular kgf requirement.

The distinction matters: back then, switching from GT3 to a prototype meant switching both the car and the brake input mapping. I may have made non-ABS cars more demanding for myself while still developing basic technique. In contrast, the current experiments were conducted after much more GT3 practice and a series of calibration changes, including the factory SR-P upgrade. The current factory SR-P configuration (December 23) is a 55% full-output endpoint and 4% angle / 96% load-cell weighting; it cannot be equated directly to the same percentage on the old DIY pedal.

There is no controlled before/after comparison here. Different circuits, cars, setups, physics versions, driver experience and pedal hardware/configuration all changed. The historical discovery does not establish that the presets caused my earlier reluctance, but it makes that reluctance an incomplete basis for judging the classes today.

#### Ligier qualifying and AI race history — updated benchmark

The expanded Delta session-history view also showed several December 23 Ligier sessions not captured in the earlier TrackTitan snapshot:

| Watkins Glen session | Recorded laps (Delta) | Best lap |
| --- | ---: | ---: |
| Practice, 10:58 | 20 | 1:40.374 |
| Qualifying, 11:32 | 8 | 1:40.191 |
| Race, 11:47 | 3 | 1:42.163 |
| Race, 11:55 | 7 | 1:41.934 |

The earlier practice screenshot from TrackTitan reported 13 laps for the 1:40.374 session. Delta reports 20 for that session; the platforms' counting conventions are not established, so these counts should not be added together as separate seat time.

The qualifying PB improves on the earlier practice PB by 0.183s. Using the same previously captured references:

| Reference | Reference lap | Gap to 1:40.191 | Relative pace |
| --- | ---: | ---: | ---: |
| Marin Bessiere — Ligier (TrackTitan) | 1:38.819 | 1.372s | 101.39% |
| Ohne — LMP3 Hotlap/Q | 1:38.350 | 1.841s | 101.87% |
| Ohne — fastest listed LMP3 (Duqueine D09) | 1:38.030 | 2.161s | 102.20% |

I therefore also crossed the 102% target in the Ligier against Ohne's class-wide Hotlap/Q benchmark, although not against his absolute fastest listed car. The earlier 1:40.374 / P2 of 7 TrackTitan result remains a valid historical snapshot; I have not verified whether the newer qualifying lap was uploaded to that leaderboard or what the updated rank would be. The cross-class table above retains its original TrackTitan snapshot values rather than mixing in an unverified leaderboard update.

#### Reflection — reassessing a preference rather than proving a limitation

My reluctance towards prototypes in October 2025 was real, but it arose under a different skill level and a different driver/pedal interface. After returning to them, my preference for GT3 has been tested again rather than accepted as a fixed limitation. The Hypercar and WEC LMP2 still impose considerable workload in my experience; the LMP3 has turned out to be a more approachable exception, including the Ginetta race sessions with lift-and-coast and the fixed-setup Monza results.

**Retrospective takeaway:** I can now distinguish my earlier experience of a class from a fundamental inability to drive it. The old prototype-specific brake preset may have contributed to the difficulty, but it is one hypothesis among several. GT3 remains my established competitive discipline, while LMP3 is a promising secondary option and the faster prototypes remain useful training tools.
