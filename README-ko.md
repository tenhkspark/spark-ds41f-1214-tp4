# 4노드 DGX Spark tp4-ring에서의 spark-ds41f-1214: 릴리스 스위트 결과

[English](README.md) | [日本語](README-ja.md) | [中文](README-zh.md) | 한국어

측정 기록(2026-12-15 HKT). 이 문서는 레시피의 포크도, 업스트림 릴리스도 아니다. 한 사이트에서
작성자의 1209 릴리스 스위트 프로토콜을 사용해 `spark-ds41f-1214` 레시피를 실행한 결과를 기록하고,
작성자가 기록한 2026-12-09 tp4 실행과 비교한다.

## 설정

- 4x DGX Spark, 스위치리스 링(`tp4-ring`), 텐서 병렬 4, 1M 컨텍스트, 동시 시퀀스 32개.
- 레시피: `christopherowen/spark-ds41f` 태그 `spark-ds41f-1214`(vLLM 0.35), 로컬 빌드.
  여섯 개의 소스 트리 레이블과 모든 패치 헤드가 레시피의 예상 레이블과 일치한다. 베이스 이미지
  `sha256:3b2e7471...`. 이 사이트의 이미지 id는 `sha256:29921ef7...`이며, 이미지가 배포 커밋을
  기록하므로 작성자의 `a4d0e6fc...`와 다르다.
