# Paper to-do

Everything still open on the paper (the newest dated copy in `notes/paper/`, currently `Image Generation Tech Paper 2026-12-30.docx`).
Aim: finish all of it by Tuesday 2026-12-08.
This is separate from the general to-do (`to-do list.txt`), which only points here.

🔜=priority  🛠=WIP  🌗=partway  ✔=Done

## From the 12/08 meeting: do these first

Rob's notes from the meeting, in his order. All of it is to be done as soon as possible. Status as of the end of 12/08; the working copy is `Image Generation Tech Paper 2026-12-08c - finalchecks.docx` (the 08b copy went out to the meeting and is not to be edited).

Order of work (Rob, 12/30): first everything that does not wait on Candace, except the equations; then the equations (item 2); then everything for Candace goes to her in one batch.

Working copy since 1/1 evening: `Image Generation Tech Paper 2027-01-01b.docx`, made from the 01-01 copy after Rob retouched the time paragraph and the Limitations sentence in it (the combined figure went in as Fig. 13 in the 12-31 copy). In 01-01b: Fig. 13 redrawn with a key under each panel whose bars have a darker and a lighter part (agent run / human-requested retries; mathematical accuracy / artistic style; machine time / a person's time) and a shorter note; two new sentences in the time paragraph giving the person's own time per usable diagram (9 / 1 / 3 min), marked "Claude (new text)" for Rob to vet. The paper is now 21 pages.

Still to do (12/31): Rob: vet the six passages marked "Claude (new text)" in the paper (three from 12/30, the Fig. 13 caption, the new paragraph on time after equation 4, and the new sentence in Limitations); then verify the references, read through, and last vet the equation letters (2). Candace, in one batch: the two-raters sentence, the two rubric definitions, the August-runs bracket, the textbook counts (for the new Fig. 11), and the other questions in `next meeting items.md`.

Figure numbers changed on 12/08: Fig. 10 was removed, so the old Figs. 11, 12 and 13 became Figs. 10, 11 and 12. They changed again on 12/30: Table 1 was replaced by a new Fig. 11 (rubric pass rates for a single call, the agent and the textbook), so the scaffold-quality figure is now Fig. 12 and the single call / agent / human-agent figure is Fig. 13. Notes below dated before the evening of 12/30 use the numbers of their day. The Excel sourcing table and `notes/paper/figures-in-paper.md` use the current numbers.

1. ✔ (12/09) Process Richard's changes. His Google Docs copy of the 12-02 paper (https://docs.google.com/document/d/1Zg7EGsBkBZqGu4pRxJwiGmTHnEG45ZRJ/edit) has 88 items: 17 comments and 71 suggested edits. Claude first read it through a simplified view that hides suggested edits, wrongly reported "he changed no text", and processed only the 17 comments on 12/08. All 88 are listed, in document order, in `notes/paper/richard-suggestions-2026-12-08.md`.
   - The 17 comments (16 Richard's, one Candace's): all dealt with, except the rubric-definitions bracket (Candace) and the two equation comments (item 2).
   - The 71 suggested edits: done 12/09. Rob accepted 51 and declined 10 (by question card); the rest were already in or moot. Two became rules for the whole paper: no contractions, and double quotation marks throughout. Each one's outcome is in `notes/paper/richard-suggestions-2026-12-08.md`.
   - The result is in `Image Generation Tech Paper 2026-12-09.docx`, now the working copy.
2. 🌗 Proofread and verify the equations. Make sure they and the text around them are clear, and that every variable has a good, meaningful letter or name. This includes Richard's two comments: [m] "what does s stand for?" (equation 1) and [p] "What is def?" (the deff in equation 2).
   - (12/15) Letters and wording done, in `Image Generation Tech Paper 2026-12-15.docx` (a copy of the 12-09 paper; nothing else in it changed). In (1): p for "passes" (was s), k for a rubric item (was x), R for the set of items (was I), plus what U means and a definition of the usable rate u. In (2): D for the design effect (was "deff"). In (3): r for retries per rejection (was h). In (4): the starred u is gone and the equation is the condition itself, u_H > u_A C_H / C_A, with cost per usable diagram (C/u) defined just before it.
   - Rob to vet and tweak. `notes/paper/equations-guide-2026-12-15.md` explains each equation: what it says, why it is in the paper, every letter, and where each number comes from. Each changed equation and sentence in the Word file has a comment by "Claude (equations)" with the old wording (8 comments); delete them once vetted.
   - (12/26) The numbers in (1) to (4) are updated in the 12-26 copy and in the guide. Rob's vetting of the letters is what is left.
3. ✔ (12/30) Cover time, if we haven't: maybe a graph like the cost breakdown. Point to make: time and cost may change, but the proportions are likely to carry.
   - (12/15) Measured from the event-log timestamps, which the cost work had already frozen; no ratings involved, so it does not wait on Candace. Everything is in `notes/paper/time_breakdown/` (README, scripts, numbers, figure).
   - The figure, `time_breakdown/figures/time_by_activity.png`, is the twin of Fig. 3: same 352 runs, same five activities and six phase bands, in minutes. A run takes 7.0 minutes on average; a single call with no agent takes 19 seconds.
   - The finding: time and money go to opposite halves of the run. Phases 1-3 take 65% of the time and 39% of the cost. Image generation is 41% of the cost and 7% of the time. Checking and fixing is 37% of the time and 36% of the cost.
   - (12/30) Rob's idea: put the time breakdown to the right of the cost breakdown in Fig. 2. Drawn both ways in `notes/paper/figures_2026-12-30/figures/`: `time_categories_pie.png` (a separate pie, drawn as Fig. 2 is) and `cost_time_pies.png` (cost and time pies in one figure). By category, image generation is 41% of the cost and 7% of the time; image viewing is 16% of the cost and 30% of the time. The 12/15 bar (`time_by_activity.png`, the twin of Fig. 3) is still there as a third option.
   - (12/30) Rob chose the combined version. In the paper: Fig. 2 is now the cost pie and the time pie side by side, the caption reads "Mean cost (left) and mean time (right) of a pipeline run by category of work (n = 365 runs)", and the Cost Breakdown paragraph ends with three new sentences on time, including Rob's point that the proportions should carry. Those sentences are Claude's wording and carry a Word comment "Claude (new text)" for Rob to vet. Script: `notes/paper/figures_2026-12-30/code/apply_2026-12-30.py`.
4. ✔ (12/26) Update all tables and figures based on the new ratings. Confirmed 12/08: the new ratings are in the EDEE Batch Testing sheet, same tabs and columns. Against the 2026-10-28 copy the figures use, a rating changed on 39 of 55 runs in 2026-09-09 Gemini, 31 of 55 in 2026-09-10 GPT and 33 of 55 in 2026-09-28 no agent, including scaffold Artistic Style ratings on the first two. 2026-09-23 Gemini+Rubrics has not changed at all. To do: take a fresh copy, rerun every quality number, figure and Table 1, and update the text.
   - (12/26) Rerun done, on 2026-09-09 plus 2026-09-23 (107 rated runs) and Table 1 on 2026-09-23 against 2026-09-28, as before. Only the rating columns of the frozen snapshot were replaced, so the runs and every cost number are exactly as they were. Everything is in `notes/paper/rerun_2026-12-26/`: the README has the before and after of every rating-dependent number in the paper, and the old numbers and figures are kept in `before/`.
   - Headline changes: usable rate 35.5% to 30.8% (33 of 107); cost per usable diagram $1.42 to $1.63; usable with a correct scaffold 73.9% to 68.4%, with an incorrect one 6.6% to 10.1%; Table 1 joint 32.7% to 26.9% against 3.6%; break-even 56% to 51%.
   - Figs. 5, 8, 9, 11 and 12 are redrawn (files only). Fig. 5 now shows the scaffold Artistic Style point (28.7%). Figs. 1 to 4, 6, 7 and 10 are unchanged.
   - In the paper (12/26): `Image Generation Tech Paper 2026-12-26.docx`, a copy of the 12-15 paper with the new numbers, all of Table 1, and Figs. 5, 8, 9, 11 and 12 replaced. Checked in Word: 20 pages, 12 figures, no broken references. `rerun_2026-12-26/apply_to_paper.py` is the script that made every change.
   - (12/27) `Image Generation Tech Paper 2026-12-27.docx`, a copy of 12-26 with three small edits (`rerun_2026-12-26/apply_2026-12-27.py`): Near Misses now ends "mathematical accuracy is rarely what holds a diagram back" (Rob); the stray web address after "n8n [28]" is gone (reference 28 gives it); the stray Cloud Run address on the end of the Coteach reference is gone. Fig. 8's panel title "The primary constraint" stays (Rob). The Fig. 11 paragraph now says "whether a human rated the scaffold as correct on the five items other than artistic style" (Rob okayed the wording; `apply_2026-12-27b.py`); the five-item definition stays.
   - Rob's wording (12/26), Near Misses: "The majority of those near-misses failed in two areas: Context understanding and text labeling. Context understanding is currently the biggest bottleneck: if it always passed..."; "would add less than 2%"; "is most effective at ensuring mathematical accuracy". The sentence saying scaffolds were not rated on artistic style is deleted. "About a third" became "About 30%".
   - "Correct scaffold" leaves out Artistic Style, on purpose (Rob, 12/27): a scaffold with no artistic style still counts as correct. The paper says so in the Fig. 11 paragraph.
   - With Candace: the Limitations sentence "No image in our batch was scored independently by two raters, so we do not report inter-rater reliability." Two coders have now been over every rating, but Rob is not sure they worked independently. Left as it was, with a Word comment "For Candace" on it. Listed in `next meeting items.md`.
   - Worth knowing: holding the problem fixed, the gain from a correct scaffold fell from 46 to 23 points (4 of 7 problems in favour, was 8 of 9). In Table 1 the pipeline is now below the single call on Artistic Style (0.827 against 0.927).
   - (12/30) Everything that quoted pre-rerun numbers is refreshed: the Excel table (`Figure number sources 2026-12-30.xlsx`, rebuilt by `figure_number_sources.py`, now on the current figure numbers; the 12-08 file is kept), `figures-in-paper.md`, and the equations guide (12/26). The two breakdown READMEs and `quality_breakdown/equations.md` are refreshed too (12/30). Two things in them could not be re-derived and are marked in place: the item-judgement counts in the review-effort census, and "survives any η above roughly one in three" in `equations.md`. Worth knowing from that pass: holding the problem fixed, the scaffold effect is now weak (odds ratio 3.5, was 14.1; sign test 4 of 7, p = 0.50), and the per-problem pipeline-against-single-call tests are borderline (paired t p = 0.05, Wilcoxon p = 0.06). The paper quotes none of those tests, only the 23 points. The dated planning notes (`section-plan.md`, `scaffold-gate-result.md`, `Outstanding paper items 2026-12-08.txt`) keep their old numbers under a note saying so. The paper's own text was searched for old values: none left.
5. ✔ for now (12/08). Which tabs the data came from: not in the text. Each figure caption and the table caption in 08c carries a Word comment (author "Data source") naming the tabs, with the link to the sheet, so Candace can go straight to the source. 11 comments. They have to be refreshed after items 4 and 13 change which tabs the rubric figures use.
   - (12/30) Refreshed in the 12-30 copy: the tabs in all 11 comments were still right after the rerun; three comments pointed to the workbook's old figure numbers and no longer do. They need another pass once new figures go in.
   - (12/30, evening) The Fig. 2 comment now mentions the time pie; the Table 1 comment is gone with the table and the new Fig. 11 has its own. 11 "Data source" comments.
6. ✔ (12/08) It was Fig. 1. The human blocks have their own shade, a fourth brightness, and the legend says "Reviewer or inspector agent". In 08c.
7. ✔ (12/08) Fig. 3: whiskers removed; the caption no longer mentions them; the total still reads "$0.51 ± $0.01". The bars were not lightened, since the whiskers were the reason. In 08c.
8. ✔ (12/08) Fig. 6: the two pictures now span the text width, each 2.33 in wide (they were 1.25 in). In 08c.
9. ✔ (12/08) Fig. 8: whiskers removed from both panels, since the bars are reported counts; caption updated. In 08c.
10. ✔ (12/08) Fig. 10 is out. Section 4.5 keeps its paragraph, which now gives the two costs in words: "(mean cost per run $0.47 with Gemini and $0.42 with gpt-image-2)". Where the time graph goes is part of item 3.
11. 🌗 A follow-up figure to the old Fig. 13 (now Fig. 12), right after it: Gemini with no agent against EDEE with Gemini. Rob, 12/08: a multi-panel graph in the same style showing the reasons to prefer one over the other: time per usable diagram, mathematical accuracy, and image quality. Cost per usable diagram is already in Fig. 12, so it is not drawn again; the usable rate appears only as a small note or label, not as its own graph.
   - (12/30) Drawn two ways in `notes/paper/figures_2026-12-30/figures/`: `single_call_vs_agent.png` (its own figure: mathematical accuracy, artistic style, time per usable diagram; the usable rate is a small note under each name) and `cost_time_hitl.png` (folded into Fig. 12 as a second row). "Image quality" is drawn as the Artistic Style rubric item, which is Claude's reading.
   - The numbers (107 rated runs against the 55 single calls, as in Fig. 12): mathematical accuracy 82% against 22%; artistic style 83% against 93%; machine time per usable diagram 22 min against 9 min (a run is 6.9 min against 19 s). The single call wins on machine time; that leaves out the person looking through about 27 images to find one usable.
   - (12/30) Rob's verdict: the stand-alone figure (`single_call_vs_agent.png`) is out. It says little, leaves out collaboration, and its machine-time panel makes the single call look faster. The combined figure is the one to work on, with the three "not measured" cells estimated.
   - (12/30) Estimates done, with the logic written out in `notes/paper/figures_2026-12-30/human-agent-estimates.md` (code: `code/hitl_estimate.py`). They are equation 3 carried over to time, using measured retry times (142 s for a scaffold retry, 102 s for a final-image retry). Collaboration: 11.0 min of machine time per run, 12.2 min per usable diagram. Rubric items: at least 90% each, since 90% pass all six. Rob's equal-chance wording gives 9.7 and 10.8 min; the figure uses the equation 3 version so its time and cost bars rest on one model.
   - Two things answer the single call's 9 minutes. A person has to check every picture: at an assumed 1 minute a picture (no data behind that) the totals per usable diagram are 36 min for the single call, 26 for the agent and 17 for collaboration, and the agent is ahead at anything over 34 s a picture. And both of the single call's usable diagrams were for the same problem: it solved 1 of the 11 problems, the agent 6 of 11 in each batch and 8 of 11 across the two.
   - (12/31) ✔ Rob's decisions: the combined figure replaces Fig. 13, with its "Rubric items" panel kept. It is in the 12-31 copy (`code/apply_2026-12-31.py`), with a longer caption and one new paragraph on time after equation 4; both are Claude's wording, marked "Claude (new text)", for Rob to vet.
   - (12/31) Rob's checking times replace Claude's 1 minute: 20 s when a person only has to judge a picture, 1 minute when they judge it and write corrections. Totals per usable diagram are now 18 min for the single call, 24 for the agent and 15 for collaboration. So at 20 s the agent on its own is slower than the single call (they tie at 34 s a picture); collaboration is the fastest. The paper's new paragraph says this as it is.
   - (1/1) ✔ Decided and in the 01-01 copy (`code/apply_2027-01-01.py`): the time paragraph now says the single call's average flatters it (2 usable of 55, wide whiskers, both for one problem; none on the other ten problems, seven of which the pipeline solved). Rob accepts the 18 / 24 / 15 min result as our best estimate. Limitations gained one sentence saying the estimates support machine-human collaboration ($0.93 against $1.63; 15 min against 24, and against 18 for the single call); the paper has no Conclusions section. Both are Claude's wording, marked for Rob to vet.
   - (1/1) Checked: there is only one single-call batch, tab 2026-09-28, run 2026-09-28 20:53 to 21:15 UTC, right after the 09-23 pipeline batch finished (19:55 the same day). No later tab (Dylan, Kristina, Amy&Lisa, Elise, all late October) has single-call runs.
   - (12/31, superseded by the line above) To decide later (Rob): whether the paper should note that the single call's success rate is low enough that we cannot be sure it ever works on harder problems (both of its usable diagrams were for one problem; 0 of 5 on the other ten). Not in the paper for now.
   - (12/31) Rob remembered the single-call baseline as partly manual (prompt set up by hand, scaffold checked first, labels excluded). The 55 runs in the paper are not that: each log holds one prompt (the problem and illustration description from the sheet) and one image back, with no scaffold, and all six items were rated. Rob's description fits the earlier method behind Fig. 10. Written up at the end of `human-agent-estimates.md`.
   - Where the item came from: Rob's own notes of the 12/08 meeting. Nothing on file says Candace asked for it.
12. 🌗 (in the paper 12/30; textbook counts still to come) Rubric pass rates by generator, on the current six items, for Gemini with no agent, EDEE, and human (a bar chart like Fig. 10's).
   - "Human" is the human-drawn or human-selected illustrations currently in the textbook, rated on the same six items. Candace's email of 12/08 gives the pass rates: Mathematical Accuracy 0.895, Support Context Understanding 0.909, Support Context-Math Connection 0.636, Artistic Style 0.864, Simplicity 0.409, Text, Organization, and Labels 0.800.
   - Still needed from Candace before it can be drawn with whiskers or compared on "usable": how many illustrations were rated (the fractions look like about 19 to 22, not the same for every item), and how many passed all six.
   - (12/30) Drawn without them: `notes/paper/figures_2026-12-30/figures/rubric_by_source.png`. Single call and agent are Table 1's numbers (2026-09-28 and 2026-09-23) with standard-error whiskers; the textbook bars have no whiskers and there is no textbook "all six" bar. The question to Candace is in `next meeting items.md`; redraw when she answers. It shows the same numbers as Table 1, so if it goes in, Rob and Candace decide whether Table 1 stays (Candace asked for not both in the earlier case).
   - (12/30, evening) In the paper as the new Fig. 11, in place of Table 1 (Rob: not both, and it is worth having even if no more information comes). "(Table 1)" in the text is now "(Fig. 11)". A new short paragraph before the figure gives the numbers the table used to give and introduces the textbook bars; it is Claude's wording, marked with a Word comment "Claude (new text)". The caption has a "For Candace" comment asking for the counts and for her to check the phrase "the illustrations currently in the textbook". The paper now has 13 figures and no table; 19 pages.
13. Most rigorously tested tabs: 2026-09-09 Gemini, 2026-09-10 GPT and 2026-09-28 Gemini+Rubrics-No Agent. Two people have looked at every code and discussed where they disagree. So anything touching the rubrics should try to use only these tabs.
   - Where things stand (12/08), so nobody forgets: every rubric number in the paper today pools 2026-09-09 Gemini with 2026-09-23 Gemini+Rubrics (107 runs), on the old single-coder ratings, and Table 1 compares 2026-09-23 with the 2026-09-28 no-agent batch. 2026-09-23 is the one tab in that set that has not been double-checked.
   - Decision (Rob, 12/08): for now, EDEE in rubric results means 2026-09-09 Gemini only (55 runs), against the 2026-09-28 no-agent control; 2026-09-10 GPT only where GPT is the subject. One wrinkle to state in the paper: 2026-09-09 ran the old rules and the control ran the rubric prompts.
   - The way back to 107 runs: Candace says it is not hard to double-check more tabs if we tell her which. Only 2026-09-23 Gemini+Rubrics is needed. Once it is done, rerun on 2026-09-09 plus 2026-09-23 again.
   - (12/15) Candace is redoing 2026-09-23 with two coders and expects to finish in a day or two. Items 4 and 13 wait for it, so the rerun happens once, on 107 runs, not on 55 now and 107 again later.
   - (12/26) The live sheet now differs from the 2026-10-28 copy on 54 of the 55 runs in 2026-09-23 (141 rating cells), where on 12/08 it had not changed at all, and every rating cell is filled, including scaffold Artistic Style on all 55 runs of 2026-09-09, 2026-09-10 and 2026-09-23. So the double-check looks done; Rob to confirm with Candace. The other three tabs are exactly as they were on 12/08. Items 4 and 13 are no longer waiting.
   - (12/26) Decision carried out: all four tabs are double-checked now, so the 2026-09-09-only fallback was never applied. The rerun under item 4 uses 107 runs.
   - Sent in some form: Candace has the request. The original draft:
     - Draft: "For the rubric results we want to get back to the full 107 pipeline runs. Two of the three tabs we need are already double-checked (2026-09-09 Gemini and 2026-09-28 no agent). The one missing is 2026-09-23 Gemini+Rubrics: 55 runs, scaffold and illustration ratings. Could you and the second coder go over that tab the same way? Until then the paper's rubric numbers will use 2026-09-09 Gemini only, 55 runs."
14. ✔ (12/08) "[any other disclaimers we want here?]": deleted from 08c. It was a question for Candace; no one has thought of another limitation to cover, so it is not actionable now. Listed under Future work as a possible item.

## What is left (as of 12/08)

The day-by-day schedule for 12/01 to 12/08 is gone; what it had left is below. Detail for each item is further down.

Rob:

- A human has to verify every reference before this goes out: open each one and confirm the authors, title, venue, year and that it says what the paper cites it for. Hallucinated references are humiliating. Notes on what Claude has and has not checked are in `notes/paper/citations/README.md`.
- Read the whole paper through once (12/08, after this session or after the meeting), then send it to Candace.

Claude:

- ✔ (done 12/08) Consistency check and formatting pass, on the `2026-12-08b - finalchecks` copy. What was checked, changed and flagged is under Text.
- ✔ (done 12/08) One table sourcing every number in every graph, for Candace: `notes/paper/Figure number sources 2026-12-08.xlsx`. Rob to send it to her.

Candace (the questions are in `context/next meeting items.md`):

- The two rubric definitions.
- Artistic style ratings for the scaffolds (Fig. 5).
- Her okay on Fig. 11 staying with Table 1 gone.
- A look at the sentences around equations (1) to (4) and the figure captions, which Claude wrote.
- The questions not yet sent: the four teacher tabs, the August runs, the failure-class sentence, double-scoring as future work, and whether images need a Gemini or GPT label.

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
- ✔ (12/08) Source all numbers for graphs: `notes/paper/Figure number sources 2026-12-08.xlsx`, built by `notes/paper/figure_number_sources.py` from the figures' own numbers files. 130 numbers: every one a graph shows, printed or only drawn, plus Table 1, each with its exact value, standard error, count, how it is computed, the runs it comes from, and the file and script behind it. Candace is going to look at this too.

From the 12/01 meeting:

- When presenting an image, mark it as Gemini or GPT (small label). Rob decided against a note on Fig. 7 (12/08) and doesn't think it matters; to ask Candace at the meeting.

## Text

Bracketed notes still in the paper:

- "[Candace: define the two rubric items…]": Candace to define Support Context Understanding and Support Context-Math Connection; the other four only need listing. The note now sits at the end of the system description, just before Performance Demonstration, which is the last spot before rubric scores are first used.
- "[There are 165 more rated runs available for this paragraph]": with Candace (12/03, goes out with the next update email). If she wants it, the sentence Claude proposes, in place of the bracket: "The same pattern appears in our older August runs, at a smaller size: 40.3% of correct scaffolds yielded a usable illustration, against 18.1% of incorrect ones (150 runs)." If she doesn't, just delete the bracket.
  - The numbers: August, 27 of 67 good scaffolds usable (40.3%) against 15 of 83 bad ones (18.1%), 150 fully rated runs of the 165. September, 34 of 46 (73.9%) against 4 of 61 (6.6%), 107 runs. August ran an earlier pipeline with different agent instructions, so we aren't sure the two are comparable.

Also:

- The failure class: with Candace (12/03, goes out with the next update email). Rob doesn't like it. Nothing about it is in the paper now. The proposal is one sentence in the limitations paragraph, after "…in order to establish first principles and common error modes.": "Three of the eleven problems produced no usable diagram with or without the pipeline, and all three ask for a scale drawing of a composite shape." Claude's sentence. If she says no, it moves to Future work.
- Closed for now (Rob, 12/08), possible later: reword the sentences around equations (1) to (4), which Claude wrote, including the one after equation (1), "By this count, 6.0% of ControlNet images, 2.8% of Flux and 3.7% of Python passed all five of the earlier categories (Fig. 11)." Candace is being asked to look at them.
- Closed for now (Rob, 12/08), possible later: reword the captions on Figs. 2 to 5 and 7 to 13, which Claude wrote from the titles on the pictures. Candace is being asked to look at them. The list is in `notes/paper/figures-in-paper.md`.

References (12/08):

- There are 36 now, numbered in order of first citation. Two were added in the Introduction on 12/08, and that moved every number from 9 up.
  - [9] is the blinded paper that was [16]. The Introduction's placeholder "(authors, date)" now cites it. That is Claude's reading of which blinded paper was meant (the one with the technical details of the earlier image trials); Candace to confirm.
  - [10] is new: Coteach, the web page at https://coteach.ai/, opened and checked on 12/08.
  - [11] to [13] are the three blinded interview papers that were [9] to [11]. The four blinded entries all read "Removed for blinding.", so when they are filled in, remember the order changed.
  - Everything else moved up by one: the ADK and Rensin references are [26] and [27], n8n, the Gemini API and Cloud Run are [28] to [30], Boehm and Basili is [31], mode collapse is [32] to [34], the Copyright Office decision is [35] and Oppenlaender is [36].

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

Moved here on 12/08:

- Possible: other limitations or disclaimers for 5.5. The bracket asking for them was deleted on 12/08 because nobody had one to add.
- A sample of the input and of each phase's output, following one problem through the six phases (Richard's comment [e], at Phase 3). A new figure or table of about half a page.
- Gemini versus GPT by rubric: a graph of rubric adherence for each image model, side by side or as the difference. From the 12/01 meeting; the paper keeps only the cost graph (Fig. 10). The `2026-09-10 GPT` tab is rated: 55 scaffolds and 55 illustrations.
- Analyses that were planned and computed but left out of the paper. Nothing in the paper is half-written because of them; they are extra points. Details in `notes/paper/section-plan.md`.
  - M4: the problem-by-problem comparison of the pipeline with a single call, with paired tests and the unused figure `quality_per_problem`. The paper has only the 32.7% against 3.6% sentence.
  - M6: which rubric items a correct scaffold improves. Holding the problem fixed, only two of the six hold up (Support Context Understanding and Text, Organization and Labels); mathematical accuracy does not. Also the odds ratio of 14.1 and the unused figure `quality_scaffold_items`. The paper has only the 46-point sentence.
  - M9: the two-by-two table of AI inspection against human rating. The paper has only the 92 / 56 sentence. (The repair-loop point from the same plan entry is listed below.)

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
- ✔ The rubric-change note in 5.1 is a sentence now (Rob, 12/08): "Note: the five categories in Fig. 11 are an early version of the rubric; the rest of the paper uses the current six rubric items."
- ✔ The Phase 6 paragraph stays as Claude wrote it (Rob, 12/08).
- ✔ Scaffold next to the final image: Fig. 6 (Fluffy) shows both, and Candace said on 12/07 it is fine as it is.
- ✔ Partly written paragraphs (M1, M4, M6, M9) checked on 12/08: the paper has no half-written paragraph. What the plan called "partly in" is extra analysis that was left out (now under Future work), plus the rubric definitions, which are waiting on Candace.
- ✔ Gemini-versus-GPT caveat is in 4.5, in Rob's wording (12/08).
- ✔ Consistency check (12/08), on `Image Generation Tech Paper 2026-12-08b - finalchecks.docx`. Every number in the text was recomputed from the data files or matched to a figure's numbers file, and all agree: the pie shares, the phase costs, the retry rates and costs, the scaffold-to-illustration drop, the near-miss counts, 35.5% to 55.1%, the old-rubric 6.0%, 2.8% and 3.7%, all of Table 1 and its ratios, the design effect, 73.9% / 6.6% / 3.6% and the 46 points, the human-agent equation values, $1.42, and the 92 and 56. The 35 references are all cited. Three brackets remain: the rubric definitions, the 165 August runs, and other disclaimers.
- ✔ Formatting pass (12/08), mechanical only, no rewording: citations renumbered into order of first appearance (the ADK and Rensin references are now 25 and 26; n8n, the Gemini API and Cloud Run are 27 to 29); a space before every citation, "[6, 7]" and "[9–11]"; a missing full stop in 3.4; two double spaces; curly quotes on ‘Average of the five’; "previously-developed"; "N8N" to "n8n"; five ragged-right paragraphs in 4.1 and 4.2 justified; the reference list made uniform (no trailing full stops, "arXiv:" throughout, the Gemini Team entry put in the same form as the rest). Still 19 pages.
- ✔ The eight things the consistency check flagged are settled (12/08). Fixed in the final-checks copy: "of the cost of a run"; the models now read Gemini 3.1 Pro, 3.7 Flash and 3.5 Flash-Lite, with the same models for image analysis and Gemini 3 Pro Image for generation and image-to-image (from `config.js` and the run logs); the abstract says "some current examples, initial metrics for the current system, and some metrics from a prior iteration"; the two missing citations in the Introduction; seven typos. Rob reworded the cereal sentence himself. Left as they are, on Rob's call: "performance increase or cost savings" in 4.5, the $0.50 and $0.51 totals in Figs. 2 and 3, and the Introduction's "currently working on systematic evaluation", which is still true.
- ✔ The number-sourcing table for Candace is built (12/08): `notes/paper/Figure number sources 2026-12-08.xlsx`, four sheets (Read me, Numbers, Data sources, Figures). Rerun `figure_number_sources.py` after any figure is redrawn.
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
