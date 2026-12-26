# 농가넌 for 조사 — 출하 데이터 저장소

『농가넌 for 조사』(안전성조사 담당자용 웹앱)가 앱을 열 때마다 불러오는 **월간 출하 데이터** 저장소입니다.
이 저장소의 `survey-data.json` **한 파일만 바꿔 커밋하면** 앱에 바로 반영됩니다(앱 재배포·재빌드 불필요).

- 저장소: https://github.com/bbqngkkc1-cloud/nongganun-survey-data
- 데이터 파일(앱이 읽는 주소): https://bbqngkkc1-cloud.github.io/nongganun-survey-data/survey-data.json
- 앱(농가넌 for 조사): https://script.google.com/macros/s/AKfycbyM05JrpS6kUQyvDffT0xqesPf5UXWz9s4g4vdUnM_8nF59IQ15dRQAp-0xqsJnmtW5/exec
  (농가넌 앱의 「농약 안전정보 바로가기」에서도 열립니다)

---

## 1. 갱신 방법 (요약)

- 갱신 주기: **매월 1·11·21일** (출하 데이터 갱신일에 새 `survey-data.json`을 이 저장소 `main`에 커밋)
- 지금 데이터: 2024-01-01~2026-12-22 전일수 · 105,596,471건 (3년 합산) / 2025-12-23~2026-12-22 · 35,590,479건 (최근 1년)

1. `survey-data.json` 을 새 데이터로 바꿔서 **같은 파일 이름 그대로** 이 저장소 `main` 브랜치에 커밋(또는 GitHub 웹에서 「Add file → Upload files」로 같은 이름 덮어쓰기)합니다.
2. GitHub Pages 가 자동으로 다시 배포됩니다. 보통 **1~2분** 안에 끝나며, 그 뒤 앱을 새로고침하면 새 데이터가 보입니다.
3. 앱은 열 때마다 `survey-data.json?v=<케이프 방지 숫자>` 로 요청하므로(브라우저 캐시 600초를 우회) Pages 배포가 끝난 뒤에는 앱을 한 번 새로고침하기만 하면 됩니다.
4. 앱(Apps Script) 배포·버전 갱신·농가넌 링크 수정은 **필요 없습니다**.

### 지켜야 할 점

- 파일 이름·경로 고정: `survey-data.json` (저장소 루트). 이름이나 위치를 바꾸면 앱이 못 읽습니다.
- UTF-8, **유효한 JSON** 으로 저장합니다(주석·트레일링 콤마 금지, 한글은 그대로).
- 최상위 키 세 개(`DATA3`, `DATA1`, `RANGE`)를 모두 유지합니다. 키 이름을 바꾸지 않습니다.
- `DATA3`·`DATA1` 의 8개 키(`groups`, `regions`, `regionGroup`, `items`, `itemTotals`, `regionCells`, `regionTotals`, `meta`)도 모두 유지합니다.
- 배열 길이 규칙: `regions`·`regionGroup` 은 같은 길이(현재 171), `items`·`itemTotals` 는 같은 길이(현재 353), `regionCells` 는 `regions.length × 36` 개(현재 6,156), `regionTotals` 는 `regions.length × 36 × 3` 글자(현재 18,468).
- `meta.range` 와 `RANGE` 의 날짜(`dates`, `datesLong`, `periodText`, `methodBasis`, `methodNote`)를 서로 맞춥니다.
- 데이터는 **품목 병합(ITEM_MERGE·ITEM_RENAME)을 적용하기 전 원본** 그대로 넣습니다. 병합·이름 바꾸기는 앱 HTML 안에서 시작 시 처리합니다(기존과 동일).
- 커밋 후 1~2분 뒤 https://bbqngkkc1-cloud.github.io/nongganun-survey-data/survey-data.json 을 열어 JSON 이 헤더의 `meta.range` 가 새 기간으로 바뀌었는지 확인하면 끝입니다.

### 이 저장소의 다른 파일

| 파일 | 역할 |
| --- | --- |
| `survey-data.json` | 앱이 읽는 월간 출하 데이터 (매월 1·11·21일 갱신) |
| `.nojekyll` | GitHub Pages 가 파일을 그대로 정적 서빙하도록 하는 빈 파일 (지우지 않음) |
| `README.md` | 이 안내 |

