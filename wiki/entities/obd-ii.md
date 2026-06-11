---
type: entity
title: OBD-II
created: 2026-06-11
updated: 2026-06-11
tags: [attack-surface, diagnostic, physical-access]
related: [can, attack-surface, intrusion-prevention-system]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# OBD-II

[[OBD-II]]는 차량 진단 포트이자 대표적인 물리 공격 진입점으로 반복적으로 등장한다. survey는 무선 침입뿐 아니라 정비 인터페이스와 직접 연결되는 유선 접근이 여전히 중요하다는 점을 강조한다.

OBD-II가 중요한 이유는 공격자가 낮은 복잡도로 [[CAN]] 트래픽에 접근하거나 재프로그래밍·메시지 주입을 수행할 수 있기 때문이다. 따라서 차량 보안에서 공격 표면 분석은 무선만이 아니라 OBD-II 같은 유지보수 인터페이스를 반드시 포함해야 한다.

예방 측면에서는 인증, 필터링, 포트 접근 통제, 침입 발생 시 메시지 차단 정책이 연결되지만, 실제 현장 운용에서는 정비 호환성과 보안 강화를 함께 만족해야 하는 제약이 크다.