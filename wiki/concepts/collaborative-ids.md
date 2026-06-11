---
type: concept
title: Collaborative IDS
created: 2026-06-11
updated: 2026-06-11
tags: [ids, distributed, correlation, attack-chain]
related: [intrusion-detection-system, intrusion-prevention-system, extended-attack-chain, c-v2x]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Collaborative IDS

[[Collaborative IDS]]는 차량 내부 네트워크와 차량 간 네트워크를 동시에 관찰하고, vehicle, edge, cloud, RSU 등 여러 관측 지점의 이벤트를 상관 분석하는 탐지 접근이다. 이 source에서 가장 강하게 밀어붙이는 핵심 개념 중 하나다.

이 개념이 필요한 이유는 실제 공격이 단일 네트워크에서 끝나지 않기 때문이다. 예를 들어 mobile app이나 cloud 경유 침입이 T-box와 ECU를 거쳐 [[CAN]]까지 도달하거나, 무선 인터페이스에서 시작한 공격이 내부 제어망으로 이동할 수 있다. 이런 다단계 경로는 [[Extended Attack Chain]] 관점 없이는 놓치기 쉽다.

source는 collaborative IDS의 필요성을 강하게 주장하지만, 실제 구현 예시와 공개 benchmark는 아직 제한적이라고 시사한다. 따라서 이 개념은 중요성이 매우 높지만 실증 기반은 아직 성숙 중인 연구 방향으로 보는 편이 적절하다.