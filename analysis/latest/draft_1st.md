[SNAPSHOT_SOURCE]
- verified_at (ET/KST): 2026-12-11T01:29:33.493277-05:00 / 2026-12-11T15:29:33.493277+09:00
- source_urls: https://raw.githubusercontent.com/KRTeknic/nba-collector-data/main/latest/manifest.json , https://raw.githubusercontent.com/KRTeknic/nba-collector-data/main/latest/espn_odds.json
- manifest.status: {"ESPN_SCOREBOARD": "OK", "ESPN_ODDS": "OK", "NBA_SCHEDULE_LEAGUEV2": "FAILED: 403 Client Error: Forbidden for url: https://cdn.nba.com/static/json/staticData/scheduleLeagueV2.json", "NBA_REF_ASSIGNMENTS": "OK", "LINEUPS_AUX": "OK", "CBS_INJURIES_AUX": "OK"}

[MARKET_SNAPSHOT_LOG]
- NY@CHA | spread(details): NY -4.5 | total: 208.5 | provider: DraftKings | start_utc: 2026-12-11T00:00Z
- CHI@ORL | spread(details): ORL -7.5 | total: 221.5 | provider: DraftKings | start_utc: 2026-12-11T00:00Z
- IND@WSH | spread(details): IND -4.5 | total: 232.5 | provider: DraftKings | start_utc: 2026-12-11T00:00Z
- DET@PHI | spread(details): PHI -5.5 | total: 213.5 | provider: DraftKings | start_utc: 2026-12-11T00:00Z
- NO@BKN | spread(details): BKN -1.5 | total: 231.5 | provider: DraftKings | start_utc: 2026-12-11T00:30Z
- CLE@MIA | spread(details): MIA -1.5 | total: 235.5 | provider: DraftKings | start_utc: 2026-12-11T00:30Z
- TOR@MIL | spread(details): TOR -6.5 | total: 226.5 | provider: DraftKings | start_utc: 2026-12-11T01:00Z
- POR@DAL | spread(details): DAL -1.5 | total: 226.5 | provider: DraftKings | start_utc: 2026-12-11T01:00Z
- OKC@PHX | spread(details): OKC -3.5 | total: 220.5 | provider: DraftKings | start_utc: 2026-12-11T02:00Z
- DEN@GS | spread(details): DEN -1.5 | total: 231.5 | provider: DraftKings | start_utc: 2026-12-11T03:00Z
- UTAH@LAL | spread(details): LAL -6.5 | total: 222.5 | provider: DraftKings | start_utc: 2026-12-11T03:00Z
- MIN@SAC | spread(details): MIN -9.5 | total: 216.5 | provider: DraftKings | start_utc: 2026-12-11T03:00Z
- HOU@LAC | spread(details): HOU -8.5 | total: 220.5 | provider: DraftKings | start_utc: 2026-12-11T03:30Z

[INJURY_SNAPSHOT_LOG]
- nba_injury_report.pdf: UNAVAILABLE (manifest missing)
- AUX(가능): RotoWire lineups / CBS injuries / ESPN injury page (충돌 시 UNRESOLVED)

[UNRESOLVED_ZONE]
- INJURY=FAILED (allow AUX check, conflicts -> UNRESOLVED)

[DRAFT_ANALYSIS_1ST]
- 픽조합 v1.0 준수(같은 경기 핸디+언오버 한 조합 중복 금지, 최소 2폴)
- PASS (engine not yet integrated): DRAFT pipeline OK; pick engine integration next

[PROCESS_LOG]
- opened: manifest, odds (scoreboard/pdf optional)
- errors: none
