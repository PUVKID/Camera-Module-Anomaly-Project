<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="camera-module-binary-classification.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Anomaly-Project&amp;view=doc&amp;file=docs%2Flatest%2Fcamera-module-binary-classification.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-스마트-장치의-카메라-모듈에-대한-이미지-기반-딥러닝-모델의-이미지-이상-탐지-성능-비교-분석"></a>

# 스마트 장치의 카메라 모듈에 대한 이미지 기반 딥러닝 모델의 이미지 이상 탐지 성능 비교 분석

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

스마트 장치의 카메라 모듈 영상을 정상·불량으로 분류할 때 YOLOv8·Vision Transformer·자체 CNN의 성능과 처리 비용을 비교한 7 쪽 연구 원고입니다.

[목적·구성·사용법·결과의 상세 안내](../versions/final-paper.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

초록과 데이터 구성에서 정상·불량 분류 문제와 분할을 확인합니다.
2. 모델별 구현 설명을 읽으며 입력 크기와 학습 조건을 나란히 기록합니다.
3. 5 쪽 결과 표와 그래프, 6 쪽 결론의 수치를 대조합니다.
4. 같은 조건의 외부 시험인지, 원고 내부 검증인지 구분한 뒤 결과를 인용합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 정상·불량 데이터 구성 | OK/NG 영상을 학습 80%·검증 20%로 분할하는 실험을 설명합니다. |
| <a id="layout18-table-1-row-2"></a> YOLOv8 분류 | 원고의 학습 호출은 imgsz64·batch32·최대 3000epoch·patience100을 사용합니다. |
| <a id="layout18-table-1-row-3"></a> ViT와 CNN 비교 | 사전 학습 ViT와 합성곱·풀링·완전 연결층 CNN을 분류 지표로 비교합니다. |
| <a id="layout18-table-1-row-4"></a> 성능과 비용 해석 | 정확도·정밀도·재현율·F1과 처리 시간·모델 크기를 함께 제시합니다. |


<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

원고 5 쪽 표와 6 쪽 결론의 보고값입니다.

| 모델 | F1 | 처리시간 | 모델 크기 |
| :---: | ---: | ---: | :--- |
| **YOLOv8** | 0.972 | 12ms | 약 15MB |
| **ViT** | 0.958 | 28ms | 약 380MB |
| **CNN** | 0.943 | 22ms | 약 4MB |

<details>
<summary><strong>파일·크기·SHA-256과 자료 연결</strong></summary>

이 표의 바이트 수와 SHA-256은 원고의 당시 기록값입니다.  
링크는 현재 작성·게재 상태 안내로 연결되며, 연결된 안내 파일의 크기·해시를 뜻하지 않습니다.  
미게재 원고 본문과 편집 원본은 로컬에 보존하며 공개하지 않습니다.

| 원문 파일 | 바이트 | SHA-256 |
| :---: | ---: | :--- |
| <a id="layout18-table-3-row-1"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | 607782 | `34ef178bf3b61f22ec9e3848bf55e6791de21a9e8a97116a12a3725c70ebcad2` |
| <a id="layout18-table-3-row-2"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | 550400 | `719a3fcbf11f8022a45d15f1fb2829a8d2bcd544268b0463a225ce32c088830b` |


</details>

[전체 설명으로 이동](../versions/final-paper.md)
