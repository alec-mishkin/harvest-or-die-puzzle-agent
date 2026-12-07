# Experimental write-up

Full methodology and results for the Harvest or Die LLM agent. The short version lives in the [README](../README.md).

All runs are recorded in [`results/runs.jsonl`](../results/runs.jsonl) with the git SHA of the code that produced them, the agent configuration, the seed range, and a `run_id` linking to per-turn transcripts under `results/transcripts/<run_id>/`.


---

## Contents

- [Method](#method) — episode loop, outcomes, reproducibility
- [Agents](#agents) — random, greedy, LLM
- [Baseline comparison](#baseline-comparison)
- [Result 1 — hazard annotation raises win rate and near-eliminates deaths](#result-1--hazard-annotation-raises-win-rate-and-near-eliminates-deaths)
- [Result 2 — deaths on the hard level are entrapment, not bad choices](#result-2--deaths-on-the-hard-level-are-entrapment-not-bad-choices)
- [Result 3 — the LLM avoids entrapment better than a perfect one-step model](#result-3--the-llm-avoids-entrapment-better-than-a-perfect-one-step-model)
- [Result 4 — futile harvests are the strongest predictor of a timeout](#result-4--futile-harvests-are-the-strongest-predictor-of-a-timeout)
- [Result 5 — the search heuristic actively rewards the futile harvest](#result-5--the-search-heuristic-actively-rewards-the-futile-harvest)
- [Result 6 — fixing the futile harvests changed behaviour but not outcomes](#result-6--fixing-the-futile-harvests-changed-behaviour-but-not-outcomes)
- [Failure modes](#failure-modes)
- [Negative and corrected results](#negative-and-corrected-results)
- [Limitations](#limitations)
- [Queued](#queued)

## Method

Each episode runs a single agent against a single level until it wins, dies, is cornered, or exhausts the turn limit. Every turn the harness:

1. converts the simulator state to a backend-agnostic `GameState`
2. renders it as an annotated ASCII prompt
3. enumerates all structurally legal turns and forward-simulates each one, marking which are fatal
4. asks the agent for a `Turn`
5. resolves it and records the outcome

Outcomes are mutually exclusive:

| Outcome | Meaning |
|---|---|
| `WIN` | every scoring tile the same colour, no holes remaining |
| `DEATH` | the agent chose a legal move that killed it |
| `CORNERED` | every legal move was fatal before the agent chose |
| `TIMEOUT` | survived to the turn limit without winning |
| `FORFEIT` | three consecutive structurally illegal moves |

### The inclusion of cornered
Cornered was included as an outcome to account for the case where the agent had no safe moves to go. This includes if they were surrounded by holes or surrounded by holes and predators. This became an important metri when investivate the results from the hard level. [Result 2](#result-2--deaths-on-the-hard-level-are-entrapment-not-bad-choices) exists entirely because this cornered was added; before it, the same data read as a 30% death rate for the greedy agent which is structurally incapable of dying by choice.

### Reproducibility
The random and greedy agents are seed and exactly reproducable. The LLM runs are not exactly reproducable because the reasoning models are nondeterministic even at fixed seetings. The LLM results are reported over N episodes. Every turn is persisted (the final prompt *as sent*, model reasoning, chosen action, outcome, latency, retry count) so any specific episode can be audited after the fact even though it cannot be regenerated.

Runs whose `git_sha` carries a `-dirty` suffix had uncommitted code changes and are not reproducible from a commit. `python -m agent.summarize --clean` filters to citable runs. Every figure quoted below comes from a clean commit.

## Agents
All agents implement one method, so baselines and LLM agents run through an identical episode loop and eval harness:

```python
def choose_turn(self, gs: GameState, candidates, error: str | None) -> Turn
```

**Random.** Uniform choice over structurally legal turns. Establishes the floor.

**Greedy.** Forward-simulates every legal turn one step, discards any that would be fatal, scores the remainder with the solver's admissible distance-to-goal bound (`min_blob_heuristic`), takes the minimum, breaks ties randomly with a seeded RNG.

**LLM.** `gpt-5.6-luna` through the OpenAI Responses API with structured outputs. The `Turn` Pydantic model is both the tool schema and the response validator, so malformed actions are impossible by construction and format failures are counted separately from bad play. The agent sees only the rendered text prompt. 

## Baseline comparison
The first experiment compares the random agent, greedy agent, and the LLM agent without hazard annotation
| Level | Agent | n | Win rate | Death | Cornered | Timeout | Mean turns |
|---|---|---|---|---|---|---|---|
| 3 | Random | 250 | 0.0% | 100.0% | 0.0% | 0.0% | 2.2 |
| 3 | Greedy | 250 | 18.4% [14.1–23.7] | 0.0% | 0.0% | 81.6% | 8.6 |
| 3 | LLM, board only | 250 | 20.4% [15.9–25.8] | 60.8% | 0.0% | 18.8% | 5.1 |
| 6 | Random | 100 | 0.0% | 100.0% | 0.0% | 0.0% | 2.2 |
| 6 | Greedy | 100 | 13.0% [7.8–21.0] | 0.0% | 0.0% | 87.0% | 11.6 |
| 6 | LLM, board only | 100 | **28.0% [20.1–37.5]** | 66.0% | 0.0% | 6.0% | 6.1 |
| 14 | Random | 1000 | 0.0% | 99.4% | 0.6% | 0.0% | 2.9 |
| 14 | Greedy | 1000 | 0.0% | 0.0% | **56.5% [53.4–59.5]** | 43.5% | 17.7 |
| 14 | LLM, board only | 30 | 0.0% | 96.7% | 3.3% | 0.0% | 11.7 |

## Result 1 — hazard annotation raises win rate and near-eliminates deaths

The harness already computes which legal turns are fatal, in order to filter them for the greedy agent. The LLM received the same data structure and ignored it, because only the rendered board reached the prompt. The ablation appends one section listing those moves:

```
FATAL this turn — these legal moves would kill you:
- harvest none, move up
- harvest up, move up
...
```

**Level 3** (9-turn limit, no predators), n = 250 per arm, same commit:

| Condition | Win | Death | Timeout | Mean turns |
|---|---|---|---|---|
| board only | 20.4% [15.4–25.4] | 60.8% | 18.8% | 5.1 |
| + fatal annotation | **34.0% [28.1–39.9]** | **0.8%** | 65.2% | 8.4 |

Win rate *p* = 0.0006. Death rate *p* ≈ 8 × 10⁻⁴⁸.

**Level 6** (12-turn limit, no predators):

| Condition | n | Win | Death | Timeout | Mean turns |
|---|---|---|---|---|---|
| board only | 100 | 28.0% [20.1–37.5] | 66.0% | 6.0% | 6.1 |
| + fatal annotation | 400 | **59.2% [54.4–64.0]** | **1.5%** | 39.3% | 10.6 |

Win rate *p* = 2 × 10⁻⁸. Death rate *p* ≈ 1 × 10⁻⁶⁰.

**Level 14** (28-turn limit, predators): deaths fall from 96.7% (n = 30) to 10.0% (n = 40), *p* ≈ 7 × 10⁻¹³.

### Replication

The win-rate effect reproduces across six independent runs on level 3:

| Condition | runs |
|---|---|
| board only | 15% (n=100), 23% (n=100), 20.4% (n=250) |
| + fatal annotation | 31% (n=100), 32% (n=100), 34% (n=250) |

The two n=100 with-fatal runs are statistically indistinguishable from each other (*p* = 0.88). With the annotation enabled, deaths on level 3 run at 2/350 across clean runs — 0.6% [0.2–2.1].

A note on the level 6 figures: an early n=100 run of the fatal-only condition returned 50.0%, which later proved to be the low outlier. Three subsequent runs of that condition landed at 59.2% (n=400), 60.0% (n=250) and 60.4% (n=250). Against the pooled 60.2% the 50.0% run sits at *p* = 0.059. The n=400 figure is used throughout; the earlier one should be read as a reminder that n=100 is not enough to pin a rate on this task.

### Delivery verification

An audit run on level 14 confirmed the FATAL section was present in the prompt **as actually sent** on **243 of 243 turns**. This check exists because an earlier audit was invalidated by a logging bug that made it appear the annotation never reached the model at all — see [Negative and corrected results](#negative-and-corrected-results).

### Interpretation

The model did not get better at the puzzle. Mean episode length nearly doubled on both predator-free levels, and the failure mode shifted almost entirely from dying to running out of time. Without hazard information the agent kills itself roughly halfway to the finish; with it, the agent survives to the turn limit and loses on the clock — the same failure mode as the greedy baseline, which never dies and still loses 82–87% of the time.

---

## Result 2 — deaths on the hard level are entrapment, not bad choices

On level 3 (no predators) the greedy agent died 0 times in 250 episodes, as expected: it forward-simulates every move and discards the fatal ones, so dying by choice is structurally impossible.

On level 14 it *appeared* to die 30% of the time. That was an artefact of not distinguishing entrapment. After splitting `CORNERED` out as its own outcome, 1000 episodes gave:

| Agent | n | Win | Death | Cornered | Timeout | Mean turns |
|---|---|---|---|---|---|---|
| Greedy | 1000 | 0.0% | **0.0%** | **56.5% [53.4–59.5]** | 43.5% | 17.7 |

Every apparent death was entrapment. One-step lookahead prevents 100% of avoidable deaths and cannot avoid entrapment at all, because entrapment is created several turns before it becomes visible at depth 1.

Random on the same level is a useful contrast: 99.4% death, **0.6% cornered**, 2.9 turns survived. Random play dies long before entrapment is reachable — so cornering is not a hazard of the level, it is a hazard of playing well enough to still be alive at turn 15.

---

## Result 3 — the LLM avoids entrapment better than a perfect one-step model

Level 14, cornering rate:

| Agent | n | Cornered |
|---|---|---|
| Greedy (exact forward model) | 1000 | 56.5% [53.4–59.5] |
| LLM + fatal annotation | 40 | **32.5% [18.0–47.0]** |

*p* = 0.0027.

The agent with no forward model is cornered significantly *less* than the agent with a perfect one-step model. This is the clearest evidence in the project that entrapment is a **planning-horizon** problem rather than an information problem: greedy has strictly more information about the next move and still walks into traps at nearly twice the rate.

Level 14 is also the only level where the LLM has won and the baselines never have — 3/40 against 0/1000 for greedy and 0/1000 for random, Fisher's exact *p* = 5 × 10⁻⁵.

That *p*-value is quoted from the exact test deliberately. A two-proportion z-test on the same comparison returns 4 × 10⁻¹⁸, which is nonsense for a claim resting on three wins; the normal approximation collapses when one arm has zero successes. `scripts/stats.py` now selects the exact test automatically whenever a cell is small, and warns when the two tests disagree by more than an order of magnitude.

Caveat: n = 40 for the LLM arm, so the interval is wide. The direction is consistent with the predator-free levels, where the annotated LLM also beats greedy (34.0% vs 18.4% on level 3; 59.2% vs 13.0% on level 6), but the cornering comparison specifically rests on 40 episodes.

---

## Result 4 — futile harvests are the strongest predictor of a timeout

With deaths removed by the hazard annotation, the dominant failure became the timeout. Because the simulator is deterministic and every turn's action is recorded, any episode can be replayed offline at no cost and measured turn by turn.

A **futile harvest** is one whose target colour equals the held seed. Per `apply_harvest` the harvested blob regrows as the held seed's colour and the new seed becomes the harvested colour — so when those are the same, the board ends up unchanged except that the tiles sit as holes for `CHANGE_MAX_LENGTH` turns. It is a provable no-op, strictly worse than not harvesting, and it costs roughly two turns. (Harvesting with seed `NONE` is excluded: that is how a seed is acquired, and it is necessary.)

Comparing wins against timeouts across every measure tracked, on level 6:

| measure (per episode) | timeout | win | ratio |
|---|---|---|---|
| **futile harvests** | **1.08** | **0.27** | **5.0×** |
| **episodes with ≥1 futile harvest** | **69%** | **23%** | **3.0×** |
| distance-to-goal regressions | 2.82 | 1.85 | 1.5× |
| peak distance from goal | 4.15 | 3.69 | 1.1× |
| seed colour switches | 4.59 | 5.18 | 0.9× |

n = 400. Nothing else came close: *p* = 9.7 × 10⁻⁹ on the futile measure, against 1.5× or less for everything else.

The last row is worth dwelling on. Winning episodes switch target colour *more* often, not less — because each conversion spends the held seed and it has to be re-acquired. Colour-switching is the price of progress, not a symptom of confusion. An earlier hypothesis that timeouts were caused by thrashing between target colours was falsified by exactly this row.

The correlation was discovered on an earlier n = 100 run (1.10 / 76% for timeouts, 0.22 / 18% for wins) and the figures above come from the n = 400 run, which replicated it closely. The n = 400 run also serves as the control arm for Result 6, so the discovery and confirmation samples are distinct.

---

## Result 5 — the search heuristic actively rewards the futile harvest

`min_blob_heuristic` returns an admissible lower bound on remaining moves. Two of its terms make it blind to exactly what a futile harvest changes:

```python
if self.cell_type(s, pos) != CT.PLANT or self.cell_color(s, pos) == target:
    continue
```

The blob count **skips holes entirely** — a hole is never counted as an off-colour region no matter what colour it is queued to regrow as. And `_hole_wait` measures only *timing*, never colour.

So converting a blob of plants into same-coloured holes removes it from the blob count without changing anything real. From a replayed episode:

```
T4  h=2  seed=RED  {YELLOW plant: 9, RED plant: 11}   harvest=down
T5  h=1  seed=RED  {YELLOW plant: 9, RED hole:  11}   harvest=None
T6  h=2  seed=RED  {YELLOW plant: 9, RED plant: 11}
```

T4 and T6 are the same state — same tally, same seed. Two of twelve moves spent returning to the starting position. And `h` went **2 → 1 → 2**: the no-op *improved* the heuristic.

**Consequence for the greedy baseline.** Its sort key is `(h, blobs)`, and a futile harvest improves both components — `h` 2→1 and `blobs` 1→0. Greedy does not incidentally make futile harvests; it is attracted to them. This is a concrete mechanism for its 81.6% (level 3) and 87.0% (level 6) timeout rates, and it explains why the sort-key A/B in [Negative and corrected results](#negative-and-corrected-results) found nothing: both orderings are fooled identically.

**What survives.** `h` remains admissible — it underestimates, which is all A* requires — so `solve()` and the optimal-play search are unaffected. It is specifically **one-step greedy selection** on an admissible-but-hole-blind heuristic that breaks. That is a sharper statement about why that baseline underperforms than "greedy is myopic".

---

## Result 6 — fixing the futile harvests changed behaviour but not outcomes

Given a provably useless move 5× more common in losses than wins, the obvious intervention is to compute it and say so — the same approach that worked for fatal moves:

```
POINTLESS this turn: harvesting left targets a RED plant while you hold RED.
Those tiles would regrow the same colour and your seed would not change — the
board ends up unaltered, with the tiles sitting as holes for two turns. To
convert a region, hold the colour you want and harvest a colour you are NOT
holding.
```

**The intervention worked.** Futile harvests fell by roughly a factor of five:

| | annotation off (n=400) | annotation on (n=250 + n=250) |
|---|---|---|
| timeout episodes with ≥1 futile harvest | 69% | **21% / 25%** |
| futile harvests per timeout episode | 1.08 | **0.22 / 0.29** |
| futile harvests per winning episode | 0.27 | **0.03 / 0.05** |

**And the outcome did not move.**

| condition | n | win rate | 95% Wilson CI |
|---|---|---|---|
| annotation off | 400 | 59.2% | [54.4–64.0] |
| annotation on | 500 | 60.2% | [55.8–64.4] |

A difference of +0.9 points, *p* = 0.773, pooled across two runs that agree with each other at *p* = 0.93. The design had 80% power to detect a 9-point shift, so this is a resolved null rather than a sample too small to tell.

**Futile harvests were a symptom of losing, not a cause of it.** The strongest correlate of failure in the dataset did not survive being intervened on.

The supporting evidence is that nothing else changed. In timeout episodes:

| measure | annotation off | annotation on |
|---|---|---|
| distance-to-goal regressions | 2.82 | 2.85 / 2.73 |
| peak distance from goal | 4.15 | 4.40 / 4.40 |
| seed colour switches | 4.59 | 4.87 / 4.70 |
| turns used | 12.0 | 11.9 / 11.7 |

The agent wanders exactly as much as before. It simply wanders without the no-ops. Removing roughly one wasted move per twelve-move episode was not the binding constraint.

### An independent confirmation of Result 5

Timeout episodes dipping to `h ≤ 1` fell from 12.1% [7.9–18.1] to 1.6% [0.5–4.5], *p* = 6 × 10⁻⁵.

That is what the hole-blindness diagnosis predicts: those spurious dips were *created* by futile harvests converting plants into same-coloured holes, which the blob count skips. Remove the futile harvests and the illusion disappears. The mechanism in Result 5 is therefore confirmed from two unrelated directions — once by inspecting a replayed episode, once as a side effect of an intervention aimed at something else.

### What this locates

Two single-turn interventions have now plateaued the agent around 60% on level 6. Hazard annotation moved it from 28% to 59% by eliminating deaths; futile-harvest annotation moved it not at all. The remaining failure is not the quality of individual moves but the **order** the harvests happen in — see [seed economy](#seed-economy-at-the-endgame) below, where a losing position is created three turns before it becomes visible. That is precisely the class of error no per-turn annotation can address.

---

## Failure modes

### Harvest/move interaction

The recurring LLM error is treating the harvest and the move as independent, when the move resolves on the board *after* the harvest. Two documented instances:

**`20260910-072357-f0f9/ep028`** — harvested the blue plant to its right, turning that tile into a hole, then moved right onto it. Reasoning: *"move right to avoid the predator's incoming square."* It dodged a predator into a hole of its own making.

**`20260916-204629-31bd/ep003`** — chose `harvest left, move left`, which was listed **sixth in that turn's FATAL section**. Reasoning: *"Harvest the adjacent blue plant to convert that tile to yellow, then move left onto the red region while avoiding the predator's predicted square."*

Both traces show correct predator tracking and explicit safety reasoning, failing on the same misconception.

### Imperfect compliance with explicit hazard information

The `ep003` case above is a compliance failure, not an information failure: the exact harvest/move pair chosen appears verbatim in the prompt. With annotation enabled, deaths run at 3/40 on level 14 and 2/350 on level 3, so this is rare but real. The current annotation is a flat enumeration of pairs the model must cross-reference against its own choice; a causal statement of the rule may work better than a list, and remains untested.

### Seed economy at the endgame

`ep003` also illustrates a trap subtler than any single bad move. At T7 it correctly harvested a 6-cell red blob while holding yellow — but that left an isolated 1-cell red blob *and* spent the yellow seed. From T9 it held red with one red cell remaining, and re-acquiring yellow would have required harvesting yellow while holding red, converting the board backwards. The losing decision was made three turns before it became visible; its last three moves were provably futile harvests of that single stranded cell.

Each conversion spends the seed: to convert blue→yellow you must hold yellow and harvest blue, which leaves you holding blue. This makes harvest *ordering* load-bearing in a way neither agent currently reasons about, and it is the leading candidate for the ~60% ceiling.

### Reasoning/action divergence

One trace appears to have the stated plan and the emitted action disagreeing — the reasoning describes harvesting a plant to the right while the action field encodes a downward harvest. Observed once, not quantified across the corpus, and included here as an open question rather than a finding.

---

## Negative and corrected results

**Greedy sort-key A/B: no effect.** Hypothesis: the distance bound includes a hole-wait term, so harvesting temporarily *worsens* the score on the turn progress is made, discouraging the agent from committing. Predicted that sorting on `(blobs, h)` rather than `(h, blobs)` would force commitment. Result: 159/1000 vs 156/1000 wins — noise. The hypothesis was wrong, and Result 5 later explained why the test could not have worked: both orderings are fooled by hole blindness in the same direction.

**The first significance test used a favourable pairing.** The original claim of "doubled the win rate, *p* = 0.007" compared the *lowest* board-only run (15/100) against a with-fatal run (31/100). The honest comparison at n=100 is 23/100 vs 32/100, which is *p* = 0.154 — not significant. A power analysis showed 186 episodes per arm were needed to detect the real effect at 80% power; n=100 was underpowered throughout. The result survived re-running at n=250 (*p* = 0.0006), but the initial inference was not sound.

**A z-test *p*-value was off by thirteen orders of magnitude.** The level 14 win comparison (0/1000 vs 3/40) was originally quoted at *p* = 4 × 10⁻¹⁸ from a two-proportion z-test. Fisher's exact test puts it at 5 × 10⁻⁵. The normal approximation collapses when one arm has zero successes. `scripts/stats.py` now picks the exact test automatically when any cell is under 5 and prints a warning when the two tests diverge.

**`h` is not a progress metric.** `min_blob_heuristic` was used as the progress signal for diagnosing timeouts because it was already there. Because the blob count ignores holes, it reported `h = 1` ("one move from winning") on positions nowhere near winning — e.g. 19 yellow plants plus 1 **red** hole, which reverts to non-uniform the moment the hole regrows. Three rounds of analysis were spent on a "reached a winning position and broke it" hypothesis that the metric had invented. An admissible search bound is not a progress metric; the terms that make it admissible are exactly the terms that make it blind.

**Seed switching as thrashing: falsified.** Hypothesis: timeout episodes thrash between target colours. Measured the opposite — wins switch *more* (5.18 vs 4.59 per episode). Switching is intrinsic to the mechanic.

**"Reached a near-win and broke it": falsified.** All 11 timeout episodes that dipped to `h ≤ 1` had `harvest=None` on that turn — none broke the position by harvesting. Three had 6–7 moves remaining, so "ran out of clock" does not cover them either. Both hypotheses were artefacts of the bad metric above.

**An earlier delivery audit was meaningless.** The transcript recorded the board *before* annotations, because `self.last_prompt = content` was assigned before the fatal section was appended to `content`; Python strings are immutable, so the later `content += ...` rebound the local name and left the recorded value pointing at the pre-annotation string. Compounding this, the field was read with `getattr(agent, "last_prompt", board)`, so the missing attribute silently substituted the un-annotated board. The audit reported 0/259 turns with annotation and appeared to invalidate Result 1. Both the ordering and the silent default are fixed, and defaults have been removed wherever the fallback is indistinguishable from a real measurement.

**An aggregation bug invalidated three runs.** The record construction and `return` sat inside the per-episode `for` loop, so `run_experiment` processed episode 0, wrote a record from one result, and returned. Three runs reported `episodes: 1000` with `outcomes: {"TIMEOUT": 1}`. The transcripts were intact; only the summaries were lost. An assertion now checks `len(episode_results) == episodes`.

**`git_sha()` silently returned `"unknown"`.** A `NameError` inside a `try/except Exception` meant every run for a period recorded no code provenance at all, with no error. The handler now catches only what it should. Separately, writing `results/` dirtied the working tree, so every run after the first in a session was flagged `-dirty` even with identical code; the check now excludes that path.

**A new ablation flag was not recorded.** `show_futile` was added to the agent but not to `config()`, so one 250-episode run's condition had to be reconstructed from its transcripts by searching the recorded prompts for the annotation text. Together with the two items above, that is three instances of the same class: **every time a new experimental variable was added, the recording of it lagged the use of it.** The structural fix now in place is a `meta.json` written into the transcript directory *before* the episodes run, rather than a summary written only on success.

**A 503 destroyed a 400-episode run's summary.** `run_one` had a `try/finally` to close the transcript file but no `except`, and `finally` does not suppress an exception — so a transient API error on episode 305 propagated through `ThreadPoolExecutor.map` and killed the run. The transcripts survived (they are flushed per turn), and `scripts/recover_run.py` was written to rebuild a record from them. `run_one` now returns an `ERROR` outcome instead of raising, and records carry a `completed` field so rates are computed over episodes that actually finished.

**Tie-break instrumentation was the wrong diagnostic.** Counting how many candidate moves share the best heuristic score measures the coarseness of the bound, not the cost of guessing among ties — a tie on a turn where the game is already lost counts the same as a decisive one. Recorded, but not used to support any claim.

---

## Limitations

**Sample sizes are asymmetric.** Baselines run at n = 250–1000 (free, instant). LLM runs are n = 30–500 because each episode is 9–28 sequential API calls. Intervals are reported accordingly and are wide for the level 14 LLM figures.

**LLM runs are not reproducible.** Transcripts mitigate this but do not fix it. The analyses over those transcripts *are* exactly reproducible, which is a weaker guarantee than it sounds: it means the numbers can be re-derived, not that re-running the experiment would produce them.

**Levels confound three variables.** Level 3 is 9 turns, no predators; level 6 is 12 turns, no predators; level 14 is 28 turns with predators. So the apparent widening of the LLM's margin over greedy (15.6 points on level 3, 46.2 on level 6) cannot be attributed to puzzle complexity alone — turn budget and predator presence move with it. A level matched on turn budget but differing in complexity would separate these.

**`solve()` optima are not published**, so performance is reported as a win rate rather than a gap from optimal. Mean winning turns (8.4 of 9 on level 3, 10.6 of 12 on level 6) suggests wins are not comfortable, but the gap from optimal is unquantified.

**Bush mechanics are unimplemented in the simulator.** Bushes parse from the level files and carry a colour — in the Unity game they are the bunny's source of coloured fruit — but `resolve_turn` rejects any harvest whose target is not `CT.PLANT`. Consequence: `solve()` is only a valid optimality oracle on bush-free levels, and any level containing bushes is out of scope.

**Single model.** All LLM results are `gpt-5.6-luna`, so it is unknown how much of the above is model-specific.

---

## Queued

- **Multi-turn planning**, the leading candidate for the ~60% ceiling: turn history in the prompt, or an explicit declared target colour the agent must commit to and is shown each turn
- Fix the greedy heuristic's hole blindness and re-measure — if its timeout rate falls, Result 5 is confirmed as causal rather than merely mechanistic
- Depth-2 greedy lookahead; if cornering falls, entrapment is a bounded-horizon problem with a measurable horizon
- Surface escape-route counts per candidate move — anticipatory entrapment information neither agent currently has
- A level matched to level 3 on turn budget but higher in complexity, to separate the three confounded variables above
- Multi-model comparison on win rate, cost and latency
- Publish per-level `solve()` optima and report the optimality gap
