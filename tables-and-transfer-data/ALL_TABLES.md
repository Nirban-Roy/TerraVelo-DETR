# All tables

### T01_boxes_per_class
RUGD boxes per class and split (TerraFlow-Det rules).

| class | train | val | calib | unseen | total |
|---|---|---|---|---|---|
| pole | 1155 | 273 | 552 | 460 | 2440 |
| vehicle | 2248 | 128 | 1025 | 757 | 4158 |
| object | 476 | 85 | 290 | 271 | 1122 |
| log | 3998 | 574 | 1017 | 325 | 5914 |
| bicycle | 2 | 0 | 4 | 10 | 16 |
| person | 49 | 21 | 23 | 17 | 110 |
| sign | 153 | 57 | 119 | 32 | 361 |
| rock | 1388 | 68 | 22 | 12 | 1490 |
| picnic-table | 644 | 0 | 0 | 208 | 852 |
| all | 10113 | 1206 | 3052 | 2092 | 16463 |

### T02_frames_per_scene

| scene | type | train | val | calib | unseen | boxes |
|---|---|---|---|---|---|---|
| creek | familiar | 367 | 53 | 105 | 0 | 1183 |
| park-1 | familiar | 403 | 57 | 116 | 0 | 2508 |
| park-2 | familiar | 415 | 59 | 119 | 0 | 2541 |
| park-8 | unseen | 0 | 0 | 0 | 323 | 1294 |
| trail | familiar | 355 | 51 | 102 | 0 | 1540 |
| trail-10 | familiar | 2 | 0 | 1 | 0 | 3 |
| trail-11 | familiar | 160 | 23 | 46 | 0 | 438 |
| trail-12 | familiar | 133 | 19 | 38 | 0 | 337 |
| trail-13 | familiar | 98 | 14 | 29 | 0 | 310 |
| trail-14 | unseen | 0 | 0 | 0 | 120 | 219 |
| trail-15 | unseen | 0 | 0 | 0 | 141 | 210 |
| trail-3 | familiar | 262 | 38 | 75 | 0 | 792 |
| trail-4 | familiar | 403 | 57 | 116 | 0 | 1744 |
| trail-5 | familiar | 191 | 27 | 55 | 0 | 1073 |
| trail-6 | familiar | 191 | 28 | 55 | 0 | 905 |
| trail-7 | familiar | 173 | 25 | 50 | 0 | 944 |
| trail-9 | familiar | 18 | 3 | 6 | 0 | 53 |
| village | unseen | 0 | 0 | 0 | 107 | 369 |

### T03_frames_per_terrain

| dominant ground | train | val | calib | unseen | total |
|---|---|---|---|---|---|
| dirt | 5 | 21 | 3 | 0 | 29 |
| sand | 0 | 0 | 0 | 0 | 0 |
| grass | 1513 | 243 | 410 | 422 | 2588 |
| water | 19 | 0 | 0 | 0 | 19 |
| asphalt | 51 | 13 | 98 | 59 | 221 |
| gravel | 314 | 37 | 115 | 116 | 582 |
| mulch | 896 | 140 | 240 | 88 | 1364 |
| rock-bed | 335 | 0 | 0 | 0 | 335 |
| concrete | 38 | 0 | 47 | 6 | 91 |
| all | 3171 | 454 | 913 | 691 | 5229 |

### T04_training_budget

| setting | value (identical for all 10 models) |
|---|---|
| input size | 448 x 448 (same as TerraFlow-Det) |
| batch size | 8 |
| optimiser | AdamW, weight decay 1e-4 |
| backbone learning rate | 0.1 x base |
| schedule | 200 warm-up steps, then cosine |
| gradient clip | 0.1 |
| precision | fp16 forward, fp32 loss, GradScaler |
| LR grid | 5e-5, 1e-4, 2e-4 (4 epochs each) |
| final epochs, patience | 16, 4 |
| selection | best validation AP50 epoch |
| seeds | 0, 1, 2 |
| augmentation (all) | horizontal flip p 0.5 |
| post-processing | model's own post-processing, score >= 0.01, top 100 |
| pretraining | public COCO checkpoints (G-DINO, RF-DETR also Objects365) |
| hardware | 1 x T4 16 GB per run (Kaggle T4 x2 notebooks) |

### T05_models
All ten detectors use a transformer decoder with set prediction.

| model | year | checkpoint | backbone | params (M) | GFLOPs @448 |
|---|---|---|---|---|---|
| DETR-R50 | 2020 | facebook/detr-resnet-50 | ResNet-50 (CNN) | 41.5 | 38.5 |
| DAB-DETR-R50 | 2022 | IDEA-Research/dab-detr-resnet-50 | ResNet-50 (CNN) | 43.7 | 46.3 |
| YOLOS-S | 2021 | hustvl/yolos-small | DeiT-S (ViT) | 30.7 | 52.6 |
| YOLOS-B | 2021 | hustvl/yolos-base | DeiT-B (ViT) | 127.7 | 180.6 |
| Grounding-DINO-T | 2024 | IDEA-Research/grounding-dino-tiny | Swin-T | 172.2 | 179.5 |
| RF-DETR-B | 2025 | rfdetr:RFDETRBase | DINOv2-S (ViT) | 31.9 | 58.8 |
| RT-DETR-R50 | 2024 | PekingU/rtdetr_r50vd | ResNet-50-vd (CNN) | 42.7 | 69.8 |
| RT-DETRv2-R50 | 2024 | PekingU/rtdetr_v2_r50vd | ResNet-50-vd (CNN) | 42.7 | 69.8 |
| D-FINE-L | 2025 | ustc-community/dfine-large-coco | HGNetv2-B4 (CNN) | 31.1 | 49.6 |
| TerraVelo-DETR (ours) | 2026 | rfdetr:RFDETRBase | DINOv2-S (ViT) | 32.4 | 65.9 |

### T06_lr_tuning
4 epochs per learning rate, validation AP50 (%). TerraVelo-DETR had no LR search of its own: it uses RF-DETR-B's chosen LR (2e-4).

