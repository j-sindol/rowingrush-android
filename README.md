# RowingRush - Android App

> **2021 한이음 ICT 멘토링 프로젝트** | 장려상 수상  
> VR 기기와 어깨 스피커를 이용한 로잉머신 헬스테인먼트 콘텐츠 — **모바일 헬스케어 앱**

---

## 프로젝트 개요

**RowingRush**는 로잉머신 운동에 VR 기술을 접목한 헬스테인먼트(Healthtainment) 시스템입니다.  
코로나19 장기화로 언택트·디지털 헬스케어 수요가 증가하는 가운데, VR 글래스를 통해 생동감 넘치는 수상 환경을 제공하고 어깨 스피커로 몰입감을 높여 사용자가 즐기면서 운동할 수 있도록 합니다.

- 실제 배를 타는 느낌의 VR 로잉 게임
- 거리별(1km / 3km / 5km) 랭킹 시스템으로 동기부여
- 모바일 앱으로 개인 운동량 기록 및 목표 관리

---

## 시스템 구성 (3개 레포)

이 프로젝트는 세 개의 독립 레포지토리로 구성됩니다.

| 레포 | 역할 | 링크 |
|---|---|---|
| **rowingrush-app** (현재) | Android 헬스케어 앱 (캘린더, 랭킹, 일정 알림) | — |
| **rowingrush-vr** | VR 글래스용 로잉 게임 콘텐츠 | [GitHub](https://github.com/j-sindol/rowingrush-vr) |
| **rowingrush-wearable** | 어깨 스피커 / 웨어러블 센서 연동 | [GitHub](https://github.com/j-sindol/rowingrush-wearable) |

---

## 이 레포 (Android App) 주요 기능

### 인증
- 회원가입 / 로그인 (Google Apps Script 기반 백엔드)

### 캘린더 & 일정 관리
- 월별·주별 캘린더 뷰
- 운동 일정 추가 / 수정 / 조회
- 하루종일 / 시간 지정 이벤트 지원
- AlarmManager를 이용한 일정 알림 푸시

### 랭킹 시스템
- 1km / 3km / 5km 거리별 랭킹 조회
- 서버에서 기록을 받아 실시간으로 순위 표시

### 설정 / 프로필
- 프로필 사진 변경 (갤러리 연동)
- 로그아웃
- 계정 정보 수정

---

## 기술 스택

| 분류 | 내용 |
|---|---|
| 플랫폼 | Android (minSdk 26 / targetSdk 30) |
| 언어 | Java |
| UI | RecyclerView, MaterialCalendarView, ConstraintLayout |
| 네트워크 | Volley, Android Networking (Fast Android Networking) |
| 데이터 | JSON / Google Apps Script (서버리스 백엔드) |
| 알림 | AlarmManager + BroadcastReceiver |

---

## 프로젝트 구조

```
app/src/main/java/com/example/trainingclub/
├── LoginActivity.java          # 로그인
├── RegisterActivity.java       # 회원가입
├── MainActivity.java           # 월별 캘린더 메인
├── WeekViewActivity.java       # 주별 캘린더
├── EventEditActivity.java      # 일정 추가
├── EventViewActivity.java      # 일정 조회
├── ModifyEventActivity.java    # 일정 수정
├── RankingActivity.java        # 1km 랭킹
├── RankingActivity3.java       # 3km 랭킹
├── RankingActivity5.java       # 5km 랭킹
├── SettingActivity.java        # 설정 / 프로필
├── AnnouncementActivity.java   # 공지사항
├── AlertReceiver.java          # 알림 BroadcastReceiver
├── CalendarAdapter.java        # 캘린더 어댑터
├── Event.java                  # 이벤트 모델
├── Filejson.java               # JSON 파싱
└── Request.java                # HTTP 요청
```

---

## 수상 이력

- **한이음 ICT 멘토링 공모전 장려상** (2021)
- 메타버스개발자경진대회 2차 진출

---

## 관련 자료

- 주제영역: 엔터테인먼트
- 기술분야: 가상현실(VR), 자동제어기술
- 사업명: 한이음 ICT멘토링 (2021년)
