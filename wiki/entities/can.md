---
type: entity
title: CAN
created: 2026-06-11
updated: 2026-06-11
tags: [intra-vehicle, bus, ids, ips]
related: [automotive-vehicle-ethernet, obd-ii, intrusion-detection-system, can-ids-taxonomy, moving-target-defense]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# CAN

[[CAN]]은 차량 내부 네트워크의 사실상 표준 버스로 제시되며, 이 source 전체에서 가장 많은 방어 연구가 축적된 영역이다. survey는 차량 IDS 연구의 상당 부분이 CAN을 중심으로 발전해 왔다고 정리한다.

CAN 보안 연구는 크게 두 방향으로 전개된다. 하나는 메시지 주기, 빈도, ID 패턴을 감시하는 네트워크 수준 탐지이고, 다른 하나는 전압, 비트 타이밍, 송신기 특성을 활용하는 물리 신호 수준 탐지다. 이 두 축은 [[CAN IDS taxonomy]]와 [[Voltage Fingerprinting]] 흐름으로 이어진다.

CAN은 공격 표면 측면에서도 핵심 위치를 차지한다. [[OBD-II]]를 통한 물리 접근, 재프로그래밍 인터페이스, infotainment 연계 경로, 무선 침입 이후의 lateral movement가 최종적으로 CAN에 도달하는 시나리오가 반복적으로 강조된다. 이 때문에 CAN은 단독 네트워크라기보다 [[Extended Attack Chain]]의 말단이자 핵심 영향 지점으로 읽어야 한다.

예방 측면에서는 메시지 폐기, ECU 격리, 인증 기반 보호, [[Moving Target Defense]] 기반 CAN ID shuffling 같은 접근이 제시된다. 다만 survey가 보여주는 바에 따르면, 탐지 대비 예방 연구는 아직 상대적으로 적고, 실제 실시간성·진단 호환성·안전성 평가도 충분히 표준화되지 않았다.