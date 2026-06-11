---
type: concept
title: single-view-dataset
created: 2026-06-11
updated: 2026-06-11
tags: [dataset, perception, autonomous-driving, benchmark]
related: [multi-view-dataset, v2x-dataset, dataset-enhancement]
sources: ["Vehicle‑to‑Everything Communication in Intelligent Connected.pdf"]
---
# single-view-dataset

[[single-view-dataset]]은 단일 차량 또는 단일 관측 시점 중심으로 수집된 자율주행 데이터셋 범주다. 이 source는 KITTI, nuScenes, Argoverse, Waymo 계열을 이 축에 배치하며, 객체 탐지와 추적의 기초 benchmark로 본다.

하지만 single-view dataset은 시야 제한, blind spot, adverse weather 취약성, 깊이 추정 불확실성 때문에 cooperative perception 평가에는 한계가 있다. 이러한 한계가 [[multi-view-dataset]]과 [[v2x-dataset]]의 필요성을 강화한다.