GAP·친환경 인증, 재배면적·생산량, 시료수거량, 정부수매 안내는 **연간 참고자료**라 앱 HTML 안에 들어 있습니다(이 저장소에 없음).

---

## 2. `survey-data.json` 구조

```json
{
  "DATA3": { … },   // 최근 3년 합산 데이터셋 (앱 기본 표시)
  "DATA1": { … },   // 최근 1년 데이터셋
  "RANGE": { … }    // 기간 라벨·안내 문구 (3y / 1y)
}
```

현재 크기 약 2.8 MB(글자 수 279만). 앱은 열 때마다 이 파일을 통째로 받아 메모리에서 집계합니다(서버 집계 없음).

### 2.1 `DATA3` · `DATA1` (데이터셋 객체 — 둘 다 같은 8개 키)

| 키 | 형식 | 설명 |
| --- | --- | --- |
| `groups` | 문자열 배열, 길이 9 | 광역 그룹: `["경남","경북","경기","강원","충남","충북","전남","전북","제주"]` (광역시는 각 도 그룹에 포함) |
| `regions` | 문자열 배열, 길이 171 | 세부 시·군 이름 (`"거제시"`, `"창원시"`, `"경상남도 미특정"` 등) |
| `regionGroup` | 정수 배열, 길이 171 | 각 `regions[i]` 가 속한 그룹 인덱스(0~8, `groups` 순서) |
| `items` | 문자열 배열, 길이 353 | 품목 이름. **이 배열의 인덱스가 `itemTotals`·`regionCells` 의 품목 번호** |
| `itemTotals` | 정수 배열, 길이 353 | 품목별 전체 거래건수(해당 데이터셋의 전국 합계 기준) |
| `regionCells` | 문자열 배열, 길이 6,156 | `regions.length × 36` 개. 인덱스 = `지역번호 × 36 + 시기번호` (시기번호 0~35 = 1월 초, 1월 중, 1월 말, …, 12월 말). 셀 하나 = 그 지역·시기의 품목별 거래건수·물량(아래 2.3 인코딩) |
| `regionTotals` | 문자열, 길이 18,468 | `지역번호 × 36 + 시기번호` 셀마다 3글자(88진법) = 그 지역·시기 전체 거래건수 |
| `meta` | 객체 | `range`: `[시작일, 종료일]` (ISO, 예 `["2024-01-01","2026-12-22"]`), `markets`: 도매시장 수(31), `total`: 전체 거래건수(정수), `groupTotals`: 그룹별 거래건수 9개(정수, `groups` 순서) |

- `DATA3` 는 "3년 합산", `DATA1` 은 "최근 1년" 데이터셋입니다. `DATA1` 도 8개 키를 모두 가진 **완전한 객체**로 넣습니다(공통 항목 `groups`·`regions`·`regionGroup`·`items` 는 `DATA3` 과 같은 값을 그대로 넣으면 됩니다).
- 두 데이터셋의 `groups`·`regions`·`regionGroup`·`items` 길이와 순서는 서로 같아야 앱이 지역·품목 번호를 그대로 씁니다(인덱스가 바뀌면 안 됨).
- 거래건수는 전국 공영도매시장 경매원천정보 전일수 기준이며, **경매 전표의 산지 표기 기준 집계**입니다(실제 생산지 물량 아님 — 화면 주의 문구 유지).
- 수치는 정수입니다(실수 없음). 물량 `qty` 는 kg 정수(음수 가능).

### 2.2 `RANGE` (기간 라벨 — 화면 문구에 그대로 쓰임)

```json
{
  "3y": {
    "label": "3년 합산",
    "dates": "2024.1.1~2026.12.22",
    "datesLong": "2024-01-01~2026-12-22",
    "periodText": "2024~2026 합산",
    "methodBasis": "같은 시기의 2024~2026년 값을 합산했습니다",
    "methodNote": "2026년 12월 말은 21~22일만 포함돼 다른 해보다 짧습니다."
  },
  "1y": {
    "label": "최근 1년",
    "dates": "2025.12.23~2026.12.22",
    "datesLong": "2025-12-23~2026-12-22",
    "periodText": "최근 1년 (2025.12.23~2026.12.22)",
    "methodBasis": "최근 1년(2025-12-23~2026-12-22)의 값을 시기별로 합산했습니다",
    "methodNote": "12월 말은 2025년 12월 23~31일과 2026년 12월 21~22일을 합쳐, 다른 시기와 같은 1년치 길이가 됩니다."
  }
}
```

