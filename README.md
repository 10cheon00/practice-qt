# practice-qt 리포지토리 설명

## 0. 참조 문서

[https://github.com/mrkuko/raspberry-pi-4-tft-ili9488](https://github.com/mrkuko/raspberry-pi-4-tft-ili9488)

## 1. 개요

라즈베리파이 5 환경에서 Qt/C++ 기반의 간단한 테스트 애플리케이션을 만들고, Raspberry Pi 5에 연결된 SPI LCD에 출력하는 프로젝트입니다.

주 목적은 리눅스 디스플레이 드라이버 설정부터 Qt 프레임워크를 써보고 SPI LCD까지 출력해보는 과정 경험입니다.

### 개발 환경

- 개발 보드: Raspberry Pi 5, SPI TFT LCD
- OS: Raspberry Pi OS (64-bit)
- Qt 버전: Qt 6 (Qt Widgets)
- 언어: C/C++

## 2. 디렉터리 구조

| 디렉터리 | 설명 |
|---|---|
|추가바람|-|
<!-- | `src/` | Qt 애플리케이션 소스 코드 및 UI |
| `drivers/` | LCD 제어 및 출력 관련 코드 |
| `config/` | Device Tree Overlay 및 환경 설정 파일 |
| `docs/` | 개발 과정, 기술 문서 및 테스트 결과 | -->

## 3. 수행 계획

이 프로젝트는 단순히 Qt 프레임워크를 **써본다**에 그치므로, **6시간 안에** 아래 단계들을 모두 완료하는 것이 계획입니다.

1. LCD 사양 확인 및 하드웨어 연결
2. SPI 활성화 및 리눅스 디스플레이 드라이버 설정
3. SPI LCD 출력 테스트
4. Qt 개발 환경 구축
5. Qt 애플리케이션 빌드 및 LCD 출력
6. Qt Widgets 기반 UI 설계 및 구현
7. GUI 애플리케이션 개발 및 빌드 확인
8. LCD 렌더링 및 출력 확인 및 오류 해결
9. 1~8단계 수행 결과를 이 리포지토리에 문서로 정리

## 4. 수행 결과

곧 다른 문서 파일에 작성하겠습니다.
