---
type: overview
title: Research Overview
created: 2026-06-11
updated: 2026-06-11
tags: [overview, vehicular-security, ids, ips, v2x, dataset, validation, routing]
related: [Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey, Vehicle‑to‑Everything Communication in Intelligent Connected, RESEARCH_SUMMARY_2026-06-11, can, automotive-vehicle-ethernet, c-v2x, collaborative-ids, v2x-communication, v2x-taxonomy, dataset-enhancement, aodv, offline-teacher-policy-distillation, stability-through-suppression]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf", "Vehicle‑to‑Everything Communication in Intelligent Connected.pdf", "RESEARCH_SUMMARY_2026-06-11.md"]
---
# Research Overview

이 위키는 차량 사이버보안과 V2X 통신 연구를 하나의 연속된 시스템 문제로 정리한다. 초기 축은 [[CAN]], [[Automotive Vehicle Ethernet]], [[OBD-II]] 같은 차량 내부 attack surface와, [[DSRC]], [[C-V2X]], [[Road Side Unit]]이 포함된 외부 연결망에서의 [[Intrusion Detection System]] 및 [[Intrusion Prevention System]] 구조를 이해하는 데 있었다. 이 맥락에서 위키는 authentication, blockchain, moving target defense, collaborative IDS 같은 방어 계층이 어디까지 실제 예방 메커니즘으로 성숙했는지를 구분하는 데 초점을 두고 있다.

동시에 위키는 보안을 더 넓은 [[v2x-communication]] 연구지형 안에 위치시킨다. [[intelligent-connected-vehicles]]와 [[intelligent-transportation-system]] 관점에서 V2X는 단순 무선 링크가 아니라 sensing, transmission, fusion, validation을 포함한 전체 파이프라인이다. 이를 위해 [[pre-communication]], [[during-communication]], [[post-communication]], [[scenario-analysis]], [[single-view-dataset]], [[multi-view-dataset]], [[v2x-validation]] 페이지를 통해 데이터셋, 시나리오, 검증 도구와 절차를 함께 축적하고 있다.

이번에 추가된 [[RESEARCH_SUMMARY_2026-06-11]]은 위키를 survey 중심 구조에서 실험 메커니즘 중심 구조로 한 단계 밀어 올린다. 새 source는 [[AODV]] 기반 threshold policy 연구를 사례로 삼아, 현재 파이프라인이 [[offline-teacher-policy-distillation]]이며 runtime online optimization이 아니라는 점을 명확히 했다. 또한 notebook의 예측 지표와 실제 scenario 결과를 분리해 해석해야 한다는 점을 강조하면서, routing 연구에서 offline metric이 높다고 해서 runtime utility가 곧바로 보장되지는 않는다는 검증 원칙을 추가했다.

가장 중요한 새 해석은 [[stability-through-suppression]]이다. scenario 8의 `train_d`에서는 [[threshold-collapse]]가 발생했지만, 그 결과 공격적인 blocking이 [[route-churn]]과 [[control-overhead]]를 크게 억제했고 높은 PDR과 함께 관찰되었다. 이는 차량 네트워크 연구에서 “정상적인 모델 출력”과 “좋은 runtime 결과”가 항상 일치하지 않을 수 있음을 보여준다. 따라서 위키의 현재 핵심 질문은 단순히 더 좋은 예측기를 찾는 것이 아니라, 어떤 정책이 어떤 제어면 동역학을 만들고 그 동역학이 전달률과 안전성에 어떤 영향을 주는지를 검증 가능한 증거 구조로 재정리하는 일이다.