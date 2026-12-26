<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Anomaly-Project&view=level&level=3)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · **3 Practitioner** · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Anomaly · Level 3 — Practitioner

## Read the reported comparison

Use the same table or manuscript location across the three models. The page 5 table and page 6 conclusion report the following internal comparison.

| Model | F1 | Reported processing time | Approximate model size |
| --- | ---: | ---: | ---: |
| YOLOv8 | 0.972 | 12 ms | 15 MB |
| ViT | 0.958 | 28 ms | 380 MB |
| CNN | 0.943 | 22 ms | 4 MB |

Cite the page 5 table when using 0.972 for YOLOv8 F1. The prose on the same page gives 0.977, and some processing times in the plots differ from the table. Keep each figure tied to its source location. In the reported table, YOLOv8 has the highest F1 and shortest processing time, and CNN has the smallest model size. The reported processing times do not establish production-line throughput. Model size also does not establish memory use during inference. The public repository contains this reading record and verification notes. Original factory images, the unpublished manuscript file and an executable experiment are outside the public copy.

Start with the label order, input dimensions and evaluation split.

Look at a false alarm and a missed defect side by side.

[Full project guide](../../README.md) · [Korean level 3](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)

## Manuscript materials at this level

- [Final manuscript · OK/NG image classification](../revisions/final-paper.md#user-content-reading-level-3)
