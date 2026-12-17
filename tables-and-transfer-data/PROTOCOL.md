# TransDet-Offroad: protocol (written 2026-12-15, before any full training run)

## Question
On the TerraFlow-Det off-road obstacle benchmark (RUGD boxes from masks, 9 classes), which
transformer detector is best when every model gets the same budget, and does our model
(TerraDETR) beat all of them?

## Data (identical to TerraFlow-Det)
- RUGD: Kaggle `arbazdevhive/rugd-dataset` + `arbazdevhive/rugd-mask`. Boxes from masks:
  connected parts per object class, area >= 120 px, both sides >= 8 px. Classes: pole, vehicle,
  object, log, bicycle, person, sign, rock, picnic-table. Expected counts: 7436 frames,
  5229 with boxes, 16463 boxes (smoke test checks this).
- Splits: 14 familiar scenes, per scene in frame order 70 % train / 10 % validation / 20 %
  calibration (3171 / 454 / 913); 4 unseen scenes park-8, trail-14, trail-15, village (691).
- Transfer: RELLIS-3D (Kaggle mirror `aryashekhar13/rellis-3d-offroad-nav-mirror`, official
  lists) and GOOSE (goose-dataset.de 2D zips), boxes by TerraFlow-Det's transfer rules.

## Models (10, all transformers, public COCO-trained checkpoints)
DETR-R50, DAB-DETR-R50, YOLOS-S, YOLOS-B, Grounding-DINO-T, RF-DETR-Base, RT-DETR-R50,
RT-DETRv2-R50, D-FINE-L, TerraDETR (ours).
(Changed before any main run, see Deviations 1.)

TerraDETR = D-FINE-L plus four parts, fixed now:
1. TCM, terrain-context modulation: pooled multi-scale encoder features -> terrain code z;
   z predicts the frame's dominant ground type (cross-entropy, weight 0.2, as in TerraFlow-Det)
   and scales/shifts every encoder level (FiLM, zero-initialised).
2. RFS, repeat-factor sampling (t = 0.1) for rare classes, same number of iterations per epoch.
3. SSA, scene-shift augmentation: brightness/contrast/colour jitter (p 0.8) and random
   scale-crop (p 0.5).
4. EMA of weights (decay 0.999, warm-up 1000 steps); EMA weights are evaluated.

## Same budget for every model
448 x 448 input; batch 8; AdamW, weight decay 1e-4; backbone LR x0.1; 200 warm-up steps then
cosine; gradient clip 0.1; fp16 autocast; horizontal flip p 0.5. LR grid {5e-5, 1e-4, 2e-4},
4 epochs each, choose best validation AP50 (tie -> lower LR). Final: 16 epochs, patience 4,
best epoch by validation AP50. Seeds 0, 1, 2 at the chosen LR. One T4 GPU per run.
Inference: each model's own Hugging Face post-processing, score >= 0.01, top 100, no extra NMS.

## Metrics
Primary: AP50 with TerraFlow-Det's evaluator (VOC all-point, IoU 0.5, mean over classes with
ground truth) on (a) calibration split = familiar held-out (never used for any choice) and
(b) unseen scenes. Also reported on validation (used for selection, so optimistic).
Secondary: COCO mAP50-95 (pycocotools), recall and precision at score 0.3, per class, per
unseen scene, per terrain, FPS on T4, parameters, transfer AP50, conformal miss-rate control.

## Pass / fail for "TerraDETR is state of the art"
PASS if TerraDETR's 3-seed mean AP50 is higher than every baseline's 3-seed mean on BOTH the
familiar held-out split and the unseen scenes. Reported separately: whether it also beats
TerraFlow-Det's published numbers (41.9 familiar validation / 31.5 unseen).
If only one of the two holds, the result is reported as partial. Anything chosen after
seeing results is labelled post hoc.

## Controls
- D-FINE-L baseline = TerraDETR without its four parts (same weights, same budget).
- Ablations: remove TCM, remove RFS, remove SSA (one run each, seed 0); remove EMA (same run,
  raw weights).
- Flip test-time augmentation is applied to ALL models as a separate table, not to the headline.

## Compute rules
Kaggle free tier, two Kaggle accounts, at most 20 GPU hours each, at most
2 GPU notebooks running at a time in total (one per account), T4 x2 per notebook.

