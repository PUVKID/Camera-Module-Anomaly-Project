<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Anomaly-Project&view=level&level=1)

**Reading levels** · **1 Beginner** · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Anomaly · Level 1 — Beginner

## Understand the decision

A camera-module photograph receives one image-level label: OK for normal or NG for defective. The manuscript compares three approaches: YOLOv8, a Vision Transformer (ViT) and a convolutional neural network (CNN).

| Measure | Question it answers |
| --- | --- |
| F1 | How the model balances precision and recall for classification. |
| Processing time | The time reported for the experiment. End-to-end time per image on a production line was not established. |
| Model size | How large the stored model is. |

Accuracy counts correct labels across all images. Precision looks at the images flagged as defective, and recall looks at the actual defective images when defects are the positive class. A label applies to the whole photograph. The public record explains the manuscript and its results; it does not provide a working factory inspection tool.

The image receives one decision for the whole module, either normal or defective.

<div align="center">

[Full project guide](../../README.md) · [Korean level 1](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

</div>

## Manuscript materials at this level

- [Final manuscript · OK/NG image classification](../revisions/final-paper.md#user-content-reading-level-1)
