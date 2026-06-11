---
type: concept
title: v2x-validation
created: 2026-06-11
updated: 2026-06-11
tags: [validation, experiment, simulation, field-test]
related: [opencda, pre-communication, during-communication, post-communication, hardware-in-the-loop, vehicle-in-the-loop]
sources: ["Vehicle‑to‑Everything Communication in Intelligent Connected.pdf"]
---
# v2x-validation

[[v2x-validation]]은 V2X 연구를 formal methods, simulation, testing, field test, in-chamber test, HiL, ViL까지 포함해 검증하는 개념이다. 이 source는 deployment readiness를 평가하려면 단일 simulator 결과만으로는 부족하다고 본다.

중요한 점은 validation 구조도 [[pre-communication]], [[during-communication]], [[post-communication]]의 단계 구분을 반영한다는 것이다. CARLA는 perception 쪽에, OpenCDA와 SUMO 결합은 communication-aware cooperative driving 쪽에 더 강하게 연결된다.