# 네러티브 재점검 제안서

- 생성 시각: 2026년 12월 14일 월요일 오후 7:06
- 분석 리포트 수: 10개 (2026-11-26, 2026-11-27, 2026-11-30, 2026-12-01, 2026-12-03, 2026-12-04, 2026-12-07, 2026-12-08, 2026-12-09, 2026-12-10)
- 적용 방식: 자동 수정 없음. 이 문서는 템플릿 변경 후보만 제안합니다.

## 기존 네러티브 점검

| 네러티브 | 판정 | 평균 점수 | TOP3 일수 | 직접 뉴스 일수 | 후보 등장 일수 | 최신 상태 |
|---|---:|---:|---:|---:|---:|---|
| AI 인프라 재가속 | 수정 | 6 | 1 | 2 | 9 | 소멸 (2) |
| 반도체 설계/공급망 재가속 | 수정 | 3.3 | 0 | 1 | 4 | 소멸 (0) |
| 반도체 장비 사이클 재평가 | 수정 | 2.6 | 0 | 0 | 4 | 소멸 (0) |
| AI 소프트웨어/사이버보안 확산 | 수정 | 10.3 | 0 | 3 | 3 | 약화 (8) |
| 사이버보안 지출 재가속 | 유지 | 51.6 | 7 | 5 | 10 | 약화 (53) |
| 소프트웨어 실적/AI 수익화 | 수정 | 15.6 | 2 | 3 | 7 | 약화 (40) |
| 위험선호 성장주 재진입 | 수정 | 5.4 | 0 | 2 | 0 | 소멸 (0) |
| 방산/안보 프리미엄 | 수정 | 11.7 | 1 | 2 | 3 | 약화 (32) |
| 전력망/원전/인프라 병목 | 삭제 관찰 | 6.1 | 0 | 1 | 1 | 소멸 (0) |
| 비트코인/디지털 자산 위험선호 | 삭제 관찰 | 2.4 | 0 | 0 | 0 | 소멸 (0) |
| 매크로 방어/헤지 | 삭제 관찰 | 6.5 | 0 | 0 | 0 | 약화 (18) |
| Data Storage 자금 유입 | 삭제 관찰 | 8.3 | 0 | 0 | 0 | 약화 (10) |
| 전력 유틸리티 수요 재평가 | 삭제 관찰 | 4.1 | 0 | 0 | 0 | 소멸 (1) |
| 필수소비재 음료 방어 성장 | 삭제 관찰 | 3.9 | 0 | 0 | 0 | 소멸 (1) |
| Aerospace & Defense 자금 유입 | 수정 | 11.9 | 1 | 1 | 1 | 약화 (37) |
| 바이오/헬스케어 촉매 | 유지 | 31.7 | 5 | 1 | 7 | 약화 (15) |
| Internet Content 자금 유입 | 삭제 관찰 | 6.8 | 0 | 0 | 0 | 약화 (0) |
| Specialty Business Services 자금 유입 | 수정 | 11.2 | 2 | 2 | 0 | 약화 (12) |
| Integrated Oil & Gas 자금 유입 | 삭제 관찰 | 4.1 | 0 | 0 | 0 | 약화 (12) |
| 소비 회복/방어주 선별 | 삭제 관찰 | 8.5 | 0 | 0 | 2 | 약화 (2) |
| Travel Services 자금 유입 | 수정 | 6.4 | 0 | 0 | 0 | 약화 (24) |
| Bitcoin Mining 자금 유입 | 삭제 관찰 | 8.1 | 2 | 0 | 1 | 소멸 (2) |
| Medical Devices 자금 유입 | 삭제 관찰 | 1.6 | 0 | 0 | 0 | 소멸 (0) |
| Discount Stores 자금 유입 | 삭제 관찰 | 9 | 1 | 0 | 0 | 약화 (0) |
| Staffing & Employment 자금 유입 | 삭제 관찰 | 15.3 | 0 | 0 | 0 | 약화 (14) |
| Telecom Services 자금 유입 | 유지 | 32 | 8 | 3 | 8 | 약화 (42) |

## 신규/분리 후보 TOP 5

### 1. 사이버보안 지출 재가속

- 발견 점수: 315.8
- 반복 일수: 7
- 평균 후보 점수: 91.5
- 기존 템플릿 포함 종목 수: 4
- 기존 연결 네러티브: 사이버보안 지출 재가속
- 구성 후보: CRWD*, FTNT*, PANW*, ZS*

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

### 2. Telecom Services 자금 유입

- 발견 점수: 142.7
- 반복 일수: 7
- 평균 후보 점수: 82.7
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

### 3. 바이오/헬스케어 촉매

- 발견 점수: 130.1
- 반복 일수: 8
- 평균 후보 점수: 77.2
- 기존 템플릿 포함 종목 수: 4
- 기존 연결 네러티브: 바이오/헬스케어 촉매
- 구성 후보: ALNY*, AMGN*, INSM*, REGN*

```js
{
  "name": "바이오/헬스케어 촉매",
  "etfs": [
    "QQQ"
  ],
  "stocks": [
    "INSM",
    "REGN",
    "ALNY",
    "AMGN"
  ],
  "nextBuyer": "바이오/헬스케어 촉매을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "QQQ"
  ],
  "preferredStocks": [
    "INSM",
    "REGN",
    "ALNY",
    "AMGN"
  ],
  "breakCondition": "QQQ 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 4. Aerospace & Defense 자금 유입

- 발견 점수: 98.4
- 반복 일수: 2
- 평균 후보 점수: 87.3
- 기존 템플릿 포함 종목 수: 4
- 기존 연결 네러티브: 방산/안보 프리미엄, Aerospace & Defense 자금 유입
- 구성 후보: AVAV*, AXON*, KTOS*, NOC*

```js
{
  "name": "Aerospace & Defense 자금 유입",
  "etfs": [
    "QQQ",
    "SPY",
    "IWM",
    "XAR",
    "SHLD"
  ],
  "stocks": [
    "NOC",
    "AVAV",
    "AXON",
    "KTOS"
  ],
  "nextBuyer": "Aerospace & Defense 자금 유입을 확인한 섹터 ETF 자금과 상대강도 추종 스윙 자금",
  "preferredEtfs": [
    "QQQ",
    "SPY",
    "IWM"
  ],
  "preferredStocks": [
    "NOC",
    "AVAV",
    "AXON",
    "KTOS"
  ],
  "breakCondition": "QQQ 20일선 이탈 또는 관련 종목 절반 이상 5일선 이탈",
  "todayAction": "기존 네러티브와 중복을 확인한 뒤 ETF/대표 종목 동조성이 살아날 때만 관찰 편입"
}
```

### 5. 소프트웨어 실적/AI 수익화

- 발견 점수: 65.9
- 반복 일수: 2
- 평균 후보 점수: 88.2
- 기존 템플릿 포함 종목 수: 2
- 기존 연결 네러티브: 소프트웨어 실적/AI 수익화
- 구성 후보: APP*, SHOP*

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

*표시는 기존 네러티브 템플릿에 이미 포함된 종목/ETF입니다.

## 적용 가이드

1. `KEEP`은 유지합니다.
2. `REWORK`는 구성 종목/ETF 또는 설명 문구를 조정합니다.
3. `삭제 관찰`은 바로 삭제하지 말고 1~2회 더 재점검합니다.
4. 신규 후보는 `reports/narrative-review.json`의 `proposedDefinition`을 검토한 뒤 승인 시 `src/main.js`의 `NARRATIVE_DEFINITIONS`에 반영합니다.