| model | val AP50 @5e-5 | @1e-4 | @2e-4 | chosen LR | tuning minutes |
|---|---|---|---|---|---|
| DETR-R50 | 2.6 | 8.3 | 6.1 | 0.0001 | 22.8 |
| DAB-DETR-R50 | 22.3 | 20.9 | 6.5 | 5e-05 | 31.2 |
| YOLOS-S | 13.5 | 11.1 | 0.1 | 5e-05 | 23.2 |
| YOLOS-B | 26.5 | 19.8 | 1.2 | 5e-05 | 52.7 |
| Grounding-DINO-T | 30.8 | 8.7 | 10.4 | 5e-05 | 133.4 |
| RF-DETR-B | 46.2 | 51.2 | 53.7 | 0.0002 | 36.9 |
| RT-DETR-R50 | 42.1 | 45.8 | 49.8 | 0.0002 | 45.2 |
| RT-DETRv2-R50 | 37.1 | 45.4 | 46.9 | 0.0002 | 45.6 |
| D-FINE-L | 14.7 | 18.2 | 28.4 | 0.0002 | 51.5 |
| TerraVelo-DETR (ours) | - | - | - | 0.0002 | 0 |

### T07_main_seed0
Seed 0. Validation is used for checkpoint selection; the familiar held-out split (calibration, 913 frames) and the unseen scenes (691 frames) are never used for any choice. recall@0.3 and precision@0.3 count only detections with score >= 0.3; RT-DETR, RT-DETRv2 and D-FINE give few scores that high after this short training, so their values are near 0 although their AP50 (no score cut-off) is normal.

| model | val AP50 | familiar held-out AP50 | unseen AP50 | familiar mAP50-95 | unseen mAP50-95 | unseen recall@0.3 | unseen precision@0.3 | best epoch | stopped by | final-run minutes |
|---|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 19.2 | 15.5 | 14.4 | 7.8 | 6.6 | 43.8 | 26.3 | 16 | max_epochs | 30.4 |
| DAB-DETR-R50 | 32.7 | 25.4 | 22.0 | 12.7 | 9.0 | 38.4 | 57.1 | 12 | early_stopping | 40.5 |
| YOLOS-S | 28.9 | 24.6 | 16.2 | 11.9 | 7.2 | 42.4 | 31.1 | 15 | max_epochs | 31.0 |
| YOLOS-B | 34.5 | 25.5 | 19.9 | 13.5 | 9.6 | 45.0 | 34.3 | 15 | max_epochs | 70.0 |
| Grounding-DINO-T | 34.0 | 25.7 | 22.9 | 15.2 | 13.4 | 51.0 | 68.9 | 8 | early_stopping | 130.4 |
| RF-DETR-B | 53.6 | 39.5 | 35.0 | 24.5 | 19.9 | 57.6 | 62.9 | 9 | early_stopping | 38.9 |
| RT-DETR-R50 | 47.1 | 35.7 | 36.6 | 22.7 | 21.6 | 1.1 | 100.0 | 2 | early_stopping | 22.8 |
| RT-DETRv2-R50 | 47.5 | 35.6 | 33.4 | 22.9 | 19.9 | 1.7 | 89.7 | 2 | early_stopping | 22.6 |
| D-FINE-L | 36.5 | 27.1 | 24.6 | 19.0 | 16.5 | 0.0 | 0.0 | 6 | early_stopping | 42.5 |
| TerraVelo-DETR (ours) | 54.6 | 40.2 | 38.0 | 24.0 | 22.1 | 54.8 | 66.2 | 7 | early_stopping | 41.1 |
| TerraDETR-RF (no velocity) [extra] | 56.9 | 40.2 | 42.0 | 25.2 | 24.6 | 58.5 | 69.9 | 13 | max_epochs | 53.6 |
| TerraDETR-DFINE (pre-registered) [extra] | 39.7 | 28.9 | 23.5 | 19.9 | 15.1 | 0.0 | 0.0 | 6 | early_stopping | 46.5 |

### T08_vs_published
Same splits, same box rules, same evaluator and same 448 input as TerraFlow-Det. Published rows are copied from the TerraFlow-Det repository (ImageNet-initialised CNN baselines; validation split was also their selection split).

| model | val AP50 | unseen AP50 | type |
|---|---|---|---|
| TerraVelo-DETR (ours) | 54.6 | 38.0 | transformer (this study) |
| RT-DETR-R50 | 47.1 | 36.6 | transformer (this study) |
| RF-DETR-B | 53.6 | 35.0 | transformer (this study) |
| RT-DETRv2-R50 | 47.5 | 33.4 | transformer (this study) |
| Faster R-CNN R50 (published) | 44.2 | 32.2 | CNN |
| TerraFlow-Det (published) | 41.9 | 31.5 | DINOv2-B + flow matching |
| Faster R-CNN R101 (published) | 44.9 | 30.9 | CNN |
| D-FINE-L | 36.5 | 24.6 | transformer (this study) |
| Faster R-CNN R50 v2 (published) | 39.1 | 23.7 | CNN |
| Grounding-DINO-T | 34.0 | 22.9 | transformer (this study) |
| DAB-DETR-R50 | 32.7 | 22.0 | transformer (this study) |
| FCOS R50 (published) | 38.2 | 20.9 | CNN |
| RetinaNet R50 (published) | 28.3 | 20.7 | CNN |
| YOLOS-B | 34.5 | 19.9 | transformer (this study) |
| RetinaNet R50 v2 (published) | 29.1 | 17.7 | CNN |
| YOLOS-S | 28.9 | 16.2 | transformer (this study) |
| DETR-R50 | 19.2 | 14.4 | transformer (this study) |
| SSD300 VGG16 (published) | 18.1 | 14.0 | CNN |
| Faster R-CNN MobileNet (published) | 17.0 | 10.9 | CNN |
| SSDlite MobileNet (published) | 9.2 | 6.0 | CNN |

### T09_three_seeds

