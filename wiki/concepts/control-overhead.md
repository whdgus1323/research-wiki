---
type: concept
title: control overhead
created: 2026-06-11
updated: 2026-06-11
tags: [routing, overhead, control-plane, efficiency]
related: [aodv, communication-efficiency, route-churn, during-communication, stability-through-suppression]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# control overhead

[[control overhead]]는 routing protocol이 경로 탐색과 유지 과정에서 발생시키는 제어 트래픽과 처리 부담을 의미한다. 이번 source에서는 `RREQ`, `RREP`, `RERR`, route discovery, invalidation 같은 활동이 대표 지표로 사용되었다.

scenario 8 비교에서 `train_d`는 매우 높은 blocking과 함께 `rreqReceived`, `routeDiscoveryStarted`, `rerrOriginated`를 크게 줄였고, 동시에 최종 PDR은 크게 높아졌다. 이 결과는 control overhead 감소가 단순 자원 절약을 넘어 effective delivery와 route stability에 직접 연결될 수 있음을 보여준다.

다만 overhead를 무조건 줄이는 것이 항상 좋은 것은 아니다. 이번 결과는 특정 scenario와 특정 failure mode에서 관찰된 것이므로, 일반화 여부는 추가 검증이 필요하다. 따라서 이 개념은 [[communication-efficiency]]의 하위 문제이면서, 동시에 [[v2x-validation]]이 요구되는 runtime 메커니즘 변수다.