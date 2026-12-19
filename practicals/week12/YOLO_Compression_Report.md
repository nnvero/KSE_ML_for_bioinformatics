# Practical 12 report: compression of a colony detector

The goal was to compress best YOLO11n and assess the
trade-off between detection quality, model size and speed.

## 2. Detection quality, onfidence, size and latency

| Model | Precision | Recall | F1 | mAP50 | mAP50–95 | Mean confidence ≥ 0.25 | Model size | CPU latency |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Original PyTorch, FP32 inference | 0.7744 | 0.1280 | 0.220 | 0.2202 | 0.0893 | 0.5054 | 5.254 MiB | 40.98 ms/image |
| FP16 TFLite | 0.7514 | 0.1371 | 0.232 | 0.2111 | 0.0820 | 0.5272 | 5.051 MiB | 6.95 ms/image |
| Split INT8 TFLite | 0.0000* | 0.0000 | 0.000* | 0.0000 | 0.0000 | 0.0000	 | 2.775 MiB | 4.88 ms/image |

- INT8 produced no detections at or above 0.25. Precision
and mean confidence are mathematically undefined when no predictions are
selected, but in the notebook (and table here as well) `0.0000` is added as a fallback. F1 is shown as zero for the same reason. No boxes
were paired with FP32 predictions at that threshold.

- FP16 reduced the file size by 3.85 % and the recorded mean latency by
  approximately 5.9X relative to the best checkpoint. Its mAP50 decreased by
  0.0091, while recall increased by 0.0091. I do not treat this conclusive, because the evaluation set is only 11 images and it is heterogenous.
- INT8 reduced file size by 47.17% and recorded approximately 8.4x
  lower mean latency, but it failed to produce usable detections. Its speed is not useful for the intended task.

The baseline detects only about **127 of 992** colonies at that
operating point; FP16 detects approximately 136. Overall, in this model recall and F1 are slightly higher, but precision and mAP are lower, meaning higher number of detections does not implн better performance.

## 3. Image-level inspection

The [comparison figure](yolo_compression_image_comparison.png) shows
predictions from the saved models: FP32 boxes are green, FP16 orange, and INT8
red. Boxes are shown at confidence >= 0.25. But agreement between models steel is not proof that box matches a ground-truth colony.

<img src="yolo_compression_image_comparison.png" height="600">

### Examples where FP16 preserves predictions

| Validation image | Labeled colonies | FP32 boxes | FP16 boxes | Matched FP32–FP16 |
|---|---:|---:|---:|---:|
| `c3_frame_94.png` | 5 | 5 | 5 | 5 |
| `pt1_WIN_20240318_11_44_54_Pro.jpg` | 37 | 7 | 7 | 7 |
| `pt1_WIN_20240422_12_06_15_Pro.jpg` | 16 | 8 | 8 | 8 |

These image pairs have matching selected boxes, modest changes in
confidence. However, the second image has only seven predictions for 37 labels:
preserving a prediction set can also preserve missed colonies.

### Examples where predictions change or fail

| Validation image | Labeled colonies | FP32 boxes | FP16 boxes | INT8 boxes |
|---|---:|---:|---:|---:|
| `c2_Ps_fluorescenes_c.jpg` | 15 | 5 | 13 | 0 |
| `c2_R_mucilaginosa.jpg` | 385 | 0 | 0 | 0 |
| `pt1_Staph_3_RAW.png` | 273 | 0 | 1 | 0 |

In `c2_Ps_fluorescenes_c.jpg`, all five FP32 boxes pair with FP16 boxes, but
FP16 has eight additional selected boxes. Both methods miss the
dense plate in `c2_R_mucilaginosa.jpg` at this threshold. On the other dense
plate, FP16 produces one box while FP32 produces none; INT8 produces none on
either plate. The overlays show that INT8 also loses the FP32 detections on
the three examples above.

## 4. Conclusions

The FP16 results initially look good: recall and F1 increased slightly,
and the measured latency and file size decreased. However, precision fell
from **0.7744 to 0.7514**, and mAP50 fell from **0.2202 to 0.2111**. On the
last row of the comparison figure, FP16 places a box over what appears to be a plate marking rather than a colony. FP16 can detect background features as colonies = produce false positives. With only 11 validation images, the small metric differences are not represented fairly.

The most compressed model is **INT8**. At the 0.25 confidence
threshold, the evaluated INT8 pipeline produced zero detections on all 11
validation images, including images where the original model detected
relatively clear colonies. Therefore, I would not expect this pipeline/model, in its current form, to provide reliable counts even with a good camera, and I would not deploy it for unattended counting.