| model | seeds | familiar AP50 mean | sd | unseen AP50 mean | sd | familiar mAP50-95 mean | sd | unseen mAP50-95 mean | sd |
|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 3 | 15.1 | 0.7 | 15.0 | 0.5 | 7.7 | 0.4 | 6.7 | 0.1 |
| DAB-DETR-R50 | 3 | 26.1 | 1.1 | 23.1 | 2.0 | 13.0 | 0.9 | 9.6 | 1.5 |
| YOLOS-S | 3 | 23.0 | 1.4 | 15.8 | 0.4 | 10.7 | 1.2 | 6.9 | 0.4 |
| YOLOS-B | 3 | 26.0 | 1.0 | 21.5 | 1.7 | 13.5 | 0.3 | 10.1 | 0.5 |
| Grounding-DINO-T | 3 | 26.7 | 1.9 | 26.1 | 3.0 | 16.5 | 1.7 | 15.6 | 1.9 |
| RF-DETR-B | 3 | 39.4 | 0.4 | 36.9 | 1.7 | 24.4 | 0.7 | 21.5 | 1.5 |
| RT-DETR-R50 | 3 | 36.2 | 1.7 | 36.1 | 0.5 | 22.9 | 0.7 | 21.3 | 0.3 |
| RT-DETRv2-R50 | 3 | 35.1 | 1.6 | 34.7 | 2.4 | 22.3 | 1.4 | 21.0 | 2.1 |
| D-FINE-L | 3 | 27.2 | 0.4 | 26.4 | 1.7 | 18.8 | 0.4 | 16.8 | 0.3 |
| TerraVelo-DETR (ours) | 3 | 40.8 | 0.9 | 37.9 | 0.8 | 24.8 | 0.9 | 22.3 | 0.6 |
| TerraDETR-RF (no velocity) [extra] | 3 | 40.7 | 1.5 | 40.3 | 1.7 | 25.5 | 0.7 | 23.8 | 1.0 |
| TerraDETR-DFINE (pre-registered) [extra] | 3 | 27.3 | 4.1 | 25.3 | 2.6 | 18.6 | 2.7 | 15.8 | 1.4 |

### T10_per_class_familiar
AP50 (%) per class, familiar held-out, seed 0. '-' = no ground truth.

| model | pole | vehicle | object | log | bicycle | person | sign | rock | picnic-table | mean |
|---|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 9.1 | 59.4 | 0.1 | 15.5 | 0.0 | 30.4 | 3.3 | 5.9 | - | 15.5 |
| DAB-DETR-R50 | 5.1 | 66.5 | 8.6 | 15.1 | 0.0 | 85.5 | 14.9 | 7.3 | - | 25.4 |
| YOLOS-S | 12.4 | 63.8 | 6.8 | 13.7 | 0.0 | 86.2 | 3.8 | 9.9 | - | 24.6 |
| YOLOS-B | 14.1 | 63.4 | 9.6 | 17.4 | 0.0 | 85.4 | 2.5 | 11.7 | - | 25.5 |
| Grounding-DINO-T | 21.4 | 60.8 | 9.0 | 20.4 | 0.0 | 71.3 | 17.5 | 5.2 | - | 25.7 |
| RF-DETR-B | 39.1 | 83.0 | 12.8 | 29.3 | 0.4 | 90.7 | 42.0 | 18.5 | - | 39.5 |
| RT-DETR-R50 | 24.0 | 80.6 | 15.2 | 24.0 | 3.4 | 91.9 | 34.5 | 12.3 | - | 35.7 |
| RT-DETRv2-R50 | 29.1 | 79.0 | 13.8 | 25.9 | 0.4 | 91.3 | 30.6 | 14.6 | - | 35.6 |
| D-FINE-L | 27.0 | 71.6 | 16.7 | 6.6 | 0.7 | 75.5 | 8.9 | 9.7 | - | 27.1 |
| TerraVelo-DETR (ours) | 36.2 | 85.2 | 18.6 | 32.1 | 0.4 | 91.4 | 42.4 | 15.6 | - | 40.2 |

### T11_per_class_unseen
AP50 (%) per class, unseen scenes, seed 0. '-' = no ground truth.

| model | pole | vehicle | object | log | bicycle | person | sign | rock | picnic-table | mean |
|---|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 13.5 | 45.9 | 2.8 | 12.0 | 0.0 | 0.0 | 0.0 | 1.7 | 54.1 | 14.4 |
| DAB-DETR-R50 | 9.8 | 46.0 | 26.3 | 13.5 | 0.3 | 31.9 | 0.0 | 11.3 | 58.5 | 22.0 |
| YOLOS-S | 13.7 | 41.3 | 23.1 | 6.1 | 0.0 | 9.8 | 0.0 | 0.6 | 51.4 | 16.2 |
| YOLOS-B | 17.1 | 45.6 | 21.7 | 8.4 | 0.0 | 15.3 | 0.2 | 15.7 | 54.8 | 19.9 |
| Grounding-DINO-T | 20.8 | 66.9 | 25.6 | 14.8 | 0.0 | 9.2 | 0.6 | 6.6 | 61.5 | 22.9 |
| RF-DETR-B | 39.8 | 75.4 | 43.4 | 21.0 | 0.2 | 47.9 | 2.1 | 0.7 | 84.7 | 35.0 |
| RT-DETR-R50 | 24.1 | 81.7 | 37.0 | 14.8 | 2.7 | 73.0 | 3.0 | 11.3 | 82.3 | 36.6 |
| RT-DETRv2-R50 | 25.6 | 77.0 | 38.4 | 19.2 | 8.9 | 53.9 | 1.1 | 1.2 | 75.0 | 33.4 |
| D-FINE-L | 21.5 | 66.9 | 41.6 | 3.5 | 0.1 | 11.0 | 0.0 | 13.1 | 63.7 | 24.6 |
| TerraVelo-DETR (ours) | 39.1 | 75.6 | 46.0 | 23.5 | 0.0 | 48.5 | 3.6 | 22.8 | 83.3 | 38.0 |

### T12_per_unseen_scene

