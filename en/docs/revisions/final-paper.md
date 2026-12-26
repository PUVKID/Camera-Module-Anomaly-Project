# Final manuscript · OK/NG image classification

[Project overview](../../README.md) · [한국어](../../../docs/versions/final-paper.md) · [Manuscript status](../../../docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The study compares three image classifiers on photographs of normal (OK) and defective (NG) camera modules. F1 combines precision and recall. Processing time and model size answer separate questions.

[Same level in Korean](../../../docs/versions/final-paper.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The manuscript describes approximately 2,000 images and an 80:20 training/validation split. It compares YOLOv8, a Vision Transformer (ViT), and a CNN. The reported split establishes an internal validation context.

[Same level in Korean](../../../docs/versions/final-paper.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Read the manuscript-location labels before using the figures. The page 5 table and page 6 conclusion report the results below. The public repository provides this reading record. The unpublished manuscript, original factory data and executable experiment are kept separately. In the reported table, YOLOv8 has the highest F1 and shortest processing time, and CNN has the smallest model size. The reported processing times do not establish production-line throughput. Model size also does not establish memory use during inference.

| Model | F1 | Processing time | Approximate size |
| --- | ---: | ---: | ---: |
| YOLOv8 | 0.972 | 12 ms | 15 MB |
| ViT | 0.958 | 28 ms | 380 MB |
| CNN | 0.943 | 22 ms | 4 MB |

[Same level in Korean](../../../docs/versions/final-paper.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

Accuracy is the share of all images classified correctly. With defects as the positive class, precision is the share of images predicted defective that are actually defective. Recall is the share of actual defects identified by the model. The reported times depend on the described setup. The manuscript gives inconsistent descriptions of whether ViT early stopping was used.

[Same level in Korean](../../../docs/versions/final-paper.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

Page 5 gives YOLOv8 F1 as 0.977 in prose and 0.972 in the table. Some timing-plot values also differ from the table. The ViT description says early stopping was applied, while the implementation account says it was removed. No external test or production-line evaluation is documented in the public validation record. The manuscript is written and publication remains pending.

[Same level in Korean](../../../docs/versions/final-paper.md#user-content-reading-level-5)
