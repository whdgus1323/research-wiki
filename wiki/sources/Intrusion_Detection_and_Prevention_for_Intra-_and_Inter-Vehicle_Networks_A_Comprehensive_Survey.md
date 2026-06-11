---
type: source
title: Intrusion Detection and Prevention for Intra- and Inter-Vehicle Networks: A Comprehensive Survey
authors: [Aya El-Fatyany, Jabar Mahmood, Michael Abebe Berwo, Xiaohang Wang, Li Lu, Qiang Xue, Kui Ren]
year: 2026
url: ""
venue: IEEE Communications Surveys & Tutorials
created: 2026-06-11
updated: 2026-06-11
tags: [vehicular-security, ids, ips, survey, can, v2x]
related: [can, automotive-vehicle-ethernet, dsrc, c-v2x, obd-ii, intrusion-detection-system, intrusion-prevention-system, collaborative-ids, moving-target-defense, can-ids-taxonomy, mutual-authentication-based-ips, blockchain-based-ips, extended-attack-chain]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Intrusion Detection and Prevention for Intra- and Inter-Vehicle Networks: A Comprehensive Survey

이 문서는 2020년대 중반 차량 보안 연구를 정리하는 종합 survey로, [[Intrusion Detection System]]과 [[Intrusion Prevention System]]을 차량 내부 네트워크와 차량 간 네트워크를 가로지르는 하나의 연속된 문제로 본다. 핵심 문제의식은 개별 링크나 단일 ECU 수준의 방어만으로는 실제 공격 연쇄를 충분히 포착하기 어렵다는 점이며, 이를 위해 [[Collaborative IDS]]와 장기적으로는 collaborative IDS/IPS가 필요하다고 주장한다.

문헌의 구조는 크게 세 축으로 읽힌다. 첫째, [[CAN]], [[Automotive Vehicle Ethernet]], [[DSRC]], [[C-V2X]], WiFi, Bluetooth 등으로 이어지는 네트워크별 공격면과 IDS 연구 흐름을 정리한다. 둘째, rule-based에서 ML, DL, hybrid로 확장된 [[CAN IDS taxonomy]]를 중심으로 경량성, unknown attack detection, label scarcity, adversarial robustness 같은 공통 제약을 비교한다. 셋째, 탐지 이후의 대응으로서 인증, 필터링, [[Moving Target Defense]], [[Mutual Authentication Based IPS]], [[Blockchain Based IPS]]를 묶어 예방 계층을 설명한다.

이 source의 가장 큰 기여는 intra-vehicle과 inter-vehicle을 별개의 분야로 나누기보다 연결된 공격면으로 다룬다는 점이다. 특히 mobile app, cloud TSP, T-box, ECU, CAN/AVE, RSU, OBU를 묶는 [[Extended Attack Chain]] 관점은 차량 보안 연구를 단순 패킷 분류 문제에서 시스템적 방어 문제로 확장한다.

동시에 한계도 분명하다. survey는 통합성과 IPS를 차별점으로 내세우지만 실제 서술 비중은 여전히 CAN IDS와 인증 중심 inter-vehicle IPS에 크게 쏠려 있다. 또한 “prevention”으로 분류된 연구 중 상당수는 실제 차단 메커니즘보다 인증·키 합의·프라이버시 프로토콜 설계에 집중되어 있어, IDS 이후의 능동적 차단을 무엇으로 볼 것인지 개념 경계가 다소 넓다.

향후 위키에서는 세 가지 추적이 중요하다. 첫째, [[Collaborative IDS]]의 실제 아키텍처와 공개 평가 체계. 둘째, [[Automotive Vehicle Ethernet]] 및 inter-vehicle 환경의 실차 기반 데이터셋 성숙도. 셋째, [[Blockchain Based IPS]]와 [[Mutual Authentication Based IPS]]가 차량의 지연·안전 요구를 만족하면서 실제 예방 효과를 제공하는지에 대한 실증 비교다.