| model | park-8 (323 fr) | trail-14 (120 fr) | trail-15 (141 fr) | village (107 fr) |
|---|---|---|---|---|
| DETR-R50 | 16.1 | 21.9 | 1.9 | 10.6 |
| DAB-DETR-R50 | 26.1 | 44.9 | 3.5 | 12.4 |
| YOLOS-S | 18.9 | 38.4 | 3.6 | 8.1 |
| YOLOS-B | 21.5 | 47.3 | 7.5 | 10.0 |
| Grounding-DINO-T | 26.2 | 40.0 | 15.1 | 15.4 |
| RF-DETR-B | 45.0 | 55.9 | 10.0 | 19.2 |
| RT-DETR-R50 | 44.0 | 43.3 | 15.8 | 33.6 |
| RT-DETRv2-R50 | 43.0 | 48.9 | 18.8 | 19.9 |
| D-FINE-L | 32.3 | 36.0 | 14.0 | 15.0 |
| TerraVelo-DETR (ours) | 48.3 | 62.0 | 10.6 | 18.2 |

### T13_per_terrain
AP50 (%) on familiar held-out + unseen frames grouped by dominant ground type.

| model | grass (832 fr) | asphalt (157 fr) | gravel (231 fr) | mulch (328 fr) | concrete (53 fr) |
|---|---|---|---|---|---|
| DETR-R50 | 17.9 | 22.9 | 11.9 | 17.3 | 20.8 |
| DAB-DETR-R50 | 28.0 | 24.2 | 15.8 | 31.7 | 30.0 |
| YOLOS-S | 26.7 | 27.9 | 7.8 | 28.3 | 19.2 |
| YOLOS-B | 29.5 | 26.6 | 11.5 | 29.7 | 20.8 |
| Grounding-DINO-T | 30.4 | 40.4 | 18.7 | 31.8 | 25.8 |
| RF-DETR-B | 43.0 | 61.3 | 25.4 | 37.2 | 36.8 |
| RT-DETR-R50 | 42.1 | 55.0 | 29.0 | 36.9 | 31.1 |
| RT-DETRv2-R50 | 42.5 | 47.1 | 23.1 | 37.8 | 46.8 |
| D-FINE-L | 30.6 | 42.1 | 19.6 | 20.4 | 26.7 |
| TerraVelo-DETR (ours) | 46.2 | 59.9 | 28.6 | 38.5 | 37.2 |

### T14_coco_unseen
pycocotools on unseen scenes, seed 0 (COCO AP50 differs from the VOC-style AP50 above: 101-point interpolation).

| model | AP | AP50 | AP75 | AP small | AP medium | AP large | AR@100 |
|---|---|---|---|---|---|---|---|
| DETR-R50 | 6.6 | 14.5 | 5.2 | 1.0 | 9.5 | 25.5 | 15.9 |
| DAB-DETR-R50 | 9.0 | 22.1 | 5.8 | 4.5 | 14.0 | 35.8 | 21.4 |
| YOLOS-S | 7.2 | 16.3 | 5.1 | 2.2 | 10.8 | 25.1 | 15.8 |
| YOLOS-B | 9.6 | 20.0 | 8.3 | 3.1 | 15.4 | 26.6 | 19.0 |
| Grounding-DINO-T | 13.4 | 23.0 | 13.3 | 9.0 | 17.5 | 32.5 | 39.8 |
| RF-DETR-B | 19.9 | 35.0 | 19.9 | 12.5 | 25.9 | 35.5 | 39.9 |
| RT-DETR-R50 | 21.6 | 36.7 | 22.0 | 16.5 | 26.2 | 32.8 | 47.2 |
| RT-DETRv2-R50 | 19.9 | 33.4 | 20.1 | 14.3 | 25.4 | 30.7 | 48.2 |
| D-FINE-L | 16.5 | 26.0 | 18.2 | 10.5 | 21.8 | 29.9 | 32.5 |
| TerraVelo-DETR (ours) | 22.1 | 38.1 | 22.7 | 14.0 | 28.4 | 34.8 | 41.0 |

### T15_efficiency
Batch 1, 448x448, one T4, including post-processing; measured in one notebook, other GPU idle.

| model | params (M) | GFLOPs | latency fp32 (ms) | FPS fp32 | latency fp16 (ms) | FPS fp16 | peak mem bs8 (GB) | unseen AP50 |
|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 41.5 | 38.5 | 24.3 | 41.1 | 34.7 | 28.8 | 0.7 | 14.4 |
| DAB-DETR-R50 | 43.7 | 46.3 | 35.6 | 28.1 | 44.9 | 22.3 | 0.7 | 22.0 |
| YOLOS-S | 30.7 | 52.6 | 69.9 | 14.3 | 58.5 | 17.1 | 0.3 | 16.2 |
| YOLOS-B | 127.7 | 180.6 | 166.2 | 6.0 | 121.3 | 8.2 | 1.0 | 19.9 |
| Grounding-DINO-T | 172.2 | 179.5 | 131.5 | 7.6 | 117.3 | 8.5 | 3.2 | 22.9 |
| RF-DETR-B | 31.9 | 58.8 | 28.3 | 35.3 | 22.7 | 44.0 | 0.5 | 35.0 |
| RT-DETR-R50 | 42.7 | 69.8 | 44.6 | 22.4 | 41.2 | 24.3 | 0.7 | 36.6 |
| RT-DETRv2-R50 | 42.7 | 69.8 | 45.5 | 22.0 | 40.9 | 24.4 | 0.8 | 33.4 |
| D-FINE-L | 31.1 | 49.6 | 43.1 | 23.2 | 59.4 | 16.8 | 0.9 | 24.6 |
| TerraVelo-DETR (ours) | 32.4 | 65.9 | 35.9 | 27.9 | 36.0 | 27.8 | 0.5 | 38.0 |

### T16_flip_tta_all_models
Horizontal-flip test-time augmentation with weighted box fusion, applied identically to every model (seed 0).

