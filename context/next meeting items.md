# Items for the next meeting

Weekly meeting: Tuesdays. My agenda for the meeting: anything to ask about, mention or show.
This is separate from the to-do list (`to-do list.txt`), though an item can be in both.
Add things as they come up; clear or move them after the meeting.

Cleared after the 2026-12-01 meeting; next meeting 2026-12-08.

## To ask

### Paper: run by Candace and Richard

These go out with the daily update email; they don't wait for Tuesday. Figure numbers are the ones in the newest paper copy.

#### To send with the next update email

- Candace: four more teacher tabs (Dylan, Kristina, Amy & Lisa, Elise) have cost logs but aren't in the paper's cost numbers, which use 365 runs from six tabs. Adding them raises the number of runs we report. It also means redoing every cost number and cost figure. Does she care either way?
- Candace: the August runs. The scaffold result (Fig. 12) also shows up in our older August runs, at a smaller size:
  - August: 27 of 67 runs with a good scaffold were usable (40.3%), against 15 of 83 with a bad scaffold (18.1%). 150 runs.
  - September, what the paper reports now: 34 of 46 (73.9%) against 4 of 61 (6.6%). 107 runs.
  - August ran an earlier version of the pipeline, and we aren't sure whether the prompts were different enough that it's significant. Does she want a sentence on it in the paper, or leave it out?
- Candace: a possible sentence for the limitations paragraph. "Three of the eleven problems produced no usable diagram with or without the pipeline, and all three ask for a scale drawing of a composite shape." Nothing about this is in the paper now. Rob doesn't like it. Does she want it in?
- Candace, a suggestion for future work: double-score about 30 of the rated images, so a later paper can report inter-rater reliability. It takes a second rater about an hour. This paper just says no image was scored by two raters.

#### Outstanding: sent, waiting on an answer

Cross each off when it's answered, and carry the answer into `paper to-do.md`.

Sent 12/03:

- Candace: Fig. 6, the Fluffy scaffold and final image from an early run. Does she want it redone? (The angle is off, but we do discuss that in the paper.)
- Candace and Richard: Fig. 8 (`quality_near_miss`), runs by number of rubric items failed, and which item the near-misses failed. Okay as it is?
- Candace: Table 1 is our only source on the previous method. We'd like the paper to refer back to it (ControlNet, Flux, Python), but all we have is the 15 pass rates printed in Table 1, nothing behind them. Does she have the per-image scores for those 1,000 images each, or anything else on the earlier method we can cite?
- Candace: Fig. 11 (`quality_table1_bounds_v2`), Table 1 drawn as bars.
  - Is the graph redundant with Table 1? Should we keep just one of them, and which?
  - The "All five" bars are a ceiling, not a measurement. Table 1 gives a pass rate for each of the five items on its own. It doesn't say how many images passed all five at once, and that can't be worked out from the five rates; the most we can say is that it can't be higher than the lowest of them (13% ControlNet, 9% Flux, 10% Python). Does she want those bars at all? If she has the per-image scores we can put the real number there. If not, we can drop them and show only the average.
- Candace and Richard: the title of Fig. 12 (`quality_three_way_v2`). Options:
  - "Usable illustrations by scaffold quality" (on the picture now)
  - "A good scaffold is what makes the illustration usable"
  - "Usable rate with no scaffold, a bad scaffold and a good scaffold"
  - "A scaffold only helps if it is correct" (the old one)
- Candace: the whiskers on the Fig. 12 bars are 95% confidence intervals. Is that the way she wants them shown? And does she want confidence intervals on every graph? Right now only Fig. 12 has them; Fig. 10 has standard-error whiskers and the rest have nothing. What each graph could carry is in the notes at the bottom of `paper to-do.md`.
- Candace: still waiting on artistic style ratings for the scaffolds (Fig. 5). Without them the scaffold dot for Artistic style stays off the graph.

## To mention or show
