<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Anomaly-Project&view=level&level=5)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · **5 Expert**

<!-- portfolio-doc-nav:end -->

# Camera Module Anomaly · Level 5 — Expert

## Keep manuscript discrepancies visible

On page 5 the YOLOv8 F1 is 0.977 in prose and 0.972 in the table. Timing plots also differ from the table in places. The ViT description says early stopping was applied, while the implementation account says it was removed.

When comparing outcomes, state the manuscript location, metric, reported setup and validation split. Record disagreements alongside the quoted values. The public validation record does not document an external test or a production-line evaluation. It lists the manuscript as written and publication pending.

Compare defect recall with false rejection of good parts.

For a new benchmark, report the hardware, input size, batch size, timing boundaries, and classification threshold. Processing time is reported by the manuscript. The public materials do not establish end-to-end time per image or throughput on a production line. Model size describes storage and does not establish memory use during inference.

[Full project guide](../../README.md) · [Korean level 5](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

## Manuscript materials at this level

- [Final manuscript · OK/NG image classification](../revisions/final-paper.md#user-content-reading-level-5)