| model | familiar | familiar +TTA | gain | unseen | unseen +TTA | gain |
|---|---|---|---|---|---|---|
| DETR-R50 | 15.5 | 17.6 | 2.1 | 14.4 | 14.3 | -0.1 |
| DAB-DETR-R50 | 25.4 | 27.0 | 1.6 | 22.0 | 22.2 | 0.3 |
| YOLOS-S | 24.6 | 25.4 | 0.9 | 16.2 | 17.6 | 1.4 |
| YOLOS-B | 25.5 | 27.2 | 1.7 | 19.9 | 21.1 | 1.2 |
| Grounding-DINO-T | 25.7 | 25.5 | -0.2 | 22.9 | 26.1 | 3.2 |
| RF-DETR-B | 39.5 | 39.8 | 0.4 | 35.0 | 37.6 | 2.6 |
| RT-DETR-R50 | 35.7 | 36.3 | 0.6 | 36.6 | 31.9 | -4.7 |
| RT-DETRv2-R50 | 35.6 | 35.5 | -0.1 | 33.4 | 32.4 | -1.0 |
| D-FINE-L | 27.1 | 28.6 | 1.5 | 24.6 | 27.5 | 2.9 |
| TerraVelo-DETR (ours) | 40.2 | 39.7 | -0.5 | 38.0 | 38.0 | -0.0 |

### T17_paired_bootstrap
Paired image-level bootstrap, 300 resamples, seed 0 runs.

| baseline | split | TerraVelo-DETR minus baseline (AP50 pts) | 95% CI low | 95% CI high | share of resamples <= 0 |
|---|---|---|---|---|---|
| DETR-R50 | familiar | 24.8 | 21.7 | 30.6 | 0.0 |
| DAB-DETR-R50 | familiar | 14.9 | 12.5 | 18.7 | 0.0 |
| YOLOS-S | familiar | 15.7 | 13.4 | 19.7 | 0.0 |
| YOLOS-B | familiar | 14.7 | 12.7 | 18.3 | 0.0 |
| Grounding-DINO-T | familiar | 14.5 | 12.0 | 18.1 | 0.0 |
| RF-DETR-B | familiar | 0.8 | -1.0 | 2.9 | 0.1 |
| RT-DETR-R50 | familiar | 4.5 | 2.0 | 6.8 | 0.0 |
| RT-DETRv2-R50 | familiar | 4.6 | 2.8 | 7.3 | 0.0 |
| D-FINE-L | familiar | 13.2 | 10.7 | 16.8 | 0.0 |
| TerraDETR-RF (no velocity) | familiar | 0.0 | -1.8 | 2.1 | 0.5 |
| TerraDETR-DFINE (pre-registered) | familiar | 11.4 | 9.7 | 14.7 | 0.0 |
| DETR-R50 | unseen | 23.6 | 20.2 | 27.3 | 0.0 |
| DAB-DETR-R50 | unseen | 16.1 | 12.8 | 18.8 | 0.0 |
| YOLOS-S | unseen | 21.8 | 18.0 | 25.6 | 0.0 |
| YOLOS-B | unseen | 18.2 | 14.7 | 21.3 | 0.0 |
| Grounding-DINO-T | unseen | 15.1 | 11.4 | 18.2 | 0.0 |
| RF-DETR-B | unseen | 3.0 | -0.3 | 7.1 | 0.1 |
| RT-DETR-R50 | unseen | 1.4 | -3.0 | 5.8 | 0.3 |
| RT-DETRv2-R50 | unseen | 4.7 | 0.0 | 8.3 | 0.0 |
| D-FINE-L | unseen | 13.4 | 10.2 | 16.1 | 0.0 |
| TerraDETR-RF (no velocity) | unseen | -4.0 | -6.9 | -1.4 | 1.0 |
| TerraDETR-DFINE (pre-registered) | unseen | 14.6 | 11.1 | 17.5 | 0.0 |

### T18_ablation
Seed 0; one run per variant. TerraVelo-DETR and TerraDETR-RF are post-hoc designs (made after wave-1 results). Hybrid steps K chosen on validation (tie -> 0).

| variant | val AP50 | familiar AP50 | unseen AP50 | familiar mAP50-95 | unseen mAP50-95 |
|---|---|---|---|---|---|
| TerraVelo-DETR (all parts) | 54.6 | 40.2 | 38.0 | 24.0 | 22.1 |
|   - hybrid steps (K=0) | 54.6 | 39.8 | 38.1 | 24.5 | 22.2 |
|   - EMA (raw weights) | 54.0 | 41.3 | 38.2 | 25.3 | 22.4 |
| velocity + hybrid only (RF-DETR-B + 2 new parts) | 48.2 | 40.4 | 34.8 | 22.8 | 19.7 |
|    - hybrid steps (K=0) | 48.0 | 40.1 | 34.7 | 23.0 | 20.0 |
| TerraDETR-RF (- velocity - hybrid) | 56.9 | 40.2 | 42.0 | 25.2 | 24.6 |
|   - velocity - hybrid - EMA | 56.5 | 38.5 | 39.9 | 24.3 | 23.6 |
|   - velocity - hybrid - TCM | 52.6 | 38.5 | 37.7 | 23.9 | 22.1 |
|   - velocity - hybrid - RFS | 56.7 | 41.7 | 41.2 | 26.6 | 24.8 |
|   - velocity - hybrid - SSA | 53.1 | 38.5 | 36.8 | 23.6 | 20.8 |
| RF-DETR-B (no new part) | 53.6 | 39.5 | 35.0 | 24.5 | 19.9 |
| TerraVelo-DETR + flip TTA | 54.0 | 39.7 | 38.0 | - | - |
| RF-DETR-B + flip TTA | 54.7 | 39.8 | 37.6 | - | - |

### T18b_ablation_terradetr_rf
Seed 0; one run per variant. TerraDETR on RF-DETR-B (post-hoc choice of base, made after wave-1 results; extra row).

