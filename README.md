# STM32 ADC PWM Control

ADC 입력에 따라 PWM 듀티를 제어하고 UART로 측정값을 전송하는 시스템.

- Nucleo-F103RB / Proteus STM32F103C8
- ADC1 PA0, 12-bit, TIM3 1 kHz (PSC 71, ARR 999)
- TIM1 PA8 PWM 20 kHz (PSC 0, ARR 3599)
- USART2 115200 bps, 8N1
- DMA1 및 GPIO PB6 샘플링 표시

TIM3 → ADC → DMA → PWM CCR 갱신 및 GPIO 토글; UART로 ADC 값 전송.

## 실행
PlatformIO에서 프로젝트 루트를 열고 Build를 실행한다. Proteus 프로젝트는 생성된 `.pio/build/nucleo_f103rb/firmware.elf`를 참조한다.

## 시연 영상
YouTube 링크 및 공개 방식: ## 시연 동영상

- YouTube: https://youtu.be/GdwFWjyzkzc
- 공개 방식: 전체 공개
- 시연 내용: Proteus 시뮬레이션 및 Nucleo-F103RB 실보드 구동, AD2 측정, ADC·PWM·UART 연동 동작 확인
