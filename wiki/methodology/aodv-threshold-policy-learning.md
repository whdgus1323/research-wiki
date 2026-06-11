---
type: methodology
title: AODV threshold policy learning
created: 2026-06-11
updated: 2026-06-11
tags: [methodology, aodv, regression, teacher-policy]
related: [aodv, offline-teacher-policy-distillation, omnetpp, v2x-validation]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# AODV threshold policy learning

[[AODV threshold policy learning]]은 AODV routing 상황에서 상태 feature로부터 `(low, high)` threshold pair를 예측하는 전체 실험 파이프라인을 가리킨다. 이 방법은 runtime online learning이 아니라 [[offline-teacher-policy-distillation]] 위에 구축된다.

핵심 절차는 다음과 같다. 먼저 decision log와 future outcome log를 결합해 state별 candidate threshold score를 계산한다. 이후 각 state에서 최고 score pair를 teacher target으로 선정하고, neural network regression으로 이를 근사한다. 마지막으로 학습된 weight를 [[OMNeT++]] 설정 형식으로 export해 runtime scenario에서 평가한다.

이 방법론의 강점은 offline supervision과 runtime evaluation을 연결한다는 점이다. 반면 한계도 명확하다. train teacher table에 없는 완전 신규 state 일반화가 직접 검증되지 않았고, regression loss는 semantic constraint를 강제하지 않아 [[threshold-collapse]] 같은 failure mode가 발생할 수 있다.

따라서 이 방법론은 예측 정확도 자체보다, 어떤 teacher score가 어떤 runtime mechanism을 유도하는지를 함께 평가해야 한다. 그 점에서 [[v2x-validation]]과 [[stability-through-suppression]] 해석이 필수적이다.