# CONTEXT.md
> Claude Code 및 AI 협업 시 이 파일을 먼저 읽혀줄 것
> 최종 업데이트: 2026-05-13

---

## 📌 프로젝트 개요

- **프로젝트명:** Chaos Depths
- **장르:** 로그라이크 + 턴제 전투 + 도트 픽셀 웹 게임
- **레퍼런스:** 포켓몬 불가사의 던전 (파랑/빨강 구조대) 스타일
- **목적:** 개인 포트폴리오 (신입 풀스택 개발자 취업 목표)
- **부가 목적:** 웹 서버 관리 및 유지보수 실무 경험

---

## 🎮 게임 기획

### 세계관
- 배경: 판타지 던전
- 플레이어 직업: 전사 / 마법사 / 암살자 / 궁수 (게임 시작 시 선택)
- 몬스터: 슬라임, 드래곤 등 판타지 계열

### 전투 방식
- 턴제 전투 (플레이어 행동 → 몬스터 행동 순서)
- 그리드(칸) 단위 이동
- 불가사의 던전처럼 이동과 공격이 동일한 턴 소모

### 멀티 요소
- 현재: 싱글플레이만 (추후 확장 가능)
- 랭킹 시스템 (최고 층수 기록)

---

## 📦 MVP 기능 정의

### 🟢 Must Have (1차 목표)
- 캐릭터 선택 (전사 / 마법사 / 암살자 / 궁수)
- 그리드 이동 (칸 단위)
- 턴제 전투 시스템
- 랜덤 던전 생성 (매판 다른 맵)
- 몬스터 AI (기본 추적 행동)
- 아이템 시스템 (바닥에서 줍기)
- 층 이동 (계단 밟으면 다음 층)
- 게임 오버 (HP 0 → 처음부터, 로그라이크 핵심)

### 🔵 Should Have (2차 목표)
- 회원가입 / 로그인 (Spring Boot + JWT)
- 세이브 데이터 (현재 층, HP, 아이템 저장)
- 랭킹 시스템 (최고 층수 기록 DB 저장)

### ⚪ Nice to Have (여유 시)
- 캐릭터별 고유 스킬
- 보스 몬스터 (5층마다)
- NPC 상점 (층 사이)

---

## 🛠️ 기술 스택

### 프론트엔드 (게임 클라이언트)
```
Phaser    3.90.0   (안정 버전 선택, 레퍼런스 풍부)
TypeScript 5.x
Vite       6.x     (빠른 번들링 및 개발 서버)
```

> Phaser 4.1.0이 2026-04-30 출시됐으나
> 출시 한 달 미만 → 레퍼런스 부족 → 3.90.0 선택
> 추후 v4 마이그레이션 경험도 포트폴리오 어필 가능

### 백엔드
```
Spring Boot  (국비 교육 과정 학습 중)
Spring Security + JWT  (인증/인가)
Spring Data JPA        (DB 접근)
MySQL                  (데이터베이스)
WebSocket              (추후 실시간 요소 시 추가)
```

### 인프라 / 배포
```
Oracle Cloud   (Always Free 영구 무료 티어)
Docker         (멀티 컨테이너 환경)
Docker Compose (Nginx + Spring Boot + MySQL 통합 관리)
Nginx          (리버스 프록시 + HTTPS)
Let's Encrypt  (무료 SSL 인증서)
GitHub Actions (CI/CD 자동 배포)
```

### 개발 환경
```
VS Code         (메인 에디터)
MacBook Air M5  (개발 머신)
iPad Air 4세대  (미러링 서브 모니터)
```

---

## 🎮 입력 시스템 설계

### 기기별 입력 방식
```
PC      키보드 방향키 + 마우스 클릭 (그리드 셀 이동)
모바일  가상 D-PAD (화면 하단 고정 버튼 UI)
```

### 기기 자동 감지
```typescript
const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
// true  → D-PAD UI 표시
// false → D-PAD 숨김, 키보드/마우스 활성화
```

### InputManager 구조
```
InputManager (입력 통합 관리자)
      ├── KeyboardInput   PC 방향키
      ├── MouseInput      PC 마우스 클릭
      └── DPadInput       모바일 가상 D-PAD

// 게임 로직은 InputManager만 바라봄
// 입력 출처(키보드/D-PAD)에 무관하게 동일하게 처리
```