| variant | val AP50 | familiar AP50 | unseen AP50 | familiar mAP50-95 | unseen mAP50-95 |
|---|---|---|---|---|---|
| all four parts | 56.9 | 40.2 | 42.0 | 25.2 | 24.6 |
|   - EMA (raw weights) | 56.5 | 38.5 | 39.9 | 24.3 | 23.6 |
|   - TCM | 52.6 | 38.5 | 37.7 | 23.9 | 22.1 |
|   - TCM - EMA | 52.4 | 39.0 | 39.8 | 24.6 | 22.7 |
|   - RFS | 56.7 | 41.7 | 41.2 | 26.6 | 24.8 |
|   - RFS - EMA | 56.8 | 41.9 | 41.0 | 26.6 | 24.6 |
|   - SSA | 53.1 | 38.5 | 36.8 | 23.6 | 20.8 |
|   - SSA - EMA | 52.4 | 38.6 | 36.1 | 23.4 | 20.5 |
| RF-DETR-B (none of the four) | 53.6 | 39.5 | 35.0 | 24.5 | 19.9 |
| all four parts + flip TTA | 58.1 | 42.4 | 43.0 | - | - |
| RF-DETR-B + flip TTA | 54.7 | 39.8 | 37.6 | - | - |

### T18c_ablation_preregistered_dfine
Seed 0; one run per variant. Pre-registered TerraDETR on D-FINE-L (extra; not one of the 10 models).

| variant | val AP50 | familiar AP50 | unseen AP50 | familiar mAP50-95 | unseen mAP50-95 |
|---|---|---|---|---|---|
| all four parts | 39.7 | 28.9 | 23.5 | 19.9 | 15.1 |
|   - EMA (raw weights) | 39.7 | 28.3 | 24.4 | 19.6 | 15.2 |
|   - TCM | 41.8 | 32.3 | 29.4 | 20.9 | 17.9 |
|   - TCM - EMA | 41.5 | 32.4 | 30.2 | 20.8 | 18.1 |
|   - RFS | 35.3 | 25.0 | 23.3 | 16.6 | 14.5 |
|   - RFS - EMA | 36.1 | 24.0 | 23.4 | 16.0 | 14.6 |
|   - SSA | 37.8 | 21.8 | 28.0 | 14.9 | 17.1 |
|   - SSA - EMA | 37.0 | 22.6 | 27.1 | 15.4 | 16.3 |
| D-FINE-L (none of the four) | 36.5 | 27.1 | 24.6 | 19.0 | 16.5 |
| all four parts + flip TTA | 37.4 | 28.7 | 27.2 | - | - |
| D-FINE-L + flip TTA | 37.1 | 28.6 | 27.5 | - | - |

### T19_conformal_standard
Conformal risk control (SafeTerrain 'standard'): threshold set on familiar calib+val frames so the expected obstacle miss rate is <= a (an obstacle is seen if any detection overlaps it with IoU >= 0.3); realised on the unseen scenes.

| model | miss% @a=0.2 | alarms/frame @a=0.2 | miss% @a=0.3 | alarms/frame @a=0.3 | miss% @a=0.4 | alarms/frame @a=0.4 |
|---|---|---|---|---|---|---|
| DETR-R50 | 28.4 | 10.8 | 38.7 | 3.8 | 48.0 | 1.6 |
| DAB-DETR-R50 | 26.5 | 13.9 | 36.2 | 2.8 | 45.4 | 0.9 |
| YOLOS-S | 28.5 | 9.0 | 40.3 | 2.5 | 47.7 | 1.2 |
| YOLOS-B | 27.4 | 9.9 | 38.4 | 2.7 | 47.7 | 1.2 |
| Grounding-DINO-T | 21.7 | 10.2 | 31.2 | 2.8 | 38.6 | 1.3 |
| RF-DETR-B | 23.1 | 3.4 | 33.4 | 1.0 | 46.1 | 0.4 |
| RT-DETR-R50 | 23.0 | 13.2 | 30.7 | 4.8 | 39.3 | 2.0 |
| RT-DETRv2-R50 | 23.6 | 6.8 | 34.6 | 2.0 | 43.7 | 0.8 |
| D-FINE-L | - | - | 24.7 | 13.6 | 42.4 | 3.7 |
| TerraVelo-DETR (ours) | 25.5 | 2.2 | 36.2 | 0.7 | 45.8 | 0.3 |

### T20_conformal_scene_level
Scene-level rule (SafeTerrain): the 80% finite-sample quantile of per-scene miss rates must be <= a.

| model | miss% @a=0.2 | alarms/frame @a=0.2 | miss% @a=0.3 | alarms/frame @a=0.3 | miss% @a=0.4 | alarms/frame @a=0.4 |
|---|---|---|---|---|---|---|
| DETR-R50 | 20.0 | 28.1 | 33.6 | 6.1 | 36.2 | 4.7 |
| DAB-DETR-R50 | 19.6 | 36.0 | 28.4 | 9.5 | 37.1 | 2.6 |
| YOLOS-S | 23.4 | 17.8 | 35.6 | 4.3 | 43.0 | 1.8 |
| YOLOS-B | 23.7 | 15.8 | 33.7 | 4.5 | 36.7 | 3.1 |
| Grounding-DINO-T | 17.1 | 20.0 | 23.9 | 8.2 | 30.0 | 3.4 |
| RF-DETR-B | 18.3 | 6.9 | 25.5 | 2.4 | 35.6 | 0.9 |
| RT-DETR-R50 | 12.7 | 50.0 | 20.1 | 19.9 | 28.4 | 6.5 |
| RT-DETRv2-R50 | 18.3 | 17.8 | 23.6 | 6.8 | 29.9 | 3.3 |
| D-FINE-L | - | - | - | - | 24.7 | 13.6 |
| TerraVelo-DETR (ours) | 17.6 | 6.4 | 29.5 | 1.3 | 38.6 | 0.6 |

### T21_transfer_rellis
Start from each model's RUGD checkpoint (seed 0), fine-tune 6 epochs on RELLIS train at the model's RUGD learning rate, test split. TerraFlow-Det published: RELLIS 40.1 (without building, log, fence) / GOOSE 25.8 mean AP50. TerraFlow-Det tuned the LR and trained up to 16 epochs for transfer; here every model gets the same shorter budget. recall@0.3 and precision@0.3 count only detections with score >= 0.3; after this short training RT-DETR, RT-DETRv2 and D-FINE give few scores that high, so their recall@0.3 is near 0 although their AP50 (which uses no score cut-off) is normal.

