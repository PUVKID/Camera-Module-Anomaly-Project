<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Anomaly-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Anomaly · Level 4 — Advanced

## Compare the design choices

The manuscript contrasts a YOLOv8, a Vision Transformer (ViT) and a CNN on image-level OK/NG classification. Reported latency depends on the setup and measurement path described in the manuscript.

| Check | Why it matters |
| --- | --- |
| False alarms and missed defects | Precision and recall describe different errors; F1 alone hides the balance. |
| Time and model size | Processing time is reported by the manuscript. The public materials do not establish end-to-end time per image or throughput on a production line. Model size describes storage and does not establish memory use during inference. |
| Training configuration | The ViT early-stopping descriptions disagree. Preserve that discrepancy before discussing reproducibility. |
| Output scope | The study reports a whole-image label. It does not establish defect localization or production-line performance. |

Keep preprocessing and timing boundaries consistent.

Separate model inference from loading and decoding.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

## Manuscript materials at this level

- [Final manuscript · OK/NG image classification](../revisions/final-paper.md#user-content-reading-level-4)
