# spark-ds41f-1214 on a 4-node DGX Spark tp4-ring: release-suite results

English | [日本語](README-ja.md) | [中文](README-zh.md) | [한국어](README-ko.md)

A measurement record (2026-12-15 HKT). This is not a fork of the recipe and not an upstream
release: it records one site's run of the `spark-ds41f-1214` recipe using the author's own
1209 release-suite protocol, compared with the author's recorded 2026-12-09 tp4 runs.

## Setup

- 4x DGX Spark, switchless ring (`tp4-ring`), tensor parallel 4, 1M context, 32 concurrent sequences.
- Recipe: `christopherowen/spark-ds41f` tag `spark-ds41f-1214` (vLLM 0.35), built locally.
  All six source-tree labels and all patch heads match the recipe's expected labels; base image
  `sha256:3b2e7471...`. The image id on this site is `sha256:29921ef7...`; it differs from the
  author's `a4d0e6fc...` because the image records the deployment commit.
- Model: `deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `8108c1f4...`, native weights, no re-quantization.
  GLP steering: none (no 1214 vector upstream yet); served model name is `deepseek-v4.1-flash` only.
- Host: kernel `7.0.0-1019-nvidia-64k` with 64 KiB pages, driver 580.178.04, fan daemon active.

## Protocol (the author's, `docs/release-benchmark.md`)

- dev arm: the release suite's engine-grid step needs the dev-mode collective RPC, so the profile
  sets `VLLM_SERVER_DEV_MODE=1`. Everything else is the production profile.
- two cleanly rebooted boots (b1, b2), each after the authored cooldown (hottest zone below 49 C,
  120 s dwell).
- suites in order: release, single-stream, sampled, c32. Thinking off
  (`chat_template_kwargs.thinking = false`).
- b2's `release` model step is scored on b1's generated text (`--corpus`).
- comparison: the author's recorded runs
  `manifests/suites/2026-12-09-spark-ds41f-1209-tp4{, -single-stream, -sampled, -c32}`, tables produced
  by the recipe's `scripts/sonar_table.py`. Suite shas: release `2c1698722faf`,
  single-stream `7c59b27e8503`, sampled `ab647d385024`, c32 `ffbfe02b2eaf`.

## Verdict summary (1209 recorded -> 1214 b1, against the run's own repeat b1 -> b2)

Counts: release 9 better / 5 same / 0 worse; single-stream 1 / 1 / 0; sampled 1 / 5 / 0; c32 4 / 2 / 0.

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

## Detail rows below the verdicts

The per-step detail sections list a few localized worse rows that the summary does not raise to
verdicts, mostly in the 131K-prefill stall steps (1209 recorded -> b1):

- `decode step mean during 131,072 prefill (s)` 0.507 -> 0.578 (+13.88%, ±9.74%) — worse
- `decode before 131,072 prefill's first chunk (s)` 0.044 -> 0.316 — worse
- `share of decode steps a chunk held during 131,072 prefill` 0.458 -> 0.552 (+20.46%, ±3.67%) — worse
- `short request TTFT p50 during 131,072 prefill (s)` 1.323 -> 1.905 (+43.97%, ±35.77%) — worse
- `decode 1x3 rows @4K` 13.299 -> 13.525 (+1.70%, ±1.40%) — worse

Full numbers: `results/suite-release.txt` (sections `== stall-3`, `== stall-11`, `== grid`).

## Default bench (separate from the suites; production profile, thinking off)

- quality gate: 5/5
- decode (aggregate tok/s): prose c1 91.2, c16 797.3, c32 974.2; code c1 131.2, c16 1013.8,
  c32 1271.9 (all points 1..32 in `results/bench-1214-decode.json`)
- prefill: 32,768 tokens 10,601.5 tok/s; 1,000,000 tokens 10,173.6 tok/s
  (`results/bench-1214-prefill.json`)

## Files

- `results/suite-{release,single-stream,sampled,c32}.txt` — full `sonar_table.py` output for each
  suite: verdict summary, then the per-boot detail sections (`1209 -> b1`, `1209 -> b2`, `b1 -> b2`).
- `results/receipts/<suite>/{b1,b2}/*.json` — suite and per-step receipts as written by the runs.
- `results/bench-1214-decode.json`, `results/bench-1214-prefill.json` — default bench receipts.

## Reproduce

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

## Edits made to the raw outputs

- arm labels were shortened to `b1` / `b2`; local absolute paths, private addresses and host names
  were removed (hosts appear as node1..node4). No number was edited.
- the two 15 MB `model.json.gz` (generated text of the release model step) are not included;
  `suite.json` carries their hashes and scores.

## Limits

- Upstream 1214 has no fresh release-suite benchmark ("each shape retains its recorded 1209
  reference"): this is the 1209 suite definition run on the 1214 recipe, not an upstream qualification.
- Only `tp4-ring` (4 nodes) was measured; other shapes were not.
- Two boots on our side; the reference is the author's recorded single run.
- The dev arm differs from production only by `VLLM_SERVER_DEV_MODE=1`.

## Credits

- Recipe, engine build and benchmark tooling: <https://github.com/christopherowen/spark-ds41f>
- Model weights: `deepseek-ai/DeepSeek-V4.1-Flash-1214`
- Measurements: tenhkspark
