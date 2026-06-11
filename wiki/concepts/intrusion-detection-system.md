---
type: concept
title: Intrusion Detection System
created: 2026-06-11
updated: 2026-06-11
tags: [ids, detection, vehicular-security]
related: [intrusion-prevention-system, can-ids-taxonomy, collaborative-ids, automotive-vehicle-ethernet]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Intrusion Detection System

[[Intrusion Detection System]]은 차량 내부와 차량 간 통신에서 비정상 행위, 악성 메시지, 공격 징후를 감지하는 메커니즘이다. 이 source에서는 단순한 패킷 분류기를 넘어, 물리 신호 분석, sequence modeling, distributed monitoring까지 포함하는 넓은 범주로 사용된다.

survey가 보여주는 핵심 변화는 IDS 연구가 attack type 중심 분류에서 배치 제약 중심 분류로 이동했다는 점이다. 즉 정확도뿐 아니라 경량성, unknown attack detection, label scarcity, adversarial robustness, 전력 소비, 실행 시간까지 함께 고려한다.

또한 차량 IDS는 intra-vehicle과 inter-vehicle을 따로 최적화하는 접근만으로는 한계가 있다. mobile app, cloud, RSU, OBU, ECU를 거치는 공격 연쇄를 고려하면 [[Collaborative IDS]]가 점점 더 중심 개념이 된다.