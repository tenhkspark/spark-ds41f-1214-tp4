# DGX Spark 4台 tp4-ring での spark-ds41f-1214：リリーススイート計測記録

[English](README.md) | 日本語 | [中文](README-zh.md) | [한국어](README-ko.md)

2026-12-15（HKT）の計測記録です。レシピのフォークでも上流のリリースでもありません。
`spark-ds41f-1214` レシピを、作者の1209リリーススイート手順で回した1サイトの記録で、
作者が記録した 2026-12-09 の tp4 実行と比べています。

## 構成

- DGX Spark 4台、スイッチなしのリング（`tp4-ring`）、テンソル並列4、文脈100万、同時32。
- レシピ: `christopherowen/spark-ds41f` のタグ `spark-ds41f-1214`（vLLM 0.35）を手元でビルド。
  source-tree ラベル6つとパッチヘッドはすべてレシピの期待値と一致、ベースイメージは
  `sha256:3b2e7471...`。このサイトのイメージIDは `sha256:29921ef7...` で、デプロイのコミットが
  焼き込まれるため作者の `a4d0e6fc...` とは異なります。
- 重み: `deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `8108c1f4...`、配布のまま（再量子化なし）。
  GLP ステアリングは未使用（1214用のベクトルが未公開）。配信名は `deepseek-v4.1-flash` のみ。
- ホスト: カーネル `7.0.0-1019-nvidia-64k`（64 KiBページ）、ドライバー 580.178.04、ファンデーモン稼働。

## 手順（作者の `docs/release-benchmark.md` に準拠）

- dev アーム: リリーススイートのエンジングリッドが dev モードの集合RPCを使うため、プロファイルに
  `VLLM_SERVER_DEV_MODE=1` を足す。それ以外は本番プロファイルと同じ。
- 冷間リブート2回（b1, b2）。各リブート前に作者の冷却手順（最高温度49℃未満、120秒待機）。
- スイートは release、single-stream、sampled、c32 の順。思考はオフ
  （`chat_template_kwargs.thinking = false`）。
- b2 の `release` の model ステップは b1 の生成テキストで採点（`--corpus`）。
- 比較対象: 作者の記録 `manifests/suites/2026-12-09-spark-ds41f-1209-tp4{, -single-stream, -sampled, -c32}`。
  表はレシピの `scripts/sonar_table.py` の出力。スイートの SHA は release `2c1698722faf`、
  single-stream `7c59b27e8503`、sampled `ab647d385024`、c32 `ffbfe02b2eaf`。

## 判定サマリ（1209 記録 -> 1214 b1、b1 -> b2 の再現付き）

件数: release 9 改善 / 5 同等 / 0 悪化。single-stream 1 / 1 / 0。sampled 1 / 5 / 0。c32 4 / 2 / 0。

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

## 判定より下の詳細行

ステップごとの詳細には、サマリでは判定に上げていない悪化行が少しあります（主に131K prefill の
stall ステップ。1209 記録 -> b1）:

- `decode step mean during 131,072 prefill (s)` 0.507 -> 0.578（+13.88%、±9.74%）悪化
- `decode before 131,072 prefill's first chunk (s)` 0.044 -> 0.316 悪化
- `share of decode steps a chunk held during 131,072 prefill` 0.458 -> 0.552（+20.46%、±3.67%）悪化
- `short request TTFT p50 during 131,072 prefill (s)` 1.323 -> 1.905（+43.97%、±35.77%）悪化
- `decode 1x3 rows @4K` 13.299 -> 13.525（+1.70%、±1.40%）悪化

数字の全文は `results/suite-release.txt`（`== stall-3`、`== stall-11`、`== grid` の節）。

## default bench（スイートとは別。本番プロファイル、思考オフ）

- 品質ゲート: 5/5
- decode（aggregate tok/s）: prose c1 91.2、c16 797.3、c32 974.2。code c1 131.2、c16 1013.8、
  c32 1271.9（1..32 の全点は `results/bench-1214-decode.json`）
- prefill: 32,768 トークン 10,601.5 tok/s、1,000,000 トークン 10,173.6 tok/s
  （`results/bench-1214-prefill.json`）

## ファイル

- `results/suite-{release,single-stream,sampled,c32}.txt` — `sonar_table.py` の出力全文。
  判定サマリのあとに、ブートごとの詳細節（`1209 -> b1`、`1209 -> b2`、`b1 -> b2`）が続きます。
- `results/receipts/<suite>/{b1,b2}/*.json` — 実行が書いたスイート・ステップごとの受領JSON。
- `results/bench-1214-decode.json`、`results/bench-1214-prefill.json` — default bench の受領JSON。

## 再現手順

```sh
git clone https://github.com/christopherowen/spark-ds41f && cd spark-ds41f
git checkout spark-ds41f-1214
# サイトプロファイルと dev アーム（extends して set.environment.VLLM_SERVER_DEV_MODE = "1"）
bin/spark --cluster-config <site-dev-arm>.json bench --suite release --compare none --label b1 \
  --output results/private/suites/1214-release/b1
# single-stream, sampled, c32 も同様。その後 冷却＋リブート、dev アームをもう一度起動して
# b2 を実行（release は --corpus results/private/suites/1214-release/b1/model.json.gz）
python3 scripts/sonar_table.py 1214-release b1 \
  manifests/suites/2026-12-09-spark-ds41f-1209-tp4 b2
```

## 生データへの編集

- アームのラベルを `b1` / `b2` に短縮し、ローカルの絶対パス・プライベートなアドレス・ホスト名を
  除きました（ホストは node1..node4）。数字は編集していません。
- 15MB の `model.json.gz`（release の model ステップの生成テキスト）2本は含めていません。
  `suite.json` にハッシュとスコアが残っています。

## 限界

- 上流の1214には新しいリリーススイートの計測がありません（「各shapeは1209の記録を引き継ぐ」）。
  これは1209のスイート定義を1214レシピで回したもので、上流の qualification ではありません。
- 計測したのは `tp4-ring`（4台）のみです。
- こちらは2ブート、参照は作者の記録1本です。
- dev アームと本番の差は `VLLM_SERVER_DEV_MODE=1` のみです。

## クレジット

- レシピ・エンジンのビルド・ベンチ道具: <https://github.com/christopherowen/spark-ds41f>
- 重み: `deepseek-ai/DeepSeek-V4.1-Flash-1214`
- 計測: tenhkspark
