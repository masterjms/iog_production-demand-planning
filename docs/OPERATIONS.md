# 운영 매뉴얼 (팀 26_DKU_GMG)

대회 기간에 쓴 주간·일일 절차다. 프로젝트 소개는 [README](../README.md)에 있다.

IOG(㈜K-Bottle) 대회용 도구 모음. 수요예측 → 생산량 결정 → P2 요일 배분 → Job 순서 최적화 → 자재 발주 달력까지 한 번에 만든다.
시뮬레이터는 실제 Ledger를 1달러 단위까지 재현한다(56/56 항목 일치).

## 설치 (처음 한 번)
```
git clone https://github.com/masterjms/iog_production-demand-planning.git
cd iog_production-demand-planning
pip install -r requirements.txt
```

## 매주 토요일 (19:30 마감 전) 주간계획 만들기
1. 최신 수요 데이터 받기 (16시 갱신 이후):
   ```
   python daily_check.py --round R2602B --start 2026-09-27 --end 2026-10-16
   ```
2. 주간계획 생성:
   ```
   python planner.py --asof 2026-10-10 --round R2602B --start 2026-09-27 --end 2026-10-16 --ig 300 \
      --mat '{"M1":..,"M2":..,"M3":..}' --inv '{"P1":..,"P2":..}' --pending '[["2026-10-12","M2",2182000,false]]'
   ```
   - `--asof` = 오늘(토요일). `--mat`/`--inv` = 대시보드의 현재 자재·완제품 재고, `--pending` = 도착 예정 주문.
   - **주의: 장부는 매일 20시경 처리된다. 토요일 20시 전에 만들면 대시보드 완제품 재고는 금요일 말 값이므로 `--inv`의 P2 = 대시보드 재고 − 토요일 예측수요** (11/7에 이걸 빼먹어 P2 월·화 품절 날 뻔했음. 입력 전 2인 독립 계산 대조).
   - 결과: `plans/<round>_<주시작일>.md` (Job 수, CUSTOM 순서, 자재 발주 달력).
   - `--ig` = P1 하루당 순서 탐색 초(권장 300, 5일이면 약 25분). P2는 몇 초 만에 하한에 도달. seqlib/에 있는 조건은 이어서 탐색하므로 다시 돌려도 나빠지지 않는다.
3. 대시보드 입력 시 주의:
   - Production: 생산하는 칸은 **○ Job sequence 선택** 후 순서 붙여넣기. 0 Job인 칸은 Job qty 0.
   - Demand: 예측 원값(안전마진 X). P1은 증시 휴장일 0.
   - Material: AUTO **OFF**, 그날 칸에만 입력.
   - 입력 후 공개 게시판에서 Planned #Jobs, Algo=CUSTOM 확인.

## 데이터 갱신 (planner 실행 전 반드시)
- 다른 PC에서는 수요 데이터가 자동 갱신되지 않는다. 16시 이후에 아래를 먼저 실행하면 `data/demand_*.csv`와 공개 보드가 갱신된다.
  ```
  python daily_check.py --round R2602C --start 2026-11-01 --end 2026-12-04
  ```

## 매일
- Windows 작업 스케줄러가 21:30에 `daily_run.py` 실행 → `logs/latest.txt` (이 PC 전용 설정).
- 다른 PC에서는 `python daily_run.py` 를 직접 실행하면 된다.

## 파일
| 파일 | 역할 |
|---|---|
| flowshop.py | makespan 계산(공식 scheduling_lib와 동일) + NEH, 순수 Python IG(예비용) |
| fastshop.py / fs_solver.js | 순서 최적화 본체. node 엔진을 여러 코어로 돌리고 최고 기록을 seqlib/에 누적. `python fastshop.py P1 mon 212 120` (node 없으면 Python IG로 자동 대체) |
| seq_backtest.py | 과거 생산일 재최적화 검증 (seq_backtest_ours.csv, seq_backtest_top3_final.csv) |
| team_compare.py / team_detail.py | 71팀 공개 장부 수집·비용 비교 |
| sim.py | Ledger 시뮬레이터 |
| planner.py | 주간 계획 생성 (예측→수량→P2 요일배분 DP→자재발주→순서) |
| backtest.py | 안전계수 z 튜닝 (현재 P1 0.3, P2 0.3; σ는 최근 60관측 실현 변동성으로 자동 스케일) |
| daily_check.py / daily_run.py | 가상 라운드 결과 vs 실제 보드 비교, 데이터 갱신 |
| fetch_board.py | 공개 보드 수집 → data/ |
| verify_sim.py | sim.py 검증: R2602A Ledger 금액 항목 48/48 일치 (verify_sim_R2602A.csv) |
| ms_table.csv | 제품·요일·Job수별 NEH makespan 표 (build_table.py로 재생성, 약 20분) |
| ptt/ | 요일별 공정시간표 (t_=P1, t2_=P2) |
| scheduling_lib.py | 주최측 공식 채점 코드 (출처: github.com/Kahkim/kahkim) |

## 검증된 게임 규칙
- AUTO SPT = 1번 기계 시간 오름차순. 자재 부족 시 Job ID 1..k만 생산.
- 인건비 = ⌊makespan/100⌋시간 × $100k, 70시간 초과분은 $100k 추가.
- 자재 구매비는 도착일 청구, 도착 당일 사용 가능. 품절은 이월 없음(lost sales).
- 대체공휴일에도 증시 휴장(P1 수요 0). 2026: 10/5, 10/9 휴장.

## 2026-11-18 추가 기능
- **A안 미국 장 신호 (현승)**: `python fetch_us.py` (토요일 06:00 이후) → planner가 P1 예측 수준을 미국 금요일 장(MU·SOX·EWY)으로 보정. 끄기: planner.py `US_SIGNAL = False`. 검증: `python bt_us_signal.py`. 두 PC는 같은 `data/us/`를 써야 Job 수가 일치한다(저장소에 포함).
- **E안 P1 당기기**: 정규시간(70h) 여유가 있는 날이 뒤 날짜의 P1 Job을 가져온다(allocate, `P1_PULL`). 70h 선은 `ms_table.csv`의 `opt` 열(새 엔진 makespan, `build_opt_table.py`)로 계산.
- **D안 M1으로 생산 조절**: `overrides.json` 에 `{"2026-11-27": {"P1": 180}}` 처럼 의도한 상한을 적으면 today.py가 그 양으로 자재·재고를 계산한다(다시 채우는 발주가 나오지 않음). 자재가 모자라면 입력한 순서에서 id ≤ k 인 Job만 그 순서대로 생산되므로, 줄일 가능성이 있는 날은 `fastshop.solve_nested(product, dow, n, [k1, k2, ...])` 로 만든 중첩 순서를 입력한다(일반 순서를 자르면 2~14% 길어짐).
