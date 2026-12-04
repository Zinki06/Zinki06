<div align="center">

## 변지민 (Jimin Byeon)

**로보틱스 · 비전-언어 기반 조작 · 인간-로봇 상호작용**  
세종대학교 AI로봇학과 Interactive Robotics Lab 학부연구생

사람의 말과 손짓을 로봇의 행동으로 바꾸는 시스템을 만들고, ROS 2로 실물 로봇에서 검증합니다.

[View in English](README.md)

<a href="mailto:jimmy.byeon@sju.ac.kr"><img src="https://img.shields.io/badge/Email-jimmy.byeon%40sju.ac.kr-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Lab-Interactive%20Robotics%20Lab-0b1f4b?style=flat-square" alt="Lab"/>

</div>

---

### 다뤄 본 로봇

| 로봇 | 종류 | 환경 | 한 일 |
|---|---|---|---|
| **Rainbow Robotics RB5-850** | 6축 협동로봇 | ROS 2 Humble, RealSense D435i | VLM 기반 인간-로봇 핸드오버, 관절공간 RRT + IK로 지시어 명령 실행 (Actuators 2026) |
| **Doosan Robotics H2017** | 6축 협동로봇 | — | 협동로봇 운용 |
| **Doosan Robotics A0509** | 6축 협동로봇 | — | 협동로봇 운용 |
| **ROBOTIS OpenMANIPULATOR-X** | 4관절 + 그리퍼 | ROS Noetic → ROS 2 Humble | 비전-언어 조작 시스템(ICROS 2025 학부생 논문상), 모바일 매니퓰레이터의 팔 |
| **ROBOTIS TurtleBot3 Waffle Pi** | 모바일 베이스 | ROS 2 Humble, Nav2, SLAM + AMCL | 스테이션 순회·물체 접근·수거 지점 주행 (2026 한이음 드림업) |

---

### 논문

