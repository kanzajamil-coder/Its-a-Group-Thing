# It's a Group Thing

**A Two-Phase Experimental Study of the Influence of Collective Knowledge, Confidence, and Insight in Group Decision-Making Processes**

PhD thesis, Bangor University

This repository holds the anonymised data and the R scripts of the thesis. In two experiments, 685 participants in 217 groups of three or four answered 20 fluid-reasoning items, first alone (individual phase) and then as a group (group phase), and rated their confidence after every response.

## Contents

1. [What is in each folder](#1-what-is-in-each-folder)
2. [How to run the scripts](#2-how-to-run-the-scripts)
3. [What each script does](#3-what-each-script-does)
4. [What the code names mean](#4-what-the-code-names-mean)
5. [How to read a model](#5-how-to-read-a-model)
6. [All the models](#6-all-the-models)
7. [The allocation scripts](#7-the-allocation-scripts)
8. [The data files](#8-the-data-files)
9. [What cannot be rerun from this repository](#9-what-cannot-be-rerun-from-this-repository)

## 1. What is in each folder

- **Analysis scripts**: the five R scripts that give the results of the thesis.
- **Anonymised data**: the data of both experiments, with names, email addresses and every other identifying detail removed.
- **Experiment allocation scripts**: the scripts that placed participants in groups during the sessions of Experiment 2.

## 2. How to run the scripts

The analyses were run in R 4.4.2. Install the packages once:

```r
install.packages(c("dplyr", "tidyr", "lme4", "lmerTest", "effectsize", "e1071", "sandwich", "lmtest", "MASS"))
```

Keep the folders as they are, because the first script reads the data from the folder `Anonymised data`. Then, for each script:

1. Open it in RStudio.
2. Choose Session > Set Working Directory > To Source File Location.
3. Select everything and press Run. Every result appears in the Console.

Run the scripts in this order:

| Order | Script | Time |
|---|---|---|
| 1 | `00_data_setup.R` | a few seconds |
| 2 | `01_variables.R` | 6 to 9 minutes |
| 3 | `ch3.R` | 5 to 7 minutes |
| 4 | `ch4.R` | under 1 minute |
| 5 | `ch5.R` | about 2 minutes |

The first two scripts make a folder called `data`, which the later scripts read. The chapter scripts can be run in any order after that.

The comment above each result gives the value reported in the thesis, so the output can be checked by eye. The scripts do not draw the figures; they give the numbers that the figures show.

## 3. What each script does

### `00_data_setup.R`: data and functions

- Reads the anonymised data of both experiments and keeps the analysed participants.
- Scores every individual response and every group response against the answer key.
- Identifies the group response on each trial: the response entered most often by the group's members.
- Makes one table with one row per member and trial.
- Holds the functions that the other scripts use, including `auroc2()`, which computes insight.

### `01_variables.R`: Chapter 2 and Appendix X

- Computes the measures of the thesis: accuracy, confidence and insight, for members and for groups.
- Gives the numbers of Chapter 2: participants, exclusions, descriptive statistics, and the reliability of the measures (bootstrap, 6,000 resamples).
- Compares the measures by gender, age and education (reported in Appendices A and B).
- Gives the data checks of Appendix X.

### `ch3.R`: Chapter 3 and Appendix A (collective knowledge)

- Tests whether collective knowledge was a ceiling for group performance: binomial tests, and one-sample *t* tests against the 20% expected from guessing.
- Tests whether knowledge overlap and collective knowledge predicted group performance: linear regressions, compared with an analysis of variance.
- Compares the high and low collective-knowledge conditions of Experiment 2: Welch's *t* tests, linear regressions, and 5,000 random allocations.
- Tests whether guessing could explain the correct group responses on trials that no member had solved: 10,000 simulated runs.
- Compares the two experiments on trials that no member had solved and on trials that members had solved: Welch's *t* test, a chi-square test, and a logistic mixed-effects regression.
- Compares the two conditions on trials that no member had solved: a chi-square test and Welch's *t* test.
- Compares groups with their collective accuracy and with their best member: paired *t* tests.
- Gives the supplementary analyses of Appendix A, including 60 new runs of the allocation script.

### `ch4.R`: Chapter 4 and Appendix B (insight and group performance)

- Tests whether members were more confident on their correct trials: linear mixed-effects regressions.
- Correlates individual-phase insight with group-phase insight, and collective insight with group performance: Pearson correlations.
- Tests whether collective insight and collective confidence predicted group performance on each trial: logistic mixed-effects regressions.
- Tests how much of these relations ran through collective confidence and collective accuracy: mediation analyses with Monte Carlo confidence intervals from 20,000 draws.
- Tests whether adding collective insight improved the model: likelihood-ratio test.
- Gives the supplementary analyses of Appendix B.

### `ch5.R`: Chapter 5 and Appendix C (influence)

- Finds the conflict trials and computes each member's influence.
- Correlates influence with individual accuracy, individual confidence and insight: Pearson correlations, with an equivalence test for insight.
- Tests what was related to influence on incorrect trials, on correct trials and on all conflict trials: logistic mixed-effects regressions.
- Compares the member with the highest individual confidence with the most insightful member.
- Tests whether groups weighted individual confidence on the trial by insight: the insight-weighted confidence model, with an equivalence test.
- Gives the supplementary analyses of Appendix C.

## 4. What the code names mean

In the data, `Fluid 1` is Experiment 1 and `Fluid 2` is Experiment 2.

### How the names are built

Most names have two parts, such as `acc.it`. The part before the dot is what was measured:

- `acc` = accuracy: whether a response was correct (1) or incorrect (0), or the proportion of responses that were correct
- `confidence` = the confidence rating, from 1 (guessing) to 4 (very confident)
- `insight` = insight (AUROC2): how well confidence separates correct from incorrect responses

The first letter after the dot is the phase:

- `i` = individual phase
- `g` = group phase
- `b` = both phases together

The second letter is who or what the value belongs to:

- `t` = one trial
- `p` = one participant
- `g` = one group

So `acc.ip` is the accuracy (`acc`) of the individual phase (`i`) for one participant (`p`), which the thesis calls individual accuracy.

### Accuracy

| Code name | What it means in the thesis |
|---|---|
| `acc.it` | **Individual accuracy on the trial**: the member's individual response was correct (1) or incorrect (0) |
| `acc.ip` | **Individual accuracy**: the proportion of a member's individual responses that were correct |
| `acc.ig` | **Collective accuracy**: the mean individual accuracy of the group's members |
| `acc.gt` | **Group performance on the trial**: the group response was correct (1) or incorrect (0) |
| `acc.gg` | **Group performance**: the proportion of the group's group responses that were correct |
| `acc_without_item` | A member's individual accuracy over their other trials, without the trial being predicted |

### Confidence

| Code name | What it means in the thesis |
|---|---|
| `confidence.it` | **Individual confidence on the trial**: the member's rating of their individual response |
| `confidence.ip` | **Individual confidence**: the mean of a member's individual confidence ratings |
| `confidence.ig` | **Collective confidence**: the mean individual confidence of the group's members |
| `confidence.gt` | The member's rating of the group response, used to compute insight and in `model4.1` to `model4.4` |
| `confidence.gp` | The mean of a member's ratings of the group responses, used only in a data check of Chapter 2 |

### Insight

| Code name | What it means in the thesis |
|---|---|
| `insight.bp` | **Insight** of a member, from the individual responses and group responses together |
| `insight.ip` | **Individual-phase insight** of a member |
| `insight.gp` | **Group-phase insight** of a member |
| `insight.bg` | **Collective insight**: one score for the group, from all its members' trials in both phases |

### Knowledge

| Code name | What it means in the thesis |
|---|---|
| `CK` | **Collective knowledge**: the proportion of trials on which at least one member's individual response was correct |
| `CK.it` | Collective knowledge on the trial: at least one member was correct (1) or none was (0) |
| `overlap` | **Knowledge overlap**: the proportion of trials on which the most common individual response was correct; when members were evenly split, the proportion of members who were correct |
| `KO` | Knowledge overlap on one trial |
| `ncorrect` | The number of members whose individual response was correct on the trial (the members who had solved it) |
| `ncorrect3` | The same number, with three or more members counted as 3 |
| `sharedwrong` | Two or more members gave the same incorrect individual response on the trial (1) or not (0) |
| `best` | The accuracy of the group's best member, found on the other 19 trials so that the trial being scored is never used |
| `advantage` | Group performance minus the accuracy of the best member |

### Influence

| Code name | What it means in the thesis |
|---|---|
| `conflict` | **Conflict trial**: the member's individual response did not have majority support in the group, because half or more of the group gave a different individual response |
| `influence` | **Influence**: on a conflict trial, the group response matched the member's individual response (1) or did not (0); for a member, the proportion of their conflict trials on which it matched |
| `influence_correct` | Influence when the member's individual response was correct |
| `influence_incorrect` | Influence when the member's individual response was incorrect |
| `relative` | Whether the only correct member was less, equally or more confident on the trial than the most confident incorrect member |
| `consensus_response` | The incorrect consensus response became the group response (1), or the correct individual response did (0) |
| `correct_member`, `incorrect_member` | Which member gave the correct (or incorrect) individual response: the one with the highest individual confidence on the trial, or the most insightful one |
| `member` | The group's most confident member over all trials, or its most insightful member |
| `configuration` | How many members gave the member's individual response against how many gave the largest other response, e.g. `1v2` |

### Agreement between members

| Code name | What it means in the thesis |
|---|---|
| `position` | The position of the item in the session, from 0 (first item) to 1 (last item) |
| `correct_over_chance` | How much more often than chance two members both gave the correct individual response |
| `same_wrong_over_chance` | How much more often than chance two members gave the same incorrect individual response |

### Other names

| Code name | What it means in the thesis |
|---|---|
| `experiment` | `Fluid 1` = Experiment 1, `Fluid 2` = Experiment 2 |
| `teamid` | The group |
| `pid` | The participant |
| `trial` | The trial, 1 to 20 |
| `item` | The item (each experiment had its own 20 items); a random intercept in most of the mixed-effects regressions, and a predictor in `model5.2` and `modelC.7` to `modelC.9` |
| `phase` | Individual phase or group phase |
| `teamsize`, `groupsize` | The number of members in the group (3 or 4) |
| `condition` | `hi` = high collective-knowledge condition, `lo` = low collective-knowledge condition (Experiment 2) |
| `session` | Session 1 to 4 (Experiment 2) |
| `z_` | At the start of a name: the variable was standardised (z-scored) within each experiment |

### One thing to know about Chapter 4

The trial-level models of group performance in `ch4.R` have one row per group and trial, not one row per member. In those models the members' values on the trial are averaged:

- `z_acc.it` = **collective accuracy** on the trial (the proportion of members who were correct)
- `z_confidence.it` = **collective confidence** on the trial (the mean of the members' individual confidence ratings)
- `z_CK.it` = **collective knowledge** on the trial

In `ch5.R`, `acc.it` and `z_confidence.it` belong to one member: individual accuracy on the trial and individual confidence on the trial.

## 5. How to read a model

Example: `model4.5`, which is Model 1 of Chapter 4:

```r
acc.gt ~ z_insight.bg + z_confidence.it + experiment + (1 | teamid) + (1 | item)
```

- Left of `~` is what the model predicts: whether the group response was correct.
- Right of `~` are the predictors: collective insight, collective confidence and experiment.
- `(1 | teamid)` is a random intercept for group, and `(1 | item)` a random intercept for item, because trials of the same group or the same item are more alike.
- `a * b` means `a`, `b` and their interaction.
- `(1 + acc | pid)` is a random intercept and a random accuracy slope for each member.
- In `model4.1` to `model4.4`, `confidence` is a confidence rating from either phase, and `acc` is whether the response it belongs to was correct (1) or incorrect (0).
- `scale()` standardises a variable, and `factor()` treats a number as categories.

The four types of test are run with these functions:

| Type of test | R function | Used when |
|---|---|---|
| linear regression | `lm()` | the outcome is a score, one row per group |
| logistic regression | `glm()` | the outcome is 1 or 0 |
| linear mixed-effects regression | `lmer()` | the outcome is a score, with random effects |
| logistic mixed-effects regression | `glmer()` | the outcome is 1 or 0, with random effects |

In the output, `experimentFluid 2` is Experiment 2 compared with Experiment 1, and `conditionhi` is the high condition compared with the low condition. For the logistic models, `exp()` of a coefficient is the odds ratio (OR).

## 6. All the models

Models are numbered by chapter: `model3.1` is the first model of Chapter 3, and `modelB.1` is the first model of Appendix B.

### Chapter 3: Collective knowledge

**Knowledge Overlap and Collective Knowledge Each Predicted Group Performance** (Experiment 1, one row per group)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.1` | **Model 1 of Chapter 3.** Do knowledge overlap and collective knowledge predict group performance? | linear regression | `scale(acc.gg) ~ scale(overlap) + scale(CK)` |
| `model3.2` | **Model 2 of Chapter 3.** Does the relation of collective knowledge depend on knowledge overlap? Compared with Model 1 in an analysis of variance. | linear regression | `scale(acc.gg) ~ scale(overlap) * scale(CK)` |

**Experiment 2 Found No Significant Difference Between High and Low Knowledge Groups** (one row per group)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.3` | Do the high and low conditions differ in group performance, with session held constant? | linear regression | `acc.gg ~ condition + session` |
| `model3.4` | Does the difference between the conditions depend on the session? Compared with `model3.3` in an *F* test. | linear regression | `acc.gg ~ condition * session` |

**Groups Outperformed the Collective-Knowledge Ceiling in Experiment 2** (one row per group and trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.5` | On trials that a single member had solved, is the group response correct more often in one experiment than in the other? | logistic mixed-effects regression | `acc.gt ~ experiment + (1 \| teamid) + (1 \| item)` |

**Groups Were More Accurate Than Their Best Member in Both Experiments** (one row per group)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.6` | Does the advantage over the best member differ between the experiments? | linear regression | `advantage ~ experiment` |

### Appendix A: Supplementary analyses for Chapter 3

One row per group and trial.

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.7` | Group performance expected from the composition of the groups, Experiment 2: the number of members who had solved the trial, group size, and a shared incorrect individual response | logistic regression | `acc.gt ~ factor(ncorrect3) + factor(teamsize) + sharedwrong` |
| `model3.8` | The same model in Experiment 1 | logistic regression | `acc.gt ~ factor(ncorrect3) + factor(teamsize) + sharedwrong` |
| `model3.9` | Do the high and low conditions differ in how often the group response is correct? | logistic mixed-effects regression | `acc.gt ~ condition + (1 \| teamid) + (1 \| item)` |
| `model3.10` | `model3.9` with session as a fixed effect | logistic mixed-effects regression | `acc.gt ~ condition + session + (1 \| teamid) + (1 \| item)` |
| `model3.11` | `model3.9` with session as a random effect | logistic mixed-effects regression | `acc.gt ~ condition + (1 \| session) + (1 \| teamid) + (1 \| item)` |
| `model3.12` | Does the relation between the number of members who had solved the trial and a correct group response differ between the experiments? | logistic mixed-effects regression | `acc.gt ~ factor(ncorrect3) * experiment + factor(teamsize) + (1 \| teamid) + (1 \| item)` |
| `model3.13` | `model3.12` without the interaction, compared with it in a likelihood-ratio test | logistic mixed-effects regression | `acc.gt ~ factor(ncorrect3) + experiment + factor(teamsize) + (1 \| teamid) + (1 \| item)` |

**Gender, Age, and Education** (one row per member)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.14` | Does the difference in individual accuracy by education differ between the experiments? | linear mixed-effects regression | `acc.ip ~ education2 * experiment + (1 \| teamid)` |
| `model3.15` | `model3.14` without the interaction, compared with it in a likelihood-ratio test | linear mixed-effects regression | `acc.ip ~ education2 + experiment + (1 \| teamid)` |

**Groups and Their Best Member in Each Experiment** (one row per group)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model3.16` | Does the gain of the group over its collective accuracy differ between the experiments? | linear regression | `acc.gg - acc.ig ~ experiment` |

### Chapter 4: Insight and group performance

**Insight Measure Was Above Chance and Consistent Across Both Experiments** (one row per confidence rating)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model4.1` | Are members more confident on their correct than on their incorrect trials? Both experiments together | linear mixed-effects regression | `confidence ~ acc + phase + experiment + (1 + acc \| pid) + (1 \| item)` |
| `model4.2` | The same in Experiment 1 | linear mixed-effects regression | `confidence ~ acc + phase + (1 + acc \| pid) + (1 \| item)` |
| `model4.3` | The same in Experiment 2 | linear mixed-effects regression | `confidence ~ acc + phase + (1 + acc \| pid) + (1 \| item)` |
| `model4.4` | Does this difference in confidence differ between the experiments? | linear mixed-effects regression | `confidence ~ acc * experiment + phase + (1 + acc \| pid) + (1 \| item)` |

**Dunning–Kruger Effect: More Insightful Groups Were More Accurate** (one row per group and trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model4.5` | **Model 1 of Chapter 4.** Do collective insight and collective confidence predict group performance on each trial? | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + experiment + (1 \| teamid) + (1 \| item)` |

**Collective Accuracy Mediated Most of Confidence but Only a Third of Insight** (one row per group and trial)

The mediation analyses use two kinds of model. Path a is the relation of the predictor with the mediator, and path b is the relation of the mediator with group performance.

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model4.6` | Path a through collective confidence | linear mixed-effects regression | `z_confidence.it ~ z_insight.bg + z_acc.it + experiment + (1 \| teamid) + (1 \| item)` |
| `model4.7` | Path b and the direct effects of both mediation analyses | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + experiment + (1 \| teamid) + (1 \| item)` |
| `model4.8` | Paths a through collective accuracy | linear mixed-effects regression | `z_acc.it ~ z_insight.bg + z_confidence.it + experiment + (1 \| teamid) + (1 \| item)` |

**Insight Predicted Group Performance Beyond Collective Knowledge, Accuracy and Confidence** (one row per group and trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model4.13` | **Model 2 of Chapter 4.** Do collective confidence, collective accuracy and collective knowledge predict group performance on each trial? | logistic mixed-effects regression | `acc.gt ~ z_confidence.it + z_acc.it + z_CK.it + experiment + (1 \| teamid) + (1 \| item)` |
| `model4.14` | **Model 3 of Chapter 4.** Does collective insight predict group performance beyond the predictors of Model 2? Compared with Model 2 in a likelihood-ratio test. | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + z_CK.it + experiment + (1 \| teamid) + (1 \| item)` |
| `model4.14_no_outliers` | Model 3 without the three outlying groups | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + z_CK.it + experiment + (1 \| teamid) + (1 \| item)` |

### Appendix B: Supplementary analyses for Chapter 4

The models of Chapter 4 in each experiment (one row per group and trial).

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelB.1` | Model 1 in Experiment 1 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + (1 \| teamid) + (1 \| item)` |
| `modelB.2` | Model 1 in Experiment 2 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + (1 \| teamid) + (1 \| item)` |
| `modelB.3` | Model 3 in Experiment 1 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + z_CK.it + (1 \| teamid) + (1 \| item)` |
| `modelB.4` | Model 3 in Experiment 2 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + z_CK.it + (1 \| teamid) + (1 \| item)` |
| `modelB.5` | Model 2 in Experiment 1 | logistic mixed-effects regression | `acc.gt ~ z_confidence.it + z_acc.it + z_CK.it + (1 \| teamid) + (1 \| item)` |
| `modelB.6` | Model 2 in Experiment 2 | logistic mixed-effects regression | `acc.gt ~ z_confidence.it + z_acc.it + z_CK.it + (1 \| teamid) + (1 \| item)` |
| `modelB.7` | Path a through collective confidence, Experiment 1 | linear mixed-effects regression | `z_confidence.it ~ z_insight.bg + z_acc.it + (1 \| teamid) + (1 \| item)` |
| `modelB.8` | Path a through collective confidence, Experiment 2 | linear mixed-effects regression | `z_confidence.it ~ z_insight.bg + z_acc.it + (1 \| teamid) + (1 \| item)` |
| `model4.11` | Path b and the direct effects, Experiment 1 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + (1 \| teamid) + (1 \| item)` |
| `model4.12` | Path b and the direct effects, Experiment 2 | logistic mixed-effects regression | `acc.gt ~ z_insight.bg + z_confidence.it + z_acc.it + (1 \| teamid) + (1 \| item)` |

**Results in Each Experiment: tests of the differences between the experiments** (Table B1)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelB.9` | Model 1 with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `acc.gt ~ (z_insight.bg + z_confidence.it) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelB.10` | Model 2 with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `acc.gt ~ (z_confidence.it + z_acc.it + z_CK.it) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelB.11` | Model 3 with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `acc.gt ~ (z_insight.bg + z_confidence.it + z_acc.it + z_CK.it) * experiment + (1 \| teamid) + (1 \| item)` |

### Chapter 5: Influence

**A Confidently Correct Member Had More Influence Than Confidently Incorrect Members** (one row per group and trial, on trials that exactly one member had solved)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.1` | Is the group response correct more often when the correct member is more confident than the incorrect members? | logistic mixed-effects regression | `acc.gt ~ relative + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.2` | Is the group response correct less often when incorrect members gave the same incorrect individual response? Standard errors are clustered by group. | logistic regression | `acc.gt ~ sharedwrong + item` |
| `model5.3` | Does an incorrect consensus response become the group response more or less often than the correct individual response? | logistic mixed-effects regression | `consensus_response ~ 1 + (1 \| teamid) + (1 \| item)` |
| `model5.4` | The same in Experiment 1 | logistic mixed-effects regression | `consensus_response ~ 1 + (1 \| teamid) + (1 \| item)` |
| `model5.5` | The same in Experiment 2 | logistic mixed-effects regression | `consensus_response ~ 1 + (1 \| teamid) + (1 \| item)` |

**On Incorrect Trials, More Insightful Members Had Less Influence Than Confident Members**

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.7` | **Incorrect-trial model.** Is influence related to individual confidence on the trial, insight and individual accuracy? (one row per member and incorrect conflict trial) | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.8` | Does the incorrect individual response have more influence when it comes from the member with the highest individual confidence on the trial or from the most insightful member? (one row per group and trial) | logistic mixed-effects regression | `influence_incorrect ~ incorrect_member + experiment + (1 \| teamid)` |

**On Correct Trials, More Insightful Members Still Had Less Influence Than Confident Members**

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.9` | **Correct-trial model.** The same as the incorrect-trial model, on correct conflict trials | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.10` | The same as `model5.8`, for the correct individual response | logistic mixed-effects regression | `influence_correct ~ correct_member + experiment + (1 \| teamid)` |

**When Equally Confident, Insightful Members Still Did Not Have More Influence** (one row per member and correct conflict trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.11` | Does influence differ between the group's most confident and most insightful member? | logistic mixed-effects regression | `influence ~ member + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.12` | The same, with individual confidence on the trial held constant | logistic mixed-effects regression | `influence ~ member + z_confidence.it + experiment + (1 \| teamid) + (1 \| item)` |

**Groups Did Not Weight Individual Confidence on the Trial by Insight** (one row per member and conflict trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.13` | **Insight-weighted confidence model.** Is individual confidence on the trial related to influence more strongly for more insightful members? | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it * z_insight.bp + experiment + (1 \| teamid) + (1 \| item)` |

**Checks described in the Method** (one row per member and conflict trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.14` | Incorrect-trial model with configuration, group size and a random intercept for participant added | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + experiment + (1 \| teamid) + (1 \| item) + configuration + groupsize + (1 \| pid)` |
| `model5.15` | Correct-trial model with the same additions | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + experiment + (1 \| teamid) + (1 \| item) + configuration + groupsize + (1 \| pid)` |
| `model5.16` | Insight-weighted confidence model with the same additions | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it * z_insight.bp + experiment + (1 \| teamid) + (1 \| item) + configuration + groupsize + (1 \| pid)` |
| `model5.17` | Incorrect-trial model, with individual accuracy without the trial being predicted | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc_without_item + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.18` | Correct-trial model, with individual accuracy without the trial being predicted | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc_without_item + experiment + (1 \| teamid) + (1 \| item)` |
| `model5.19` | Insight-weighted confidence model, with individual accuracy without the trial being predicted | logistic mixed-effects regression | `influence ~ acc.it + z_acc_without_item + z_confidence.it * z_insight.bp + experiment + (1 \| teamid) + (1 \| item)` |

### Appendix C: Supplementary analyses for Chapter 5

**Results in Each Experiment**

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelC.1` | `model5.10` in Experiment 1 | logistic mixed-effects regression | `influence_correct ~ correct_member + (1 \| teamid)` |
| `modelC.2` | `model5.10` in Experiment 2 | logistic mixed-effects regression | `influence_correct ~ correct_member + (1 \| teamid)` |
| `modelC.3` | Influence on incorrect trials for each member, Experiment 1 (one row per member) | linear mixed-effects regression | `influence_incorrect ~ z_confidence.ip + z_insight.bp + z_acc.ip + (1 \| teamid)` |
| `modelC.4` | The same in Experiment 2 | linear mixed-effects regression | `influence_incorrect ~ z_confidence.ip + z_insight.bp + z_acc.ip + (1 \| teamid)` |
| `modelC.5` | Insight-weighted confidence model in Experiment 1 | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it * z_insight.bp + (1 \| teamid) + (1 \| item)` |
| `modelC.6` | Insight-weighted confidence model in Experiment 2 | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it * z_insight.bp + (1 \| teamid) + (1 \| item)` |
| `modelC.7` | Does the relation of a shared incorrect individual response with the group response differ between the experiments? | logistic regression | `acc.gt ~ sharedwrong * experiment + item` |
| `modelC.8` | `model5.2` in Experiment 1 | logistic regression | `acc.gt ~ sharedwrong + item` |
| `modelC.9` | `model5.2` in Experiment 2 | logistic regression | `acc.gt ~ sharedwrong + item` |
| `modelC.10` | `model5.1` in Experiment 1 | logistic mixed-effects regression | `acc.gt ~ relative + (1 \| teamid) + (1 \| item)` |
| `modelC.11` | `model5.1` in Experiment 2 | logistic mixed-effects regression | `acc.gt ~ relative + (1 \| teamid) + (1 \| item)` |
| `modelC.12` | Incorrect-trial model in Experiment 1 | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + (1 \| teamid) + (1 \| item)` |
| `modelC.13` | Incorrect-trial model in Experiment 2 | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + (1 \| teamid) + (1 \| item)` |
| `modelC.14` | Correct-trial model in Experiment 1 | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + (1 \| teamid) + (1 \| item)` |
| `modelC.15` | Correct-trial model in Experiment 2 | logistic mixed-effects regression | `influence ~ z_confidence.it + z_insight.bp + z_acc.ip + (1 \| teamid) + (1 \| item)` |

**Participant-Level Model of Influence on Incorrect Trials** (one row per member)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelC.16` | Is a member's influence on incorrect trials related to their individual confidence, insight and individual accuracy? Both experiments together | linear mixed-effects regression | `influence_incorrect ~ experiment + z_confidence.ip + z_insight.bp + z_acc.ip + (1 \| teamid)` |

**Agreement Over the Session** (one row per group and trial, Experiment 1)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelC.17` | Do members give the same correct individual response more often later in the session? | linear mixed-effects regression | `correct_over_chance ~ position + (1 \| teamid)` |
| `modelC.18` | Do members give the same incorrect individual response more often later in the session? | linear mixed-effects regression | `same_wrong_over_chance ~ position + (1 \| teamid)` |

**Individual Accuracy on the Trial and Influence** (one row per member and conflict trial)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `modelC.19` | How strongly is individual accuracy on the trial related to influence? | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it + z_insight.bp + experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.20` | The same in Experiment 1 | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it + z_insight.bp + (1 \| teamid) + (1 \| item)` |
| `modelC.21` | The same in Experiment 2 | logistic mixed-effects regression | `influence ~ acc.it + z_acc.ip + z_confidence.it + z_insight.bp + (1 \| teamid) + (1 \| item)` |
| `modelC.22` | Do the relations of individual accuracy, individual confidence on the trial and insight with influence depend on whether the individual response was correct? | logistic mixed-effects regression | `influence ~ acc.it * (z_acc.ip + z_confidence.it + z_insight.bp) + experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.23` | The same in Experiment 1 | logistic mixed-effects regression | `influence ~ acc.it * (z_acc.ip + z_confidence.it + z_insight.bp) + (1 \| teamid) + (1 \| item)` |
| `modelC.24` | The same in Experiment 2 | logistic mixed-effects regression | `influence ~ acc.it * (z_acc.ip + z_confidence.it + z_insight.bp) + (1 \| teamid) + (1 \| item)` |

**Results in Each Experiment: tests of the differences between the experiments** (Table C1)

| Model | What it tests | Type of test | Formula |
|---|---|---|---|
| `model5.6` | Does the result of `model5.3` (incorrect consensus response) differ between the experiments? | logistic mixed-effects regression | `consensus_response ~ experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.25` | `model5.10` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence_correct ~ correct_member * experiment + (1 \| teamid)` |
| `modelC.26` | `model5.1` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `acc.gt ~ relative * experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.27` | `model5.13` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence ~ (acc.it + z_acc.ip + z_confidence.it * z_insight.bp) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.28` | `model5.7` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence ~ (z_confidence.it + z_insight.bp + z_acc.ip) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.29` | `model5.9` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence ~ (z_confidence.it + z_insight.bp + z_acc.ip) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.30` | `modelC.16` with every predictor × experiment: do its relations differ between the experiments? | linear mixed-effects regression | `influence_incorrect ~ (z_confidence.ip + z_insight.bp + z_acc.ip) * experiment + (1 \| teamid)` |
| `modelC.31` | `modelC.19` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence ~ (acc.it + z_acc.ip + z_confidence.it + z_insight.bp) * experiment + (1 \| teamid) + (1 \| item)` |
| `modelC.32` | `modelC.22` with every predictor × experiment: do its relations differ between the experiments? | logistic mixed-effects regression | `influence ~ acc.it * (z_acc.ip + z_confidence.it + z_insight.bp) * experiment + (1 \| teamid) + (1 \| item)` |

## 7. The allocation scripts

These scripts placed the participants of Experiment 2 in groups during each session, between the individual phase and the group phase (Chapter 3, Group-Allocation Algorithm). They are here to show how the groups were formed.

- **Original scripts**: the version used in Session 1.
- **Updated Scripts**: the version used in Sessions 2 to 4. It keeps only completed entries, can keep only one session date, sets a random seed, and numbers the groups in random order.

Each version has two files:

- **Step 1** holds the functions: reading the response file, scoring a group, and searching for the groups.
- **Step 2** runs the allocation:
  1. It sorts the participants by individual accuracy and places them alternately in the low and the high pool.
  2. It swaps two participants at random, 6,000 times in each pool, and keeps a swap when it raises (high pool) or lowers (low pool) the group score.
  3. It gives and saves the final groups.

| Function | What it does |
|---|---|
| `calc_CK()` | scores collective knowledge on each trial |
| `calc_consensus()` | scores knowledge overlap on each trial |
| `objective_function()` | gives the group score: collective knowledge and knowledge overlap, weighted equally |
| `init_teams()` | makes the starting groups of three, and adds any remaining participants as fourth members |
| `iterative_improvement()` | runs the search: swaps participants and keeps the better groups |

As Chapter 3 reports, the collective-knowledge part of the score read the wrong columns; the knowledge-overlap part read the correct ones. The scripts are kept as they were used, except that lines with old file paths were removed, and `ch3.R` tests what difference this made.

## 8. The data files

Participants are identified only by codes. Excluded records are kept, with the reason for the exclusion.

**`anonymised_fluid1.RData`** (Experiment 1)

- `fluid1`: one row per record. `Q3.1` is the individual response to item 3 and `Q3.2` the group response; `.conf` at the end is the confidence rating of that response.
- `fluid1_key`: the correct option of each item (column `B`).

**`anonymised_fluid2.RData`** (Experiment 2)

- `fluid2_individual`: one row per record of the individual phase. `Q3_response` is the response to item 3 and `Q3_confidence` its confidence rating.
- `fluid2_group`: the same for the group phase.
- `sessions`: the allocation of members to groups. `global_t` is the allocated group and `predicted` the condition (`hi` or `lo`).

In `fluid1`, the columns `criteria` and `reason` show which records were excluded or corrected and why. In `fluid2_individual` and `fluid2_group`, these columns are `criteria` and `reasoning`.

## 9. What cannot be rerun from this repository

- Five rows of Table X1 compare the data with the original files, which hold names and email addresses and are not shared. `01_variables.R` names these rows in a comment.
- The allocation scripts read the original response files of each session, which are not shared for the same reason.
