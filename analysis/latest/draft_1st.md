[SNAPSHOT_SOURCE]
{
  "verified_at": {
    "verified_at_utc": "2026-12-27T02:25:21.459439+00:00",
    "verified_at_et": "2026-12-26T21:25:21.459439-05:00",
    "verified_at_kst": "2026-12-27T11:25:21.459439+09:00"
  },
  "source_urls": {
    "manifest.json": "https://raw.githubusercontent.com/KRTeknic/nba-collector-data/main/latest/manifest.json",
    "espn_odds.json": "https://raw.githubusercontent.com/KRTeknic/nba-collector-data/main/latest/espn_odds.json"
  },
  "manifest_status_summary": {
    "ESPN_ODDS": "OK",
    "ESPN_SCOREBOARD": "OK",
    "NBA_INJURY_PDF": "",
    "NBA_REF_ASSIGNMENTS": "OK",
    "FATIGUE_PACK": ""
  }
}

[MARKET_SNAPSHOT_LOG]
{
  "rows": [
    {
      "match": "POR@WSH",
      "details": "POR -7.5",
      "total": 222.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-26T18:00Z",
      "event_id": "401910187"
    },
    {
      "match": "CHA@ATL",
      "details": "ATL -5.5",
      "total": 211.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-26T20:30Z",
      "event_id": "401910188"
    },
    {
      "match": "IND@UTAH",
      "details": "IND -2.5",
      "total": 232.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-26T22:00Z",
      "event_id": "401910189"
    },
    {
      "match": "NO@BKN",
      "details": "BKN -2.5",
      "total": 225.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-26T23:00Z",
      "event_id": "401910190"
    },
    {
      "match": "TOR@ORL",
      "details": "ORL -3.5",
      "total": 216.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-27T00:00Z",
      "event_id": "401910191"
    },
    {
      "match": "DET@CHI",
      "details": "DET -4.5",
      "total": 224.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-27T01:00Z",
      "event_id": "401910192"
    },
    {
      "match": "PHX@DAL",
      "details": "DAL -2.5",
      "total": 221.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-27T01:00Z",
      "event_id": "401910193"
    },
    {
      "match": "MEM@LAC",
      "details": "MEM -9.5",
      "total": 221.5,
      "provider": "DraftKings",
      "start_utc": "2026-12-27T03:30Z",
      "event_id": "401910194"
    }
  ],
  "drift_vs_open_anchor": []
}

[INJURY_SNAPSHOT_LOG]
{
  "nba_injury_report_pdf_present": false,
  "nba_injury_report_pdf_path": null,
  "note": "보조 확인(RotoWire/CBS/ESPN)은 다음 단계에서 별도 수집기로 분리 권장"
}

[UNRESOLVED_ZONE]
[
  {
    "tag": "U3",
    "reason": "INJURY PDF missing — INJURY=FAILED (보조확인 필요)"
  }
]

[DRAFT_ANALYSIS_1ST]
{
  "status": "OK",
  "candidates": [
    {
      "match": "POR@WSH",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "CHA@ATL",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "IND@UTAH",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "NO@BKN",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "TOR@ORL",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "DET@CHI",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "PHX@DAL",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    },
    {
      "match": "MEM@LAC",
      "candidate": "PASS",
      "reason": "현재 단계: SSOT/드리프트/게이트 자동화 완료. 모델 코어(백서 11.5a) 픽 엔진 연결은 다음 단계에서 적용."
    }
  ],
  "note": "FAIL-FAST: ESPN_ODDS OK가 아니면 종료(대체 마켓 금지)."
}

[PROCESS_LOG]
loaded: latest/manifest.json
loaded: latest/espn_odds.json
FAIL_FAST=NO
anchors_count=0
drift_rows=0