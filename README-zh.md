# 4 节点 DGX Spark tp4-ring 上的 spark-ds41f-1214：release-suite 结果

[English](README.md) | [日本語](README-ja.md) | 中文 | [한국어](README-ko.md)

一份测量记录（2026-12-15 HKT）。这不是该 recipe 的 fork，也不是上游发布：它记录了一个站点使用作者自己的 1209 release-suite 协议运行 `spark-ds41f-1214` recipe 的结果，并与作者记录的 2026-12-09 tp4 运行进行对比。

## 环境配置

- 4x DGX Spark，无交换机环形拓扑（`tp4-ring`），张量并行 4，1M 上下文，32 个并发序列。
- Recipe：`christopherowen/spark-ds41f` 标签 `spark-ds41f-1214`（vLLM 0.35），本地构建。
  全部六个源码树标签和所有补丁头均与 recipe 的预期标签一致；基础镜像
  `sha256:3b2e7471...`。本站点的镜像 id 为 `sha256:29921ef7...`；它与作者的
  `a4d0e6fc...` 不同，因为镜像记录了部署提交。
- 模型：`deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `8108c1f4...`，原生权重，未重新量化。
  GLP 引导：无（上游尚无 1214 向量）；服务模型名仅为 `deepseek-v4.1-flash`。
- 主机：内核 `7.0.0-1019-nvidia-64k`，64 KiB 页，驱动 580.178.04，风扇守护进程已启用。

## 协议（作者的，`docs/release-benchmark.md`）

- dev 分支：release suite 的 engine-grid 步骤需要 dev 模式的集合 RPC，因此该 profile
  设置 `VLLM_SERVER_DEV_MODE=1`。其余均为生产 profile。
- 两次干净重启后的启动（b1、b2），每次均在作者规定的冷却之后（最热区域低于 49 C，
  静置 120 s）。
- suite 顺序：release、single-stream、sampled、c32。关闭思考
  （`chat_template_kwargs.thinking = false`）。
- b2 的 `release` 模型步骤基于 b1 生成的文本评分（`--corpus`）。
- 对比：作者记录的运行
  `manifests/suites/2026-12-09-spark-ds41f-1209-tp4{, -single-stream, -sampled, -c32}`，表格由
  recipe 的 `scripts/sonar_table.py` 生成。Suite sha：release `2c1698722faf`，
  single-stream `7c59b27e8503`，sampled `ab647d385024`，c32 `ffbfe02b2eaf`。

## 结论摘要（1209 记录 -> 1214 b1，对照本次运行自身的重复 b1 -> b2）

计数：release 9 更好 / 5 相同 / 0 更差；single-stream 1 / 1 / 0；sampled 1 / 5 / 0；c32 4 / 2 / 0。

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

## 结论之下的明细行

各步骤明细部分列出了若干局部变差的条目，摘要未将其提升为结论，主要集中在 131K prefill 停顿步骤（1209 记录 -> b1）：

- `decode step mean during 131,072 prefill (s)` 0.507 -> 0.578（+13.88%，±9.74%）— 更差
- `decode before 131,072 prefill's first chunk (s)` 0.044 -> 0.316 — 更差
- `share of decode steps a chunk held during 131,072 prefill` 0.458 -> 0.552（+20.46%，±3.67%）— 更差
- `short request TTFT p50 during 131,072 prefill (s)` 1.323 -> 1.905（+43.97%，±35.77%）— 更差
- `decode 1x3 rows @4K` 13.299 -> 13.525（+1.70%，±1.40%）— 更差

完整数字：`results/suite-release.txt`（`== stall-3`、`== stall-11`、`== grid` 各节）。

## 默认 bench（独立于各 suite；生产 profile，关闭思考）

- 质量门：5/5
- decode（聚合 tok/s）：prose c1 91.2，c16 797.3，c32 974.2；code c1 131.2，c16 1013.8，
  c32 1271.9（1..32 全部数据点见 `results/bench-1214-decode.json`）
- prefill：32,768 tokens 10,601.5 tok/s；1,000,000 tokens 10,173.6 tok/s
  （`results/bench-1214-prefill.json`）

## 文件

- `results/suite-{release,single-stream,sampled,c32}.txt` — 每个 suite 的完整 `sonar_table.py` 输出：
  结论摘要，随后是各次启动的明细部分（`1209 -> b1`、`1209 -> b2`、`b1 -> b2`）。
- `results/receipts/<suite>/{b1,b2}/*.json` — 运行写入的 suite 及各步骤回执。
- `results/bench-1214-decode.json`、`results/bench-1214-prefill.json` — 默认 bench 回执。

## 复现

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

## 对原始输出所做的编辑

- 分支标签缩短为 `b1` / `b2`；本地绝对路径、私有地址和主机名已移除（主机显示为 node1..node4）。
  未编辑任何数字。
- 两个 15 MB 的 `model.json.gz`（release 模型步骤生成的文本）未包含在内；
  `suite.json` 载有它们的哈希和分数。

## 局限

- 上游 1214 没有新的 release-suite 基准（“每种形态保留其记录的 1209 参考”）：这是在 1214 recipe 上运行 1209 suite 定义，而非上游认证。
- 仅测量了 `tp4-ring`（4 节点）；其他形态未测。
- 我方两次启动；参考为作者记录的单一运行。
- dev 分支与生产仅相差 `VLLM_SERVER_DEV_MODE=1`。

## 致谢

- Recipe、引擎构建和基准工具：<https://github.com/christopherowen/spark-ds41f>
- 模型权重：`deepseek-ai/DeepSeek-V4.1-Flash-1214`
- 测量：tenhkspark
