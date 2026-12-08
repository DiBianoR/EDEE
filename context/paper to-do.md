# Paper to-do

Everything still open on the paper (the newest dated copy in `notes/paper/`, currently `Image Generation Tech Paper 2026-12-08.docx`).
Aim: finish all of it by Tuesday 2026-12-08.
This is separate from the general to-do (`to-do list.txt`), which only points here.

🔜=priority  🛠=WIP  🌗=partway  ✔=Done

## Schedule, 12/01 to 12/08

Times are Rob's time, rough. Full days are about 3 hours; today is half. Claude items run alongside and don't count.
Candace gets one draft at the end of each day. Everything new is finished by Friday; Monday is kept for her revisions and whatever she adds; the weekend is unscheduled overflow.
The full list of items, with detail, follows this schedule.

### Tue 12/01 (half day, about 1.5 h): decisions that unblock the rest

- ✔ (done 12/03) Rob, 45 min: figure decisions. Go figure by figure and mark keep, cut or change, using the per-figure notes below. Includes: cut "Table 1 as published"? One Gemini-versus-GPT graph or a rubric-adherence version? Is Fig. 2 enough for scaffold next to final?
- ✔ (done 12/03) Rob, 20 min: do-or-drop pass on the optional work. Outcome: rules versus rubrics, other post-run issues, double-scoring, the four older items and content-defined products moved to Future work; the four teacher tabs and the August runs go to Candace; the procedure section is done. The failure-class sentence goes to Candace too.
- ✔ (sent 12/03) Rob, 15 min: send Candace draft 1 with her asks: the two rubric definitions, any disclaimers, and whether she can double-score.
- ✔ (found 12/03) Claude: find citations for the 1-10-100 rule and for the generate-hundreds-and-pick workflow.
- Claude: build one table sourcing every number in every graph, for Candace. No longer held, now that Fig. 11 is settled (12/08). A start: `notes/paper/figures-in-paper.md` lists the image, script and numbers file behind each figure; the number-by-number table is not built.

### Wed 12/02 (about 3 h): text, first half

