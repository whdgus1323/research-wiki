---
type: concept
title: Moving Target Defense
created: 2026-06-11
updated: 2026-06-11
tags: [ips, mtd, prevention, can]
related: [intrusion-prevention-system, can, can-ids-taxonomy, extended-attack-chain]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Moving Target Defense

[[Moving Target Defense]]는 시스템의 구성, 식별자, 주소, 자원 노출 방식을 계속 바꾸어 공격자의 정찰과 재사용 공격을 어렵게 만드는 예방 전략이다. source에서는 차량 보안의 능동 방어 축으로 명시적으로 분류된다.

차량 맥락에서 대표 예시는 CAN ID shuffling과 유사한 식별자 변경 전략이다. 이는 replay, impersonation, eavesdropping, reconnaissance를 어렵게 만들 수 있다는 장점이 있다.

반면 운영 비용도 크다. 실시간 제어, 진단 호환성, 유지보수, 기존 ECU와의 상호운용성에 미치는 영향이 충분히 검증되어야 한다. source는 이 기법을 유망하다고 보지만, 넓은 배치 경험과 공통 평가 기준은 아직 부족한 상태로 읽힌다.