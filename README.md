# VR-SRA · 보조로봇팔의 작업공간과 사용자 감각

**추가된 로봇팔의 작업공간을 사람은 얼마나 정확하게 인지할 수 있을까?**

VR에서 보조로봇팔의 상단·하단 작업공간을 구현하고, 30명의 사용자 실험을 통해 위치 감각, 신체주변공간 인식, embodiment를 비교했습니다.

**김두용 · 제1저자** | 한양대학교 HCI Lab | 한국컴퓨터그래픽스학회논문지(KCGS), 2025

[📄 논문 DOI](https://doi.org/10.15701/kcgs.2025.31.3.35) · [🏫 대학 연구성과](https://hanyang.scholarworks.kr/item/81051a0f-e739-4cdb-bacb-e957ea269e1b)

## 🎬 실험 시연

<a href="https://github.com/ddoo0922/ddoo0922/blob/main/assets/sra-vr-demo.gif"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="https://github.com/ddoo0922/ddoo0922/raw/main/assets/sra-vr-demo.gif"><img src="https://github.com/ddoo0922/ddoo0922/raw/main/assets/sra-vr-poster.png" alt="참가자의 VR 조작과 가상 보조로봇팔의 움직임을 함께 보여주는 연구 시연" width="640"></picture></a>

VR 참가자와 가상 보조로봇팔의 반응을 함께 보여주는 8초 반복 GIF입니다.

## 🔎 연구 질문

보조로봇팔(Supernumerary Robotic Arm, SRA)은 기존 신체에 추가적인 팔을 제공하는 착용형 로봇입니다. 로봇팔의 가동범위를 넓히는 것과 사용자가 그 범위를 자신의 활동 공간으로 인지하는 것은 별개의 문제입니다.

이 연구는 **보조로봇팔의 작업공간에 따라 사용자의 감각과 적응이 달라지는지**를 평가합니다.

## 🛠 구현과 내 기여

**Unity · C# · VR HMD · Tracker · Inverse Kinematics · Arduino**

- **연구 주제와 실험 설계**: 상단·하단 작업공간 비교, 훈련 전후 측정, 평가 과제 구성
- **VR 실험환경 구현**: HMD·Tracker 입력과 IK를 이용한 가상 보조로봇팔 제어
- **하드웨어·피드백 연동**: Arduino 기반 촉각 피드백과 시각 자극을 결합한 실험 시스템 구현
- **사용자 실험과 분석**: 30명 대상 실험 진행, 행동·설문 데이터 수집 및 통계 분석

## 🧪 실험 설계

30명 모두 상단형(SRA-URM)과 하단형(SRA-LRM)을 경험하는 **집단 내 반복측정 설계**입니다. 훈련 전후의 행동 지표와 조건별 embodiment 설문을 평가했습니다.

| 평가 대상 | 과제·방법 | 측정값 |
| --- | --- | --- |
| Proprioception · 로봇팔 위치 감각 | JPRT: 시각정보 없이 이전 자세 재현 | 팔꿈치·손목·손끝의 3D 위치 재현 오차 |
| Peripersonal Space · 신체주변공간 인식 | CCT: 시각·촉각 자극의 일치 여부에 따른 반응 비교 | 반응시간·응답 정확도 |
| Sense of Embodiment | 14문항, 7점 척도 설문 | 신체소유감·행위감·자기위치감 |

## 📊 주요 결과

- **로봇팔 위치 감각**: 훈련 이후 상단형 SRA에서 하단형보다 자세 재현 정확도가 높았습니다.
- **신체주변공간 인식**: 훈련 이후 두 조건 모두 향상됐으며, 작업공간에 따른 차이는 나타나지 않았습니다.
- **Embodiment 설문**: 상단형과 하단형 사이에 유의한 차이는 나타나지 않았습니다.

**설계 시사점**: 보조로봇팔을 설계할 때 물리적 가동범위와 함께, 사용자가 추가된 작업공간에 적응하고 위치를 인지하는 특성을 고려해야 합니다.

이 결과는 VR 사용자 실험에서 얻었습니다. 실제 로봇의 무게, 충돌 우려 등 물리적·심리적 요인이 포함된 현장 사용성으로 일반화하려면 추가 검증이 필요합니다.

## 📚 논문과 자료

> 김두용, 김지환, 김광욱. (2025). 보조 신체 로봇 팔의 작업 공간에 따른 사용자의 감각에 대한 연구. 한국컴퓨터그래픽스학회논문지, 31(3), 35–44. https://doi.org/10.15701/kcgs.2025.31.3.35

**English title**: Impact of Motion Capabilities in Supernumerary Robot Arms

이 저장소는 연구 개요와 시연을 소개합니다. Unity 프로젝트 소스코드와 원시 실험 데이터는 포함하지 않습니다.

## ✉️ Contact

[김두용 · rlaendyd0147@gmail.com](mailto:rlaendyd0147@gmail.com) · [GitHub](https://github.com/ddoo0922)