- ✔ (done 12/03) Subsection headers, in the three long sections.
- ✔ (done 12/03) Architecture cleanups: reviewer versus inspector, and the org chart said twice.
- ✔ (decided 12/03: leave as is) Perspective bias: own paragraph, passing mention, or artistic model bias in general.
- ✔ (done 12/03) Claude (was Rob's): put in the 1-10-100 citation and the professional-workflow sentence with its citations.
- ✔ (done 12/03) Cost paragraph: the 90% is stated and the bracket deleted. The repair-loop point is dropped (now under Future work).
- ✔ (done 12/03) Rob: review Claude's first batch of redone figures (the cost ones).
- ✔ (done 12/03) Claude: redo the cost figures to Tuesday's decisions: big, black and white compatible. Includes the `cost_1_10_100` and `cost_retries` changes. Error bars were split off as a later item (see Figures).
- ✔ Send Candace draft 2: folded into the one draft sent 12/03.

### Thu 12/03 (about 3 h): text, second half. All wording final tonight

- Rob, 45 min: reword the sentences around equations (1) to (4). (The Table 1 decision was applied 12/08: Table 1 and equation (2) are out.)
- Rob, 30 min: clear the Metrics brackets: which usable rate that sentence quotes, the 165 August runs, the disclaimers.
- Rob, 45 min: write the paragraphs kept on Tuesday, and the Gemini-versus-GPT caveat sentence. Put in Candace's rubric definitions.
- ✔ (done 12/03) Rob: review Claude's second batch of figures (the quality ones and Gemini versus GPT).
- ✔ (12/08) Sunny O's: images gathered from the job archive, Rob picked five, and the row is in the paper as Fig. 7. Still open from this line: pick the scaffold and final pair for a side-by-side figure, if we still want one.
- ✔ (done 12/03) Claude: redo the quality figures, the Gemini-versus-GPT graph, and the `quality_drift` fixes.
- ✔ (done 12/08) Claude: draft a first version of the six-phase diagram.
- Send Candace draft 3: text complete.

### Fri 12/04 (about 3 h): figures complete. Nothing new starts after today

- ✔ (12/08) Six-phase diagram: Rob approved Claude's draft as drawn, and it is in the paper as Fig. 1.
- Rob, 30 min: final figure corrections.
- Rob, 30 min: fold in Candace's comments on drafts 1 to 3.
- Rob, 30 min: read the whole paper through once the figures are in.
- Claude: sunny O's grid, scaffold-beside-final figure, Gemini or GPT labels on images. Put every final figure into the paper; number the figures, write captions, fix every in-text reference. Consistency check: numbers in the text against the figures and data files, leftover brackets, citation order.
- Send Candace draft 4: the complete paper.

### Sat 12/05 and Sun 12/06: nothing scheduled

Overflow if a weekday slips.

### Mon 12/07 (about 3 h, reserved): revisions only

- Rob: Candace's comments on the complete draft, and the extra items she adds.
- Claude: re-run the consistency check after the edits; final formatting pass.
- Send Candace draft 5: final, for sign-off.

### Tue 12/08: sign off at the meeting

Typo-level fixes only.

## Figures

Second-round pictures were drawn on 12/03 from Rob's figure-by-figure decisions. They sit next to the originals with `_v2` on the name; the originals are untouched. Code: `notes/paper/cost_breakdown/code/cost_graphs_v2.py` and `notes/paper/quality_breakdown/code/quality_graphs_v2.py`. All are drawn at the width of the text block with larger type, on white, and hatched or directly labelled so they survive a black and white print. They went into the paper on 12/03.

Third-round pictures were drawn on 12/08, after Candace asked for error bars on every graph as standard error of the mean. They are the second-round pictures with ±1 standard error whiskers and a line saying so, named `_v3`; the `_v2` and original files are untouched. Code: `cost_graphs_v3.py` and `quality_graphs_v3.py`, next to the v2 scripts. All nine are in `Image Generation Tech Paper 2026-12-08.docx`. Where a line below says `_v2`, the picture in the paper is now the `_v3` of the same name.

- Questions for Candace and Richard go out with each day's update email. The first batch went 12/03; what is still unanswered is under "Outstanding" in `context/next meeting items.md`. Fold answers back in here as they come.

Where each figure stands:

- Fig. 1, workflow diagram: redrawn 12/08 as six bands, one per phase (`notes/paper/phase_diagram/phase_diagram.png`), and in the paper in place of the n8n screenshot. Rob approved it as drawn; it was not restyled after the PaperBanana diagram Candace mentioned.
- Fig. 2, `cost_categories_pie`: keep as is. The $0.50 is right: $0.503 is the mean over all 365 Gemini pipeline runs. Rob, 12/08: it stays a pie, with no error bars, and it is black and white safe as drawn (the segments are separated and each has a label pointing to it).
- Fig. 3, `cost_1_10_100_v2`: one bar for all Gemini pipeline runs, with the six phases as bands behind it and the 1-3 and 4-6 halves bracketed on top. The text's 1-3 and 4-6 split is left alone.
- Fig. 4, `cost_retries_v2`: mean cost of one retry only, with the average retries per run written inside each bar ("0.40 retries per run").
- Fig. 5, `quality_drift_v2`: Gemini only, legend moved off the plot. In v3 the scaffold and illustration dots sit side by side so their whiskers don't cover each other.
  - Waiting on Candace for artistic style ratings of the scaffolds. On 12/07 she said they would be in later that day; not in the sheet as of 12/08. A scaffold that was never rated is not a zero, so the lower dot and the green arrow on Artistic style are left off and the spot says "scaffold not rated". To put them back: once her ratings are in the sheet, refresh the snapshot, set `SCAFFOLD_ARTISTIC_STYLE_RATED = True` at the top of `quality_graphs_v2.py`, redraw, and swap the picture. If they never arrive, it stays as drawn. The "[Remove green arrows…]" note is out of the paper (12/03).
- Fig. 6, Fluffy example: stays as it is (Candace, 12/07).
- Fig. 7, `sunny_cereal/sunny_row.png`: one row of six sun or morning themed cereal boxes, each smaller than the last and fading at the end, then an ellipsis. The first five are Rob's picks. All six were rendered by the GPT image model; Rob decided on 12/08 that needs no note, since the planning agents choose the theme before any image model runs. Captioned "The continuum of sunny O's: …" at Rob's suggestion (12/08).
- Fig. 8, `quality_near_miss_v2`: content okayed 12/03; the type is larger, the two panels no longer run into each other, and the right panel is titled "The primary constraint". Candace okayed it 12/07. The v3 adds a whisker to each count, so it is no longer exactly the picture she okayed.
- Fig. 9, `quality_leverage_v2`: retitled "Usable rate if one rubric item always passed", legend moved below the plot. Title settled (Rob, 12/08).
- Fig. 10, `cost_gemini_vs_gpt_v2`: the rubrics panel is gone; one panel, the 09-09 Gemini and 09-10 GPT batches.
- Fig. 11, `quality_table1_bounds_v3`: stays (Rob, 12/08); Table 1 is out of the paper, as Candace asked for not both. It shows Table 1's five item rates, "Average of the five", and "All five passed", which is measured from Candace's per-image scores: ControlNet 6.0%, Flux 2.8%, Python 3.7%. Where the counts came from is in `notes/paper/quality_breakdown/README.md`.
  - Careful with the comparison: those three are "passed all five" on the earlier rubric; the pipeline's 35.5% is "passed all six" on the current one, on different problems.
- Fig. 12, `quality_three_way_v2`: titled "Usable illustrations by scaffold quality"; Candace picked that title on 12/07. In v3 its whiskers are standard errors (3.6% ± 2.5, 6.6% ± 3.2, 73.9% ± 6.5 points), no longer 95% confidence intervals.
- Fig. 13, `cost_hitl_v2`: retitled "Single call vs. agent vs. human-agent collaboration"; all three panels kept. Still an estimate (see Future work). In v3 the two measured rows have whiskers; the collaboration row is an estimate and has none. Cost per usable diagram: single call $3.78 ± $2.62, agent $1.42 ± $0.19.

Still to do:

- ✔ (12/08) Everything is black and white compatible: the v3 figures are hatched or directly labelled, and Rob judged the pie (Fig. 2) safe as drawn.
- ✔ (done 12/08) Error bars on every graph, as standard error of the mean (Candace, 12/07). Figs. 3, 4, 5, 8, 9, 10, 11, 12 and 13 have them. Fig. 2 is a pie and has none; Rob decided on 12/08 to leave it that way. The captions still have to say what the whiskers are; each picture says it in a footnote for now.
- Source all numbers for graphs. (Candace is going to look at this too.) Values and method per figure are in `notes/paper/cost_breakdown/README.md` and `notes/paper/quality_breakdown/README.md`; every v2 figure also has its plotted numbers in `data/figure_values/<figure>_v2.csv`. Which image file, script and numbers file is behind each figure: `notes/paper/figures-in-paper.md`.

From the 12/01 meeting:

- Show the scaffolding next to the final image at least once in the paper. Fig. 2 (Fluffy) already has both, stacked, from an early run; decide whether that counts or redo it side by side with a current example.
- Gemini versus GPT (12/03: one cost graph kept, the rubrics panel dropped; the rest of this is still open): keep one graph with the paragraph, since it's a topic of primary interest, but explore other options that show rubric adherence for each model. Could show them side by side; showing the relative difference is probably more instructive. (The `2026-09-10 GPT` tab is rated: 55 scaffolds and 55 illustrations.)
- When presenting an image, mark it as Gemini or GPT (small label).

## Text

Bracketed notes still in the paper:

- "[Candace: define the two rubric items…]": Candace to define Support Context Understanding and Support Context-Math Connection; the other four only need listing. The note now sits at the end of the system description, just before Performance Demonstration, which is the last spot before rubric scores are first used.
- "[There are 165 more rated runs available for this paragraph]": with Candace (12/03, goes out with the next update email). If she wants it, the sentence Claude proposes, in place of the bracket: "The same pattern appears in our older August runs, at a smaller size: 40.3% of correct scaffolds yielded a usable illustration, against 18.1% of incorrect ones (150 runs)." If she doesn't, just delete the bracket.
  - The numbers: August, 27 of 67 good scaffolds usable (40.3%) against 15 of 83 bad ones (18.1%), 150 fully rated runs of the 165. September, 34 of 46 (73.9%) against 4 of 61 (6.6%), 107 runs. August ran an earlier pipeline with different agent instructions, so we aren't sure the two are comparable.
- "[any other disclaimers we want here?]"

Also:

- Gemini versus GPT paragraph: add the caveat from the old notes, that our workflow deals with a couple of very specific image-to-image cases, object replacement and sketch-to-image generation.
- The failure class: with Candace (12/03, goes out with the next update email). Rob doesn't like it. Nothing about it is in the paper now. The proposal is one sentence in the limitations paragraph, after "…in order to establish first principles and common error modes.": "Three of the eleven problems produced no usable diagram with or without the pipeline, and all three ask for a scale drawing of a composite shape." Claude's sentence. If she says no, it moves to Future work.
- Reword the Phase 6 paragraph, "Phase 6, Final Output and Reporting, …"; Claude wrote it (12/03).
- Reword the sentences around equations (1) to (4); Claude wrote them. Equation (2) was removed on 12/08 and the rest renumbered. That includes the new one after equation (1): "By this count, 6.0% of ControlNet images, 2.8% of Flux and 3.7% of Python passed all five of the earlier categories (Fig. 11)."
- In 5.1, turn the bracketed note "[Note: the five categories in Fig. 11 are the earlier rubric; …]" into a sentence, then delete the bracket. Candace's point (12/07) was that the change of categories is confusing.
- Captions: Figs. 2 to 5 and 7 to 13 now have real captions, written by Claude from the titles on the pictures (12/08). Reword any that don't read right. The list is in `notes/paper/figures-in-paper.md`.
- Paragraphs written only in part: M1, M4, M6, M9. Details and status lines are in `notes/paper/section-plan.md`. (Of the three never written, P12 and P8b are in Future work, and M10 is the failure-class item above.)

## Data and decisions

- The four newest teacher tabs (Dylan, Kristina, Amy & Lisa, Elise): with Candace (12/03, goes out with the next update email). They have cost logs but aren't in the cost numbers, which use 365 runs from six tabs. Adding them raises the number of runs the paper reports, and means redoing every cost number and cost figure.

## Future work on the paper (after 12/08)

Held back so the paper can be wrapped up; not part of this week.

- More analysis of why runs miss on Support Context Understanding, to discuss with Candace.
  - Where: the paragraph that starts "Of 107 scored runs", with Fig. 8 and Fig. 9. The "[more analysis, discuss with Candace]" note sat at the end of it.
  - What we have: 21 of the 31 runs that miss by exactly one item miss on this one; if it always passed, usable would go from 35.5% to 55.1%.
  - What is missing: why. The 12/01 meeting asked for speculation with Candace's input. Two places to start: read those 21 runs and sort the reasons; and note that the scaffolds already fail the item almost as often (63.9% pass as scaffolds, 59.8% as illustrations), so most of the loss happens before the illustration step.
- Look into why perceived mathematical accuracy falls between the scaffold and the illustration.
  - Where: the paragraph that starts "Another benefit of Constraint-First Generation", with Fig. 5. It says accuracy "falls from 96.3% to 80.4% with Gemini" and stops there.
  - What we have: 104 of 108 scaffolds were rated mathematically accurate, but only 86 of 107 illustrations made from them. In 17 runs a correct scaffold turned into an incorrect illustration; it never went the other way. It is the only change in Fig. 5 that is clearly bigger than the noise. GPT does the same thing (98.2% to 76.4%, 12 runs of 55), though that number is no longer in the paper.
  - A lead: the 17 runs are bunched. Two of the eleven problems account for 12 of them, and five problems never lose accuracy at all.
  - What is missing: what the image model actually changes in those runs (perspective, proportions, labels, counts), why those two problems, and why the final image review lets them through. Start by looking at the 17 pairs side by side.
- Upgrade the human-agent collaboration numbers in Fig. 13 from an estimate to a measurement. Candace confirmed on 12/01 that 90% usable is reasonable. To measure: the usable rate with a person in the loop, how many retries a rejection really takes (2 is assumed), and the cost per run.

Moved here by the do-or-drop pass (12/03):

- The repair loop works (dropped 12/03 as too thin for this paper). Of the 16 rated runs whose scaffold our inspectors rejected at least once, 11 ended with a scaffold a human rated good (69%), against 36 of the 92 they never rejected (39%). So when the AI gate fires, the fix usually lands; its weakness is noticing problems, not repairing them. Only 16 runs, so suggestive; worth a look again with more rated runs. The two-by-two table is in `notes/paper/section-plan.md` under M9.
- Double-score about 30 of the rated images so we can report inter-rater reliability. Needs a second rater for about an hour. The paper keeps its sentence saying no image was scored by two raters. Going to Candace as a suggestion for future work.
- Other post-run issues: a paragraph next to perspective bias and mode collapse for other oddities seen in runs. Nothing was ever written for it; Rob has seen far more runs than the notes record. (P8b in `notes/paper/section-plan.md`.)
- Content-defined (customizable) products: maybe mention them or do something with them. From the old outline of the procedure section; never in the paper. The mode-collapse paragraph covers a lot of the same ground.
- Next time we publish, if there is another version: go through the work that is new since this paper and see whether any of it is publishable. Checked for this paper on 12/03 against the FINISHED section of `to-do list.txt`: what is there (going back to rejected versions, small scaffold fixes, the review gate, the cost counter) is already covered by the human-in-the-loop description and the cost figures.
- Rules versus rubrics, done properly. Switching from the rule list to rubrics raised cost per run by 9%, but we never computed whether quality rose, so as it stands it isn't a helpful result, and Rob isn't convinced the rubrics went in well enough for a fair comparison. A real test would put the rubrics in carefully and compare usable rates on the same problems. The unused figure is `cost_rubrics_vs_rules` (P12 in `notes/paper/section-plan.md`).
- The four older items, none started:
  - Feature matching against competing systems, where possible.
  - Environmental cost.
  - Timing breakdown.
  - Describe the architecture and its behavior more mathematically.

## Done

- ✔ Mention the old system needing many attempts. Already in the paper, twice: "our workflow required dozens of runs in order to produce a suitable image" and "a marked improvement over the older method of batching". It says dozens, not hundreds.
- ✔ Citations for the three [cite] blocks.
- ✔ Equations (1) to (5) in Metrics.
- ✔ `cost_hitl.png` regenerated on the measured usable rate.
- ✔ `cost_hitl` picture in the paper swapped for the regenerated one (36%, $1.42).
- ✔ Human-in-the-loop success rate: Candace confirmed 90% is a good estimate (12/01).
- ✔ Figure numbers (12/02): all 13 figures are numbered by Word caption fields, and every in-text mention is a linked cross-reference. After adding, removing or moving a figure, press Ctrl+A then F9 to renumber.
- ✔ Figure decisions, figure by figure (12/03), and the second-round `_v2` pictures drawn from them.
- ✔ The nine `_v2` pictures are in the paper, at full text width (12/03).
- ✔ Six phases (12/03): the abstract and the phase overview say 6, with Final Output and Reporting as the sixth, and a Phase 6 paragraph follows Phase 5. Confirmed against the n8n workflow and `config.js`.
- ✔ Final image retries now reads 0.400, the same count as the 0.203 beside it and as Fig. 4: retries of the review, per run. It was 0.416, which counted extra image generations.
- ✔ Citations in the paper (12/03), 35 references now. The 1-10-100 rule cites Boehm and Basili (2001) as [30]; the three mode-collapse references moved up to [31, 32, 33]. After "…required dozens of runs in order to produce a suitable image." comes Rob's sentence, "Generating hundreds of images and hoping to get lucky was the standard professional workflow for several years, not just ours [34, 35].", citing the Copyright Office decision on Théâtre D'opéra Spatial [34] and Oppenlaender (2022) [35]. Both sources were read on 12/03; what each says is in `notes/paper/citations/README.md`, "Checked 2026-12-03". They back "hundreds of attempts" and "generate many, then pick one"; "professional" and "for several years" are ours.
- ✔ Subsection headers (12/03), 14 of them, numbered by Word: 3.1 Constraint-First Generation, 3.2 Multi-Agent Architecture, 3.3 Implementation, 3.4 Workflow Phases; 4.1 Cost Breakdown, 4.2 Scaffold versus Illustration, 4.3 Mode Collapse, 4.4 Near Misses, 4.5 Gemini versus GPT; 5.1 Prior Method, 5.2 Pipeline versus Single Call, 5.3 Scaffold Quality, 5.4 Cost per Usable Diagram, 5.5 Limitations. No text was moved. The paper is 19 pages now. The first paragraph under each header is set flush left, as LNCS wants. Also fixed a typo in 3.2 ("to see review the results" is now "to review the results").
- ✔ Reviewer versus inspector (12/03). Rob's definition is in 3.2: "Reviewers check work before we generate; inspectors check results after we generate." Phase 3 and the limitations paragraph now say inspection and inspectors for the agents that look at the rendered scaffold. Org chart twice: Rob reworded it.
- ✔ The 90% (12/03): after "…at any usable rate above 56%." the paper says "We estimate about 90% with a human in the loop, well above that.", and the "[improve estimate…]" bracket is gone. Candace confirmed the 90% on 12/01.
- ✔ Perspective bias (12/03): left as the passing mention in the Fluffy paragraph.
- ✔ Error bars on every graph (12/08): the nine `_v3` pictures, with ±1 standard error whiskers, are in the 12-08 paper at the same sizes as before. Still 19 pages.
- ✔ Fig. 11's "All five" bars are measured (12/08), from the per-image scores Candace shared: 6.0%, 2.8%, 3.7%.
- ✔ Figure references and captions made final (12/08): in the text, "[Fig. 3: cost_1_10_100]" is now "Fig. 3" or "(Fig. 3)", still a linked cross-reference; every caption has real text in place of the image name. The image behind each figure is listed in `notes/paper/figures-in-paper.md`.
- ✔ Table 1 removed (12/08). The old Table 2 is now Table 1, and its one reference in the text was updated. "Table 1 … shows" and "As can be seen from the table" now point at Fig. 11. The "[Do we want to put Fig. 11 instead of table 1?]" bracket is gone. Rob reworded the "Total column of Table 1" sentence to point at the "Average of the five" bars in Fig. 11.
- ✔ Equation (2) removed (12/08), with its lead-in and the "at most 13%… 9%… 10%" sentence; the measured rates are stated in their place. Equations (3), (4), (5) are now (2), (3), (4). Nothing in the text referred to them by number.
- ✔ The usable rate in 5.2 stays 32.7%, the batch matched to the single-call control, and the "[vs control batch, 35.5% of all rated]" bracket is gone (12/08). 5.4 gives the 35.5% for all rated runs.
- ✔ "binding constraint" in 4.4 now reads "primary constraint", matching Fig. 8 (12/08). It was the only place.
- ✔ Fig. 1 redone (12/08): the six-phase diagram replaces the n8n screenshot, at 4.8 by 4.3 in. Built from `main_workflow_nodes/STRUCTURE.md`, `config.js` and the paper's phase paragraphs. Simplified on purpose: an agent doing two jobs is drawn as two blocks; in phase 3 the reviewers and inspectors carry a dark "Manager" top; the scaffold's user review is drawn between phases 3 and 4. Caption now ends "…workflow, in six phases" in place of "…workflow in n8n".
- ✔ Fig. 7 is the continuum of sunny cereal boxes (12/08), in place of the single box. Source: the job archive bucket, 86 cereal-box runs, 35 with a final image, 17 of them sun or morning themed (16 of the 24 pipeline runs since 8 September). Details in `notes/paper/sunny_cereal/README.md`. One shrinking row, 4.8 by 1.1 in; the paper stays at 19 pages.
- ✔ Do-or-drop pass on the optional work (12/03). The procedure and architecture section is done, with Phase 6 added.
- ✔ Taken out of the paper (12/03): the GPT clause in the scaffold-versus-illustration sentence, the "[Remove green arrows…]" note, and the "[more analysis, discuss with Candace]" note (now under Future work).

## Notes

### Error bars, figure by figure (12/03)

Whether error bars are possible and whether they would be useful. Settled by Candace on 12/07: error bars on every graph, the same kind throughout, and she prefers the standard error of the mean. So the cost bars are already right, and the quality bars change from 95% confidence intervals to standard error. The notes below were written before her answer; where one says 95% interval, read standard error. A standard-error whisker is about half as long as a 95% interval.

- Fig. 2, pie: not possible on a pie. The spread could go in the caption. Not worth it.
- Fig. 3, `cost_1_10_100`: possible, a whisker at each boundary or a blurred edge. Not very useful as standard errors, which are tiny over 352 runs (total $0.51, plus or minus $0.01). The spread between runs is the interesting part: the two checking-and-fixing segments vary more than their own size (scaffold fixes $0.06 with a standard deviation of $0.08, illustration fixes $0.12 with $0.17), because most runs need no fix and a few need several. Worth one sentence or a caption line rather than whiskers.
- Fig. 4, `cost_retries`: possible and easy, a whisker on each bar end. Mildly useful. The standard errors are small ($0.004, $0.003, $0.001) next to gaps of $0.05 and $0.09, so they would only confirm the ordering.
- Fig. 5, `quality_drift`: possible, a 95% interval on each dot. The most useful one. Each dot is good to about 7 to 9 points either way, so only the math drop (96% to 80%) is clearly real; the changes of 4, 4 and 1 points are inside the noise. Without whiskers a reader will take all five arrows as findings. A cleaner option than twelve whiskers: mark which changes pass a paired test, since the scaffold and the illustration come from the same run.
- Fig. 8, `quality_near_miss`: not applicable. These are counts of runs, not estimates.
- Fig. 9, `quality_leverage`: possible, one whisker on the top bar or a caption line. Moderately useful: the gain of 19.6 points is 21 of 107 runs, so about 13 to 28 points.
- Fig. 10, `cost_gemini_vs_gpt`: already has them (plus or minus one standard error). The caption has to say so. They are what backs "no significant cost difference".
- Fig. 11, Table 1 bars: possible but pointless. With 1,000 images per generator the intervals are 3 points at most, and the "at most" bars are ceilings, not estimates.
- Fig. 12, `quality_three_way`: already has them (95% intervals). One caution: runs of the same problem resemble each other (the design effect of 5.7 in equation (3)), so these whiskers are narrower than they should be. The gap between 74% and 7% is far too large for that to matter; say it in the caption or leave it to the clustering sentence.
- Fig. 13, `cost_hitl`: partly possible, and useful for one bar. The single-call cost per usable diagram, $3.78, rests on 2 usable images out of 55, so the honest range is roughly $1 to $14; the agent's $1.42 is roughly $1.10 to $1.90. The collaboration row is an assumption, so it gets no error bar; a range (say 80% to 95% usable) would be the equivalent.
- Fig. 1, Fig. 6 and Fig. 7 are pictures, not graphs.
