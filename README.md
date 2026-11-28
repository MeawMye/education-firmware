# Education Firmware

> STM32 USB CDC · UART DMA · Internal Flash Lab

NUCLEO-F429ZI에서 USB CDC 통신, USART6 DMA 수신, 내부 Flash 제어를 실습하는 펌웨어입니다. PC 시리얼 터미널에서 Flash를 시험하거나, 보드의 USER 버튼으로 USB CDC와 USART6 사이의 양방향 브리지를 켤 수 있습니다.

## 개발 환경

- 보드 및 MCU: NUCLEO-F429ZI / STM32F429ZI
- 개발 도구: STM32CubeIDE, STM32Cube HAL
- 언어: C
- PC 연결: USB CDC Virtual COM Port
- 외부 UART: USART6, 115200 baud, PG14(TX) / PG9(RX)

## 디렉터리 구조

    APP/                     STM32CubeIDE 프로젝트
    └── src/
        ├── main.c           펌웨어 진입점
        ├── ap/              Flash 실습, UART 브리지, LED 및 버튼 처리
        ├── bsp/             보드 초기화 및 시스템 설정
        ├── common/          공통 정의와 링버퍼 유틸리티
        ├── hw/              하드웨어 초기화 및 설정
        │   └── driver/      USB, CDC, UART, Flash, LED, RTC, Reset 모듈
        └── lib/Cube_f429/   STM32Cube HAL 및 USB Device 코드

## 드라이버

| 소스 | 역할 |
| --- | --- |
| `usb.c`, `cdc.c` | USB Device 및 CDC 가상 COM 포트 처리. 수신 바이트는 링버퍼에 적재합니다. |
| `uart.c` | USB CDC와 USART6을 공통 UART 인터페이스로 제공하고 USART6 DMA 수신을 처리합니다. |
| `flash.c` | 주소에 해당하는 Bank와 섹터를 찾아 삭제하고, half-word 단위로 쓰며, 메모리 매핑 주소에서 읽습니다. |
| `led.c`, `rtc.c`, `reset.c` | LED, RTC, Reset 관련 하드웨어 모듈입니다. |

## 애플리케이션 동작

[`ap.c`](APP/src/ap/ap.c)의 `apInit()`에서 USB CDC와 USART6을 열고 USER 버튼(PC13)을 초기화합니다. `apMain()`은 LED를 500ms마다 토글하고, 버튼 입력에 30ms 디바운스를 적용한 뒤 현재 모드의 작업을 실행합니다.

### Flash 실습 모드

부팅 직후의 기본 모드입니다. USB CDC 터미널에서 아래 문자를 보내면 펌웨어에 지정된 테스트 영역을 사용합니다.

| 입력 | 동작 |
| --- | --- |
| `1` | 테스트 영역을 읽고 주소별 값을 터미널에 출력합니다. |
| `2` | 테스트 영역에 해당하는 Flash 섹터를 삭제합니다. |
| `3` | 테스트 영역에 바이트 인덱스를 값으로 사용하는 패턴을 씁니다. |

`2` → `3` → `1` 순서로 보내면 삭제, 쓰기, 읽기 결과를 확인할 수 있습니다.

### USB CDC ↔ USART6 브리지 모드

USER 버튼을 누르면 브리지 모드가 켜집니다. USB CDC로 들어온 바이트는 USART6으로 보내고, USART6에서 DMA로 수신한 바이트는 USB CDC로 돌려보냅니다. 애플리케이션은 방향별 전송량을 집계해 로그를 남깁니다. USER 버튼을 다시 누르면 Flash 실습 모드로 돌아갑니다.
