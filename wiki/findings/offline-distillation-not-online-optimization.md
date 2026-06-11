---
type: finding
title: Offline distillation, not online optimization
source: "[[RESEARCH_SUMMARY_2026-06-11]]"
confidence: high
replicated: false
created: 2026-06-11
updated: 2026-06-11
tags: [finding, methodology, aodv, teacher-policy]
related: [offline-teacher-policy-distillation, aodv-threshold-policy-learning, v2x-validation]
sources: ["RESEARCH_SUMMARY_2026-06-11.md"]
---
# Offline distillation, not online optimization

이번 source가 직접 확인한 가장 중요한 방법론적 사실은 현재 파이프라인이 online optimization이 아니라는 점이다. notebook 구조상 시스템은 runtime에서 threshold를 탐색하지 않고, offline 로그에서 만든 teacher threshold를 supervised regression으로 근사한다.

이 finding의 의미는 성능 해석 범위를 제한한다는 데 있다. 예측 모델이 잘 학습되었다는 사실은 teacher score를 잘 근사했다는 뜻이지, runtime routing objective를 직접 최적화했다는 뜻은 아니다. 따라서 threshold prediction metric과 실제 scenario utility는 구분되어야 한다.

이 finding은 [[offline-teacher-policy-distillation]] 개념 페이지와 [[v2x-validation]]의 검증 원칙을 뒷받침한다.