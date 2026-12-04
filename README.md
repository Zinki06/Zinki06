<div align="center">

## Jimin Byeon (변지민)

**Robotics · Vision-Language Manipulation · Human-Robot Interaction**  
Undergraduate researcher at the Interactive Robotics Lab, Dept. of AI & Robotics, Sejong University (Seoul)

I build systems that turn human speech and gestures into robot actions, and I test them on real robots with ROS 2.

[한국어로 보기](README.ko.md)

<a href="mailto:jimmy.byeon@sju.ac.kr"><img src="https://img.shields.io/badge/Email-jimmy.byeon%40sju.ac.kr-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Lab-Interactive%20Robotics%20Lab-0b1f4b?style=flat-square" alt="Lab"/>

</div>

---

### Robots I've Worked With

| Robot | Type | Stack | What I did |
|---|---|---|---|
| **Rainbow Robotics RB5-850** | 6-axis cobot | ROS 2 Humble, RealSense D435i | VLM-based human–robot handover; joint-space RRT + IK execution of deictic commands (Actuators 2026) |
| **Doosan Robotics H2017** | 6-axis cobot | — | Collaborative robot operation |
| **Doosan Robotics A0509** | 6-axis cobot | — | Collaborative robot operation |
| **ROBOTIS OpenMANIPULATOR-X** | 4-joint arm + gripper | ROS Noetic → ROS 2 Humble | Vision-language manipulation (ICROS 2025 award); arm of the mobile manipulator |
| **ROBOTIS TurtleBot3 Waffle Pi** | Mobile base | ROS 2 Humble, Nav2, SLAM + AMCL | Station patrol, object approach and drop-off navigation (Hanium Dream-Up 2026) |

---

### Publications

