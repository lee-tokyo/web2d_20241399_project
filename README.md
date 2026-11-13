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
※2026/9/25 측정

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

## 5주차 실습 — 카메라·UI 구성과 AI 에셋 적용

### 1. 실습 목표

- 카메라 설정에 따른 화면 영역과 타일맵 컬링 변화 확인
- UI Canvas 분리와 합치기에 따른 렌더링 비용 비교
- AI로 생성한 플레이어 및 적 캐릭터 이미지 제작
- 기존 에셋과 AI 에셋의 성능 측정 및 비교

### 2. AI 에셋 제작 및 적용

`asset_prompt.md`의 프롬프트를 참고하여 AI 이미지를 생성하고 Unity 프로젝트에 적용하였다.

- **Player:** 기사 캐릭터
- **Enemy:** 슬라임 캐릭터
- **가공:** 마젠타 배경 제거 및 게임 규격에 맞게 크기 조정
- **적용:** Unity 아트 스튜디오를 이용하여 기존 캐릭터 에셋 교체

#### AI 이미지 생성 결과

![AI 이미지 생성 결과](./스크린샷/ai_screenshot.png)

#### AI 에셋 적용 후 게임 화면

![AI 에셋 적용 후 게임 화면](./스크린샷/ai_screenshot2.png)

### 3. 에디터 성능 측정

Game View 해상도: 1920 × 1080

| 측정 항목 | DrawCalls | SetPass | Tris | FPS |
|---|---:|---:|---:|---:|
| 기존 에셋 1회 | 12 | 12 | 9.9k | 31.0 |
| 기존 에셋 2회 | 11 | 12 | 8.6k | 30.4 |
| AI 에셋 1회 | 10 | 14 | 8.6k | 24.1 |
| AI 에셋 2회 | 11 | 14 | 8.6k | 24.3 |

### 4. 브라우저 성능 측정

브라우저 창 크기: 1280 × 860

| 측정 항목 | 기존 에셋 | AI 에셋 |
|---|---:|---:|
| 로딩 시간(s) | 15.60 | 12.75 |
| 전송량(MB) | 76.8 | 76.8 |
| FPS | 60.1 | 60.1 |
| p95(ms) | 16.90 | 17.00 |

#### 5주차 측정 기록표

![5주차 측정 기록표](./스크린샷/5주차기록표.png)

### 5. 추가 분석
AI 에셋을 Unity 게임에 적용하고 기존 에셋과 렌더링 및 브라우저 성능을 비교하였다. 브라우저 FPS는 두 상태에서 동일하게 측정되었으며, 에디터에서는 DrawCalls, SetPass 및 FPS에 차이가 나타났다. 이를 통해 에셋 변경에 따른 성능 차이를 실제 측정값으로 확인하였다.

## 3. 6주차 — 색 공간과 아트 가이드

## 6주차 실습 요약
- **색 공간:** Linear와 Gamma의 화면 출력 차이를 측정하고, 색 텍스처와 데이터 텍스처의 sRGB 설정을 확인했습니다.
- **팔레트와 UI:** 1·2·1 팔레트를 생성하고 버튼의 5가지 상태와 한글 픽셀 폰트를 적용했습니다.
- **씬 톤과 접근성:** 배경과 캐릭터의 조명을 분리하고 테마 전환 및 흑백·색약 미리보기를 통해 가독성을 확인했습니다.

## 결과물 및 아트 가이드

- [ArtGuide.md 보기](./ArtGuide.md)

### 색상 팔레트

![6주차 색상 팔레트](스크린샷/palette_swatch.png)

## 측정 결과

### 1. 5주차 ↔ 6주차 색 테마 비교

![게임 테마 비교](스크린샷/6week_1.png)

### 2. UI 테마 적용 전후 비교

6주차 테마 2종 적용 결과를 비교했습니다.

![UI 테마 적용 전후](스크린샷/6week_2.png)

### 3. 접근성 미리보기

원본, 흑백, 적록 색약 미리보기를 통해 색상 구분이 어려운 환경에서도 게임 요소를 확인했습니다.

![원본 흑백 적록 색약 미리보기](스크린샷/6week_3.png)

### 4. 측정 기록표

색 공간, 틴트 방식별 SetPass, 게임 화면 비교 및 명도 대비 측정 결과입니다.

![6주차 측정 기록표](스크린샷/6week_4.png)

## 7주차 — Normal Map과 2D 입체감

## 1. 7주차 실습 요약
1. Normal Map을 이용하여 2D 스프라이트에 표면의 방향 정보를 추가하고 빛의 방향에 따른 입체감을 표현했다.
2. 캐릭터는 혼합 방식, 타일은 밝기 방식으로 노멀 맵을 제작하고 Sprite Editor의 Secondary Textures에 연결했다.
3. 조명의 Normal Maps 설정에 따른 입체감 변화와 DrawCalls, SetPass, 렌더 텍스처 및 메모리 비용을 측정했다.

## 2. 측정 #1 · #2 · #3 표(Console 그대로)

![측정 #1](Captures/7week1.png)

![측정 #2](Captures/7week2.png)

![측정 #3](Captures/7week3.png)


## 3. 그림 3장(Captures)

![실험 씬](Captures/measure1_lab_left_right.png)

![벽 타일 노멀 맵](Captures/method_tile_wall_32.png)

![노멀 맵 적용 전후](Captures/week7_normalmap_before_after.png)


## 4. 조명을 움직이는 짧은 GIF · 영상
[조명 이동 MP4 영상 보기](Captures/Lighting.mp4)

## 8주차 — 2D 라이트와 그림자

## 측정 #1 - 7주차 화면 분석
**측정 조건:** 고정 카메라 · 캐릭터 숨김 · 게임 정지
### 1. 화면 밝기 측정 결과
| 화면 | 어두운 쪽 5% | 가운데 | 밝은 쪽 5% | 명암 폭 | 하얗게 날아감 |
|---|---:|---:|---:|---:|---:|
| 7주차 밤 장면 | 16 | 19 | 34 | **18** | 0.0% |

### 2. 그림별 평균 반사율
| 그림 | 평균 반사율 |
|---|---:|
| 바닥 `tile_ground_32` | **2.8%** |
| 벽 `tile_wall_32` | **8.6%** |

### 3. 측정 결과 및 분석
- 화면의 명암 폭은 **18**로 측정되었다.
- 바닥의 평균 반사율은 **2.8%**, 벽의 평균 반사율은 **8.6%**로 나타났다.
- 하얗게 날아간 픽셀은 **0.0%**이다.
- 그림 자체가 어두워서 빛을 받아도 밝기 변화가 충분히 나타나지 않았다.

**측정 결과 해석**
화면 값은 그림의 색과 받은 빛에 의해 결정된다.
`화면 값 = 그림의 색(반사율) × 받은 빛`
반사율은 그림이 받은 빛 중 얼마만큼을 되돌려 주는지를 나타낸다. 기존 7주차 밤 장면은 바닥 반사율이 낮아 조명을 비춰도 충분한 밝기와 명암 차이가 나타나지 않았다.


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
