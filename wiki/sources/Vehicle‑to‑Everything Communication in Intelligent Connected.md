---
type: source
title: Vehicle-to-Everything Communication in Intelligent Connected Vehicles
authors: [Jiaqiang, E, Xinyu, Chen, Hongming, Zhang, Yi, Zhang]
year: 2025
url: ""
venue: Automotive Innovation
created: 2026-06-11
updated: 2026-06-11
tags: [v2x, survey, intelligent-connected-vehicles, cooperative-perception, dataset, validation]
related: [v2x-communication, v2x-taxonomy, intelligent-connected-vehicles, intelligent-transportation-system, pre-communication, during-communication, post-communication, scenario-analysis, single-view-dataset, multi-view-dataset, v2x-validation, dataset-enhancement, communication-efficiency, communication-security, real-world-driving-scenarios]
sources: ["Vehicle‑to‑Everything Communication in Intelligent Connected.pdf"]
---
# Vehicle-to-Everything Communication in Intelligent Connected Vehicles

이 페이지는 지능형 연결 차량 환경에서의 [[v2x-communication]]을 통신 방식 나열이 아니라, 문제 구조화와 실험 생태계까지 포함한 survey로 정리한다. 문헌의 핵심 기여는 V2X를 [[intelligent-connected-vehicles]]와 [[intelligent-transportation-system]]의 기반 인프라로 위치시키고, 문제를 [[pre-communication]], [[during-communication]], [[post-communication]]의 세 단계로 분해해 해석한 점이다.

저자들은 응용 맥락을 [[scenario-analysis]]로 정리하며, Traffic Control, Information Service, ICV Safety and Security, Smart City의 네 가지 시나리오가 서로 다른 QoS와 계산 요구를 갖는다고 본다. 이 구조는 단일 알고리즘 성능보다 어떤 상황에서 어떤 통신 제약과 sensing 제약이 우세한지를 파악하는 데 유용하다.

문헌은 실험 기반 측면에서도 의미가 크다. [[single-view-dataset]]과 [[multi-view-dataset]]을 구분해 cooperative perception 연구가 어떤 데이터 축 위에서 발전하는지 보여주고, [[v2x-validation]] 문맥에서 CARLA, SUMO, OpenCDA, HiL, ViL 같은 검증 경로를 함께 정리한다. 따라서 이 source는 차량 보안 중심으로 형성된 기존 위키를 perception, communication, dataset, validation으로 확장하는 기준점이 된다.

가장 중요한 후반부 메시지는 [[dataset-enhancement]]다. 기존 autonomous driving 및 V2X dataset은 360도 perception과 temporal reasoning에 지나치게 집중되어 있으며, 더 넓은 [[real-world-driving-scenarios]]를 반영하는 데이터셋이 부족하다고 지적한다. 이 문제의식은 향후 [[communication-security]]와 [[communication-efficiency]]를 포함한 통합 benchmark 설계로 연결될 수 있다.

## 핵심 주장

- V2X는 안전성, 효율, 자율주행 지원, 인프라 협력의 핵심 기반이다.
- stage-based taxonomy는 sensing, synchronization, delay, localization, lossy communication 문제를 구조적으로 정리하는 데 유효하다.
- 시나리오별 요구가 다르므로 scenario-aware 설계가 필요하다.
- cooperative perception 연구는 multi-view/V2X dataset에 점점 더 의존한다.
- 현실 다양성이 부족한 benchmark는 과도하게 특화된 해법을 유도할 수 있다.

## 위키 내 의미

이 source는 기존 [[dsrc]], [[c-v2x]], [[intrusion-detection-system]], [[intrusion-prevention-system]], [[collaborative-ids]] 페이지와 직접 연결되며, 보안 연구를 V2X 전체 연구지형 속에 재배치한다. 특히 앞으로는 IDS/IPS 관점과 cooperative perception 관점을 [[v2x-validation]]이나 상위 synthesis에서 함께 평가하는 구조가 필요함을 시사한다.