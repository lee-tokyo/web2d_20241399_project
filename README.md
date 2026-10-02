# [Web2d_20241399_project] — 웹게임(2D) 기반 그래픽 실습

> 컴퓨터그래픽스(2) | 2026학년도 2학기 | 담당교수: 최도현
> 작성자: 20241399 / 이동경
> 최종 수정일: (2026-10-01)

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [개발 환경](#2-개발-환경)
3. [x 주차 별 세부 내용]
4. [실행 방법](#5-실행-방법)
5. [트러블슈팅 기록](#6-트러블슈팅-기록)
6. [참고 자료](#7-참고-자료)

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | Web2d_20241399_project |
| 장르 | 2D 탑뷰 서바이벌 액션 (Vampire Survivors 스타일) |
| 플랫폼 | Web (WebGL2) |
| 조작 | WASD / 방향키 이동, 자동 공격 |
| 한 줄 소개 | (자신의 게임을 한 문장으로 설명) |

---

## 2. 개발 환경

| 항목 | 값 |
|---|---|
| Unity 버전 | 6000.3.11f1 |
| Render Pipeline | Universal RP (2D Renderer) |
| Input System | New Input System (Input System Package) |
| UI | TextMesh Pro |
| 웹 빌드 | WebGL 2 (WebGPU 실험적 지원 별도) |

---

## 3. 2주차 — 프로젝트 준비 & 웹 빌드

### 3.1 프로젝트 초기 세팅

- [x] Unity 6000.3.11f1로 2D URP 템플릿 프로젝트 생성
- [x] `2주차_StarterProject.unitypackage` 임포트
- [x] `CG2 Starter → Step 1 → Step 2 → Step 3` 순서로 씬 빌드
- [x] ▶ Play 버튼으로 정상 동작 확인 (WASD 이동, 자동 공격, 적 스폰)

### 3.2 씬 구성 요약

```
Player      SpriteRenderer(Order 2) · Rigidbody2D · CircleCollider2D
            PlayerController · HitReceiver · Health · WeaponController

Enemy       SpriteRenderer(Order 1) · Rigidbody2D · CircleCollider2D
            EnemyAI · HitReceiver · Health

Projectile  SpriteRenderer(Order 3) · Rigidbody2D · CircleCollider2D(Trigger)
            Projectile

Canvas      Screen Space - Overlay · HUD(Script)
            HpBar / ExpBar / ScoreText / LevelText / TimeText / GameOverPanel
```

### 3.3 웹 빌드 확인

- [x] `File → Build Profiles → Web → Build And Run`으로 브라우저 실행 확인
- [x] 빌드 소요 시간: 약 (5)분
- [x] 브라우저 정상 실행 여부: (예)

**웹 빌드 vs 에디터 Play 차이**

| 항목 | 에디터 Play | 웹 빌드 |
|---|---|---|
| 실행 속도 | 즉시 | 1~3분 |
| 확인 목적 | 로직 테스트 | 실제 브라우저 동작 확인 |

### 3.4 GitHub 업로드 체크리스트

- [x] `.gitignore`에 `Library/`, `Temp/`, `Obj/`, `Build/`, `Logs/`, `UserSettings/` 포함 확인
- [x] `Assets/`, `ProjectSettings/`, `Packages/`는 반드시 포함
- [x] 개별 파일 100MB 초과 여부 확인 (대용량은 Git LFS 고려)

## 3. 3주차 — 드로우콜: 2주차에 만든 게임에서 확인

### 측정 결과
| 조건 | Draw Calls | SetPass Calls |
|---|---:|---:|
| SRP Batcher ON (기본값) | 11 | 4 |
| SRP Batcher OFF | 5 | 5 |

# 드로우콜 실습 결과

## 1. 성능 측정 결과

| 조건 | Draw Calls | SetPass | 텍스처 수 | 텍스처 메모리 | FPS |
|---|---:|---:|---:|---:|---:|
| SRP ON · Atlas X | 1 | 1 | 1528 | 179.1 MB | 34.0 |
| SRP ON · Atlas O | 5001 | 4 | 15007 | 193.4 MB | 12.6 |
| SRP OFF · Atlas X | 1 | 1 | 1479 | 182.2 MB | 54.2 |
| SRP OFF · Atlas O | 5001 | 5001 | 1486 | 189.4 MB | 4.3 |

## 2. Frame Debugger 비교

| 항목 | SRP ON | SRP OFF |
|---|---|---|
| 트리에 보이는 항목 | Clear, Render2D Pass, BlitFinalToBackBuffer, Draw Procedural | Clear, Render2D Pass, BlitFinalToBackBuffer, Draw Procedural |
| 드로우콜 줄 수 | 1 | 1 |

## 3주차 실습 스크린샷
| Frame Debugger | SRP Measurement |
|:---:|:---:|
| ![Frame Debugger](./frame_debugger.png) | ![SRP Measurement](./srp_measurement.png) |

## 3. 4주차 — Tilemap 렌더링 최적화

### #1 기본 Chunk 테스트
<img src="./스크린샷/%231.png" alt="#1 Stats" width="800">

### #2 Individual 테스트
<img src="./스크린샷/%232.png" alt="#2 Stats" width="800">

### #6 Mixed + Atlas 테스트
<img src="./스크린샷/%236.png" alt="#6 Stats" width="800">

### 4. 성능 측정 기록표 이미지
![Performance Measurement Record](스크린샷/Record.png)

### 5. 추가 분석
Sprite Atlas를 적용하면 여러 텍스처가 하나로 합쳐져 텍스처 전환과 DrawCalls를 줄일 수 있다.
Tris는 큰 변화가 없으며, 실제 성능 차이는 Stats 측정값을 통해 확인할 수 있다.
기존 Mixed(#3)와 Mixed + Atlas(#6)의 측정값을 비교하여 성능 변화를 확인하였다.

## 3. 5주차 — 카메라·UI 구성과 에셋적용

[측정] 카메라 Size 5단계 · Game 뷰 1920×1080 · 텍스처 PPU 64
| Size | 보이는 영역(유닛) | 화면px/유닛 | 화면px/텍셀 | DrawCalls | SetPass | Tris |
|---|---|---|---|---|---|---|
|       5 |  17.8 × 10.0 | 108.00 | 1.688 |    10 |   11 |   8,588 |
|       7 |  24.9 × 14.0 |  77.14 | 1.205 |    10 |   11 |   8,588 |
|  8.4375 |  30.0 × 16.9 |  64.00 | 1.000 |    10 |   11 |   8,588 |
|      10 |  35.6 × 20.0 |  54.00 | 0.844 |    10 |   11 |  11,148 |
|      12 |  42.7 × 24.0 |  45.00 | 0.703 |    10 |   11 |  11,148 |

## 4. 실행 방법

### 에디터에서 실행

```
1. Unity 6000.5.1f1로 프로젝트 열기
2. Assets/StarterProject/Scenes/SampleScene 열기
3. ▶ Play 버튼 클릭
```

### 웹 빌드 실행

```
1. File → Build Profiles → Web 선택
2. Build And Run 클릭
3. 브라우저에서 자동 실행 확인
```

---

## 5. 트러블슈팅 기록

> 진행 중 겪은 문제와 해결 과정을 기록하세요 (선택 사항이지만 권장).

| 문제 | 원인 | 해결 방법 |
|웹에서 live 안열림|live server 미활성화|활성화 버튼으로 바꾸기|
| (예: unitypackage 임포트 실패) | (예: 압축 구조 불일치) | (예: 개별 스크립트 수동 교체) |
| | | |

---

## 6. 참고 자료
- 수업 자료: 2주차 PPT
