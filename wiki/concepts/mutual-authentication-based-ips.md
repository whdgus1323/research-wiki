---
type: concept
title: Mutual Authentication Based IPS
created: 2026-06-11
updated: 2026-06-11
tags: [ips, authentication, v2x, privacy]
related: [intrusion-prevention-system, blockchain-based-ips, c-v2x, dsrc]
sources: ["Intrusion_Detection_and_Prevention_for_Intra-_and_Inter-Vehicle_Networks_A_Comprehensive_Survey.pdf"]
---
# Mutual Authentication Based IPS

[[Mutual Authentication Based IPS]]는 inter-vehicle 환경에서 차량, RSU, OBU, 인프라 노드가 서로의 정당성을 확인해 악성 참여자를 사전에 배제하려는 예방 접근이다. source에서는 inter-vehicle IPS의 가장 큰 비중을 차지하는 범주로 정리된다.

세부 연구는 PKI, hash, symmetric cryptography, MAC, asymmetric cryptography, hybrid cryptography, privacy-preserving authentication, batch verification 등으로 세분된다. 공통적으로 MiTM, replay, impersonation, DoS 완화와 anonymity 보장을 함께 주장한다.

다만 이 범주의 중요한 해석상 문제는, 많은 연구가 인증 프로토콜 설계 자체에 집중하고 실제 침입 차단 로직은 약하게 다룬다는 점이다. 따라서 “IPS”라는 이름과 실제 기능 범위를 구분해 읽어야 하며, 인증 실패 이후 어떤 차단 조치가 안전하게 실행되는지 추가 검토가 필요하다.