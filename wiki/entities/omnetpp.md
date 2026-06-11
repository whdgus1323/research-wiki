---
type: entity
title: OMNeT++
created: 2026-06-11
updated: 2026-06-11
tags: [simulation, network-simulator, experiment]
related: [aodv, v2x-validation, offline-teacher-policy-distillation, aodv-threshold-policy-learning]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# OMNeT++

[[OMNeT++]]는 이번 연구에서 학습된 threshold policy를 runtime 실험으로 연결하는 simulation 도구다. `v.7_regression.ipynb`는 학습된 neural network weight를 OMNeT++ `.ini` 스타일 라인으로 export하며, 이를 통해 offline teacher approximation 결과가 실제 routing scenario에서 어떤 동작을 보이는지 점검한다.

이 도구의 의미는 단순한 실행 환경을 넘는다. notebook 내부의 예측 metric과 OMNeT++ runtime 결과가 분리되어 있기 때문에, [[v2x-validation]] 관점에서 offline accuracy와 scenario-level utility를 구분하는 검증 체계를 가능하게 한다.

이번 source는 OMNeT++ 기반 runtime 검증이 없으면 threshold regression의 실효성을 주장하기 어렵다는 점을 분명히 보여준다. 즉, supervised prediction 성능은 필요 조건일 수 있지만, 실제 routing 개선의 증거는 OMNeT++ scenario 결과에서만 확보된다.