| 등급 | 논문 | 게재처 |
|---|---|---|
| ![SCIE](https://img.shields.io/badge/SCIE-JCR%20Q2-e0115f?style=flat-square) ![Scopus](https://img.shields.io/badge/Scopus-orange?style=flat-square) | **A Prompt-Driven Vision-Language Framework for Deictic Interpretation in Human-Robot Handover**<br>**변지민**(제1저자), 유송민, 박규민* | *Actuators* 15(6), 345, MDPI, 2026.06 · [논문](https://www.mdpi.com/2076-0825/15/6/345) · [DOI](https://doi.org/10.3390/act15060345) |
| ![KCI](https://img.shields.io/badge/KCI-등재-0b1f4b?style=flat-square) | **페르소나 반영 LLM 기반 시뮬레이션 환경 생성**<br>김시현, **변지민**, 박규민* | 제어·로봇·시스템학회 논문지 32(10), pp. 1370–1379, 2026.10 · [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE13003074) · [DOI](https://doi.org/10.5302/J.ICROS.2026.26.0184) |
| ![Conf](https://img.shields.io/badge/국내%20학술대회-gray?style=flat-square) | **범용 인터랙티브 로봇 조작을 위한 비전-언어 모델 기반 AI 시스템**<br>**변지민**(제1저자), 유송민, 김기현, 박규민* | 제40회 제어로봇시스템학회 학술대회(ICROS 2025), pp. 1120–1121, 2025.06 · 🏆 학부생 논문상 · [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12313642) |

---

### 대표 프로젝트

**협동로봇 지시어 핸드오버** · RB5-850 · 2025–2026  
"이거 줘", "저기 놔"처럼 말만으로는 풀리지 않는 지시를 음성·손 동작·장면 맥락으로 해석해 물체를 건네고 받습니다.
- 파인튜닝 없는 계층형 프롬프트: 의도 분류 → 시공간 그라운딩 → 출력 자기검증
- 4개 시나리오 × 20회 실물 실험에서 **명령 해석 정확도 100%** (pick-and-place, 로봇→사람, 사람→로봇, 시간적 지시어)
- 영어 프롬프트 + 한국어 명령 조건에서도 동작, rosbag 기반 음성·영상 동기 기록, 관절공간 RRT 실행
- Stack: `ROS 2 Humble` `Gemini` `MediaPipe` `RealSense D435i` `RB5-850`

**실내 정리 모바일 매니퓰레이터** · TurtleBot3 + OpenMANIPULATOR-X · 2026 한이음 드림업 · [Code](https://github.com/Zinki06/MobileManipulator)  
바닥의 물체를 찾아 집어 수거 지점으로 옮기는 과정을 ROS 2 한 임무로 묶었습니다.
- 재시도·복구를 포함한 25개 상태의 임무 상태 머신, Jetson Orin Nano 위 자체 ROS 2 패키지 8개
- 직접 수집한 5종 824장으로 YOLOv11s 학습, SAM2 마스크 단면으로 휜 물체의 몸통 파지점 계산
- Gemini는 처리 대상 *선택*만 담당(JSON 스키마 검증, 규칙 기반 폴백), 좌표·IK는 기하 모듈이 계산
- 파지 전 IK·손가락–바닥 여유 검증, 그리퍼 간격으로 인양 판정, 손목 카메라 외부 파라미터 보정(약 4 cm)
- 위치추정: 천장 ArUco → 바닥 마커 map→odom 보정 → SLAM 지도 + AMCL(Nav2)로 발전
- Stack: `ROS 2 Humble` `Nav2` `YOLOv11` `SAM2` `Gemini API` `Jetson Orin Nano`

**[Vision-Language 로봇 조작 시스템](./projects/Vision-Language-Robotic-Manipulation.ko.md)** · OpenMANIPULATOR-X · 2025  
손가락 포인팅 + 음성 → 대상 물체·목표 위치 추론 → 로봇팔 실행.
- YOLOv8·MiDaS·MediaPipe·GPT-4o 3단계 프롬프팅, main/coordinator ROS 노드 직접 설계
- 🏆 ICROS 2025 학부생 논문상
- Stack: `ROS Noetic` `YOLOv8` `MiDaS` `MediaPipe` `GPT-4o`

**페르소나 반영 시뮬레이션 환경 생성** · Isaac Sim · 2026  
LLM·이미지 생성·SAM 2/SAM 3D로 자산 라이브러리 없이 책상 환경을 만들어 Isaac Sim에 배치, 선제적 정리 행동 학습용 데이터를 생성합니다.

<details>
<summary>기타 프로젝트</summary>

- **[Vibe-HandTune with LLM](./projects/Vibe-HandTune-with-LLM.ko.md)** — 제스처 + Whisper 음성 EDM 컨트롤러 (`MediaPipe` `Whisper` `TouchDesigner`)
- **[가치있다](./projects/Gachiitda.ko.md)** — Growthon 2025 재능기부 매칭 웹앱, 백엔드 (`React` `Express` `MongoDB`)
- **Team UI:MI** — 학생 창업팀 CTO

</details>

---

### 기술 스택

**Robotics**  
<img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/ROS-Noetic-22314E?style=flat-square&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/Nav2-SLAM%20·%20AMCL-22314E?style=flat-square"/> <img src="https://img.shields.io/badge/TF%20·%20URDF%20·%20IK-22314E?style=flat-square"/> <img src="https://img.shields.io/badge/PyBullet-gray?style=flat-square"/> <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Jetson%20Orin%20Nano-76B900?style=flat-square&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/RealSense%20D435i-0071C5?style=flat-square&logo=intel&logoColor=white"/>

**Perception & AI**  
<img src="https://img.shields.io/badge/YOLOv8%20/%20v11-00FFFF?style=flat-square&logo=yolo&logoColor=black"/> <img src="https://img.shields.io/badge/SAM2-0467DF?style=flat-square&logo=meta&logoColor=white"/> <img src="https://img.shields.io/badge/MediaPipe-0097FF?style=flat-square&logo=google&logoColor=white"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/> <img src="https://img.shields.io/badge/GPT--4o-412991?style=flat-square&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>

**Languages & Tools**  
<img src="https://skillicons.dev/icons?i=python,cpp,linux,docker,git,vscode" alt="Languages and tools"/>

---

### 수상

| | | |
|:-:|:-:|:-:|
| <img src="./assets/awards/icros2025-award.jpg" width="220" alt="ICROS 2025 학부생 논문상"/> | <img src="./assets/awards/creative-learning-award.jpg" width="220" alt="창의학습공동체 우수상"/> | <img src="./assets/awards/academic-advising-award.jpg" width="220" alt="Academic Advising 수기 공모전 동상"/> |
| ICROS 2025 학부생 논문상 | 창의학습공동체 우수상 (팀장) | Academic Advising 수기 공모전 동상 |

- **2026.11** 2026 AI로봇학과 학술제 2등 (인공지능융합대학학장상)
- **2025.12** 2025 우수 Academic Advising 수기 공모전 동상 — 세종대학교 대양휴머니티칼리지
- **2025.11** 세종드림블록 우수사례 공유회 우수상 — 세종대학교 · 고용노동부
- **2025.08** 창의학습공동체 우수상 (팀 LLM 패스파인더 팀장) — 세종대학교 교수학습개발센터
- **2025.06** ICROS 2025 학부생 논문상 — 제어·로봇·시스템학회

---

### 연락처
- GitHub: [@Zinki06](https://github.com/Zinki06)
- Email: [jimmy.byeon@sju.ac.kr](mailto:jimmy.byeon@sju.ac.kr)
- Lab: Interactive Robotics Lab (지도교수 박규민)
