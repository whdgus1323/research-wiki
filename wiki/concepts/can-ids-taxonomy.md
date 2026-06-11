---
type: concept
title: CAN IDS taxonomy
created: 2026-06-11
updated: 2026-06-11
tags: [can, ids, taxonomy, machine-learning]
related: [can, intrusion-detection-system, collaborative-ids]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# CAN IDS taxonomy

[[CAN IDS taxonomy]]는 이 source가 CAN 보안 연구를 구조화하는 핵심 틀이다. 기본 분류는 rule-based, conventional ML-based, DL-based, hybrid models로 구성된다.

rule-based 계열은 메시지 주기, ID 빈도, 프로토콜 일관성, 물리 신호 규칙을 활용한다. ML/DL 계열은 feature selection, imbalance handling, unknown attack detection, sequence and payload modeling, transfer learning, lightweight deployment 등으로 확장된다. hybrid 계열은 서로 다른 표현과 모델을 결합해 정확도와 일반화를 동시에 노린다.

이 taxonomy의 의미는 단순 분류표에 그치지 않는다. source는 CAN IDS 연구가 데이터 품질, 경량성, adversarial robustness, explainability 같은 실제 배치 문제를 축으로 진화하고 있음을 보여주며, 이는 다른 vehicular IDS 영역에도 반복되는 패턴으로 연결된다.