# TRD (기술 요구사항 정의서): 구글 폼 기반 실시간 응답 분석 및 시각화 대시보드

## 1. 시스템 아키텍처

### 1.1 권장 아키텍처: Google Apps Script(GAS) 올인원 웹 앱
참고 사이트와 동일하게 별도의 외부 서버, DB, 클라우드 호스팅 비용 없이 **Google Workspace 생태계 내부에서 완결되는 서버리스 구조**를 채택합니다.

```text
[사용자 / 응답자]
   │
   ├── (1) 설문 제출 ──▶ [Google Forms] ──(자동 저장)──▶ [Google Sheets (DB)]
   │                                                            ▲
   │                                                            │ (SpreadsheetApp 읽기)
   └── (2) 대시보드 접속 ──▶ [GAS Web App (doGet)] ◀────────────┴── [CacheService (캐시)]
                                 │                                    ▲
                                 ▼                                    │ (선택: 주기적 요약/분류)
                         [Frontend SPA (HTML/JS)]             [Gemini API (선택)]
                         - Tailwind CSS
                         - Chart.js (막대/영역/도넛/스파크라인)
                         - WordCloud 렌더링
```

### 1.2 대안 아키텍처 비교
| 구분 | Google Apps Script (권장) | Next.js / React + Vercel + Sheets API |
| --- | --- | --- |
| **비용 / 인프라** | 완전 무료, 별도 서버 불필요 | Vercel 무료 티어 + GCP 서비스 계정 필요 |
| **구글 시트 연동** | `SpreadsheetApp` 네이티브 내장 (인증 간편) | Google Sheets API v4 + OAuth/Service Account 설정 필요 |
| **배포 난이도** | 매우 쉬움 (클릭 몇 번으로 `/exec` URL 발급) | Git, Node.js, 환경변수 관리 필요 |
| **제약사항** | iframe 샌드박스 환경, 실행 시간 제한(6분) | 없음 (완전한 커스텀 도메인 및 SSR 가능) |

---

## 2. 기술 스택 (Tech Stack)

### 2.1 Backend (Google Apps Script)
- **런타임**: Google Apps Script V8 Runtime
- **데이터 소스**: `SpreadsheetApp.getActiveSpreadsheet()`
- **캐싱**: `CacheService.getScriptCache()` (동시 접속 시 시트 읽기 부하 방지, TTL 60~300초)
- **설정 관리**: `PropertiesService.getScriptProperties()` (구글 폼 URL, Gemini API Key 등 저장)
- **외부 API 연동(선택)**: `UrlFetchApp`을 통한 Gemini API 호출 (고급 NLP 요약/군집 분류용)

### 2.2 Frontend (GAS `HtmlService` 내장 SPA)
- **마크업 & 스타일**: HTML5 + Tailwind CSS (CDN: `https://cdn.tailwindcss.com`) + `Pretendard` 웹폰트
- **아이콘**: Lucide Icons 또는 Heroicons SVG 인라인
- **데이터 시각화**:
  - **Chart.js (v4.x)**: 막대 차트(`bar`), 시계열 영역 차트(`line` + `fill: true`), 도넛 차트(`doughnut`), KPI 스파크라인(축/격자 제거된 미니 `line` 차트)
  - **워드클라우드**: 커스텀 플렉스/태그 클라우드 알고리즘 (빈도 기반 `font-size`, `color`, 위첨자 카운트 배치 — 반응형과 클릭 이벤트 처리가 가장 안정적임) 또는 `wordcloud2.js`
- **통신**: `google.script.run.withSuccessHandler(...).withFailureHandler(...)` 비동기 RPC 호출

---

## 3. 데이터 모델 및 백엔드 API 명세

### 3.1 정규화된 응답 객체 (`ResponseRecord`)
백엔드는 스프레드시트의 각 행을 아래 JSON 스키마로 변환하여 프론트엔드에 전달합니다.

```typescript
interface ResponseRecord {
  rowIndex: number;          // 시트 행 번호 (예: 24)
  timestamp: string;         // ISO 8601 또는 'YYYY-MM-DD HH:mm'
  displayTime: string;       // '12/05 15:03'
  respondent: string;        // 작성자명 (민감정보 제외)
  tools: string[];           // 파싱된 도구 목록 (예: ["ChatGPT", "Gemini"])
  situation: string;         // 활용 상황
  method: string;            // 구체적 활용 방법
  usageStatus: "꾸준히 활용" | "간헐적 활용" | "시도 중" | string;
  resourceUrl: string | null;// 첨부 자료 URL (유효성 검증 후 반환)
  cluster: string;           // 분류된 군집명
  summary: string;           // 한 줄 핵심 요약
  keywords: string[];        // 추출된 해시태그/키워드
}
```

### 3.2 대시보드 통합 페이로드 (`DashboardPayload`)
```typescript
interface DashboardPayload {
  meta: {
    title: string;
    formUrl: string;
    lastUpdated: string;
    totalCount: number;
  };
  kpis: {
    totalCases: number;
    activeToolsCount: number;
    topTool: { name: string; count: number };
    ongoingUsageRate: number;    // % (0~100)
    ongoingUsageCount: number;
    resourceShareRate: number;   // % (0~100)
    resourceShareCount: number;
    sparklines: {
      cases: number[];
      tools: number[];
      usage: number[];
      resources: number[];
    };
  };
  nlpSummary: {
    paragraphs: string[];        // 실시간 NLP 핵심 요약 문단 배열
    featuredCases: ResponseRecord[]; // 추천 사례 Top 3
  };
  wordCloud: Array<{ text: string; count: number }>; // 상위 48개 키워드
  clusters: Array<{
    id: string;
    name: string;
    description: string;
    color: string;
    count: number;
    percentage: number;
    topTags: string[];
  }>;
  timeSeries: Array<{
    label: string;               // '12/04 21:40'
    cumulative: number;          // 누적 사례
    newCount: number;            // 구간 신규
  }>;
  responses: ResponseRecord[];   // 최신순 정렬 전체 목록
}
```