- 모델: `deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `8108c1f4...`, 네이티브 가중치, 재양자화 없음.
  GLP 스티어링: 없음(업스트림에 아직 1214 벡터가 없음). 서빙 모델 이름은 `deepseek-v4.1-flash`뿐이다.
- 호스트: 커널 `7.0.0-1019-nvidia-64k`(64 KiB 페이지), 드라이버 580.178.04, 팬 데몬 활성.

## 프로토콜(작성자의 `docs/release-benchmark.md`)

- dev arm: 릴리스 스위트의 엔진 그리드 단계는 dev 모드 집합 RPC가 필요하므로 프로파일에서
  `VLLM_SERVER_DEV_MODE=1`을 설정한다. 그 외에는 모두 프로덕션 프로파일이다.
- 깨끗하게 재부팅한 두 번의 부팅(b1, b2), 각각 작성된 쿨다운(가장 뜨거운 구역 49 C 미만,
  120 s 유지) 후에 수행.
- 스위트 순서: release, single-stream, sampled, c32. 사고 끄기
  (`chat_template_kwargs.thinking = false`).
- b2의 `release` 모델 단계는 b1이 생성한 텍스트로 채점한다(`--corpus`).
- 비교 대상: 작성자가 기록한 실행
  `manifests/suites/2026-12-09-spark-ds41f-1209-tp4{, -single-stream, -sampled, -c32}`, 표는
  레시피의 `scripts/sonar_table.py`로 생성. 스위트 sha: release `2c1698722faf`,
  single-stream `7c59b27e8503`, sampled `ab647d385024`, c32 `ffbfe02b2eaf`.

## 판정 요약(1209 기록 -> 1214 b1, 실행 자체의 반복 b1 -> b2 대비)

집계: release 9 개선 / 5 동일 / 0 악화; single-stream 1 / 1 / 0; sampled 1 / 5 / 0; c32 4 / 2 / 0.

### release

```
verdicts: 2026-12-09-spark-ds41f-1209-tp4 (recorded) -> b1, against the run's own repeat (b1 -> b2)
metric                                 change    ±95%   repeat   floor  margin  verdict
grid: decode geometric mean (20)       -0.40%   0.12%   -0.04%   0.37%   0.39%  better (both candidate boots; recorded A/A floor)
c16: decode tok/s, paired              +0.22%   1.26%   -0.08%   0.37%   1.32%  same (both candidate boots; window tok/s +1.12% ±0.89%)
c16: output tok/s                      +1.12%   0.89%   +0.03%       -   0.92%  better
c8: decode tok/s, paired               +0.38%   1.29%   +0.11%   0.34%   1.33%  same (both candidate boots; window tok/s +0.46% ±1.10%)
c8: output tok/s                       +0.46%   1.10%   +0.12%       -   1.22%  same
poisson: output tok/s                  -0.16%  21.41%   -0.02%       -  21.43%  same
stall-3: prefill 131,072 tok/s under decode   +5.74%   6.22%   -1.07%       -   7.29%  same
stall-11: prefill 131,072 tok/s under decode   +6.29%   4.75%   +0.83%       -   5.58%  better
stall-15: prefill 131,072 tok/s under decode   +3.01%   2.49%   +0.48%       -   2.97%  better
prefill: prefill 32,768 tok/s          +3.19%   0.89%   -0.15%       -   1.04%  better
prefill: prefill 131,072 tok/s         +2.98%   1.27%   -0.10%       -   1.37%  better
prefill: prefill 262,144 tok/s         +3.01%   0.67%   -0.05%       -   0.72%  better
prefill: prefill 524,288 tok/s         +2.89%   0.88%   +0.05%       -   0.92%  better
prefill: prefill 1,000,000 tok/s       +3.02%   0.29%   -0.01%       -   0.30%  better
```

### single-stream

```
verdicts: 2026-12-09-spark-ds41f-1209-tp4-single-stream (recorded) -> b1, against the run's own repeat (b1 -> b2)
metric                                 change    ±95%   repeat   floor  margin  verdict
c1: decode tok/s, paired               +2.67%   2.31%   -0.10%   0.30%   2.32%  better (both candidate boots; window tok/s +1.51% ±3.10%)
c1: output tok/s                       +1.51%   3.10%   -0.02%       -   3.12%  same
```

### sampled

```
verdicts: 2026-12-09-spark-ds41f-1209-tp4-sampled (recorded) -> b1, against the run's own repeat (b1 -> b2)
metric                                 change    ±95%   repeat   floor  margin  verdict
c16: decode tok/s, paired              +1.18%   1.33%   +0.18%   0.37%   1.38%  same (both candidate boots; window tok/s +1.57% ±0.85%)
c16: output tok/s                      +1.57%   0.85%   -0.12%       -   0.97%  better
c8: decode tok/s, paired               +0.75%   1.41%   +0.21%   0.34%   1.45%  same (both candidate boots; window tok/s +1.09% ±1.22%)
c8: output tok/s                       +1.09%   1.22%   -0.06%       -   1.28%  same
c1: decode tok/s, paired               +0.43%   1.45%   -0.07%   0.30%   1.48%  same (both candidate boots; window tok/s +1.02% ±3.11%)
c1: output tok/s                       +1.02%   3.11%   -0.01%       -   3.12%  same
```

### c32

```
verdicts: 2026-12-09-spark-ds41f-1209-tp4-c32 (recorded) -> b1, against the run's own repeat (b1 -> b2)
metric                                 change    ±95%   repeat   floor  margin  verdict
c32: output tok/s                      +1.31%   0.50%   -0.23%       -   0.72%  better
c24: output tok/s                      +1.25%   0.67%   -0.09%       -   0.77%  better
c32-sampled: output tok/s              +1.42%   0.78%   -0.01%       -   0.79%  better
poisson-c32: output tok/s              +0.02%  12.74%   -0.06%       -  12.80%  same
stall-23: prefill 131,072 tok/s under decode   +5.67%   1.81%   -0.67%       -   2.49%  better
stall-31: prefill 131,072 tok/s under decode   +1.69%   3.09%   +0.00%       -   3.09%  same
```

## 판정 아래의 세부 행

단계별 세부 섹션에는 요약에서 판정으로 올리지 않은 국소적인 악화 행이 몇 개 나열되어 있으며,
대부분 131K 프리필 스톨 단계에 있다(1209 기록 -> b1):

- `decode step mean during 131,072 prefill (s)` 0.507 -> 0.578 (+13.88%, ±9.74%) — 악화
- `decode before 131,072 prefill's first chunk (s)` 0.044 -> 0.316 — 악화
- `share of decode steps a chunk held during 131,072 prefill` 0.458 -> 0.552 (+20.46%, ±3.67%) — 악화
- `short request TTFT p50 during 131,072 prefill (s)` 1.323 -> 1.905 (+43.97%, ±35.77%) — 악화
- `decode 1x3 rows @4K` 13.299 -> 13.525 (+1.70%, ±1.40%) — 악화

