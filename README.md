<img src="doxygen/image/전력전자학회로고1.png" width="300px"/>

# RC_Driver

## 프로젝트 개요

**RC_Driver**는 STM32G474RET6 마이크로컨트롤러 기반의 **14V / 10A PMSM(영구자석 동기 전동기) 인버터 드라이버** 펌웨어입니다.
RC카용 브러시리스 모터를 **FOC(Field Oriented Control)** 방식으로 구동하며, Hall 센서 기반 위치/속도 추정과 센서리스 EEMF 옵저버를 모두 지원합니다.
제어 루프는 TIM2 인터럽트(10kHz, 100µs 주기)에서 실행됩니다.

## 📖 문서
[![Documentation](https://img.shields.io/badge/docs-Doxygen-blue)](https://rcdriver.netlify.app)

[문서 바로가기](https://rcdriver.netlify.app)

## 하드웨어 환경

| 항목 | 내용 |
|------|------|
| MCU | STM32G474RET6 (Cortex-M4, 170MHz, LQFP64) |
| 게이트 드라이버 | DRV8300DPWR – 3상 상하 암 6채널 구동 |
| 전력 스위치 | ISG0613N04NM6HATMA1 N-MOSFET × 6 |
| 전류 센서 | ACS725LLCTR-20AB-T (±20A, 66mV/A) × 3상 |
| 전원 공급 | TPS54202DDCR 벅 컨버터 (14V → 3.3V) |
| 홀 센서 인터페이스 | 74LVC125AD 레벨 시프터 + TPS60150 차지 펌프 (5V) |
| 입력 전압 | 14V (최대), 외부 12V IC 전원 사용 가능 |
| 정격 전류 | 10A |

## 주요 기능

- **FOC(Field Oriented Control)**: Clarke/Park 변환 기반 d-q 축 독립 PI 전류 제어
- **PI 속도 제어기**: 속도 기준 경사 제한(Ramp) 및 Anti-windup 포함
- **SVPWM**: min-max 오프셋 방식, NLC(비선형 보상) 전압 추가
- **Hall PLL 옵저버**: 3비트 Hall 상태 → 전기각 매핑 → PI-PLL 속도/위치 추정
- **EEMF 센서리스 옵저버**: 확장 동기 좌표계 역기전력 기반 위치 오차 추정
- **다중 운전 모드**: 폐루프 속도 제어, 전류/전압 개루프 제어, d축 정렬, 파라미터 추정
- **하드웨어/소프트웨어 고장 보호**: 과전류(±80A) 감지 및 PWM 즉시 차단
- **RC 수신기 입력**: TIM15 입력 캡처로 PWM 듀티비 측정 → 속도/토크 기준 변환

## 지원 운전 모드

| 플래그 | 모드 설명 |
|--------|-----------|
| `INV_RUN` | 폐루프 속도 제어 (Hall PLL + FOC 전류 제어) |
| `INV_OLC` | 전류 개루프 제어 (d/q 전류 기준 직접 지정) |
| `INV_VOLC` | 전압 개루프 제어 (d/q 전압 기준 직접 지정) |
| `INV_ALIGN` | 초기 d축 정렬 (4단계 상태 머신) |
| `Param_Estimation` | 파라미터 추정 (d축 구형파 전압 주입) |
| `HALL_POS_TEST` | Hall 센서 위치 확인 (기본 전압 벡터 순차 인가) |
| `DUTY_TEST` | PWM 듀티 직접 설정 테스트 |

## 프로젝트 구조

```
RC_Driver/
├── Core/
│   ├── Inc/
│   │   ├── main.h
│   │   ├── adc.h            # ADC 초기화 헤더
│   │   ├── control.h        # 제어 루프 헤더
│   │   ├── inv.h            # 인버터/FOC 알고리즘 헤더
│   │   ├── speed_observer.h # 속도 옵저버 헤더
│   │   ├── fault.h          # 고장 보호 헤더
│   │   ├── flag.h           # 운전 모드 플래그 헤더
│   │   ├── tim.h            # 타이머 헤더
│   │   ├── gpio.h           # GPIO 헤더
│   │   └── variable.h       # 전역 상수/매크로 헤더
│   └── Src/
│       ├── main.c           # 시스템 초기화, 파라미터 설정, 메인 루프
│       ├── control.c        # 메인 제어 루프 (TIM2 ISR)
│       ├── inv.c            # FOC 핵심 알고리즘 (Clarke/Park, PI, SVPWM, Hall PLL)
│       ├── speed_observer.c # 전체차원 속도 옵저버 및 EEMF 센서리스
│       ├── adc.c            # ADC1 초기화 및 3상 전류/DC링크 전압 측정
│       ├── fault.c          # 고장 감지 및 PWM 차단
│       ├── flag.c           # 운전 모드 플래그 정의
│       ├── tim.c            # TIM1(PWM 20kHz), TIM2(제어 10kHz), TIM15 초기화
│       ├── gpio.c           # PWM_EN 출력 및 Hall 센서 입력 GPIO 설정
│       └── variable.c       # 모듈 간 공유 전역 변수
├── Drivers/                 # STM32 HAL/LL 드라이버 라이브러리
├── doxygen/                 # Doxygen 설정 및 이미지 리소스
├── RC_Driver.ioc            # STM32CubeMX 프로젝트 설정 파일
├── STM32G474RETX_FLASH.ld   # 플래시 링커 스크립트
├── STM32G474RETX_RAM.ld     # RAM 링커 스크립트
└── Doxyfile                 # Doxygen 문서 생성 설정
```

## 시스템 클럭

HSI(16MHz) → PLL(×85/4/2) → SYSCLK **170MHz**
- APB1/APB2: 85MHz
- ADC1: SYSCLK/4 = 42.5MHz

## 개발 환경

- IDE: STM32CubeIDE (Eclipse 기반)
- HAL Library: STM32G4xx HAL (STM32CubeG4)
- 문서화: Doxygen

## 빌드 방법

### STM32CubeIDE 사용
1. STM32CubeIDE에서 `File > Open Projects from File System` 선택
2. 프로젝트 루트 디렉터리(`RC_Driver/`) 선택
3. `Project > Build Project` (단축키: `Ctrl+B`)
4. `Run > Debug` 또는 ST-Link를 통해 플래시

### 수동 빌드 (arm-none-eabi-gcc)
```bash
# 프로젝트 루트에서
make -C Debug all
```

### 플래시
```bash
# ST-Link CLI 사용
ST-LINK_CLI.exe -c SWD -p Debug/RC_Driver.elf -Rst
# 또는 STM32CubeProgrammer 사용
```

## 저자

- **HALAB_G** (2024–2026)
