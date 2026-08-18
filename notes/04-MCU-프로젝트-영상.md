# 04 · MCU 프로젝트 영상과 피지컬 AI

## 먼저 결론

**MCU 프로젝트도 피지컬 AI가 될 수 있습니다.** 다만 Arduino나 ESP32로 모터를 움직였다는 사실만으로 피지컬 AI인 것은 아닙니다.

| 단계 | 예 | 피지컬 AI와의 관계 |
|---|---|---|
| 고정 규칙 제어 | 센서값이 50보다 작으면 정지 | 일반 임베디드·자동제어 |
| MCU에서 ML 인식 | 소리·사람·동작을 TinyML로 분류 | 피지컬 AI의 지각 부품 |
| ML 인식 → 물리 행동 → 재관찰 | 사람을 감지해 이동하고 계속 경로 수정 | 작은 형태의 피지컬 AI |
| 큰 AI + MCU 제어 | SBC/클라우드가 계획하고 MCU가 모터·안전을 담당 | 현대 피지컬 AI의 전형적 시스템 구조 |

핵심은 칩의 크기가 아니라 다음 고리입니다.

```text
센서 → 학습된 모델/추론 → 행동 결정 → 액추에이터 → 바뀐 현실 → 센서
```

## 가장 먼저 볼 3개

### 1. ESP-SparkBot — ESP32-S3와 LLM을 합친 이동 로봇

