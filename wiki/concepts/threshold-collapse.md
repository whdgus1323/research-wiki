---
type: concept
title: threshold collapse
created: 2026-06-11
updated: 2026-06-11
tags: [failure-mode, regression, runtime, routing]
related: [aodv, offline-teacher-policy-distillation, route-churn, stability-through-suppression, scenario-8-train-d-collapse-improved-pdr]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# threshold collapse

[[threshold collapse]]는 모델 출력이 다양한 threshold pair를 예측하지 못하고 사실상 하나의 pair로 수렴하는 현상이다. 이번 source에서는 `train_d` scenario 8에서 모든 debugged prediction이 `(0,5)`로 round된 사례가 대표적이다.

이 현상은 보통 regression failure mode로 읽히지만, 이번 문서에서는 그 의미가 더 복합적이다. `(0,5)` collapse는 매우 공격적인 blocking을 유도했고, 결과적으로 [[route-churn]]과 [[control-overhead]]를 크게 줄이며 높은 PDR과 함께 관찰되었다. 즉, 방법론적으로는 비정상적이지만 runtime outcome 측면에서는 강한 효과를 낳았다.

따라서 threshold collapse는 단순 오류가 아니라, 어떤 scenario에서는 억제적 정책이 성능 향상으로 이어질 수 있음을 드러내는 실험적 단서다. 다만 이 결과를 일반 정책으로 확대 해석해서는 안 되며, 다른 scenario에서도 재현되는지 추가 검증이 필요하다.

관련 메커니즘 해석은 [[stability-through-suppression]]에서, 구체적 사례는 [[scenario-8-train-d-collapse-improved-pdr]]에서 다룬다.