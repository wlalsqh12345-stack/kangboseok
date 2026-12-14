# 데이터 정제 로그

- clubs: total_market_value(100% 결측), filename(스크래퍼 내부 경로) 컬럼 삭제
- clubs: net_transfer_record 문자열(+€5.90m 등) → 숫자 EUR 컬럼 net_transfer_record_eur 추가 (파싱 실패 0건)
- clubs: squad_size=0 인 42개 클럽은 미수집 데이터로 보고 squad_size·foreigners_number·national_team_players를 결측 처리
- clubs: stadium_seats=0 1건 결측 처리
- clubs: 최신 시즌(2025) 소속 리그 여부 is_active 컬럼 추가
- players: 전체 문자열 앞뒤 공백 제거 및 연속 공백 정리 (city_of_birth 44,493건 등 후행 공백)
- players: position 'Missing'(586건) → 결측
- players: date_of_birth, contract_expiration_date → 날짜형(YYYY-MM-DD)
- players: height_in_cm < 150 인 이상치 13건(17~19cm, 입력 오류) 결측 처리
- players: age 컬럼 추가 (기준일 2026-12-10)
- players: international_caps/goals 결측은 '대표팀 기록 없음' 의미로 보고 has_national_team_record 플래그 추가 (원 값은 결측 유지)
- players: current_club_id가 clubs 테이블에 없는 2986명 식별 → club_in_clubs_table 플래그 (삭제하지 않음)
- players: image_url 컬럼 삭제 (분석 불필요)
- understat: players_3/4/5 (분데스리가 2023·2024·2025 시즌) → 한 파일로 병합 (1474행), provider/competition 단일값 컬럼 삭제
- understat: 시즌 중 이적 선수의 'A,B' 형태 club 값(32건) → club(마지막 소속)·first_club·club_list·n_clubs로 분리
- understat: position 코드(GK/D/M/F/S, S=교체출전) → 포지션별 불리언 플래그 + position_group(GK/DF/MF/FW/MULTI/SUB_ONLY) 추가
- understat: penalty_goals, 90분당 지표(*_p90), 표본 필터용 min_450(450분 이상) 플래그 추가 — 출전시간 적은 선수의 p90 왜곡 주의

## 참고
- Understat player_id 와 Transfermarkt player_id 는 서로 다른 체계라 직접 조인 불가 (이름 기반 매칭 필요)