| model | pole | vehicle | object | building | log | person | fence | barrier | rubble | mean AP50 (all) | mean AP50 (TerraFlow classes) | recall@0.3 | val AP50 | minutes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 6.9 | 11.2 | 0.5 | 0.0 | 0.0 | 91.9 | 0.1 | 3.7 | 3.1 | 13.0 | 19.6 | 29.7 | 22.7 | 10.3 |
| DAB-DETR-R50 | 10.4 | 16.2 | 14.6 | 0.1 | 0.8 | 98.0 | 0.3 | 7.2 | 19.2 | 18.5 | 27.6 | 18.0 | 31.8 | 12.8 |
| YOLOS-S | 6.9 | 13.2 | 2.1 | 0.0 | 0.5 | 97.1 | 2.3 | 7.2 | 27.2 | 17.4 | 25.6 | 24.1 | 26.1 | 10.1 |
| YOLOS-B | 6.0 | 15.2 | 1.5 | 0.0 | 4.6 | 97.7 | 0.2 | 14.3 | 37.6 | 19.7 | 28.7 | 26.8 | 28.7 | 21.2 |
| Grounding-DINO-T | 29.7 | 30.2 | 12.6 | 0.1 | 0.3 | 88.8 | 2.8 | 17.9 | 39.8 | 24.7 | 36.5 | 28.8 | 36.4 | 53.7 |
| RF-DETR-B | 34.4 | 45.0 | 45.3 | 0.4 | 0.1 | 97.8 | 11.2 | 38.8 | 49.8 | 35.9 | 51.8 | 41.3 | 44.3 | 14.9 |
| RT-DETR-R50 | 33.5 | 36.0 | 45.4 | 0.0 | 0.1 | 98.3 | 19.0 | 14.5 | 39.4 | 31.8 | 44.5 | 0.0 | 49.5 | 19.2 |
| RT-DETRv2-R50 | 34.4 | 38.2 | 47.4 | 0.2 | 0.1 | 98.2 | 11.4 | 31.7 | 49.1 | 34.5 | 49.8 | 0.0 | 47.2 | 19.2 |
| D-FINE-L | 26.9 | 16.9 | 24.9 | 0.0 | 0.0 | 98.5 | 9.9 | 10.3 | 24.1 | 23.5 | 33.6 | 0.0 | 39.4 | 21.3 |
| TerraVelo-DETR (ours) | 44.4 | 35.3 | 36.5 | 0.0 | 0.3 | 98.3 | 13.9 | 20.1 | 51.0 | 33.3 | 47.6 | 36.0 | 46.0 | 21.2 |
| TerraDETR-RF (no velocity) [extra] | 34.4 | 28.4 | 24.0 | 0.0 | 11.5 | 98.5 | 3.2 | 17.8 | 57.2 | 30.6 | 43.4 | 31.4 | 44.9 | 18.2 |

### T22_transfer_goose
Start from each model's RUGD checkpoint (seed 0), fine-tune 6 epochs on GOOSE train at the model's RUGD learning rate, test split. TerraFlow-Det published: RELLIS 40.1 (without building, log, fence) / GOOSE 25.8 mean AP50. TerraFlow-Det tuned the LR and trained up to 16 epochs for transfer; here every model gets the same shorter budget. recall@0.3 and precision@0.3 count only detections with score >= 0.3; after this short training RT-DETR, RT-DETRv2 and D-FINE give few scores that high, so their recall@0.3 is near 0 although their AP50 (which uses no score cut-off) is normal.

| model | pole | vehicle | object | bicycle | person | sign | rock | mean AP50 (all) | mean AP50 (TerraFlow classes) | recall@0.3 | val AP50 | minutes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DETR-R50 | 3.6 | 35.9 | 0.0 | 0.0 | 20.6 | 8.2 | 2.8 | 10.2 | 10.2 | 31.3 | 10.5 | 13.1 |
| DAB-DETR-R50 | 7.3 | 38.0 | 1.5 | 11.7 | 21.7 | 16.1 | 3.4 | 14.3 | 14.3 | 22.4 | 17.1 | 16.7 |
| YOLOS-S | 5.7 | 36.2 | 2.8 | 1.8 | 20.2 | 14.2 | 1.9 | 11.9 | 11.9 | 34.2 | 19.3 | 12.9 |
| YOLOS-B | 9.6 | 41.2 | 20.4 | 6.2 | 29.8 | 19.3 | 2.1 | 18.4 | 18.4 | 37.6 | 21.8 | 31.8 |
| Grounding-DINO-T | 27.0 | 54.5 | 0.4 | 12.2 | 46.1 | 34.1 | 13.2 | 26.8 | 26.8 | 38.5 | 33.7 | 81.0 |
| RF-DETR-B | 43.6 | 62.9 | 19.6 | 23.4 | 49.4 | 47.2 | 17.3 | 37.7 | 37.7 | 51.2 | 51.2 | 21.9 |
| RT-DETR-R50 | 26.9 | 55.1 | 26.9 | 24.8 | 55.6 | 38.8 | 15.3 | 34.8 | 34.8 | 0.0 | 47.9 | 27.6 |
| RT-DETRv2-R50 | 34.9 | 58.5 | 15.0 | 25.7 | 55.3 | 40.8 | 9.2 | 34.2 | 34.2 | 0.0 | 46.9 | 27.5 |
| D-FINE-L | 8.7 | 35.8 | 6.1 | 18.5 | 33.7 | 21.1 | 1.4 | 17.9 | 17.9 | 0.0 | 30.7 | 29.9 |
| TerraVelo-DETR (ours) | 43.2 | 64.8 | 21.6 | 25.5 | 54.0 | 49.3 | 19.1 | 39.6 | 39.6 | 52.8 | 53.1 | 24.7 |
| TerraDETR-RF (no velocity) [extra] | 42.7 | 62.7 | 25.0 | 25.4 | 54.8 | 47.9 | 20.9 | 39.9 | 39.9 | 52.8 | 52.8 | 23.2 |

### T23_compute_per_run

