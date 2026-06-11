---
type: concept
title: Extended Attack Chain
created: 2026-06-11
updated: 2026-06-11
tags: [attack-chain, systems-security, vehicular-security]
related: [collaborative-ids, intrusion-prevention-system, can, c-v2x, obd-ii]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Extended Attack Chain

[[Extended Attack Chain]]은 차량 공격을 단일 인터페이스 침입이 아니라 mobile app, cloud TSP, T-box, infotainment, wireless links, ECU, [[CAN]] 또는 [[Automotive Vehicle Ethernet]]으로 이어지는 다단계 경로로 보는 관점이다. source의 통합적 가치가 가장 잘 드러나는 개념이다.

이 관점은 왜 [[Collaborative IDS]]와 collaborative IDS/IPS가 필요한지 설명한다. 개별 네트워크에서 정상처럼 보이는 이벤트도 여러 계층을 연결하면 명백한 공격 연쇄가 될 수 있기 때문이다.

또한 예방 설계 역시 이 개념을 따라 달라진다. 인증, 필터링, anomaly detection, MTD, distributed learning은 각각의 지점에서 따로 작동하는 것이 아니라, 공격 이동을 끊는 연동된 통제 집합으로 설계되어야 한다.