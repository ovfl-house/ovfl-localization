# CLAUDE.md

## 언어

모든 답변은 한국어로 작성한다.

## 패키지 개요

`com.ovfl.localization`은 Unity Localization 확장 패키지. 언어 전환 시 TextMeshPro 폰트를 자동으로 교체한다.

- 전제 조건: 사용 프로젝트에 **Unity Localization** 패키지가 설치되어 있어야 함
- 사용 프로젝트: Catverse

## 제공 컴포넌트

| 컴포넌트 | 역할 |
|---------|------|
| `LocalizeTMPFontEvent` | GameObject에 부착. Localization의 언어 변경 이벤트를 수신해 TMP 컴포넌트의 폰트를 언어별 설정으로 교체 |

## 테스트

기능 구현 시 적절한 테스트도 함께 구현한다.