전체 수치: `results/suite-release.txt`(섹션 `== stall-3`, `== stall-11`, `== grid`).

## 기본 벤치(스위트와 별개; 프로덕션 프로파일, 사고 끄기)

- 품질 게이트: 5/5
- 디코드(집계 tok/s): 산문 c1 91.2, c16 797.3, c32 974.2; 코드 c1 131.2, c16 1013.8,
  c32 1271.9(1..32의 모든 지점은 `results/bench-1214-decode.json`)
- 프리필: 32,768 토큰 10,601.5 tok/s; 1,000,000 토큰 10,173.6 tok/s
  (`results/bench-1214-prefill.json`)

## 파일

- `results/suite-{release,single-stream,sampled,c32}.txt` — 각 스위트의 전체 `sonar_table.py` 출력:
  판정 요약, 이어서 부팅별 세부 섹션(`1209 -> b1`, `1209 -> b2`, `b1 -> b2`).
- `results/receipts/<suite>/{b1,b2}/*.json` — 실행이 기록한 스위트 및 단계별 영수증.
- `results/bench-1214-decode.json`, `results/bench-1214-prefill.json` — 기본 벤치 영수증.

## 재현

```sh
git clone https://github.com/christopherowen/spark-ds41f && cd spark-ds41f
git checkout spark-ds41f-1214
# site profile + dev arm (extends it, set.environment.VLLM_SERVER_DEV_MODE = "1")
bin/spark --cluster-config <site-dev-arm>.json bench --suite release --compare none --label b1 \
  --output results/private/suites/1214-release/b1
# single-stream, sampled, c32 the same way; then cooldown + reboot, start the dev arm again,
# and run b2 (release with --corpus results/private/suites/1214-release/b1/model.json.gz)
python3 scripts/sonar_table.py 1214-release b1 \
  manifests/suites/2026-12-09-spark-ds41f-1209-tp4 b2
```

## 원본 출력에 가한 편집

- arm 레이블을 `b1` / `b2`로 줄였다. 로컬 절대 경로, 사설 주소, 호스트 이름은 제거했다(호스트는
  node1..node4로 표시). 어떤 수치도 편집하지 않았다.
- 15 MB짜리 `model.json.gz` 두 개(릴리스 모델 단계의 생성 텍스트)는 포함하지 않았다.
  `suite.json`에 해시와 점수가 들어 있다.

## 한계

- 업스트림 1214에는 새로운 릴리스 스위트 벤치마크가 없다("각 형상은 기록된 1209 참조를 유지한다").
  이는 1214 레시피에서 1209 스위트 정의를 실행한 것이며, 업스트림 인증이 아니다.
- `tp4-ring`(4노드)만 측정했고 다른 형상은 측정하지 않았다.
- 우리 쪽은 두 번 부팅했고, 참조는 작성자가 기록한 단일 실행이다.
- dev arm은 `VLLM_SERVER_DEV_MODE=1`만 프로덕션과 다르다.

## 크레딧

- 레시피, 엔진 빌드, 벤치마크 도구: <https://github.com/christopherowen/spark-ds41f>
- 모델 가중치: `deepseek-ai/DeepSeek-V4.1-Flash-1214`
- 측정: tenhkspark
