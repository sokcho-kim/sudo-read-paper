# sudo-read-paper

Couldn't read papers as a normal user, so I tried sudo.

## Index

| # | 날짜 | 논문 | 분야 | 노트 | 발표 |
|---|------|------|------|------|------|
| 1 | 2026-08-08 | [X-VARS: Introducing Explainability in Football Refereeing with Multi-Modal Large Language Models](https://arxiv.org/abs/2404.06332) | Multimodal LLM / Sports | [note](papers/2026-08-08-x-vars/note.md) · [review](papers/2026-08-08-x-vars/review.md) | [slides](papers/2026-08-08-x-vars/slides.md) |
| 2 | 2026-08-18 | [Recent use of deep learning techniques in clinical applications based on gait: a survey](https://doi.org/10.1093/jcde/qwab054) | Deep Learning / Gait / Clinical | [note](papers/2026-08-18-gait-dl-survey/note.md) | - |
| 3 | 2026-08-25 | [Machine Learning Models for Reliable Gait Phase Detection Using Lower-Limb Wearable Sensor Data](https://doi.org/10.3390/app16031397) | Machine Learning / Gait Phase / Wearable | [note](papers/2026-08-25-gait-phase-detection/note.md) · [assets](papers/2026-08-25-gait-phase-detection/assets/) | [slides](papers/2026-08-25-gait-phase-detection/slides.md) |
| 4 | 2026-10-19 | [τ-Voice: Benchmarking Full-Duplex Voice Agents on Real-World Domains](https://arxiv.org/abs/2603.13686) | Voice Agent / Evaluation / Tool Use | [note](papers/2026-10-19-tau-voice/note.md) · [assets](papers/2026-10-19-tau-voice/assets/) | - |
| 5 | 2026-10-19 | [Voice Agents under Acoustic Stress: From Signal Degradation to Interaction and Action](https://arxiv.org/abs/2609.29452) | Voice Agent / Robustness / Evaluation | [note](papers/2026-10-19-voice-agents-acoustic-stress/note.md) · [assets](papers/2026-10-19-voice-agents-acoustic-stress/assets/) | - |
| 6 | 2026-10-19 | [EVA-Bench: A New End-to-end Framework for Evaluating Voice Agents](https://arxiv.org/abs/2605.13841) | Voice Agent / Evaluation / Benchmark | [note](papers/2026-10-19-eva-bench/note.md) · [assets](papers/2026-10-19-eva-bench/assets/) | - |
| 7 | 2026-10-20 | [Refuse without Refusal: A Structural Analysis of Safety-Tuning Responses for Reducing False Refusals in Language Models](https://arxiv.org/abs/2609.04714v1) | LLM / Safety Tuning / False Refusal | [note](papers/2026-10-20-refuse-without-refusal/note.md) · [assets](papers/2026-10-20-refuse-without-refusal/assets/) | - |
| 8 | 2026-11-18 | [Simulating ideal assistive devices to reduce the metabolic cost of walking with heavy loads](https://doi.org/10.1371/journal.pone.0180320) | Musculoskeletal Simulation / OpenSim / Exoskeleton | [note](papers/2026-11-18-dembia-ideal-assistive-devices/note.md) · [assets](papers/2026-11-18-dembia-ideal-assistive-devices/assets/) | - |
| 9 | 2026-11-18 | [OpenSim Moco: Musculoskeletal optimal control](https://doi.org/10.1371/journal.pcbi.1008493) | Musculoskeletal Simulation / OpenSim / Optimal Control | [note](papers/2026-11-18-opensim-moco/note.md) · [assets](papers/2026-11-18-opensim-moco/assets/) | - |
| 10 | 2026-12-02 | [A Gait-Conditioned Human-in-the-Loop Optimization Framework Based on Gait–Assistance–Response Relationship Model for Exoskeleton Assistance](https://doi.org/10.3390/bioengineering13101210) | Exoskeleton / HIL Optimization / sEMG | [note](papers/2026-12-02-han-gait-conditioned-hilo/note.md) · [assets](papers/2026-12-02-han-gait-conditioned-hilo/assets/) | [slides](papers/2026-12-02-han-gait-conditioned-hilo/slides.md) |

## 구조

- `papers/YYYY-MM-DD-슬러그/` — 논문 하나당 폴더 하나 (`note.md` + 발표 시 `slides.md`, `assets/`)
- `templates/` — 요약(`summary.md`) · 정독(`review.md`) · 발표(`slides.md`, Marp) 템플릿
- 논문 PDF 원본은 커밋하지 않음 (노트에 원문 링크 기록)

노트 상태: `summary → deep → presented`. 발표자료 형식: Marp 마크다운. 변환 예시:

```bash
npx @marp-team/marp-cli papers/<폴더>/slides.md -o slides.pptx
```
