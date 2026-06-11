---
type: concept
title: Intrusion Prevention System
created: 2026-06-11
updated: 2026-06-11
tags: [ips, prevention, response]
related: [intrusion-detection-system, mutual-authentication-based-ips, blockchain-based-ips, moving-target-defense]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Intrusion Prevention System

[[Intrusion Prevention System]]은 침입을 감지하는 데서 멈추지 않고, 유해 패킷 폐기, ECU 격리, 인증 실패 처리, 필터링, 구성 변경 같은 능동적 대응을 수행하는 계층이다. source는 IDS와 IPS를 분리해 다루면서도 두 기능이 실제 차량 환경에서는 밀접히 결합된다고 본다.

intra-vehicle에서는 authentication, firewall/filter, [[Moving Target Defense]]가 핵심 분류로 제시된다. inter-vehicle에서는 주로 [[Mutual Authentication Based IPS]]와 [[Blockchain Based IPS]]가 비중 있게 다뤄진다.

다만 이 survey가 보여주는 중요한 긴장은, 예방 연구의 상당 부분이 실제 차단 제어보다는 인증·키 합의·프라이버시 보호 프로토콜에 집중되어 있다는 점이다. 따라서 IPS라는 용어를 읽을 때는 “실제 차단 메커니즘”과 “사전 접근 통제 설계”를 구분해서 해석할 필요가 있다.