# Measuring and reaching very high dice-reading accuracy

Research for [issue #6](https://github.com/burksbuilds/dicetower-core/issues/6), informing [how accuracy is measured](https://github.com/burksbuilds/dicetower-core/issues/11). Compiled December 2026. The [draft overview][ov] aspires to at least 99.9% of dice confidently and correctly interpreted and at most 0.01% confidently and incorrectly interpreted.

## Summary

- Demonstrating a failure rate at 95% confidence takes at least about 3 ÷ rate independent test dice with zero failures: 2,995 for 0.1% and 29,956 for 0.01%. Passing reliably takes several times more.
- Even if all roughly 1,600 existing die images were independent test dice, the tightest bound would be about 0.19%.
- Thresholds can carry statistical guarantees, which need held-out data of similar size and matching conditions.
- Synthetic images have good evidence as training data and weak evidence as a substitute for real test data.
- No source found demonstrates 99.9% end-to-end accuracy on mixed polyhedral dice.

## What is counted

The goals leave at most 0.1% of dice for Unreadable Dice, confident errors, and misses combined. Selective-classification literature usually reports coverage (share accepted) and risk (errors among accepted dice) ([Geifman & El-Yaniv][sgr]). The overview's wording uses all dice as the denominator. The two nearly coincide at 99.9% coverage and diverge at lower coverage.

Open definitions include how missed dice, phantom detections, wrong types, and Cocked Dice are scored. [DiceTracker][tracker] shows one layout: detection rate, accuracy on all dice, accuracy when confident with the share covered, false positives per image, and slices by size and occlusion.

Per-die rates compound. With independent dice at 99.9%, a seven-die roll is fully correct 99.3% of the time and a twenty-die roll 98.0%.

## Sample sizes and confidence intervals

The common symmetric interval is unreliable with few failures and has zero width with none. [NIST][nist] gives the Wilson and exact (Clopper-Pearson) alternatives. The exact interval covers the true rate at least as often as stated ([NIST TN 2119][tn]). For example, 3 failures in 3,000 dice (0.1%) gives a two-sided 95% exact interval of 0.02% to 0.29%.

Below are the independent test dice needed for a one-sided 95% exact upper bound at or below each target, computed here from the binomial distribution. Columns headed by a failure count fix the allowed failures. The last two give the smallest plan (dice / allowed failures) that a better-than-target system passes at least 80% of the time.

| Target failure rate | Equivalent accuracy | 0 failures | ≤1 | ≤2 | ≤5 | True rate ½ target | True rate ¼ target |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1% | 99% | 299 | 473 | 628 | 1,049 | 1,941 / 12 | 773 / 3 |
| 0.5% | 99.5% | 598 | 947 | 1,258 | 2,100 | 3,885 / 12 | 1,549 / 3 |
| 0.1% | 99.9% | 2,995 | 4,742 | 6,294 | 10,511 | 19,439 / 12 | 7,752 / 3 |
| 0.05% | 99.95% | 5,990 | 9,486 | 12,590 | 21,024 | 38,882 / 12 | 15,505 / 3 |
| 0.01% | 99.99% | 29,956 | 47,437 | 62,956 | 105,128 | 194,422 / 12 | 77,535 / 3 |

- A system exactly at the target passes any of these plans at most 5% of the time. One at half the target passes the zero-failure plan only 22% of the time.
- For 0.1% with zero failures, 90% confidence needs 2,302 dice and a two-sided 95% interval needs 3,688.
- With zero failures, 320 dice bound the rate at 0.93%, 850 at 0.35%, and 1,600 at 0.19%.
- Counts apply per claim: 0.1% for each of seven types needs at least 20,965 dice.
- **Clustering.** Dice sharing a roll or capture session may fail together. The sample grows by about 1 + (m − 1)ρ for groups of m with within-group correlation ρ ([Hund et al.][hund]). Cluster-adjusted standard errors handle this in reporting ([Miller][miller]).
- **Stopping.** Extending a fixed test after seeing results undermines its guarantees. Sequential tests allow early stopping ([Snyder et al.][step], [Howard et al.][cs]).
- **Comparing models.** McNemar's test uses only dice where exactly one of two models is right ([Dietterich][diet]). An exact two-sided 5% version needs at least six such dice, all favoring one model. Showing that a model "matches" needs a stated tolerance.
- **Collection.** A hobby servo rig photographed one die about 790 times an hour ([Fickett][fickett]). Another automated roller produced dependent consecutive rolls until it rolled twice per photo ([Campbell & Wimsatt][wku2]).

## Confidence calibration and reject thresholds

- Modern networks are often miscalibrated. Temperature scaling fits one parameter on validation data without changing predictions ([Guo et al.][guo]). Detector scores can also be calibrated by image position and box size ([Küppers et al.][kup]).
- A single threshold needs only a good ranking of correct above incorrect reads ([Geifman & El-Yaniv][sgr]). Calibration gives thresholds a consistent meaning across games and models.
- Expected calibration error depends on binning choices, which can reorder methods ([Nixon et al.][nixon]). A risk-coverage curve shows the trade-off directly.
- Selection with Guaranteed Risk ([Geifman & El-Yaniv][sgr]) and Learn then Test ([Angelopoulos et al.][ltt]) pick a threshold on held-out data so that error among accepted predictions stays below a target with stated probability. Both use exact binomial bounds on accepted samples and correct for trying several thresholds, so the counts above are a floor.
- Conformal prediction yields sets containing the true value with a chosen probability, averaged over all inputs ([Angelopoulos & Bates][conf]).
- These guarantees assume independent samples from one distribution. Under shift, post-hoc calibration degrades and ensembles hold up best ([Ovadia et al.][ovadia]).

## Leakage-free splits

[Kapoor & Narayanan][kapoor] catalog leakage including duplicates, dependent training and test samples, temporal leakage, and a test set unrepresentative of the claimed use. Grouped splits keep dependent samples together ([scikit-learn][sk]). Near-duplicates across splits inflated license-plate recognition scores and changed model rankings ([Laroca et al.][laroca]).

For dice, candidate grouping units run from one image, to one undisturbed arrangement (repeated frames, nudges in Passive Mode), to one capture session, to one physical setup. Wider groups test broader claims with fewer groups. Derived images belong with their sources. Reusing the same physical dice fits a claim limited to that set.

Repeated adaptive use of a test set can overfit it; the Ladder releases a new score only after a meaningful improvement ([Blum & Hardt][ladder]). Freshly collected CIFAR-10 and ImageNet test sets lowered accuracy 3–15%, which the authors attribute to harder images ([Recht et al.][recht]).

Label errors matter at this scale. Ten common benchmarks averaged at least 3.3% test-label errors ([Northcutt et al.][north]). One wrong label per 1,000 dice equals the whole 0.1% budget.

## Observations from dicetower-dev

† marks figures recomputed here from committed files ([commit 105c15c][dev]).

- **Staged versus real.** Early CNNs scored 92.5–100% on rotated validation crops from staged photos. On 16 real rolls the pipeline found 100 of 112 dice and read 90 ([#3][d3]).
- **Clustering.** A classical matcher misread 34 of 851 reviewed roll crops ([#7][d7]). 28 of those errors came from 71 crops captured within about three minutes† ([review][rev]).
- **Scores.** The matcher's acceptance rule passed 778 of 851 with one error† ([labels][lab]). Early CNNs, on unfamiliar crop framing ([#6][d6]), scored at least 0.99 on 383 crops with 20 wrong†. Three d4s marked cocked scored about 1.0 with the CNNs†.
- **Agreement.** Where both readers agreed with scores of at least 0.8, one of 590 was wrong† (two-sided 95% interval up to 0.94%).
- **Selection.** The review covers only dice the matcher found. Ten crops without a value were dropped from training ([#8][d8]).
- **Splits.** Retrained CNNs reached 99.0% over rotated views of 323 validation crops† ([metrics][fam]). Splitting by crop left 295 sharing a source image with training, and the same crops chose the checkpoint†. A separate [report][val] of 99.8% rebuilt a different split, putting 234 of its 323 crops in training†.

## Synthetic and simulated images

| Use | Evidence | Limits |
| --- | --- | --- |
| Pasting real cutouts into scenes | Combined with real images, over 21% relative gain in instance detection ([Dwibedi et al.][cut]) | Pasting artifacts hurt unless handled. Reuses existing appearances. dicetower-dev built a compositor; no results recorded. |
| Rendered scenes for training | Randomized renders plus real fine-tuning beat real data alone on KITTI cars ([Tremblay et al.][trem]). Simulation cut real grasping samples by up to 50× ([Bousmalis et al.][grasp]) | Purely synthetic training often transfers poorly ([Bousmalis et al.][grasp]). Requires modeling the dice. |
| Rendered dice | A type detector scored mAP50 0.984 synthetic and 0.532 real, then at least 0.989 per class with real photos added ([Saperstein][syn]). Another project reports F1 1.0 synthetic and 0.97–0.99 real ([DICE][vos]) | Informal. The first tested mostly close-ups from the same collections; the second omits test size. |
| Comparing models in simulation | Correlation with reality rose from 0.18 to 0.84 after tuning ([Kadian et al.][kad]). SIMPLER found strong correlation ([Li et al.][simpler]) | Robot tasks; validity checked against real trials. |
| Probing rare cases | Generated tests can estimate subgroup and shift performance ([van Breugel et al.][s3]) | Absolute estimates may be inaccurate. Robustness to synthetic perturbations often failed to transfer to natural shifts ([Taori et al.][taori]). |
| Stretching labeled data | AutoEval mixes model-labeled real inputs with human labels, raising effective sample size up to 50% in GPT-4 experiments ([Boyeau et al.][auto]) | Needs real inputs; uses asymptotic intervals. |

No source found supports counting simulated dice toward a confidence bound on real accuracy.

## Techniques for reaching high accuracy

| Technique | Evidence | Cost or limit |
| --- | --- | --- |
| Reject low-confidence reads | 2% top-5 ImageNet error guaranteed at about 60% coverage ([Geifman & El-Yaniv][sgr]) | Each rejection counts against the 99.9% goal. |
| More, broader real data | Error often falls as a power law with data ([Hestness et al.][hest]). Larger, more diverse data was the main aid under natural shift ([Taori et al.][taori]) | Collection and labeling. |
| Ensembles | Better uncertainty ([Lakshminarayanan et al.][ens]); about five members may suffice ([Ovadia et al.][ovadia]) | Multiplies compute. Shared errors remain. |
| Test-time augmentation | Fewer overconfident errors in medical segmentation ([Wang et al.][tta]) | Several passes per die. |
| Training to abstain or rank confidence | Gains on image benchmarks ([Liu et al.][gamb], [Moon et al.][crl]) | No dice evidence found. |
| Exposure to invalid inputs | Outlier exposure improves anomaly detection ([Hendrycks et al.][oe]) | Needs examples such as Cocked Dice. |
| Focus on weak groups | Group DRO raised worst-group accuracy 10–40 points ([Sagawa et al.][dro]) | Needs group labels. |
| Redundant capture | Patents describe rerolling when reads under different lights disagree ([US 8351701][p1]) and combining viewpoints ([US 8724888][p3]) | Pip dice; no measured gain given. |
| Controlled capture | One rig aimed LEDs away from the camera to limit glare and used a long lens to limit distortion ([Fickett][fickett]) | Constrains hardware. |

## Implications for decisions

- **Acceptance bar.** A point estimate, a bound at the target, or a bound at a looser interim target trade evidence strength against data.
- **Metrics.** The denominator and scoring of missed, extra, and Cocked Dice determine what labels record. Per-type and per-roll figures expose what pooling hides.
- **Thresholds.** With thresholds in Game rules, evaluation could report a risk-coverage curve, reference thresholds, or both. Guarantees cover only validated thresholds. Calibration parameters need a home.
- **Test set.** Session-based holdouts need session and setup identifiers on records. Stored split assignments prevent recomputation mismatches. Refreshing limits reuse.
- **Promotion.** "Beats or matches" can mean a raw comparison, a significance test, or a non-inferiority margin. Rare errors leave paired tests little signal.
- **Labeling.** Reviewing only disagreements misses shared errors. Active testing corrects selective labeling ([Kossen et al.][active]). Player corrections capture only noticed errors.
- **Synthetic data.** Options are none, training only, or also separately reported stress tests.
- **Build order.** Automated rolling eases large collections; the proposed order puts Dice Roller support last.

## Remaining unknowns

- How strongly errors cluster within rolls and sessions on the target setup.
- How many of the existing images are independent real rolls, and whether any remain unseen by earlier models.
- The achievable human labeling error rate and labeling speed.
- Natural frequency of Cocked Dice and other invalid states.
- Whether confidence from retrained models separates errors well enough for useful rejection.
- How much rendered dice images help in one fixed setup.
- How far accuracy falls on a second build of the same design.

[ov]: https://github.com/burksbuilds/dicetower-core/blob/ed69dc5543309758ddf0852cefa95b709105ce1e/docs/overview.md
[sgr]: https://arxiv.org/abs/1705.08500
[tracker]: https://github.com/zalo/DiceTracker
[nist]: https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm
[tn]: https://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.2119.pdf
[hund]: https://doi.org/10.1371/journal.pone.0129564
[miller]: https://arxiv.org/abs/2411.00640
[step]: https://arxiv.org/abs/2503.10966
[cs]: https://arxiv.org/abs/1810.08240
[diet]: https://doi.org/10.1162/089976698300017197
[fickett]: https://www.markfickett.com/stuff/artPage.cgi?id=389
[wku2]: https://digitalcommons.wku.edu/seas_faculty_pubs/7
[guo]: https://arxiv.org/abs/1706.04599
[kup]: https://arxiv.org/abs/2004.13546
[nixon]: https://arxiv.org/abs/1904.01685
[ltt]: https://arxiv.org/abs/2110.01052
[conf]: https://arxiv.org/abs/2107.07511
[ovadia]: https://arxiv.org/abs/1906.02530
[kapoor]: https://arxiv.org/abs/2207.07048
[sk]: https://scikit-learn.org/stable/modules/cross_validation.html
[laroca]: https://arxiv.org/abs/2304.04653
[ladder]: https://arxiv.org/abs/1502.04585
[recht]: https://arxiv.org/abs/1902.10811
[north]: https://arxiv.org/abs/2103.14749
[dev]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e
[d3]: https://github.com/burksbuilds/dicetower-dev/pull/3
[d6]: https://github.com/burksbuilds/dicetower-dev/pull/6
[d7]: https://github.com/burksbuilds/dicetower-dev/pull/7
[d8]: https://github.com/burksbuilds/dicetower-dev/pull/8
[rev]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/review/face_review_completed.csv
[lab]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/labels/face_angles.csv
[fam]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/models_face_angle
[val]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/models_face_angle/validation.json
[cut]: https://arxiv.org/abs/1708.01642
[trem]: https://arxiv.org/abs/1804.06516
[grasp]: https://arxiv.org/abs/1709.07857
[syn]: https://hksaperstein.github.io/projects/dice-detection/
[vos]: https://github.com/Vosatorp/DICE
[kad]: https://arxiv.org/abs/1912.06321
[simpler]: https://arxiv.org/abs/2405.05941
[s3]: https://arxiv.org/abs/2310.16524
[taori]: https://arxiv.org/abs/2007.00644
[auto]: https://arxiv.org/abs/2403.07008
[hest]: https://arxiv.org/abs/1712.00409
[ens]: https://arxiv.org/abs/1612.01474
[tta]: https://arxiv.org/abs/1807.07356
[gamb]: https://arxiv.org/abs/1907.00208
[crl]: https://arxiv.org/abs/2007.01458
[oe]: https://arxiv.org/abs/1812.04606
[dro]: https://arxiv.org/abs/1911.08731
[p1]: https://patents.google.com/patent/US8351701B2/en
[p3]: https://patents.google.com/patent/US8724888B2/en
[active]: https://arxiv.org/abs/2103.05331
