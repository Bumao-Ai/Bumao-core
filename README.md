# bumao-core

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![local](https://img.shields.io/badge/local--first-no%20cloud-informational)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Bumao-Ai/badge.svg)](https://hub.xerj.org/contributors/Bumao-Ai)
Local-first AI execution governance. Current release **v0.3.0** (2026-12-02).

## Features

- Shared governance kernel reused by community / minimal / personal.
- Gate registry, rule adjudication, equivalence tests, version contract 1.33.
- CORE_VERSION 0.10; modules declare ^0.10.

## Quick start

```bash
git clone -b v0.3.0 https://github.com/Bumao-Ai/bumao-core.git
cd bumao-core
python -m bumao_core selftest   # contract self-test
python -m bumao_core check --strict
```

## Verify

- `check --strict` exit code is the verdict; run twice on a clean clone (credential written at end of first run).
- Rules = written clauses; checks = gates. One rule may map to several gates.
- Last commit 2026-12-02; three-end check all green 2026-12-02 (44 / 28 / 85).

## License

Apache-2.0. See LICENSE / NOTICE.

---

# bumao-core（中文）

本地优先的 AI 执行治理。当前发行 **v0.3.0**（2026-12-02）。

## 功能特性

- 三端共用的治理内核。
- 闸门注册、规则判定、等价性测试、版本契约 1.33。
- CORE_VERSION 0.10；模块声明 ^0.10。

## 快速开始

```bash
git clone -b v0.3.0 https://github.com/Bumao-Ai/bumao-core.git
cd bumao-core
python -m bumao_core selftest   # contract self-test
python -m bumao_core check --strict
```

## 核验

- `check --strict` 退出码即结论；干净克隆连跑两次（凭据在首跑末尾写入）。
- 规则=书面条款；检查=闸门；一条规则可对应多闸。
- 最近提交 2026-12-02；2026-12-02 三端 check 全绿（44／28／85）。

## 许可

Apache-2.0，见 LICENSE／NOTICE。
