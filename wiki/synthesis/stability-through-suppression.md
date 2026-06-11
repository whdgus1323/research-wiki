---
type: synthesis
title: stability-through-suppression
created: 2026-06-11
updated: 2026-06-11
tags: [synthesis, routing, stability, suppression]
related: [aodv, threshold-collapse, route-churn, control-overhead, communication-efficiency, during-communication, scenario-8-train-d-collapse-improved-pdr]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# stability-through-suppression

[[stability-through-suppression]]은 공격적인 blocking이나 억제적 threshold policy가 route expansion과 control propagation을 줄여, 결과적으로 routing stability와 delivery를 개선하는 메커니즘 해석이다. 이번 source의 핵심 해석 축이 바로 이것이다.

scenario 8에서 `train_d`는 정상적인 continuous regression의 성공 사례라기보다, `(0,5)` [[threshold-collapse]]가 유발한 극단적 억제 정책의 사례로 보인다. 이 조건에서는 `rreqReceived`, `routeDiscoveryStarted`, `routeInvalidate`, `rerrOriginated`가 크게 감소했고, 최종 PDR은 baseline과 `train_d_2`를 크게 상회했다. 반면 `train_d_2`는 더 정상적인 threshold 분포를 보였지만 같은 수준의 억제 효과를 만들지 못했다.

이 해석은 [[communication-efficiency]]를 다시 보게 만든다. 효율은 단순히 bandwidth 절약이 아니라, 불필요한 control-plane 확산과 churn을 얼마나 줄이느냐의 문제일 수 있다. 동시에 이 결과는 좋은 성능과 좋은 방법론이 항상 일치하지 않음을 보여준다. 즉, runtime 성능이 높아도 그 원인이 일반화 가능한 학습 성공인지, 특정 failure mode인지 구분해야 한다.

현재로서는 이 메커니즘이 scenario 8 외 다른 조건에서도 반복되는지 확인되지 않았다. 따라서 이 synthesis는 강한 해석적 후보이지만, 더 넓은 scenario와 새로운 score 설계에서 검증이 필요하다.