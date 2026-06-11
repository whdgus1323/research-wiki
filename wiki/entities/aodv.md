---
type: entity
title: AODV
created: 2026-06-11
updated: 2026-06-11
tags: [routing, vanet, v2x, protocol]
related: [internet-of-vehicles, v2x-communication, during-communication, route-churn, control-overhead, offline-teacher-policy-distillation, aodv-threshold-policy-learning]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# AODV

[[AODV]]는 이 위키에서 다루는 routing adaptation 실험의 중심 protocol이다. 이번 source에서는 `RREQ`, `RREP`, `RERR`, route discovery, invalidation, delete 같은 동적 제어 메커니즘이 threshold policy에 의해 어떻게 달라지는지 분석하는 기준 프로토콜로 사용되었다.

문서에서 중요한 점은 AODV 성능이 단순한 threshold prediction 정확도보다도 [[route-churn]]과 [[control-overhead]] 억제 정도에 더 민감하게 반응했다는 것이다. scenario 8의 `train_d`에서는 예측 threshold가 `(0,5)`로 붕괴했음에도 불구하고, route discovery와 RERR 전파가 크게 줄면서 PDR이 크게 상승했다.

따라서 AODV는 단순히 조정 대상 protocol이 아니라, runtime stability와 suppression policy의 효과를 드러내는 실험적 계측면으로 봐야 한다. 이 관점은 [[during-communication]]과 [[communication-efficiency]] 페이지를 더 구체적인 routing 메커니즘 수준으로 확장한다.

관련 방법론은 [[offline-teacher-policy-distillation]]과 [[aodv-threshold-policy-learning]]에서, 주요 해석은 [[stability-through-suppression]]에서 연결된다.