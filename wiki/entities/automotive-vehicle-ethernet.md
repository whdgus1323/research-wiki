---
type: entity
title: Automotive Vehicle Ethernet
created: 2026-06-11
updated: 2026-06-11
tags: [intra-vehicle, ethernet, real-time, ids]
related: [can, intrusion-detection-system, collaborative-ids, extended-attack-chain]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Automotive Vehicle Ethernet

[[Automotive Vehicle Ethernet]]은 고대역폭 차량 애플리케이션을 위한 내부 네트워크로 설명되며, 카메라·센서·도메인 통합이 확대될수록 중요성이 커지는 대상으로 다뤄진다. survey는 CAN 중심 기존 review가 이 영역을 충분히 다루지 못했다고 비판한다.

이 영역의 IDS 연구는 고속 트래픽과 실시간성 제약 때문에 정확도만이 아니라 계산 복잡도와 지연을 함께 다뤄야 한다. 따라서 unknown attack detection과 lightweight inference가 동시에 핵심 과제로 제시된다.

source는 AVE 연구가 독립된 하위 분야로 성장하고 있음을 보여주지만, 공개 데이터셋과 실차 기반 비교의 성숙도는 [[CAN]]보다 낮아 보인다는 긴장도 함께 드러낸다. 이 점은 향후 [[Collaborative IDS]]나 [[Extended Attack Chain]] 연구에서 중요한 공백으로 남는다.