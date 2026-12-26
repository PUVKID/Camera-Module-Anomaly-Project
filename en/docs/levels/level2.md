<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Anomaly-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Anomaly · Level 2 — Explorer

## Follow an image through validation

The manuscript describes approximately 2,000 images and an 80:20 split for training and validation. It compares how YOLOv8, ViT and a CNN classify the same normal/defective image task.

| Stage | What it establishes |
| --- | --- |
| Training split | The images used to fit the model in the reported setup. |
| Validation split | The held-out internal comparison described in the manuscript. |
| Results | F1 summarizes classification. The reported processing time and stored model size describe speed and storage separately. |

The internal results do not describe an external dataset or an evaluation on a production line. Use the manuscript-location notes when comparing values reported in a table, plot, or paragraph.

CNN, ViT and YOLO models process spatial detail differently.

Compare them on the same normal and defective samples.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Manuscript materials at this level

- [Final manuscript · OK/NG image classification](../revisions/final-paper.md#user-content-reading-level-2)