## Deviations (written before seeing any main result)
1. Model set changed after smoke tests, before main runs. Conditional-DETR-R50 was swapped
   at the user's request (too many ResNet-50 models). Deformable-DETR and Deformable-DETR
   two-stage were dropped: in fp16 their matching cost became non-finite ("invalid numeric
   entries"), and in fp32 they ran out of memory at batch 8 on a T4. Replacements: YOLOS-B
   (DeiT-B ViT backbone), Grounding-DINO-T (Swin-T backbone), RF-DETR-Base (DINOv2 ViT).
2. Grounding-DINO-T does not fit batch 8 on a T4. It uses 2 chunks of 4 images with summed
   gradients, so each optimiser step still sees 8 images (same budget). Its text prompt is
   the 9 class names; boxes are scored by the best phrase token. Evaluation batch 4.
3. RF-DETR uses the rfdetr package (not Hugging Face) with its own loss and post-processing. Its matcher
   uses scipy's exact Hungarian solver because the optional torch_linear_assignment package is missing.
4. Grounding-DINO and RF-DETR were pre-trained on more data than COCO (Objects365 and
   grounding data). This is reported next to their results.
5. Wave 1A (account 1) ran an earlier code version: no gradient chunking, no skip of
   non-finite steps. For its six models this is the same computation.
6. All models compute the loss in fp32 (forward in fp16), added after the Deformable failure.
7. POST HOC (decided 2026-12-15 after wave-1 seed-0 results, by the user, in two steps):
   the pre-registered TerraDETR (D-FINE-L base) scored val 39.7 / familiar 28.9 / unseen 23.5 AP50,
   far below the best baselines. Step 1 rebuilt it on RT-DETR-R50 (never run); step 2, once wave 1B
   finished, chose RF-DETR-B instead, the best model on validation (the selection split):
   val 53.6 / familiar 39.5 / unseen 35.0 (RT-DETR-R50: 47.1 / 35.8 / 36.6).
   Headline "ours" = TerraDETR on RF-DETR-B with the same four parts, same settings, same budget
   (own LR grid, 3 seeds, 3 ablations). The model count stays 10. The pre-registered D-FINE-L version
   is still reported in full (3 seeds, ablations) as an extra row, and the PASS rule is evaluated for
   BOTH versions. Any win of the RF-DETR version must be read with this in mind: its base was chosen
   after seeing results (validation numbers, but the test numbers were visible too).
   Also fixed before any ablation ran: "-TCM" now removes the TCM module itself, not only its loss.
8. Transfer (RELLIS-3D, GOOSE): every model starts from its own RUGD seed-0 checkpoint and is
   fine-tuned 6 epochs at its RUGD learning rate, best epoch by transfer validation AP50.
   TerraFlow-Det used an LR search and up to 16 epochs, so our transfer budget is smaller.
   RELLIS mean is also reported without building, log, fence, as TerraFlow-Det did.
9. POST HOC, third change of "ours" (user request 2026-12-15 evening, after the wave-1 results and
   while wave 2 was running; written before any TerraVelo run): headline "ours" becomes
   **TerraVelo-DETR** = TerraDETR-RF (RF-DETR-B + TCM + RFS + SSA + EMA) plus two new parts, fixed now:
   a. Velocity loss (training only). For every ground-truth box, 4 noisy copies (each copy its own
      self-attention group, so copies cannot see each other). Start box x0 = g + noise (centre noise
      0.5 x box size, log-size noise 0.5), t ~ U(0, 0.95), x_t = (1-t) x0 + t g in (cx, cy, log w, log h).
      The model's own decoder (same weights, second pass over the same memory) reads these queries;
      query content = learned vector + time embedding + terrain code (TCM). A small MLP reads the
      velocity g - x0 from every decoder layer. Loss = 5 L1(velocity) + 2 (1 - GIoU(endpoint, g)),
      weight 1, averaged over the 3 decoder layers.
   b. Hybrid flow steps (test time). The one-shot DETR boxes are taken as the flow state at t = 0.5 and
      moved by 2 Euler steps of the velocity field to t = 1. Scores and classes are unchanged.
      K in {0, 2} is chosen on the validation split (tie -> 0); the other K is reported as an ablation.
   Budget: same 16 epochs, patience 4, batch 8, 448 px. No LR search of its own: it uses the base
   RF-DETR-B's chosen LR (2e-4), which is not in its favour. Training time per step is higher
   (one extra decoder pass); test-time cost is reported in the efficiency table with K = 2.
   Seeds 0, 1, 2; transfer to RELLIS-3D and GOOSE from seed 0; ablation "velocity + hybrid only"
   (RF-DETR-B + the two new parts, no TCM/RFS/SSA/EMA, seed 0). TerraDETR-RF (wave 2B, no velocity)
   is the "-velocity -hybrid" ablation row; the D-FINE version stays an extra row.
   PASS rule unchanged (3-seed mean above every baseline on BOTH familiar and unseen), reported as
   POST HOC for TerraVelo-DETR. Prior-art check (3 searches): flow matching for detection exists
   (DiffusionDet, FlowDet 2025, TerraFlow-Det) and noisy-box queries exist (DN-DETR, DINO); using them
   inside one set-prediction decoder that then refines its own one-shot boxes was not found.
   Claimed as "somewhat novel" only.
