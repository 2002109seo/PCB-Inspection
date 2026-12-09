# 🔍 PCB Inspection — YOLOv8 + Raspberry Pi 5 기반 실시간 PCB 검사 시스템

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Raspberry%20Pi%205-A22846?style=flat&logo=raspberrypi&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLOv8-00FFFF?style=flat&logo=yolo&logoColor=black"/>
  <img src="https://img.shields.io/badge/Hailo--8-0A1F44?style=flat"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white"/>
  <img src="https://img.shields.io/badge/Fusion%20360-F37C21?style=flat&logo=autodesk&logoColor=white"/>
</p>

<p align="center">
  Raspberry Pi 5 + Hailo AI 가속기 + YOLOv8 기반 임베디드 PCB 조립 불량 검사 시스템<br/>
  컨베이어 위 PCB를 실시간으로 검사하고, 불량 유형에 따라 서보 모터로 자동 분류합니다.
</p>

<p align="center">
  <img src="total.png" width="640"/>
</p>

---

## 📌 프로젝트 개요

컨베이어 벨트로 이동하는 PCB(Arduino Nano 보드)를 카메라로 촬영하고, Hailo AI 가속기에서 YOLOv8 모델로 조립 불량을 검출하는 임베디드 검사 시스템입니다.

PCB가 검사 영역(ROI)에 일정 프레임 이상 머무르면 검사를 시작하고, 불량이 여러 프레임 연속으로 확인되면 Raspberry Pi 5가 Arduino Nano로 분류 신호를 보내 서보 모터가 해당 불량 칸으로 PCB를 보냅니다. 정상 PCB는 그대로 통과합니다.

| 검사 대상 | 설명 |
|---|---|
| **Good** | 정상 PCB |
| **Bent** | 부품 휨 (꺾인 부품) |
| **Missing** | 부품 누락 |
| **Solder Defect** | 납땜 불량 |

---

## ⚙️ 주요 기능

### 하드웨어 — 모델링 · 회로 구성 (담당 파트)

| 기능 | 설명 |
|------|------|
| **구조물 모델링** | 컨베이어 벨트 프레임, 카메라 거치대, 불량 분류 슈트, 투입부 등 Fusion 360으로 검사 장치 구조물 설계 후 3D 프린팅으로 제작 |
| **회로 구성** | Raspberry Pi 5, Arduino Nano, L9110S 모터 드라이버, TT 모터, 서보 모터 3개 배선 |
| **컨베이어 구동부** | Raspberry Pi 5 GPIO 22·23 → L9110S → TT 모터, PWM 75% |
| **불량 분류부** | Arduino Nano D9 · D10 · D11 → 서보 모터 3개 (Bent · Missing · Solder) |
| **통신 연결** | Raspberry Pi 5 ↔ Arduino Nano USB Serial (`/dev/ttyUSB0`, 9600bps) |

### 소프트웨어

| 기능 | 설명 |
|------|------|
| **실시간 영상 입력** | Raspberry Pi Camera Module 3 (960 × 540) |
| **AI 추론** | Hailo 가속기에서 YOLOv8 (HEF, 입력 512 × 512, Confidence 0.50) |
| **PCB 감지** | ROI 안에서 HSV 파란색 비율로 PCB 감지, 8프레임 연속 시 검사 |
| **불량 확정** | 3프레임 연속 검출 시 불량 확정 |
| **자동 분류** | 불량 유형별 서보 동작 명령 전송 |
| **결과 표시 · 기록** | 정상/불량 카운트, 불량 이미지 저장 · 표시, 검사 로그 저장 |

---

## 🔄 시스템 구조

```
[Camera Module 3] ─▶ [Raspberry Pi 5] ─▶ [Hailo-8 (YOLOv8)] ─▶ 불량 판정
                           │                                    │
                     GPIO 22·23                           USB Serial 9600
                           ▼                                    ▼
                    [L9110S] ─▶ [TT 모터 (컨베이어)]      [Arduino Nano] ─▶ [서보 × 3 (분류)]
```

---

## 🔌 하드웨어 구성

| Hardware | 역할 |
|---|---|
| Raspberry Pi 5 | 시스템 제어, 영상 처리 |
| Hailo AI Accelerator | YOLOv8 추론 가속 |
| Raspberry Pi Camera Module 3 | PCB 영상 촬영 |
| Arduino Nano | 서보 모터 제어 |
| L9110S | DC 모터 드라이버 |
| TT Motor | 컨베이어 벨트 구동 |
| Servo Motor × 3 | 불량 유형별 PCB 분류 |

---

## 🎬 시연 영상

[![시연 영상](https://img.youtube.com/vi/jeZfq20nUto/0.jpg)](https://youtu.be/jeZfq20nUto)

> 클릭하면 영상으로 이동합니다.

---

## 📁 프로젝트 구조

```
PCB-Inspection/
├── python/
│   ├── main.py          # 전체 실행 루프
│   ├── config.py        # 카메라 · ROI · 임계값 · GPIO 설정
│   ├── camera.py        # Picamera2 영상 입력
│   ├── detector.py      # Hailo YOLOv8 추론
│   ├── inspector.py     # PCB 감지 · 불량 확정
│   ├── conveyor.py      # L9110S 컨베이어 제어
│   ├── arduino.py       # Arduino 시리얼 통신
│   ├── display.py       # 화면 표시
│   └── logger.py        # 검사 로그
├── arduino/
│   └── servo_controller.ino   # 서보 3개 분류 제어
├── model_conversion/          # ONNX → HEF 변환
├── requirements.txt
└── total.png                  # 완성 장치 사진
```

> HEF 모델 파일과 학습 데이터셋은 용량 문제로 저장소에 포함하지 않았습니다.

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **언어** | Python, C++ (Arduino) |
| **AI** | YOLOv8, HailoRT, Hailo Model Zoo (ONNX → HEF) |
| **영상** | OpenCV, Picamera2 |
| **하드웨어 제어** | lgpio, pyserial |
| **모델링 · 제작** | Fusion 360, 3D 프린팅 |
| **하드웨어** | Raspberry Pi 5, Hailo-8, Camera Module 3, Arduino Nano, L9110S, TT 모터, 서보 모터 |

---

## ▶️ 실행 방법

```bash
pip install -r requirements.txt
cd python
python3 main.py
```

카메라, Hailo 가속기, Arduino Nano, L9110S, 컨베이어 모터, 서보 모터가 연결되어 있어야 합니다.

---

## 👥 팀 구성 (4인)

| 이름 | 역할 | 담당 |
|------|------|------|
| **장서진** | **팀원** | **하드웨어 — 검사 장치 구조물 모델링(Fusion 360 · 3D 프린팅), 회로 구성 (컨베이어 구동부 · 서보 분류부 배선)** |
| 팀원 **[확인필요]** | | |
| 팀원 **[확인필요]** | | |
| 팀원 **[확인필요]** | | |