| Index | Paper | Venue |
|---|---|---|
| ![SCIE](https://img.shields.io/badge/SCIE-JCR%20Q2-e0115f?style=flat-square) ![Scopus](https://img.shields.io/badge/Scopus-orange?style=flat-square) | **A Prompt-Driven Vision-Language Framework for Deictic Interpretation in Human-Robot Handover**<br>**Jimin Byeon**, Song Min Ryu, Kyu Min Park* | *Actuators* 15(6), 345, MDPI, Jun 2026 · [Paper](https://www.mdpi.com/2076-0825/15/6/345) · [DOI](https://doi.org/10.3390/act15060345) |
| ![KCI](https://img.shields.io/badge/KCI-등재-0b1f4b?style=flat-square) | **Simulation Environment Generation Using a Persona-aware LLM** (페르소나 반영 LLM 기반 시뮬레이션 환경 생성)<br>Sihyun Kim, **Jimin Byeon**, Kyu Min Park* | Journal of Institute of Control, Robotics and Systems 32(10), pp. 1370–1379, Oct 2026 · [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE13003074) · [DOI](https://doi.org/10.5302/J.ICROS.2026.26.0184) |
| ![Conf](https://img.shields.io/badge/Domestic%20Conf.-gray?style=flat-square) | **Vision-Language Model-Based AI System for Universal Interactive Robotic Manipulation** (범용 인터랙티브 로봇 조작을 위한 비전-언어 모델 기반 AI 시스템)<br>**Jimin Byeon**, Song Min Ryu, Gihyeon Kim, Kyu Min Park* | ICROS 2025 (40th), pp. 1120–1121, Jun 2025 · 🏆 Undergraduate Paper Award · [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12313642) |

---

### Highlighted Projects

**Deictic Handover with a Collaborative Robot** · RB5-850 · 2025–2026  
Resolves commands like "give me that" or "put it over there" by combining speech, hand motion and scene context, then hands objects to / from the user.
- Training-free hierarchical prompt: intent classification → spatio-temporal grounding → output self-validation
- **100% command interpretation accuracy** over 4 scenarios × 20 real-robot trials (pick-and-place, robot→human, human→robot, temporal reference)
- Works with Korean commands under English prompts; rosbag-synced speech/vision capture, joint-space RRT execution
- Stack: `ROS 2 Humble` `Gemini` `MediaPipe` `RealSense D435i` `RB5-850`

**Indoor Tidy-Up Mobile Manipulator** · TurtleBot3 + OpenMANIPULATOR-X · 2026 Hanium Dream-Up · [Code](https://github.com/Zinki06/MobileManipulator)  
Finds objects on the floor, picks them up and carries them to a drop-off point, as one ROS 2 mission.
- 25-state mission state machine with retry/recovery; 8 team-written ROS 2 packages on Jetson Orin Nano
- YOLOv11s trained on a self-collected 5-class dataset (824 images) + SAM2 mask cross-sections for grasp points on curved objects
- Gemini restricted to *choosing* the target (JSON-schema checked, rule-based fallback); geometry modules compute poses and IK
- Pre-grasp IK / finger-to-floor clearance check, lift verification by gripper gap, wrist-camera extrinsic calibration (~4 cm fix)
- Localization evolved from ceiling ArUco → floor-marker map→odom correction → SLAM map + AMCL with Nav2
- Stack: `ROS 2 Humble` `Nav2` `YOLOv11` `SAM2` `Gemini API` `Jetson Orin Nano`

**[Vision-Language Robotic Manipulation](./projects/Vision-Language-Robotic-Manipulation.md)** · OpenMANIPULATOR-X · 2025  
Pointing gesture + speech → target object and goal location → robot arm execution.
- YOLOv8, MiDaS, MediaPipe and GPT-4o with 3-stage prompting; custom ROS main/coordinator nodes
- 🏆 ICROS 2025 Undergraduate Paper Award
- Stack: `ROS Noetic` `YOLOv8` `MiDaS` `MediaPipe` `GPT-4o`

**Persona-aware Simulation Environment Generation** · Isaac Sim · 2026  
LLM + image generation + SAM 2 / SAM 3D build library-free desk scenes in Isaac Sim for learning proactive tidy-up behavior.

<details>
<summary>Other projects</summary>

- **[Vibe-HandTune with LLM](./projects/Vibe-HandTune-with-LLM.md)** — gesture + Whisper voice controlled EDM system (`MediaPipe` `Whisper` `TouchDesigner`)
- **[Gachiitda](./projects/Gachiitda.md)** — Growthon 2025 talent-sharing web app, backend (`React` `Express` `MongoDB`)
- **Team UI:MI** — CTO of a student startup team

</details>

---

### Tech Stack

**Robotics**  
<img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/ROS-Noetic-22314E?style=flat-square&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/Nav2-SLAM%20·%20AMCL-22314E?style=flat-square"/> <img src="https://img.shields.io/badge/TF%20·%20URDF%20·%20IK-22314E?style=flat-square"/> <img src="https://img.shields.io/badge/PyBullet-gray?style=flat-square"/> <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Jetson%20Orin%20Nano-76B900?style=flat-square&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/RealSense%20D435i-0071C5?style=flat-square&logo=intel&logoColor=white"/>

**Perception & AI**  
<img src="https://img.shields.io/badge/YOLOv8%20/%20v11-00FFFF?style=flat-square&logo=yolo&logoColor=black"/> <img src="https://img.shields.io/badge/SAM2-0467DF?style=flat-square&logo=meta&logoColor=white"/> <img src="https://img.shields.io/badge/MediaPipe-0097FF?style=flat-square&logo=google&logoColor=white"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/> <img src="https://img.shields.io/badge/GPT--4o-412991?style=flat-square&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>

**Languages & Tools**  
<img src="https://skillicons.dev/icons?i=python,cpp,linux,docker,git,vscode" alt="Languages and tools"/>

---

### Awards

| | | |
|:-:|:-:|:-:|
| <img src="./assets/awards/icros2025-award.jpg" width="220" alt="ICROS 2025 Undergraduate Paper Award"/> | <img src="./assets/awards/creative-learning-award.jpg" width="220" alt="Creative Learning Community Excellence Award"/> | <img src="./assets/awards/academic-advising-award.jpg" width="220" alt="Academic Advising Essay Contest Bronze"/> |
| ICROS 2025 Undergraduate Paper Award | Creative Learning Community, Excellence (team lead) | Academic Advising Essay Contest, Bronze |

- **2026.11** 2nd Place, 2026 Dept. of AI & Robotics Academic Festival (Dean's Award, College of AI Convergence)
- **2025.12** Bronze, 2025 Academic Advising Essay Contest — Sejong University
- **2025.11** Excellence Award, Sejong Dream Block Best Practice Showcase — Sejong University · Ministry of Employment and Labor
- **2025.08** Excellence Award, Creative Learning Community (team LLM Pathfinder, team lead) — Sejong University
- **2025.06** Undergraduate Paper Award, ICROS 2025 — Institute of Control, Robotics and Systems

---

### Contact
- GitHub: [@Zinki06](https://github.com/Zinki06)
- Email: [jimmy.byeon@sju.ac.kr](mailto:jimmy.byeon@sju.ac.kr)
- Lab: Interactive Robotics Lab (Advisor: Prof. Kyu Min Park)
