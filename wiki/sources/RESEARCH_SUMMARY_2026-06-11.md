---
type: source
title: RESEARCH SUMMARY 2026-06-11
authors: [workspace-analysis]
year: 2026
url: ""
venue: "로컬 연구 요약 문서"
created: 2026-06-11
updated: 2026-06-11
tags: [aodv, routing, v2x, runtime-validation, teacher-policy, distillation]
related: [aodv, omnetpp, offline-teacher-policy-distillation, threshold-collapse, route-churn, control-overhead, stability-through-suppression, aodv-threshold-policy-learning, scenario-8-train-d-collapse-improved-pdr, offline-distillation-not-online-optimization]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# RESEARCH SUMMARY 2026-06-11

이 페이지는 2026-06-11 기준으로 워크스페이스와 연결된 실험 산출물을 직접 점검해 작성된 연구 요약 문서의 내용을 정리한다. 핵심 주제는 [[AODV]] 기반 threshold policy 학습이 실제로 무엇을 하고 있었는지, 그리고 runtime 성능 향상이 어떤 메커니즘으로 설명되는지에 있다.

가장 중요한 정리는 현재 파이프라인이 [[offline-teacher-policy-distillation]]이라는 점이다. 즉, runtime에서 threshold를 직접 탐색하거나 최적화하는 방식이 아니라, offline 로그에서 teacher threshold를 먼저 만들고 이를 supervised regression으로 근사한다. 따라서 notebook의 `R2`, `MAE`는 threshold 예측 품질을 의미할 뿐, 곧바로 routing improvement를 보장하지 않는다.

문서의 가장 강한 runtime 관찰은 scenario 8의 `train_d` 결과다. 이 조건에서는 예측 threshold가 사실상 전부 `(0,5)`로 수렴하는 [[threshold-collapse]]가 발생했고, 동시에 blocking이 급증하며 [[route-churn]]과 [[control-overhead]]가 크게 줄었다. 최종 PDR은 baseline과 `train_d_2`보다 훨씬 높았으며, 이에 따라 성능 향상 메커니즘은 정교한 연속 threshold 회귀보다 [[stability-through-suppression]]으로 해석하는 것이 더 타당하다.

또한 이 문서는 방법론적 제한도 분명히 남긴다. train teacher table에 존재하는 state 중심으로 평가가 이루어져 완전 신규 state 일반화는 검증되지 않았고, regression loss 자체는 semantic constraint를 직접 강제하지 않는다. `v.13_regression_stability_score.ipynb`는 안정성 패널티를 추가했지만 teacher threshold 분포를 크게 이동시키지 못한 것으로 보이며, 더 강한 패널티를 넣은 `v.14_regression_aggressive_stability_score.ipynb`는 아직 실행되지 않았다.

이 source는 [[v2x-validation]] 관점에서 중요한 사례다. offline metric과 runtime utility를 구분해야 하며, routing 연구에서는 정확한 prediction보다 불안정한 route expansion을 어떻게 억제하느냐가 더 직접적인 성능 요인이 될 수 있음을 보여준다.