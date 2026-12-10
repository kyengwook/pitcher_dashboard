# ⚾ MLB Pitcher Daily Dashboard

Streamlit 기반 MLB 투수 일일 투구 정보 대시보드입니다. 디비전 → 팀 → 투수 → 경기 날짜를 고르면 그 경기의 투구 내용을 한 화면에서 확인할 수 있습니다.

## 주요 기능
- **Pitch Summary**: 경기별 구종 요약 (구사율, 구속, 회전수, 무브먼트)
- **Matchups**: 상대 타자별 투구·결과
- **Pitch Details**: 투구 로케이션과 투구별 상세 기록
- PC 버전과 모바일 버전을 따로 구성 (`*_mobile.py`)

## 파일
| 파일 | 설명 |
|---|---|
| `pitch_information(daily).py` | 투수 대시보드 (PC) |
| `pitch_information(daily_mobile).py` | 투수 대시보드 (모바일) |
| `pitchinfo.py` | 투수 대시보드 (모바일 개선판) |
| `batter_game_info.py` | 타자 경기 정보 |
| `Batter_ID(2025).xlsx` | 타자 ID-이름 매핑 |

## 실행
```bash
pip install -r requirements.txt
streamlit run "pitch_information(daily).py"
```

## 데이터
- [Baseball Savant](https://baseballsavant.mlb.com/) MLB 2025 정규시즌 Statcast (`pybaseball`, Google Drive 캐시 CSV)

## 관련
- [batter_dashboard](https://github.com/kyengwook/batter_dashboard) · [baseball-analytics](https://github.com/kyengwook/baseball-analytics)
