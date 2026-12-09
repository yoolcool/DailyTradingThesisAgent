# 네러티브 재점검 제안서

- 생성 시각: 2026년 12월 9일 수요일 오후 3:56
- 분석 리포트 수: 10개 (2026-11-18, 2026-11-20, 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-01, 2026-12-03, 2026-12-04, 2026-12-07, 2026-12-08)
- 적용 방식: 자동 수정 없음. 이 문서는 템플릿 변경 후보만 제안합니다.

## 기존 네러티브 점검

| 네러티브 | 판정 | 평균 점수 | TOP3 일수 | 직접 뉴스 일수 | 후보 등장 일수 | 최신 상태 |
|---|---:|---:|---:|---:|---:|---|
| AI 인프라 재가속 | 수정 | 5.8 | 1 | 1 | 9 | 소멸 (0) |
| 반도체 설계/공급망 재가속 | 수정 | 3.3 | 0 | 1 | 6 | 소멸 (0) |
| 반도체 장비 사이클 재평가 | 삭제 관찰 | 2.6 | 0 | 0 | 2 | 소멸 (0) |
| AI 소프트웨어/사이버보안 확산 | 수정 | 7.4 | 0 | 2 | 3 | 약화 (0) |
| 사이버보안 지출 재가속 | 유지 | 38 | 6 | 4 | 9 | 관찰 (61) |
| 소프트웨어 실적/AI 수익화 | 수정 | 9.5 | 1 | 1 | 5 | 소멸 (0) |
| 위험선호 성장주 재진입 | 수정 | 5.4 | 0 | 2 | 0 | 소멸 (0) |
| 방산/안보 프리미엄 | 수정 | 7.8 | 1 | 2 | 3 | 약화 (4) |
| 전력망/원전/인프라 병목 | 삭제 관찰 | 6.1 | 0 | 1 | 2 | 약화 (0) |
| 비트코인/디지털 자산 위험선호 | 삭제 관찰 | 2.4 | 0 | 0 | 0 | 소멸 (0) |
| 매크로 방어/헤지 | 삭제 관찰 | 4.3 | 0 | 0 | 0 | 약화 (1) |
| Data Storage 자금 유입 | 삭제 관찰 | 7.3 | 0 | 0 | 0 | 약화 (0) |
| 전력 유틸리티 수요 재평가 | 삭제 관찰 | 4 | 0 | 0 | 0 | 소멸 (0) |
| 필수소비재 음료 방어 성장 | 삭제 관찰 | 2.7 | 0 | 0 | 0 | 약화 (5) |
| Aerospace & Defense 자금 유입 | 삭제 관찰 | 5.2 | 0 | 1 | 0 | 약화 (0) |
| 바이오/헬스케어 촉매 | 유지 | 31 | 7 | 1 | 8 | 약화 (30) |
| Internet Content 자금 유입 | 삭제 관찰 | 6.5 | 0 | 0 | 0 | 약화 (8) |
| Specialty Business Services 자금 유입 | 수정 | 10.4 | 2 | 2 | 0 | 소멸 (0) |
| Integrated Oil & Gas 자금 유입 | 삭제 관찰 | 2.5 | 0 | 0 | 0 | 약화 (0) |
| 소비 회복/방어주 선별 | 삭제 관찰 | 8.2 | 0 | 0 | 2 | 약화 (0) |
| Travel Services 자금 유입 | 삭제 관찰 | 4 | 0 | 0 | 0 | 소멸 (0) |
| Bitcoin Mining 자금 유입 | 삭제 관찰 | 7.9 | 2 | 0 | 2 | 소멸 (0) |
| Medical Devices 자금 유입 | 삭제 관찰 | 1.6 | 0 | 0 | 0 | 소멸 (0) |
| Discount Stores 자금 유입 | 유지 | 12.7 | 3 | 0 | 1 | 약화 (1) |
| Staffing & Employment 자금 유입 | 삭제 관찰 | 13.4 | 0 | 0 | 0 | 약화 (7) |
| Telecom Services 자금 유입 | 유지 | 24.3 | 7 | 2 | 8 | 약화 (33) |

## 신규/분리 후보 TOP 5

### 1. 사이버보안 지출 재가속

- 발견 점수: 230.3
- 반복 일수: 5
- 평균 후보 점수: 90
- 기존 템플릿 포함 종목 수: 2
- 기존 연결 네러티브: 사이버보안 지출 재가속
- 구성 후보: FTNT, PANW, CRWD*, ZS*