- `dates`(점 표기), `datesLong`(ISO), `datesLong` 은 `meta.range` 와 맞춥니다(3y = `DATA3.meta.range`, 1y = `DATA1.meta.range`).
- `datesLong` 은 "산출 근거" 안내의 자료 기간, `dates` 는 타임라인 아래 문구, `methodBasis`·`methodNote` 는 시기 안내 문구로 표시됩니다. 기간이 바뀌면 이 문장들도 새 기간에 맞게 고칩니다.
- `label` 은 기간 전환 버튼 글자("3년 합산"·"최근 1년")이니 그대로 둡니다.

### 2.3 인코딩 (앱 HTML 안 디코더와 짝 — 바꾸지 말 것)

`regionTotals` 와 `regionCells` 는 기존 배포본과 같은 문자열 인코딩을 씁니다. 앱 HTML(농가넌 for 조사 `index.html`)의 `ALPH`·`dec`·`decVar` 함수가 그대로 디코더입니다. 요약하면:

- **알파벳 `ALPH`**: ASCII 33~126 에서 `"`(34) `'`(39) `` ` ``(96) `|`(124) `<`(60) `\`(92) 6개를 뺀 88글자를 ASCII 순서로 나열. `AIDX[문자]` = 0~87.
- **`dec(s, off, w)`** (고정 길이 `regionTotals`): `w` 글자를 **88진법 빅엔디언**으로 읽음 — `값 = Σ AIDX[s[off+i]] × 88^(w-1-i)`. `regionTotals` 는 셀마다 `w=3`(최대 681,471).
- **`decVar(s, pos)`** (가변 길이 `regionCells`): **리틀엔디언 44진법 + 계속 플래그**. 글자 하나 `d = AIDX[문자]`; `d ≥ 44` 이면 값 `d−44` 를 현재 자리(×44^i)에 더하고 계속 읽음, `d < 44` 이면 값 `d` 를 더하고 끝.
- **`regionCells[지역×36+시기]`** 문자열 = 그 셀의 품목 행들을 **거래건수 내림차순**으로 이은 것. 행 하나 = `decVar` 세 개 `(a, b, c)`:
  - `a` = 품목 번호(`items` 인덱스)
  - `b` = 거래건수. 첫 행은 `b` 자체가 건수, 다음 행부터는 `b = 직전 행 건수 − 이번 행 건수` (내림차순이라 0 이상)
  - `c` = 물량(kg)의 지그재그 인코딩: `c = qty ≥ 0 ? 2×qty : −2×qty−1`, 복원 `qty = c % 2 ? −(c+1)/2 : c/2`

예) 앱에서 12월 22일(시기 35 = 12월 말) 기준 지역별 1위 품목을 확인해 새 데이터의 합계(`meta.total`)·품목별 합계(`itemTotals`)와 맞춰 보면 오류를 빨리 잡을 수 있습니다.

---

## 3. 앱 쪽(참고)

- 앱은 Google Apps Script 웹앱(농가넌 for 조사)이고, `index.html` 이 시작할 때
  `fetch("https://bbqngkkc1-cloud.github.io/nongganun-survey-data/survey-data.json?v=" + Date.now())`
  로 이 파일을 받아 `__ngnSurveyStart(json)` 로 기존 초기화를 그대로 실행합니다.
- 로딩 중에는 "출하 데이터를 불러오는 중…" 안내가 보이고, 실패하면 "출하 데이터를 불러오지 못했습니다." + 「다시 시도」 버튼이 나옵니다.
- 앱을 고칠 때는 Apps Script 프로젝트 `농가넌 for 조사` 의 `index.html` 을 고쳐 새 버전으로 배포하며, 이때 **데이터를 HTML에 다시 넣지 않고** 이 저장소만 갱신하면 됩니다.
