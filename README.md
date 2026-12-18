# Fon-Der-Flaass 构造的有限上界 / The finite bound on 3n vertices

对任意自然数 $n$ 和 $3n$ 个顶点上不含诱导有向四圈的定向图 $G$，令 $F(G)$ 收集诱导子图没有孤立点且没有出度为二的顶点的三元组。则

**Lean 4.36.0 · Goldbach CI 已验收 / Accepted.** 已逐文件核对 75 个证明文件的 SHA-256。下表链接到原始回执。[独立构建记录 / Verification runs](https://github.com/OurGoldbachProofs/fon-der-flaass-bound/actions/workflows/verify.yml)

$$
2|F(G)| \le n^2(5n-3).
$$

## 定理入口 / Results

| 结果与源码 / Source | 类型 / Result | 证据 / Evidence |
|---|---|---|
| [Fon-Der-Flaass · 3n](Conjectures/TuranHypergraphs/TargetFonDerFlaassConjecture.lean#L6) | 证明 / Proof | [题面](https://doi.org/10.1007/BF01158925) · [任务](https://www.goldbach.tech/problems/turan-hypergraphs/api/task?lemma=L-turan-hypergraphs-target-fon-der-flaass-conjecture) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_b51a86cfbf70b141b677eb7a4dad58f0) |

## 背景与方法 / Context and proof

For every natural number $n$ and every oriented graph on $3n$ vertices without an induced directed four-cycle, the triples with neither an isolated vertex nor a vertex of outdegree two satisfy this bound. The result covers the Fon-Der-Flaass construction. The unrestricted Turán problem lies outside its scope.

[原问题](https://doi.org/10.1007/BF01158925) 的有限式保留了二次项。仅有主项密度无法推出这个逐阶不等式。参见 [Razborov 对该构造的研究](https://arxiv.org/abs/1008.4707)。`Fdf.frozen_from_ineq` 把无序三元组计数化为整数不等式，`coord_complete` 提取结构，`qsum_clone_bounds` 将估计归约到 `qsum_ferrers` 处理的情形。

Haozun Huang (@u5n) 的 [v1.0.0 论文和代码](https://github.com/u5n/fon-der-flaass-conjecture/releases/tag/v1.0.0) 于 2026-12-16 15:32 UTC 发布。本仓 75 个证明文件的 Git 对象与该版本相同。作者另有覆盖任意阶的 [v2.1.1](https://github.com/u5n/fon-der-flaass-conjecture/releases/tag/v2.1.1)，本仓核验范围限于 Goldbach 的 $3n$ 版本。

## 构建与核验 / Reproduction

从 [Goldbach 固定快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/063cd2f811674319542414fa296c354e4dbf7b36/lean) 提取传递依赖，保留原模块名、[工具链](lean-toolchain) 和 [依赖锁](lake-manifest.json)。Mathlib 锁定在 [fc4f59e5](https://github.com/leanprover-community/mathlib4/commit/fc4f59e577feb1a4956671bc04ac18aaaf8cd842)。在装有 Git、elan 和 Python 3.9+ 的独立目录执行以下命令。

```bash
git clone https://github.com/OurGoldbachProofs/fon-der-flaass-bound.git
cd fon-der-flaass-bound
python3 audit_check.py
lake exe cache get
lake env lean --version
lake build
lake env lean Audit.lean > audit.txt
python3 audit_check.py audit.txt
```

[Results.lean](Results.lean) 汇集入口。[Audit.lean](Audit.lean) 对顶层定理和关键引理运行 `#check` 和 `#print axioms`。原平台回执中顶层定理的公理只有 `propext`、`Classical.choice`、`Quot.sound`，无 `sorryAx`。定理显式前提以源码为准。[核验程序](audit_check.py) 比对文件集合与哈希，并检查公理输出。[Linux 工作流](.github/workflows/verify.yml) 在新检出中复用 Mathlib 缓存，从源码构建本仓模块。平台回执与本仓运行分别记录。

### 独立核验结果 / Independent verification

[GitHub Actions #50286376771](https://github.com/OurGoldbachProofs/fon-der-flaass-bound/actions/runs/50286376771) 于 2026-12-18 11:34:25 UTC 成功完成。核验提交 [`6027bac27f`](https://github.com/OurGoldbachProofs/fon-der-flaass-bound/commit/6027bac27fe2aa33b8bf81e18702c5e38008a8a1)。Linux x86-64，Lean 4.36.0，编译器 `611c117bfaf7`。复用 Mathlib 缓存，重新编译 75 个本仓证明文件。`lake build`、Lean 审计入口和哈希检查均以 0 退出。共核对 5 个声明，公理均为 `propext`、`Classical.choice`、`Quot.sound`。[逐项公理输出](AXIOMS.md)

## 贡献与时间 / Contributions

以下均为 **2026-12-16 UTC**。Git 作者时间来自原提交。平台完成时间来自验收回执，PR 创建和合并时间来自 GitHub 服务器。

| 内容 | 原提交者与源码 | Git 作者时间 | 平台验收 | PR 与创建时间 | 合并 |
|---|---|---|---|---|---|
| Fon-Der-Flaass · 3n | [@u5n](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/03b5065f0f34d84d8b969410a6500db1286b9d9d) · [`03b5065f0`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/03b5065f0f34d84d8b969410a6500db1286b9d9d/lean/Conjectures/TuranHypergraphs/TargetFonDerFlaassConjecture.lean) | 10:48:10 | [10:46:57](https://www.goldbach.tech/api/v1/submissions/sub_b51a86cfbf70b141b677eb7a4dad58f0) | [#11745](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11745) · 10:48:16 | [10:48:20](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/7016e4f6e87b24c65607ad431047f56bdaade7a1) |

[来源清单](provenance.json) 保存完整提交号、任务与提交回执、模型登记、文件哈希和合并记录。迁移保留证明字节和原作者，另加构建、审计和说明文件。历史优先权不在本次核验范围内。

## 引用与许可 / Citation and license

引用时请列出对应贡献者、表中原始提交和本仓所用版本。源码沿用 [Apache-2.0](LICENSE)。保留原文件中的署名与第三方说明。
