###

# 노션-구글챗 연동 자동 입고알림 시스템 (입고알림봇)

[**https://script.google.com**](https://script.google.com/)

## 1. 프로젝트 목적

- 노션 발주DB와 제품DB 기반 입고 정보 자동 수집
- 입고 데이터를 기준으로 총수량 / 층별 / 원산지 / 생산공장별 자동 분류 및 정리
- 당일 / 주간 / 월간 입고 현황을 자동 집계
- 집계 결과를 **구글챗으로 자동 알림 전송**

## 2. 시스템 아키텍처

![시스템 아키텍처](image1.png)

## 3. 알림봇 데이터 구성 및 활용 구조

### 3.1 활용 DB 핵심 요약

제품의 기준 정보가 담긴 **제품DB**와 입고일 정보가 담긴 **발주DB** 두 가지를 연동하여 활용합니다.

- **오즈키즈 제품DB** `[ID: 5d2ae356...]` : 원산지, 생산공장, 복종 등 마스터 정보 관리
- **오즈키즈 발주DB** `[ID: 55e81c37...]` : 입고일, 제품명, 발주수량, 진행상태 등 변동 정보 관리

### 3.2 핵심 컬럼 구성안

#### ① 발주DB (입고 데이터 추출용)

- **`b.입고일(예정)`** : 알림을 보낼 타깃 날짜 필터링 기준
- **`e.제품명`** : 구글챗에 노출될 실제 상품명
- **`g.발주수량`** : 입고 수량 집계 및 합산
- **`c.진행상태`** : '진행취소' 건을 알림에서 제외하기 위한 필터
- **`관계형 title`** : 제품DB와 연결된 고유 매칭 ID

#### ② 제품DB (층별/나라별/공장별 분류용)

- **`원산지`** : 국가별 국기 이모지 매핑 (예: 대한민국 ➔ 🇰🇷)
- **`생산공장`** : 공장별 품목 및 수량 그룹화
- **`복종`** : 물류창고 층 분류 기준 (**1순위**)
- **`의류/슈즈/잡화`** : 복종 값이 비어있을 때 사용하는 대체 층 분류 기준 (**2순위**)

### 3.3 DB 데이터 연동 매커니즘

[발주DB 행 데이터] ➔ **[관계형 title] ID 추출** ➔ [제품DB 페이지] 직접 API 조회 ➔ [상세 정보] 매핑 완료

> **핵심**: 데이터 정확도 향상(제품명 텍스트 매칭이 아닌 **관계형 ID로 정확하게 연결)**
>

## 4. 알림 종류 및 결과

### **4-1. [당일 알림] 입고 상세 현황**

- **트리거 :** 매일 오전 7~8시 발송 (주말 제외)
- **결과(메시지):** 당일 총 수량 요약, 층별 분류, 원산지/공장별 상세 제품 리스트
    
    ![당일](image_today.png)
    

### **4-2. [주간 알림] 차주 요일별 입고일정 요약**

- **트리거 :** 매주 금요일 오후 2~3시 발송
- **결과(메시지):** 다음 주 평일 요일별 예정 수량, 층별 분류, 국가별 요약
    
    ![주간](image_w.png)
    

### **4-3. [월간 알림] 익월 주차별 입고일정 요약**

- **트리거 :** 매월 마지막 평일 오후 2~3시 발송
- **결과(메시지):** 다음 달 주차별 예정 수량, 층별 분류, 국가별 요약
    
    ![월간](image_m.png)
    

## 설정 정보

- **상세보기**
    
    ### 필수 값 (코드 상단 설정 값)
    
    JavaScript
    
    ```
    const NOTION_TOKEN   = "ntn_...";        // 노션 API 인테그레이션 토큰
    const NOTION_DB_ID   = "55e81c37...";    // 오즈키즈 발주DB ID
    const NOTION_PROD_ID = "5d2ae356...";    // 오즈키즈 제품DB ID
    const GCHAT_WEBHOOK  = "https://chat.googleapis.com/..."; // 구글챗 웹훅 URL
    ```
    
    > **수신 스페이스(채널) 변경:** `GCHAT_WEBHOOK` 주소만 변경 처리
    >
    
    ### Notion API 설정
    
    | 항목 | 내용 |
    | --- | --- |
    | Integration 이름 | 입고알림봇 |
    | 연결된 DB | 오즈키즈 발주DB, 오즈키즈 제품DB |
    | API Version | 2022-06-28 |
    
    ### GAS 프로젝트
    
    | 항목 | 내용 |
    | --- | --- |
    | 프로젝트명 | 오즈키즈입고알림 |
    | URL | [https://script.google.com](https://script.google.com/) |
    | 트리거 수 | 2개 |
    
    ### GitHub 저장소
    
    | 항목 | 내용 |
    | --- | --- |
    | 저장소 | https://github.com/deure-inf/store-alarm |
    | 공개 여부 | Private |
    | 로컬 경로 | C:\dev\store-alarm |

## 구현 단계

- **상세보기**
    
    ### STEP 1 — 노션 API Key 발급
    
    1. https://www.notion.so/my-integrations 접속
    2. `+ New integration` 클릭
    3. 이름: `입고알림봇` 입력 → Submit
    4. **Internal Integration Token 복사 후 저장**
    
    ### STEP 2 — 노션 DB 연결
    
    1. 발주DB 페이지 열기 → 우상단 `••` → `Connections` → `입고알림봇` 추가
    2. 제품DB 페이지도 동일하게 연결
    3. 각 DB URL에서 ID 복사
    
    ### STEP 3 — 구글챗 Webhook 발급
    
    1. Google Chat → 알림받을 스페이스 선택
    2. 스페이스 이름 클릭 → `앱 및 통합` → `웹훅` → `웹훅 추가`
    3. 이름: `입고알림봇` → 저장 → **URL 복사**
    
    ### STEP 4 — Google Apps Script 설정
    
    1. [https://script.google.com](https://script.google.com/) 접속
    2. `새 프로젝트` → 이름: `오즈키즈입고알림`
    3. 코드 전체 붙여넣기
    4. 상단 4줄 본인 값으로 교체
    5. 💾 저장
    
    ### STEP 5 — 테스트 실행
    
    1. 함수 선택: `sendTodayAlert`
    2. `▶ 실행` 클릭 → 권한 승인
    3. 구글챗 메시지 수신 확인
    
    ### STEP 6 — 트리거 설정
    
    1. GAS 좌측 ⏰ 트리거 클릭
    2. `+ 트리거 추가` → 2개 설정
    
    | 함수 | 유형 | 시간 |
    | --- | --- | --- |
    | `sendTodayAlert` | 일 타이머 | 오전 7~8시 |
    | `sendEveningAlert` | 일 타이머 | 오후 2~3시 |

## **GitHub + clasp 버전관리 및 유지보수**

- **상세보기**
    
    ### 사전준비
    
    | 항목 | 설치 URL |
    | --- | --- |
    | Node.js (LTS) | [https://nodejs.org](https://nodejs.org/) |
    | clasp | `npm install -g @google/clasp` |
    | git | [https://git-scm.com](https://git-scm.com/) |
    | GitHub 계정 | [https://github.com](https://github.com/) |
    
    ### 최초 설정 순서
    
    **1. GAS API 활성화**
    
    - https://script.google.com/home/usersettings 접속
    - `Google Apps Script API` → `사용` 으로 변경
    
    **2. clasp 로그인**
    
    bash
    
    `clasp login`
    
    **3. GAS 프로젝트 연결**
    
    bash
    
    `cd C:\dev\store-alarm
    clasp clone [GAS 스크립트 ID]`
    
    > GAS 스크립트 ID: 프로젝트 설정(⚙️) → 스크립트 ID
    >
    
    **4. GitHub 저장소 생성**
    
    - [https://github.com](https://github.com/) → `+` → `New repository`
    - 이름: `store-alarm` / Private / Add README: ❌
    
    **5. GitHub 연결**
    
    bash
    
    `cd C:\dev\store-alarm
    git init
    git add .
    git commit -m "최초 업로드"
    git remote add origin https://github.com/deure-inf/store-alarm.git
    git push -u origin main`
    
    ### 코드 수정 루틴 (매번)
    
    bash
    
    `# 코드 수정 후 한 줄로 실행
    cd C:\dev\store-alarm && clasp push && git add . && git commit -m "수정내용" && git push`
    
    | 명령어 | 역할 |
    | --- | --- |
    | `clasp push` | GAS에 코드 자동 업로드 |
    | `git add .` | 변경 파일 스테이징 |
    | `git commit -m "내용"` | 변경 내용 스냅샷 저장 |
    | `git push` | GitHub에 백업 |