| run | tuning min | final/fine-tune min | epochs run | stopped by | skipped non-finite steps |
|---|---|---|---|---|---|
| dab_detr_r50 | 31.2 | 40.5 | 16 | early_stopping | 0 |
| dab_detr_r50_goose | 0 | 16.7 | 6 | max_epochs | 0 |
| dab_detr_r50_rellis | 0 | 12.8 | 6 | max_epochs | 0 |
| dab_detr_r50_s1 | 0 | 41.2 | 16 | max_epochs | 0 |
| dab_detr_r50_s2 | 0 | 33.6 | 13 | early_stopping | 0 |
| detr_r50 | 22.8 | 30.4 | 16 | max_epochs | 0 |
| detr_r50_goose | 0 | 13.1 | 6 | max_epochs | 0 |
| detr_r50_rellis | 0 | 10.3 | 6 | max_epochs | 0 |
| detr_r50_s1 | 0 | 32.3 | 16 | max_epochs | 0 |
| detr_r50_s2 | 0 | 32.2 | 16 | max_epochs | 0 |
| dfine_l | 51.5 | 42.5 | 10 | early_stopping | 0 |
| dfine_l_goose | 0 | 29.9 | 6 | max_epochs | 0 |
| dfine_l_rellis | 0 | 21.3 | 6 | max_epochs | 0 |
| dfine_l_s1 | 0 | 40.6 | 9 | early_stopping | 0 |
| dfine_l_s2 | 0 | 48.6 | 11 | early_stopping | 0 |
| gdino_t | 133.4 | 130.4 | 12 | early_stopping | 0 |
| gdino_t_goose | 0 | 81.0 | 6 | max_epochs | 0 |
| gdino_t_rellis | 0 | 53.7 | 6 | max_epochs | 0 |
| gdino_t_s1 | 0 | 183.7 | 16 | max_epochs | 0 |
| gdino_t_s2 | 0 | 177.4 | 16 | max_epochs | 0 |
| rf_detr | 36.9 | 38.9 | 13 | early_stopping | 0 |
| rf_detr_goose | 0 | 21.9 | 6 | max_epochs | 0 |
| rf_detr_rellis | 0 | 14.9 | 6 | max_epochs | 0 |
| rf_detr_s1 | 0 | 38.6 | 12 | early_stopping | 0 |
| rf_detr_s2 | 0 | 44.1 | 14 | early_stopping | 0 |
| rtdetr_r50 | 45.2 | 22.8 | 6 | early_stopping | 0 |
| rtdetr_r50_goose | 0 | 27.6 | 6 | max_epochs | 0 |
| rtdetr_r50_rellis | 0 | 19.2 | 6 | max_epochs | 0 |
| rtdetr_r50_s1 | 0 | 23.6 | 6 | early_stopping | 0 |
| rtdetr_r50_s2 | 0 | 23.7 | 6 | early_stopping | 0 |
| rtdetrv2_r50 | 45.6 | 22.6 | 6 | early_stopping | 0 |
| rtdetrv2_r50_goose | 0 | 27.5 | 6 | max_epochs | 0 |
| rtdetrv2_r50_rellis | 0 | 19.2 | 6 | max_epochs | 0 |
| rtdetrv2_r50_s1 | 0 | 24.3 | 6 | early_stopping | 0 |
| rtdetrv2_r50_s2 | 0 | 27.3 | 7 | early_stopping | 0 |
| smoke_terravelo | 0 | 1.1 | - | - | 0 |
| terradetr | 55.8 | 46.5 | 10 | early_stopping | 0 |
| terradetr_no_rfs | 0 | 38.2 | 8 | early_stopping | 0 |
| terradetr_no_ssa | 0 | 43.5 | 10 | early_stopping | 0 |
| terradetr_no_tcm | 0 | 48.1 | 10 | early_stopping | 0 |
| terradetr_rf | 40.8 | 53.6 | 16 | max_epochs | 0 |
| terradetr_rf_goose | 0 | 23.2 | 6 | max_epochs | 0 |
| terradetr_rf_no_rfs | 0 | 52.8 | 16 | max_epochs | 0 |
| terradetr_rf_no_ssa | 0 | 36.8 | 11 | early_stopping | 0 |
| terradetr_rf_no_tcm | 0 | 41.6 | 13 | early_stopping | 0 |
| terradetr_rf_rellis | 0 | 18.2 | 6 | max_epochs | 0 |
| terradetr_rf_s1 | 0 | 53.7 | 16 | early_stopping | 0 |
| terradetr_rf_s2 | 0 | 38.5 | 12 | early_stopping | 0 |
| terradetr_s1 | 0 | 47.7 | 10 | early_stopping | 0 |
| terradetr_s2 | 0 | 44.2 | 9 | early_stopping | 0 |
| terravelo | 0 | 41.1 | 11 | early_stopping | 0 |
| terravelo_goose | 0 | 24.7 | 6 | max_epochs | 0 |
| terravelo_rellis | 0 | 21.2 | 6 | max_epochs | 0 |
| terravelo_s1 | 0 | 57.9 | 15 | early_stopping | 0 |
| terravelo_s2 | 0 | 51.0 | 15 | early_stopping | 0 |
| terravelo_velo_only | 0 | 20.7 | 6 | early_stopping | 0 |
| yolos_b | 52.7 | 70.0 | 16 | max_epochs | 0 |
| yolos_b_goose | 0 | 31.8 | 6 | max_epochs | 0 |
| yolos_b_rellis | 0 | 21.2 | 6 | max_epochs | 0 |
| yolos_b_s1 | 0 | 64.0 | 14 | early_stopping | 0 |
| yolos_b_s2 | 0 | 73.1 | 16 | max_epochs | 0 |
| yolos_s | 23.2 | 31.0 | 16 | max_epochs | 0 |
| yolos_s_goose | 0 | 12.9 | 6 | max_epochs | 0 |
| yolos_s_rellis | 0 | 10.1 | 6 | max_epochs | 0 |
| yolos_s_s1 | 0 | 30.4 | 16 | early_stopping | 0 |
| yolos_s_s2 | 0 | 28.6 | 15 | early_stopping | 0 |
