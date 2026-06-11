---
type: concept
title: offline teacher policy distillation
created: 2026-06-11
updated: 2026-06-11
tags: [supervised-learning, policy-learning, routing, methodology]
related: [aodv, omnetpp, aodv-threshold-policy-learning, v2x-validation]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# offline teacher policy distillation

[[offline teacher policy distillation]]은 simulation 로그에서 teacher policy를 먼저 만들고, 그 policy를 supervised learning으로 근사하는 접근이다. 이번 source에서 현재 파이프라인을 가장 정확히 설명하는 표현이 바로 이것이다.

구체적으로는 상태 feature를 binning해 state를 정의한 뒤, 각 state에서 candidate threshold pair의 offline score를 계산하고 가장 높은 pair를 teacher label로 선택한다. 이후 neural network는 `localCbr`, `neighborCount`, `hopCount`, `isDirectRoute` 같은 feature를 입력받아 `(low, high)` threshold를 회귀 예측한다.

이 개념의 핵심 함의는 현재 접근이 online optimization이 아니라는 점이다. runtime에서 threshold를 직접 탐색하거나 reward를 받아 정책을 갱신하지 않기 때문에, “최적”이라는 표현은 teacher generation에 사용한 score 정의에 종속된다. 따라서 이 방법론은 정책 학습이라기보다 score-conditioned policy approximation에 가깝다.

이 페이지는 [[aodv-threshold-policy-learning]]의 상위 방법론 설명이며, runtime 해석 한계는 [[v2x-validation]]과 [[threshold-collapse]]에서 이어진다.