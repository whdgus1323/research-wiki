---
type: finding
title: Scenario 8 train_d collapse improved PDR
source: "[[RESEARCH_SUMMARY_2026-06-11]]"
confidence: high
replicated: false
created: 2026-06-11
updated: 2026-06-11
tags: [finding, runtime, pdr, route-churn, threshold-collapse]
related: [aodv, threshold-collapse, route-churn, control-overhead, stability-through-suppression, v2x-validation]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# Scenario 8 train_d collapse improved PDR

scenario 8의 `train_d` 조건에서는 debugged prediction이 전부 `(0,5)`로 round되는 [[threshold-collapse]]가 직접 확인되었다. 동시에 `dl_direct_threshold_blocked`가 매우 높았고, `routeDiscoveryStarted`, `rreqReceived`, `routeInvalidate`, `rerrOriginated`가 baseline 대비 크게 감소했다.

이 조건의 최종 PDR은 baseline `test`와 `train_d_2`보다 훨씬 높았다. 반면 `train_d_2`는 더 정상적인 threshold cluster를 보였지만, 최종 PDR은 크게 낮았다. 따라서 이번 source는 scenario 8의 성능 향상이 정교한 regression 성공보다 [[stability-through-suppression]] 메커니즘과 더 잘 부합한다고 해석한다.

다만 이 finding은 단일 scenario에 강하게 의존한다. 다른 scenario나 아직 실행되지 않은 `v.14` 계열 실험에서 같은 패턴이 재현되는지는 아직 확인되지 않았다.