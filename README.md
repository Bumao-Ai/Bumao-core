# Bumao Core

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![gates](https://img.shields.io/badge/gate%20templates-13-brightgreen)
![runtime](https://img.shields.io/badge/runtime-stdlib%20only-informational)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Bumao-Ai/badge.svg)](https://hub.xerj.org/contributors/Bumao-Ai)

> **Version** — this README describes stable release `v0.3.0`. The interface contract in `kernel_contract.json` has its own version, currently `1.23`; release and contract numbers are independent.

Stdlib-only rule-execution kernel for AI agents: one written rule set in, one deterministic `ALL PASS` / `FAIL` verdict out — and the verdict cannot be silently loosened.

**What it is** — a kernel, not a framework. It ships no rules of its own.
**Who it's for** — developers building their own host who want the same verdict logic underneath.
**What it solves** — the same rule set being judged differently by different implementations.

![Kernel self-test](docs/screens/selftest.png)
*Real output: `test_check_rc.py` plus the shipped `bumao_core/` tree. Terminal capture, no mock UI.*

## Current version v0.3.0 — what this release brings

- **A shared rule-execution kernel with 13 reusable check templates.**
- Provides rule evaluation, a check registry, equivalence tests, and a stable interface contract.
- Stable repository release `v0.3.0`; interface contract version `1.23`.
- Uses only the Python standard library and runs locally without a cloud service.
- Internal-only information is not included. Use the commands below to test the kernel and your integration.

## Quick start (30 seconds)

```bash
git clone -b v0.3.0 https://github.com/Bumao-Ai/bumao-core.git
cd bumao-core
python bumao_core/test_check_rc.py     # smoke test, prints PASS
```

Then wire it into your own host. The snippet below runs from the repository root; two symbols are yours to supply and are marked `# replace`:

```python
import sys
sys.path.insert(0, "bumao_core")                  # repo-relative, no change needed
import engine as core

core.configure(rules_db_module=my_rules_db)       # replace my_rules_db with your rules module
core.register("B1", my_gate, "my first gate")     # replace my_gate with your gate function
core.set_expected("MyEdition", frozenset(["B1"])) # missing-check baseline
raise SystemExit(core.main(["check", "--strict"]))# exit code is the verdict
```

Two symbols are host-supplied: `my_rules_db` (your rules module) and `my_gate` (your gate function). Everything else in the block is copy-paste as is.

Subcommands: `whoami` (`--full`), `check` (`--strict`, `--quick`), `audit`, `bump`, `show <clause-id>`, `selftest` (`--kernel`), `refresh`.

- `check --quick` runs only the A-section structural checks. It skips host-injected B/Z checks, the missing-check reconciliation, and the check-state write. Both passing and failing output explicitly state that it cannot replace `check --strict`.
- `--strict` is a legacy-compatible flag: every FAIL already returns a non-zero exit code, so it does not change any judgement.
- `whoami --full` appends four diagnostic lines; without it the output is byte-identical to earlier versions.

**Optional runtime supervision** — `bumao_core/jiancha/` provides supervision, action records, scope checks, reason codes, and cleanup. It is disabled by default. `bumao_core.jiancha.loader.load_if_enabled()` returns `None` unless `BUMO_JIANCHA_MODE` is `shadow` or `enforce`; unset, `off`, and unknown values do not load it. `engine.py` does not import this package, and it does not change kernel results. The host-layout adapters (`personal_adapter.py`, `gate_check.py`) require the corresponding host directory structure.

## Self-test: kernel vs host

Two entries, deliberately separate — the kernel one needs no host:

```bash
python -m bumao_core.engine selftest --kernel   # kernel self-test, no rules_db required
python -m bumao_core.engine selftest            # host integration; without configure() it prints
                                                # prints a missing-rules error and exits 2
python contract_test.py                         # full governance contract test
```

`selftest --kernel` checks six things: engine import, CLI parser (7 subcommands, no duplicate registration), `Out` counting, the missing-check detection round trip, `gate_registry` importability plus the A10 verdict, and the explicit error when `rules_db` is missing.

## Install as a package (optional)

```bash
pip install -e .
python -c "from bumao_core import engine; print(engine.build_parser().prog)"
```

Both loading styles work on the same files: `pip install -e .` followed by `from bumao_core import engine`, or `sys.path.insert(0, "bumao_core")` followed by `import engine`. `pyproject.toml` declares packaging only and adds no runtime dependencies.

## Verification

| Item | Value | How to verify |
|---|---|---|
| Commits at `v0.3.0` | 39 | `git rev-list --count v0.3.0` |
| Interface contract | `1.23` | `kernel_contract.json` |
| Reusable check templates | 13 | `bumao_core/bumao_core_gates.py` |
| Shipped tests | `test_check_rc.py`, `test_build_parser.py`, `test_a10_policy.py`, `test_gate_registry.py` | `python bumao_core/<test>.py` |
| Repository tags | 20, including pre-releases | `git tag` |
| Changelog | [CHANGELOG.md](CHANGELOG.md) | — |

## 中文

- **是什么**：规则执行内核，不是完整应用框架，本身不预置具体规则。
- **给谁用**：需要在自己的应用中复用同一套规则判定逻辑的开发者。
- **解决什么**：避免同一份规则因不同实现而得到不同结论。

使用上方代码即可开始。宿主需要实现的 12 个成员见 [`bumao_core/HOST_CONTRACT.md`](bumao_core/HOST_CONTRACT.md)。`bumao_core/bumao_core_rules.py` 是参考实现，不参与运行时；完整接入示例见 [`examples/minimal_host.py`](examples/minimal_host.py)。配套版本包括 `bumao-xtgl-community`（59 条规则、44 项检查）和 `bumao-xtgl-minimal`（默认无规则、28 项检查）。

## Architecture

```mermaid
flowchart LR
  H[Host application] --> W[Edition wrapper]
  W --> E[engine.py]
  E --> R[gate_registry.py]
  E --> G[bumao_core_gates.py<br/>13 templates]
  R --> D{expected set matches?}
  D -->|yes| P[ALL PASS]
  D -->|no| F[FAIL]
```

## What gets checked

| Area | Templates | Examples |
|---|---|---|
| Rule source structure | 6 | chapter count, unique IDs, contiguous blocks, missing keys, shell clauses, broken references |
| Rendered views | 2 | view drift, render idempotence |
| Repository layout | 2 | root files not flat, sub-directory naming |
| Hygiene | 3 | PII/path scan, stale lock, version syntax |

Total: 13 gate templates. A host supplies the rule set and the gate functions; the kernel supplies the contract, the registry and the verdict.

## Layout

```text
bumao_core/
  engine.py            sole runtime engine
  gate_registry.py     check registry, missing-check detection, explicit A10 result
  gate_count.py        check counting
  bumao_core_gates.py  13 reusable check templates
  bumao_core_rules.py  reference loader; not used at runtime
  host_reference.py    minimal host skeleton using GateRegistry
  jiancha/             optional runtime supervision, disabled by default
    supervisor.py      interrupt, restore, and halt state machine
    ledger.py          append-only, hash-linked action records
    scope.py           in-scope, out-of-scope, and frozen-zone resolution
    reasons.py         reason-code lookup
    qingli.py          evidence and baseline retention cleanup
    personal_adapter.py host-layout adapter
    gate_check.py      host A/B self-check for the supported host layout
    jiancha_canshu.json runtime parameters
    schema/reason_codes.json reason codes, including RESTORE_FAILED
  __init__.py          package entry for `pip install -e .`
  test_check_rc.py     exit-code regression tests
  test_build_parser.py command-line parser regression tests
  test_a10_policy.py   A10 denial and pass cases
  test_gate_registry.py registry add/remove regression tests
  test_equivalence.py  engine equivalence regression tests
  HOST_CONTRACT.md     the 12 members a host must implement
examples/
  minimal_host.py      standalone integration example
kernel_contract.json   frozen interface contract, read by A10
contract_test.py       contract self-test
pyproject.toml         packaging configuration; no runtime dependencies
30_taizhang/
  shenpi_jilu.txt      authorization-record template used by A10
assets/                official logos
```

Keep `kernel_contract.json` one level **above** `bumao_core/`—at the repository root here, or under `kernel/` in an edition. That is the path read by `engine.py`; without it, `A10` fails with `FileNotFoundError`.

## Status and known issues

- The recorded contract-test result is `12 items, 0 FAIL, 0 SKIP, 3 N/A`. The three N/A entries are internal-only modules declared outside the contract scope in `HOST_CONTRACT.md` section 10; they are not optional runtime dependencies. A missing core file still produces a failure.
- `A10` returns `DENY` when the authorization records do not satisfy the same-day rule. `A13` creates its baseline on the first run and then checks subsequent core-file changes against that baseline and the corresponding authorization record.
- `bumao_core/gate_count.py` and `bumao_core/test_equivalence.py` require the `<ROOT>/kernel/bumao_core` layout with all three editions checked out as siblings. Outside that layout they print a layout-requirement message and exit with code `2`, rather than reporting a pass or fail.
- `python examples/minimal_host.py` runs a real check without any edition. Its check exits with code `1` when no qualifying authorization record is present; the script prints the `A10` denial explicitly.
- Runtime supervision under `bumao_core/jiancha/` remains disabled unless `BUMO_JIANCHA_MODE` is `shadow` or `enforce`. `engine.py` does not import it. `personal_adapter.py` and `gate_check.py` require the supported host directory layout.

## Docs / License

- Host contract: [`bumao_core/HOST_CONTRACT.md`](bumao_core/HOST_CONTRACT.md)
- Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO: [`DCO`](DCO)
- Security: [`SECURITY.md`](SECURITY.md)
- License: Apache-2.0, see [`LICENSE`](LICENSE)
- Trademark boundary: [`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao

---

# Bumao Core（中文）

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![gates](https://img.shields.io/badge/gate%20templates-13-brightgreen)
![runtime](https://img.shields.io/badge/runtime-stdlib%20only-informational)

> **版本** — 本文介绍稳定发布版本 `v0.3.0`。`kernel_contract.json` 中的接口契约独立编号，当前为 `1.23`；发布版本号与接口契约号不混用。

面向 AI 代理的规则执行内核，只使用 Python 标准库：输入一份规则集，得到一个明确的通过或失败结论，判定标准不能被静默放宽。

**是什么** — 一个内核，不是框架；本身不含任何具体规则。
**给谁用** — 要自己搭宿主、但想复用同一套判定逻辑的开发者。
**解决什么** — 同一份规则集在不同实现里被判出不同结论。

![内核自检](docs/screens/selftest.png)
*真实输出：`test_check_rc.py` 加随版本提供的 `bumao_core/` 目录树。终端截取，非模拟界面。*

## 当前版本 v0.3.0 — 本版带来什么

- **提供共用规则执行内核和 13 个可复用检查模板。**
- 包含规则判定、检查注册、等价性测试和稳定的接口契约。
- 仓库稳定发布版本为 `v0.3.0`，接口契约版本为 `1.23`。
- 只使用 Python 标准库，在本地运行，不依赖云服务。
- 不包含内部专用信息；可使用下方命令测试内核及你的接入实现。

## 快速开始（30 秒）

```bash
git clone -b v0.3.0 https://github.com/Bumao-Ai/bumao-core.git
cd bumao-core
python bumao_core/test_check_rc.py     # 基础测试，输出通过结果
```

然后把它接进你自己的宿主。下面的片段在仓库根目录运行；其中两个符号由你提供，已标 `# replace`：

```python
import sys
sys.path.insert(0, "bumao_core")                  # 相对仓库路径，无需改动
import engine as core

core.configure(rules_db_module=my_rules_db)       # 把 my_rules_db 换成你的规则模块
core.register("B1", my_gate, "my first gate")     # 把 my_gate 换成你的检查函数
core.set_expected("MyEdition", frozenset(["B1"])) # 用于检测检查项缺失的基线
raise SystemExit(core.main(["check", "--strict"]))# 退出码即结论
```

你需要提供两个符号：`my_rules_db`（你的规则模块）和 `my_gate`（你的检查函数）。示例中的其余部分可以原样复制。

子命令：`whoami`（`--full`）、`check`（`--strict`、`--quick`）、`audit`、`bump`、`show <clause-id>`、`selftest`（`--kernel`）、`refresh`。

- `check --quick` 只运行 A 段结构检查，跳过宿主注入的 B/Z 段检查、缺失检查核对和检查状态写入。无论通过还是失败，输出都会明确说明它不能替代 `check --strict`。
- `--strict` 是兼容旧用法的开关：任何检查失败本来都会返回非零退出码，所以它不改变任何判定。
- `whoami --full` 追加四行诊断信息；不加时输出与早期版本逐字相同。

**可选的运行过程监督** — `bumao_core/jiancha/` 提供监督、动作记录、范围检查、原因代码和清理功能，默认关闭。只有将 `BUMO_JIANCHA_MODE` 设为 `shadow` 或 `enforce`，`bumao_core.jiancha.loader.load_if_enabled()` 才会加载它；未设置、设为 `off` 或填入未知值都不会加载。`engine.py` 不导入该模块，它也不会改变内核结论。`personal_adapter.py` 和 `gate_check.py` 需要相应的宿主目录结构。

## 自检：内核与宿主

提供两个独立入口，内核自检不需要宿主：

```bash
python -m bumao_core.engine selftest --kernel   # 内核自检，无需 rules_db
python -m bumao_core.engine selftest            # 宿主集成；未 configure() 时打印
                                                # "内核自检需宿主注入规则库（rules_db）…" 并以 2 退出
python contract_test.py                         # 完整的治理契约测试
```

`selftest --kernel` 检查六项内容：引擎可以导入、命令行解析器正确注册 7 个子命令、`Out` 计数正确、缺失检查检测及其结果恢复正常、`gate_registry` 可以导入并给出 A10 结果，以及缺少 `rules_db` 时会明确报错。

## 作为包安装（可选）

```bash
pip install -e .
python -c "from bumao_core import engine; print(engine.build_parser().prog)"
```

两种加载方式都可使用：`pip install -e .` 后执行 `from bumao_core import engine`，或执行 `sys.path.insert(0, "bumao_core")` 后执行 `import engine`。`pyproject.toml` 只负责打包配置，不增加运行时依赖。

## 核验信息

| 项目 | 内容 | 验证方式 |
|---|---|---|
| `v0.3.0` 的提交数 | 39 | `git rev-list --count v0.3.0` |
| 接口契约 | `1.23` | `kernel_contract.json` |
| 可复用检查模板 | 13 个 | `bumao_core/bumao_core_gates.py` |
| 随版本提供的测试 | `test_check_rc.py`、`test_build_parser.py`、`test_a10_policy.py`、`test_gate_registry.py` | `python bumao_core/<test>.py` |
| 仓库版本标签 | 20 个，包含预发布标签 | `git tag` |
| 变更记录 | [CHANGELOG.md](CHANGELOG.md) | — |

## 架构

架构与上方图示一致：宿主应用通过版本适配层调用 `engine.py`，再由 `gate_registry.py` 和 `bumao_core_gates.py` 执行检查，最后根据预期检查集合是否匹配给出通过或失败的结果。

## 检查什么

| 域 | 模板数 | 举例 |
|---|---|---|
| 规则源结构 | 6 | 章数正确、标识唯一、内容块连续、必填字段完整、无空条款、引用有效 |
| 渲染视图 | 2 | 视图与源文件是否一致、重复渲染结果是否一致 |
| 仓库布局 | 2 | 根目录文件布局、子目录命名 |
| 仓库规范 | 3 | 个人信息／路径扫描、残留锁文件、版本号格式 |

合计 13 个检查模板。宿主提供规则集与检查函数；内核提供契约、注册表与结论。

## 目录

```text
bumao_core/
  engine.py            唯一的运行时引擎
  gate_registry.py     检查注册表、缺失检查检测、明确的 A10 结果
  gate_count.py        检查项计数
  bumao_core_gates.py  13 个可复用检查模板
  bumao_core_rules.py  参考装载器，不参与运行时
  host_reference.py    使用 GateRegistry 的最小宿主骨架
  jiancha/             可选的运行过程监督，默认关闭
    supervisor.py      中断、恢复和停止状态机
    ledger.py          只能追加、带哈希链的动作记录
    scope.py           范围内、范围外和冻结区域判定
    reasons.py         原因代码查询
    qingli.py          证据与基线的保留和清理
    personal_adapter.py 宿主目录适配器
    gate_check.py      支持特定宿主目录的 A/B 自检
    jiancha_canshu.json 运行参数
    schema/reason_codes.json 原因代码，包括 RESTORE_FAILED
  __init__.py          `pip install -e .` 的包入口
  test_check_rc.py     退出码回归测试
  test_build_parser.py 命令行解析器回归测试
  test_a10_policy.py   A10 拒绝与通过用例
  test_gate_registry.py 注册表增删回归测试
  test_equivalence.py  引擎等价性回归测试
  HOST_CONTRACT.md     宿主必须实现的 12 个成员
examples/
  minimal_host.py      可独立运行的接入示例
kernel_contract.json   冻结的接口契约，由 A10 读取
contract_test.py       接口契约自检
pyproject.toml         打包配置，不增加运行时依赖
30_taizhang/
  shenpi_jilu.txt      A10 使用的授权记录模板
assets/                官方徽标
```

`kernel_contract.json` 必须位于 `bumao_core/` 的**上一层**：在本仓库是仓库根目录，在各版本中是 `kernel/`。这是 `engine.py` 读取的路径；缺少该文件时，`A10` 会因 `FileNotFoundError` 失败。

## 状态与已知问题

- 接口契约测试记录为 `12 项，0 FAIL，0 SKIP，3 N/A`。三个 N/A 项是 `HOST_CONTRACT.md` 第十节中声明不属于接口契约范围的内部模块，不是可选运行依赖；核心文件缺失仍会判定失败。
- 授权记录不符合当日规则时，`A10` 会明确拒绝。`A13` 首次运行时建立基线，之后根据该基线和相应授权记录检查核心文件变更。
- `bumao_core/gate_count.py` 和 `bumao_core/test_equivalence.py` 需要 `<ROOT>/kernel/bumao_core` 目录结构，并要求三个版本克隆到同一级目录。不满足时，它们会说明目录要求并以退出码 `2` 结束，不会误报通过或失败。
- `python examples/minimal_host.py` 无需任何配套版本即可执行真实检查。没有符合条件的授权记录时，检查以退出码 `1` 结束，并明确显示 `A10` 的拒绝结果。
- `bumao_core/jiancha/` 的运行过程监督默认关闭，只有将 `BUMO_JIANCHA_MODE` 设为 `shadow` 或 `enforce` 才会启用。`engine.py` 不导入该模块；`personal_adapter.py` 和 `gate_check.py` 需要相应的宿主目录结构。

## 文档与许可

- 宿主契约：[`bumao_core/HOST_CONTRACT.md`](bumao_core/HOST_CONTRACT.md)
- 参与贡献：[`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO：[`DCO`](DCO)
- 安全策略：[`SECURITY.md`](SECURITY.md)
- 许可：Apache-2.0，见 [`LICENSE`](LICENSE)
- 商标边界：[`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao
