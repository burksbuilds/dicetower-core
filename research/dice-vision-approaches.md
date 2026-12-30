# Vision approaches for reading polyhedral dice

Research for [issue #5](https://github.com/burksbuilds/dicetower-core/issues/5), informing [imagery input](https://github.com/burksbuilds/dicetower-core/issues/12) and [vision approach](https://github.com/burksbuilds/dicetower-core/issues/13). Compiled December 2026.

## Summary

- Published evidence is mostly hobby projects, student reports, and patents. Datasets, dice, and metrics differ, so figures from different sources are not directly comparable. None demonstrates the 99.9% per-die aspiration on a mixed set.
- In dieCamera and DiceTracker, locating dice or naming their type scores higher than reading values.
- The highest value accuracies (95–99.9%) are on pre-cropped dice or a single setup. End-to-end systems for varied dice report much lower figures.
- No measured accuracy was found for detecting Cocked Dice or stacked dice, or for reading pyramid d4 values.

## Approaches

Here "one-stage" means a single detector that outputs box, type, and value. "Two-stage" means locating dice, then classifying each crop. Either can use any detector family, such as [Faster R-CNN][frcnn], YOLO, or [RT-DETR][rtdetr].

**Classical.** Dice are isolated by background subtraction or color thresholding, then matched to reference faces with keypoints ([autodice][autodice], [dicehistogram][fickett]) or by searching rotations for the best pixel overlap ([Dicer][dicer]). One reference image per face can suffice. Dicer found SIFT/SURF unreliable on sparse numerals and names per-die tuning as a main challenge. dicehistogram processed thousands of single-die rolls with [manual tuning and labeling][frepo]. None publishes accuracy.

**One-stage.** [BeholDie][beholdie] trained YOLOv8 on 76 type-plus-value classes from about 4,000 labeled images of varied dice: mAP50 71.7%, precision 85%, recall 68%. [D20-IRL-detection][irl] runs a 20-class YOLOv8n for one setup on a Raspberry Pi and publishes no accuracy. A [Faster R-CNN project][artkor] (2,682 dice, d6–d12) reports reading several faces of one die, without numbers.

**Two-stage.** A [practitioner comparison][tds] on d6–d12 (about 400 images for the first model) got the full roll total right in 8 of 25 held-out images with one detector and 16 of 25 with a face detector plus classifier. Its classifier scored 97% on validation crops. [dieCamera][dc] offers a type detector followed by either a whole-crop classifier (41% on held-out crops) or a numeral detector plus classifier (55–88% by type, cross-validated). Its [dataset][dcd] has 587 trusted values across several rigs, and the authors call the comparison unsettled.

**Crop classifiers alone.** A [student study][wku] trained one CNN per type on about 16,000 pre-cropped [Kaggle images][kaggle], holding out every eighth: 99.8% (d6) down to 95.1% (d10) and 95.4% (d20). The images are video frames, so near-duplicates may straddle the split. A [single-d20 rig builder][fortuna] reports 99.67% after 25,000 hand-sorted images, with no test protocol.

**Hybrids.** [Dice Vault][vault], a phone app, chains a low-threshold D-FINE detector, a filtering classifier, a model predicting value and face corners, and a second classifier on the flattened face. It publishes no accuracy. [DiceTracker][tracker] predicts corners, solves 3D pose geometrically, and classifies orientation. On synthetic d6 scenes one of its models read 88.7% of resting dice, or 97.4% of the 84% it was confident about. It was never tested on photographs.

**OCR and general vision-language models.** In [one thesis][fmr], Tesseract failed to read dice, and a cloud OCR service often chose side faces. General vision-language models scored 42–75.5% on 200 [pip-dice summing tasks][vlm].

## Comparison

| Approach | Value-accuracy evidence | Data needs | Confidence output | Cost on a single-board computer |
| --- | --- | --- | --- | --- |
| Classical matching | 96–99.5% in dicetower-dev, one setup | One or more references per face, plus tuning | Similarity score and margin over runner-up | Unmeasured; grows with dice and templates |
| One-stage detector | 71.7% mAP50 on varied dice; 32% whole rolls in one small test | Boxes labeled per type-value class | One score per box | Fixed per frame, about 55–150 ms (nano, Pi 5) |
| Two-stage detector and classifier | 41–88% on mixed rigs; 64% whole rolls in the same small test | Boxes for type; labeled crops per value | Separate detection, type, and value scores | One detector pass plus a few ms per die |
| Classical locator and learned classifier | 99% on crops in dicetower-dev, type given | Labeled crops per value | Value scores only; missed dice carry none | Locator unmeasured, plus a few ms per die |
| Geometry-aware hybrid | About 89% on synthetic d6; none published for polyhedral dice | Keypoints or poses, often synthetic | Agreement between readers, geometric fit | Several model passes; unmeasured |
| Vision-language model | 42–75.5% on pip-dice sums | None for prompting | No per-die score by default | Unmeasured |

## Observations from dicetower-dev

Source: stacked pull requests ending at [#10][d10] ([commit 105c15c][dev]), using one top-down 2592×1944 camera, black felt, and one color-coded set with a tombstone d4. † marks figures recomputed here from committed files.

| Experiment | Observed | Conditions and limits |
| --- | --- | --- |
| Classical matcher, detection ([#5][d5]) | Counts matched on 97 of 100 images; 527 of 530 dice found | Given the expected counts, which rules out extra or unexpected dice. 30 stacked images unscored. 0% on 30 images of another set and lighting. |
| Classical matcher, value ([#5][d5]) | 99.3% of 700 dice | Staged groups of five identical values. Built from 70 reference images. |
| Brightness-blob locator with CNNs ([#3][d3]) | Counts matched on 71 of 100 images. On 16 seven-die rolls: 100 of 112 found, 90 of 100 values right | No expected counts given. Values scored by eye. CNNs trained on staged crops only. |
| Early CNNs on matcher crops ([#7][d7]) | Matcher 817/851 (96.0%), CNN 723/851 (85.0%) | Only dice the matcher found, using its type. Crop framing was new to the CNNs ([#6][d6]). 28 of 34 matcher errors fall in one four-minute capture†. Outside it: 774/780 and 674/780†. |
| CNNs retrained with roll crops ([metrics][fam]) | 99.0% over six rotations†, 99.7% unrotated†; d100 lowest at 95.4% | 1,617 crops, about 23 per value. 323 validation crops, 162 staged†. Split by crop, so 295 share a source image with training†. Same split chose the checkpoint. Type given. |
| YOLO11n detectors ([summary][ys]) | Counts matched on 86/92 images (any die) and 84/92 (per type) | Scored against matcher output on held-out images, 45 staged†. All six any-die mismatches are extra detections where the matcher found fewer dice than the filename lists†. No value reader attached. |

The matcher locates dice by per-type hue mask and distance transform, aligns each template with ORB keypoints, and scores pixel differences on the top and neighboring faces ([code][dcode]).

A separate [report][val] shows 99.8%. Its [script][vscript] splits all types together while [training][tcode] splits per type, so 234 of its 323 crops were in training†. No inference timings are recorded.

## Hard cases

- **Rotation.** Classical methods align explicitly. Learned ones commonly augment with rotations ([example][tds]). A dicetower-dev d6 CNN trained near two poses fell from 98% to 11% at 90° ([#3][d3]). Picking the most confident rotation was within 20° of the matcher's angle 17.8% of the time ([summary][ang]). A trained angle output had median error of 2–7°, or 24° on d12 ([metrics][fam]). Rotation-equivariant layers exist ([paper][gcnn]); no dice results were found. 6 versus 9 recurs as a failure ([Dicer][dicer], [dieCamera][dc]).
- **Touching dice.** Classical locators use distance transforms and watershed ([OpenCV][ws]). Touching pairs caused all detection misses in both dicetower-dev locators ([#3][d3], [#5][d5]). In detectors, overlap suppression can drop a neighbor ([Soft-NMS][snms]); rotated boxes ([OBB][obb]) and NMS-free heads ([YOLO26][y26]) are general remedies without dice measurements.
- **Cocked and stacked dice.** dicetower-dev has silhouette rules without recorded results ([code][iss]). On three d4s marked cocked, matcher scores were 0–0.06 and CNN scores about 1.0; on two unreadable crops from stacked-d6 images both exceeded 0.93† ([review][rev]). A [patent application][p2] describes checking die angle and stacking with no method or results. Estimated 3D pose ([DiceTracker][tracker]) exposes tilt.
- **Pyramid d4.** It has no top face. The value is the numeral repeated on all three visible faces, at the apex or base, or on some designs the hidden bottom face ([overview][d4]). dicehistogram [clustered d4 rolls][fd4] and Dice Vault [supports][vault2] the shape, both without figures. Dicer groups d4 with its hardest shapes, and the OCR thesis advises a non-pyramid d4. dicetower-dev excludes its pyramid d4 images ([notes][ds]).
- **Off-center dice and resolution.** Near the tray edge a side face can look like the top ([#7][d7], [Dicer][dicer]). dieCamera reports good reads near 270 px per die and poor near 140 px. Shrinking a 2592 px frame to 640 px leaves a 240 px die about 60 px wide†; tiled inference ([SAHI][sahi]) or cropping from the full frame preserves detail.

## Several images or viewpoints

- **Varied lighting.** A [patent][p1] captures one image per light direction and rerolls on disagreement. No results given.
- **Several cameras.** Aligning views on the top-face plane strengthens top-face marks and weakens side marks ([patent][p3]), and can recover marks lost to glare ([paper][mv]). Both concern pip dice. Mixed polyhedral dice have top faces at different heights.
- **From below.** A camera under glass sees the resting face ([Dicer][dicer]). Mapping it to the top value needs a known face layout.
- **Video.** Frame differencing detects settling ([example][baylor]); cross-checking frames is described in a [patent application][p2].

No measured gain was found for polyhedral dice. Each added image costs capture, compute, and storage.

## Confidence scores

- Classical similarity scores are absolute, so an unfamiliar die can score low everywhere ([Dicer][dicer]). They are hand-scaled. Of 851 dicetower-dev reads, 767 scored at least 0.8 with 3 wrong† ([review][rev]); the matcher's acceptance rule passed 778 with 1 wrong† ([labels][lab]).
- Softmax scores help rank errors ([baseline][ood]) but are often miscalibrated ([calibration][cal]), as are detector scores ([detector calibration][dcal]). The early dicetower-dev CNNs scored at least 0.99 on 383 reads with 20 wrong†, under crop shift. No calibration data exists for the retrained CNNs.
- Agreement between models ([ensembles][ens], [Dice Vault][vault]) adds a check at extra compute. In the review both readers gave the same wrong value 3 times in 851†.
- A die that is never detected produces no score.

## Data and compute

Ultralytics' generic advice is 1,500 images per class ([tips][tips]); the dice projects above mostly used fewer. A type detector trained only on renders reached mAP50 0.53 on real photos and at least 0.99 after adding real photos from the same collections ([report][syn]).

On a Raspberry Pi 5 at 640 px, excluding pre- and post-processing, generic YOLO26n takes 56–143 ms in optimized runtimes, YOLO11n 147 ms (ONNX), and YOLO26s 128–345 ms ([Ultralytics][pi]). An INT8 MobileNetV3-Small classifier takes about 2 ms at 224 px ([Arm][arm]). D20-IRL-detection claims about 50 ms on a Pi 4 without a method.

## Licenses

| Tool | License |
| --- | --- |
| [OpenCV](https://github.com/opencv/opencv), [Tesseract](https://github.com/tesseract-ocr/tesseract) | Apache-2.0 |
| [Ultralytics YOLO][ul] | AGPL-3.0 or paid. Ultralytics states this covers trained weights. |
| [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX), [RT-DETR](https://github.com/lyuwenyu/RT-DETR), [MMDetection](https://github.com/open-mmlab/mmdetection), [timm](https://github.com/huggingface/pytorch-image-models) | Apache-2.0 |
| [D-FINE](https://github.com/Peterande/D-FINE) | Apache-2.0; Objects365-pretrained weights may carry dataset terms |
| [RF-DETR](https://github.com/roboflow/rf-detr) | Apache-2.0 for most sizes; some under a Roboflow license |
| [torchvision](https://github.com/pytorch/vision) | BSD-3-Clause; pretrained weights may carry other terms |
| [autodice][autodice] / [dicehistogram][fickett] / [dieCamera models][dc] / dicetower-dev | WTFPL / CC BY-NC 4.0 / AGPL-3.0 / MIT |

## Implications for decisions

- **Imagery.** The measured polyhedral results use one still. Accepting several images leaves room for varied lighting or cameras and widens the input contract. Frame-difference settling needs a stream in whichever system owns it.
- **Approach.** A staged design lets the locator and value reader be replaced and measured separately, and keeps full-resolution crops. A single detector has one model and fixed cost. Classical matching needs the least data and relies on per-setup tuning. dicetower-dev's differing conditions prevent a ranking.
- **Output.** Which scores exist (per candidate, per stage, invalid pose) depends on the approach. A threshold inside the detector limits what later layers see.
- **Expected dice.** Used inside the search they narrow it and can hide extra dice. Compared afterward they expose misses. Passive Mode has none.
- **Setup.** Accuracy in these sources is tied to one rig, crop recipe, and dice set.
- **Licensing.** Ultralytics' stated terms bear on this repository's current MIT license.

## Remaining unknowns

- End-to-end accuracy of any approach on whole held-out rolls from the target setup.
- Whether retrained classifiers' confidence separates errors, Cocked Dice, and stacked dice.
- Value accuracy for pyramid versus tombstone d4s.
- Benefit of extra images or viewpoints for polyhedral dice.
- Latency of classical matching and full pipelines on target boards.
- How many labeled dice per value the target accuracy needs.

[frcnn]: https://arxiv.org/abs/1506.01497
[rtdetr]: https://arxiv.org/abs/2304.08069
[autodice]: https://github.com/Artefact2/autodice
[fickett]: https://www.markfickett.com/stuff/artPage.php?id=389
[fd4]: https://github.com/markfickett/dicehistogram/tree/master/data/151026d4chessexgeminicoppersteel
[frepo]: https://github.com/markfickett/dicehistogram
[dicer]: https://www.donationcoder.com/Software/Mouser/dicer/DicerC1.pdf
[beholdie]: https://engineering.usu.edu/ece/students/senior-projects/fall2024-spring2025/projects/beholdie-a-dice-reader
[irl]: https://github.com/rsandrini/D20-IRL-detection
[artkor]: https://github.com/Artkor1/Dice-Reader
[tds]: https://towardsdatascience.com/a-two-stage-stage-approach-to-counting-dice-values-with-tensorflow-and-pytorch-e5620e5fa0a3/
[dc]: https://huggingface.co/G-G-Games/diecamera-models
[dcd]: https://huggingface.co/datasets/G-G-Games/diecamera-dice
[wku]: https://digitalcommons.wku.edu/seas_faculty_pubs/5
[kaggle]: https://www.kaggle.com/datasets/ucffool/dice-d4-d6-d8-d10-d12-d20-images
[fortuna]: https://www.reddit.com/r/DnD/comments/luq56z/i_roll_d20_dice_1000_times_to_check_for_fairness/
[vault]: https://www.patreon.com/DiceVaultApp/posts/introducing-dice-151098936
[vault2]: https://dicevault.app/
[tracker]: https://github.com/zalo/DiceTracker
[fmr]: https://hdl.handle.net/2117/417098
[vlm]: https://arxiv.org/abs/2605.19538
[gcnn]: https://arxiv.org/abs/1602.02660
[ws]: https://docs.opencv.org/4.x/d3/db4/tutorial_py_watershed.html
[snms]: https://arxiv.org/abs/1704.04503
[obb]: https://docs.ultralytics.com/tasks/obb/
[y26]: https://docs.ultralytics.com/models/yolo26/
[d4]: https://en.wikipedia.org/wiki/Four-sided_die
[sahi]: https://arxiv.org/abs/2202.06934
[p1]: https://patents.google.com/patent/US8351701B2/en
[p2]: https://patents.google.com/patent/US20250384735A1/en
[p3]: https://patents.google.com/patent/US8724888B2/en
[mv]: https://doi.org/10.1109/icsmc.2012.6377835
[baylor]: https://github.com/BaylorRice/DiceReader
[ood]: https://arxiv.org/abs/1610.02136
[cal]: https://arxiv.org/abs/1706.04599
[dcal]: https://arxiv.org/abs/2004.13546
[ens]: https://arxiv.org/abs/1612.01474
[tips]: https://docs.ultralytics.com/yolov5/tutorials/tips-for-best-training-results/
[syn]: https://hksaperstein.github.io/projects/dice-detection/
[pi]: https://docs.ultralytics.com/guides/raspberry-pi/
[arm]: https://huggingface.co/Arm/mobilenet-v3-small-int8-xnnpack-executorch
[ul]: https://www.ultralytics.com/license
[d3]: https://github.com/burksbuilds/dicetower-dev/pull/3
[d5]: https://github.com/burksbuilds/dicetower-dev/pull/5
[d6]: https://github.com/burksbuilds/dicetower-dev/pull/6
[d7]: https://github.com/burksbuilds/dicetower-dev/pull/7
[d10]: https://github.com/burksbuilds/dicetower-dev/pull/10
[dev]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e
[fam]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/models_face_angle
[ys]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e/dice_yolo/results
[dcode]: https://github.com/burksbuilds/dicetower-dev/tree/105c15c79328798379ccccc542579978ab74a46e/DiceTowerVision
[val]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/models_face_angle/validation.json
[vscript]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/scripts/validate_face_angle_models.py
[tcode]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/src/dice_vision_ml/train_face_angle.py
[ang]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/labels/face_angles_summary.json
[lab]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/labels/face_angles.csv
[iss]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/src/dice_vision_ml/issues.py
[rev]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/review/face_review_completed.csv
[ds]: https://github.com/burksbuilds/dicetower-dev/blob/105c15c79328798379ccccc542579978ab74a46e/dice_vision_ml/docs/dataset.md