### 3.3 주요 서버 함수 (`Code.gs`)
1. `doGet(e)`: `HtmlService.createTemplateFromFile('Index').evaluate()` 반환. `setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` 및 모바일 뷰포트 메타태그 설정.
2. `getDashboardData(forceRefresh)`:
   - `forceRefresh`가 `false`이고 캐시(`CacheService`)에 데이터가 있으면 즉시 반환.
   - 캐시 미스 시 시트 데이터 로드 → 정규화 → 군집/키워드/통계 집계 → 캐시 저장(예: 120초) 후 반환.
   - **주의**: `CacheService` 단일 키 용량 제한은 **100KB**이므로, 데이터가 커질 경우 `JSON.stringify` 길이를 체크하여 청크 분할 저장하거나 요약 데이터만 캐싱.

---

## 4. 텍스트 분석(NLP) 및 군집 분류 설계

구글 폼 데이터가 들어올 때마다 빠르고 일관되게 분류하기 위해 **2단계 하이브리드 방식**을 권장합니다.

### 4.1 1단계: 규칙 기반 고속 분류 및 키워드 추출 (기본 탑재, 비용 0원)
- **도구/카테고리 정규화 사전**:
  - 예: `gpt`, `챗지피티`, `chatgpt` → `ChatGPT`
  - 예: `제미나이`, `gemini` → `Gemini`
  - 예: `클로드`, `claude` → `Claude`
- **군집(Cluster) 스코어링**:
  - 각 군집별로 가중치 키워드 사전을 정의하고, 응답의 `도구 + 상황 + 방법` 텍스트에서 매칭 점수가 가장 높은 군집을 할당합니다.
- **한국어 키워드 추출(워드클라우드용)**:
  - 공백/특수문자 기준 토큰화 + 조사/어미 간단 정규식 제거 + 불용어 사전(`것`, `수`, `등`, `활용`, `수업`, `통해`, `있습니다` 등) 필터링 후 빈도수 상위 48개 추출.

### 4.2 2단계: Gemini API 연동 고급 요약 (선택 사항)
- 전체 응답이 추가될 때(또는 `onFormSubmit` 트리거 실행 시) Gemini API(`gemini-2.5-flash` 등 경량 모델)를 호출하여:
  - 개별 행의 **한 줄 핵심 요약** 생성
  - 전체 데이터를 종합한 **실시간 NLP 핵심 요약 2~3문단** 생성
- 생성된 요약 결과는 스프레드시트의 숨겨진 보조 열(또는 별도 `AnalysisCache` 시트)에 저장하여 매 조회마다 API를 재호출하지 않도록 설계합니다.

---

## 5. 프론트엔드 상태 관리 및 렌더링 파이프라인

프론트엔드는 전역 `state` 객체를 중심으로 단방향 렌더링을 수행합니다.

```javascript
const state = {
  data: null,               // 서버에서 받은 DashboardPayload
  searchQuery: '',          // 상단 검색창 입력값
  selectedCluster: null,    // 선택된 군집 ID (null이면 전체)
  selectedKeyword: null,    // 워드클라우드에서 선택된 키워드
  barChartMode: 'cluster',  // 'cluster' | 'tool'
  isLoading: false
};
```

- **필터링 파이프라인 (`applyFilters()`)**:
  1. `state.data.responses`에서 `selectedCluster` 일치 여부 필터
  2. `selectedKeyword` 포함 여부 필터 (대소문자 무시)
  3. `searchQuery` 포함 여부 필터 (`respondent`, `tools`, `situation`, `method`, `summary`)
  4. 필터링된 결과(`filteredResponses`)로 **응답 카드 피드** 및 **현재 필터 배지**만 즉시 재렌더링 (KPI 및 전체 통계 차트는 전체 기준 유지 또는 옵션에 따라 연동).

---

## 6. 보안, 성능 및 운영 고려사항

1. **XSS(크로스 사이트 스크립팅) 방지**:
   - 응답자가 구글 폼에 `<script>` 등 HTML 태그를 입력할 수 있으므로, 프론트엔드에서 DOM 삽입 시 반드시 `escapeHtml()` 함수를 거치거나 `textContent`를 사용합니다.
   - 첨부 링크(`resourceUrl`)는 `http://` 또는 `https://`로 시작하는 경우에만 `<a>` 태그로 렌더링합니다(`javascript:` 스킴 차단).
2. **구글 폼 동시성 및 폴링**:
   - 자동 새로고침(폴링) 주기는 최소 60초 이상으로 설정하여 GAS 일일 할당량(UrlFetch, 실행 시간)을 보호합니다.
3. **모바일 및 GAS iframe 뷰포트 대응**:
   - GAS 웹 앱은 기본적으로 외부 `iframe` 내부에서 실행되므로, `HtmlService` 출력 시 `.addMetaTag('viewport', 'width=device-width, initial-scale=1')`을 반드시 포함하여 모바일 레이아웃 깨짐을 방지합니다.