---

## 🗄️ DB 설계 (MySQL)

```sql
users
  ├── id
  ├── username
  ├── password  (BCrypt 암호화)
  └── created_at

save_data
  ├── id
  ├── user_id     (FK → users)
  ├── floor       (현재 층수)
  ├── hp
  ├── items       (JSON 형태 저장)
  └── updated_at

ranking
  ├── id
  ├── user_id     (FK → users)
  ├── score
  ├── floor_reached
  └── cleared_at
```

---

## 🌐 REST API 설계

```
POST   /api/auth/register    회원가입
POST   /api/auth/login       로그인 → JWT 발급

GET    /api/save             세이브 데이터 불러오기
POST   /api/save             세이브 데이터 저장

GET    /api/ranking          랭킹 Top 10 조회
```

---

## 🐳 Docker 구성

```yaml
# docker-compose.yml 구조
services:
  nginx:       # 80, 443 포트 오픈 (외부 노출)
  springboot:  # 8080 (Docker 내부 네트워크만)
  mysql:       # 3306 (Docker 내부 네트워크만)

# 외부 → Nginx(80/443) → SpringBoot(8080) → MySQL(3306)
# 8080, 3306은 절대 외부 노출 X
```

---

## 🔒 보안 레이어

```
1계층  Oracle Cloud 방화벽   80, 443, 22(내 IP만) 오픈
2계층  Nginx HTTPS           Let's Encrypt 무료 인증서
3계층  Spring Security JWT   API 인증/인가
4계층  BCrypt                비밀번호 암호화
5계층  Docker 내부 네트워크  DB 포트 외부 차단
```

---

## 📁 프로젝트 폴더 구조

```
fantasy-dungeon/
├── src/
│   ├── main.ts
│   ├── config.ts
│   ├── scenes/
│   │   ├── BootScene.ts
│   │   ├── MenuScene.ts
│   │   ├── GameScene.ts
│   │   └── GameOverScene.ts
│   ├── objects/
│   │   ├── Player.ts
│   │   ├── Monster.ts
│   │   └── Item.ts
│   ├── systems/
│   │   ├── DungeonGenerator.ts
│   │   ├── TurnManager.ts
│   │   └── InputManager.ts
│   ├── ui/
│   │   └── DPad.ts
│   └── api/
│       └── ApiClient.ts
├── public/
│   └── assets/
│       ├── tiles/
│       ├── sprites/
│       └── ui/
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## 📅 개발 로드맵

```
1주차  Phaser3 기본 게임 구현 (그리드 맵, 캐릭터 이동, 입력 시스템)
2주차  랜덤 던전 생성 알고리즘
3주차  몬스터 AI + 턴제 전투 시스템
4주차  아이템 + 층 이동 + 게임 오버
5주차  Spring Boot 연동 (로그인, 세이브, 랭킹)
6주차  Oracle Cloud + Docker + Nginx 배포 + GitHub Actions CI/CD
```

---

## 💼 포트폴리오 어필 포인트

```
- Phaser3 + TypeScript 기반 로그라이크 웹 게임 개발
- Spring Boot REST API 서버 설계 및 JWT 인증 구현
- Docker Compose 멀티 컨테이너 환경 구축
- Oracle Cloud 서버 배포 및 Nginx 리버스 프록시 설정
- GitHub Actions CI/CD 파이프라인 구축
- 보안 취약점 직접 분석 및 개선 (BCrypt, SQL Injection 방어 등)
```

---

## 🤝 AI 협업 전략

```
프론트 (Phaser, TypeScript, 인프라)
  → 바이브 코딩: Claude Code에 구현 맡기고 결과 보며 학습

백엔드 (Spring Boot, DB, 보안)
  → 직접 설계 및 구현
  → Claude에게 코드 리뷰 + 보안 취약점 분석 요청
  → 스스로 수정하며 실력 향상
```

---

## 🔗 참고 레퍼런스

- Phaser 3 공식 문서: https://newdocs.phaser.io
- Phaser 3 예제: https://phaser.io/examples
- 무료 픽셀 에셋: https://itch.io/game-assets/free
- Spring Boot 공식: https://spring.io/projects/spring-boot