- 영상: [ESP-Demo: Large Language Model Robot with ESP32-S3](https://www.youtube.com/watch?v=meZDJf8QTdM)
- 제작: Espressif Systems
- MCU: ESP32-S3
- 하는 일: 음성 대화, 영상 인식, 원격 제어와 로봇 기능을 묶는다. 오프라인 음성·얼굴·동작 인식은 장치에서 수행하고, OpenAI 연동 대화 기능도 사용한다.
- 관련성: **높음 — 하이브리드 피지컬 AI**
- 이유: MCU가 센서와 몸을 담당하고 더 큰 언어 모델이 고수준 상호작용을 보완한다. 실제 제품형 피지컬 AI에서 흔한 `큰 두뇌 + 작은 실시간 제어기` 구조를 보기 좋다.
- 볼 때 주의: LLM 전체가 ESP32-S3에서 실행된다는 뜻은 아니다. 온디바이스 기능과 네트워크 기능을 구분해 봐야 한다.

### 2. Arduino Nicla Vision + FOMO — MCU에서 30fps 물체 탐지

- 영상: [30 fps Object Detection on Arduino Nicla Vision with FOMO](https://www.youtube.com/watch?v=357_S4iBuhM)
- 제작: Edge Impulse
- MCU: STM32H747 계열 Cortex-M7/M4
- 하는 일: 카메라에서 캔과 병을 구분하고 위치를 약 30fps로 찾는다. 설명 기준 약 245KB RAM을 사용한다.
- 관련성: **중간 — 피지컬 AI의 지각 모듈**
- 이유: 인식 결과를 로봇 팔이나 이동 로봇의 행동에 연결하면 닫힌 고리가 된다. 영상 자체는 인식까지만 보여 주므로 단독으로는 완전한 피지컬 AI 시스템이라기보다 핵심 부품이다.
- 함께 보기: [FOMO 공식 설명과 재현 프로젝트](https://docs.edgeimpulse.com/studio/projects/learning-blocks/blocks/object-detection/fomo)

### 3. Arduino Nano 33 BLE Sense — MCU에서 직접 TinyML

- 영상: [Machine Learning on Arduino with TensorFlow Lite Micro](https://www.youtube.com/watch?v=HzCRZsGJLbI)
- 제작: Arduino
- MCU: nRF52840, Arm Cortex-M4
- 하는 일: 마이크의 간단한 음성 명령과 IMU의 손동작을 작은 신경망으로 분류한다. 모델 추론이 PC나 클라우드가 아니라 보드에서 실행된다.
- 관련성: **중간 — 지각·의도 입력 모듈**
- 이유: 분류 결과로 모터, 그리퍼, 조명 등을 제어하면 좁은 범위의 피지컬 AI가 된다. 영상의 분류 데모만 놓고 보면 아직 물리 행동 고리는 없다.
- 함께 보기: [Arduino 공식 실습 문서](https://docs.arduino.cc/tutorials/nano-33-ble-sense/get-started-with-machine-learning/)

## 프로젝트 관점으로 더 보기

### 4. 사람 감지 Arduino — 인식 결과로 장치를 깨우기

- 영상: [Arduino Nano 33 BLE Sense — Person Detection](https://www.youtube.com/watch?v=QrPY8aIQ3JU)
- 프로젝트: [Person Detection with TensorFlow and Arduino](https://www.hackster.io/little_lookout/person-detection-with-tensorflow-and-arduino-47ae01)
- MCU: nRF52840 + ArduCam
- 하는 일: TensorFlow Lite Micro로 사람을 감지하고 릴레이를 통해 전력 소모가 큰 장치나 DonkeyCar 같은 시스템을 깨우는 구성을 보여 준다.
- 관련성: **중간~높음 — 좁은 목적의 피지컬 AI**
- 이유: `카메라 → ML 판단 → 물리 장치 작동`이 이어진다. 다만 한 번의 분류로 켜고 끄는 단순 반응이라 범용 로봇 지능과는 거리가 있다.

### 5. micro-ROS 창고 로봇 팔 — MCU가 AI 시스템의 몸이 되는 법

- 영상: [Warehouse automation with micro-ROS](https://www.youtube.com/watch?v=10Gq-q8k2tw)
- 제작: eProsima
- MCU: STM32F407, Zephyr RTOS
- 하는 일: MCU가 ToF 거리 센서를 읽어 micro-ROS로 전달하고, Raspberry Pi 4를 거쳐 OpenMANIPULATOR-X가 물체를 집어 옮긴다.
- 관련성: **인접 기술 — 영상 자체에는 학습 모델이 없음**
- 이유: micro-ROS는 AI가 아니라 통신·실시간 로봇 소프트웨어다. 하지만 VLA나 비전 모델의 고수준 명령을 센서·모터와 연결하는 피지컬 AI 하부 구조로 매우 중요하다.
- 핵심 구분: ROS를 썼다고 AI는 아니며, MCU를 썼다고 TinyML인 것도 아니다.

### 6. OpenMV 라인 추종 자동차 — 좋은 반례

- 영상 포함 글·코드: [Linear Regression Line Following](https://openmv.io/blogs/news/linear-regression-line-following)
- 보드: OpenMV Cam MCU 보드
- 하는 일: 카메라 영상에서 선을 찾고 조향값을 계산해 자동차가 코스를 따라간다.
- 관련성: **보통은 전통적 머신 비전·제어**
- 이유: 여기서 말하는 linear regression은 학습 데이터로 훈련한 범용 AI라기보다 영상 속 선을 계산하는 알고리즘에 가깝다. 센서-행동 고리는 있지만 ‘학습된 지능’이라는 기준에서는 피지컬 AI로 부르기 애매하다.
- 왜 볼까: 자율적으로 움직이는 것, 컴퓨터 비전을 쓰는 것, AI를 쓰는 것이 서로 같은 말이 아님을 보여 준다.

## MCU가 피지컬 AI에서 맡기 좋은 일

- 엔코더, IMU, 힘·거리·온도 센서를 일정 주기로 읽기
- 모터 PWM, 서보, 밸브와 그리퍼를 낮은 지연으로 제어하기
- 충돌 감지, 비상 정지와 관절 한계 같은 안전 규칙 유지하기
- 음성 키워드, 제스처, 이상 진동, 작은 물체 탐지 같은 TinyML 추론
- 배터리로 오래 동작하며 네트워크 없이 로컬 판단하기
- ROS 2, CAN, UART 등을 통해 상위 AI 컴퓨터와 통신하기

## MCU가 혼자 하기 어려운 일

- 대형 VLM·VLA·LLM 전체 실행
- 고해상도 다중 카메라와 긴 영상 문맥 처리
- 복잡한 3D 지도 작성과 긴 작업 계획
- 대규모 모델 학습

그래서 실제 구조는 흔히 이렇게 나뉩니다.

```text
클라우드 또는 GPU/SBC
  - 자연어 이해, 비전, VLA, 장기 계획
              ↓ 목표·동작 명령
MCU
  - 센서 샘플링, 모터 제어, 실시간 안전
              ↓
로봇 몸과 현실 세계
              └──── 센서 피드백 ────┘
```

## 프로젝트를 판별하는 질문

1. 학습된 모델이 실제로 어디에서 추론되는가 — MCU, SBC, 스마트폰, 클라우드?
2. 센서를 분류만 하는가, 결과가 액추에이터 행동으로 이어지는가?
3. 한 번 작동하고 끝나는가, 행동 결과를 다시 관찰해 수정하는가?
4. 모델이 빠져도 같은 고정 규칙으로 동작할 수 있는가?
5. MCU는 AI 추론기인가, 센서·모터용 하위 제어기인가?
6. 네트워크가 끊겨도 안전하게 정지하거나 기본 기능을 유지하는가?

## 한 문장 정리

> MCU는 거대한 로봇 파운데이션 모델을 돌리는 두뇌라기보다, 작은 ML 능력을 직접 실행하거나 큰 AI의 결정을 현실에서 빠르고 안전하게 수행하는 신경·반사계에 가깝다.