```js
{
  "name": "사이버보안 지출 재가속",
  "etfs": [
    "HACK",
    "CIBR",
    "IHAK",
    "IGV"
  ],
  "stocks": [
    "ZS",
    "PANW",
    "FTNT",
    "CRWD"
  ],
  "nextBuyer": "사이버보안 지출 재가속을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "HACK",
    "CIBR",
    "IHAK"
  ],
  "preferredStocks": [
    "ZS",
    "PANW",
    "FTNT",
    "CRWD"
  ],
  "breakCondition": "HACK 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 2. 바이오/헬스케어 촉매

- 발견 점수: 145.3
- 반복 일수: 8
- 평균 후보 점수: 76.2
- 기존 템플릿 포함 종목 수: 5
- 기존 연결 네러티브: 바이오/헬스케어 촉매
- 구성 후보: ALNY, AMGN*, GILD*, INSM*, REGN*, VRTX*

```js
{
  "name": "바이오/헬스케어 촉매",
  "etfs": [
    "QQQ"
  ],
  "stocks": [
    "REGN",
    "INSM",
    "ALNY",
    "GILD",
    "AMGN",
    "VRTX"
  ],
  "nextBuyer": "바이오/헬스케어 촉매을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "QQQ"
  ],
  "preferredStocks": [
    "REGN",
    "INSM",
    "ALNY",
    "GILD"
  ],
  "breakCondition": "QQQ 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 3. Telecom Services 자금 유입

- 발견 점수: 111.1
- 반복 일수: 6
- 평균 후보 점수: 81.2
- 기존 템플릿 포함 종목 수: 2
- 기존 연결 네러티브: Telecom Services 자금 유입
- 구성 후보: CHTR*, CMCSA*

```js
{
  "name": "Telecom Services 자금 유입",
  "etfs": [
    "QQQ",
    "SPY",
    "IWM"
  ],
  "stocks": [
    "CHTR",
    "CMCSA"
  ],
  "nextBuyer": "Telecom Services 자금 유입을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "QQQ",
    "SPY",
    "IWM"
  ],
  "preferredStocks": [
    "CHTR",
    "CMCSA"
  ],
  "breakCondition": "QQQ 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 4. 소프트웨어 실적/AI 수익화

- 발견 점수: 75.9
- 반복 일수: 2
- 평균 후보 점수: 90.5
- 기존 템플릿 포함 종목 수: 1
- 기존 연결 네러티브: 소프트웨어 실적/AI 수익화
- 구성 후보: SHOP, APP*

```js
{
  "name": "소프트웨어 실적/AI 수익화",
  "etfs": [
    "IGV",
    "AIQ",
    "QQQ"
  ],
  "stocks": [
    "APP",
    "SHOP"
  ],
  "nextBuyer": "소프트웨어 실적/AI 수익화을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "IGV",
    "AIQ",
    "QQQ"
  ],
  "preferredStocks": [
    "APP",
    "SHOP"
  ],
  "breakCondition": "IGV 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 5. Aerospace & Defense 자금 유입

- 발견 점수: 44.1
- 반복 일수: 2
- 평균 후보 점수: 66
- 기존 템플릿 포함 종목 수: 1
- 기존 연결 네러티브: 방산/안보 프리미엄
- 구성 후보: AXON, NOC*

```js
{
  "name": "Aerospace & Defense 자금 유입",
  "etfs": [
    "QQQ",
    "SPY",
    "IWM"
  ],
  "stocks": [
    "NOC",
    "AXON"
  ],
  "nextBuyer": "Aerospace & Defense 자금 유입을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "QQQ",
    "SPY",
    "IWM"
  ],
  "preferredStocks": [
    "NOC",
    "AXON"
  ],
  "breakCondition": "QQQ 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

*표시는 기존 네러티브 템플릿에 이미 포함된 종목/ETF입니다.

## 적용 가이드

1. `KEEP`은 유지합니다.
2. `REWORK`는 구성 종목/ETF 또는 설명 문구를 조정합니다.
3. `삭제 관찰`은 바로 삭제하지 말고 1~2회 더 재점검합니다.
4. 신규 후보는 `reports/narrative-review.json`의 `proposedDefinition`을 검토한 뒤 승인 시 `src/main.js`의 `NARRATIVE_DEFINITIONS`에 반영합니다.

