---
type: concept
title: route churn
created: 2026-06-11
updated: 2026-06-11
tags: [routing, stability, control-plane, aodv]
related: [aodv, during-communication, control-overhead, communication-efficiency, stability-through-suppression]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# route churn

[[route churn]]은 route invalidation, delete, rediscovery, RERR propagation이 반복되며 routing state가 지속적으로 흔들리는 불안정 상태를 뜻한다. 이번 source에서는 scenario 8 성능 차이를 해석하는 중심 현상으로 등장한다.

`train_d`는 baseline과 `train_d_2`에 비해 `routeDiscoveryStarted`, `routeInvalidate`, `rerrOriginated`, `rreqReceived`가 크게 낮았다. 이는 경로 확장과 제어 전파가 억제되면서 route churn이 줄었음을 시사한다. 반대로 `train_d_2`는 보다 정상적인 threshold 분포를 보였지만 route activity가 더 활발했고, 최종 PDR은 훨씬 낮았다.

이 개념은 [[during-communication]] 페이지의 동적 전송 메커니즘을 더 구체화한다. 또한 단순 전달률이 아니라 제어면의 불안정성을 줄이는 것이 실효 성능 개선의 핵심일 수 있음을 보여주며, [[communication-efficiency]]를 bandwidth와 latency를 넘어 control-plane stability 문제까지 확장한다.