# Ozzie AI

A private, locally hosted personal AI assistant with layered safety governance, a staged request pipeline, and a built-in quality-control and evaluation plane.

This repository is a **showcase only**. The source code is private and is not published here.

## What it is

Ozzie AI is a local assistant I have been building in Python (3.11+) since 28 February 2026. It is designed as a controlled, user-sovereign system: the operator stays in authority, and safety and capability limits are enforced in layers rather than left to a single prompt.

The main interface is a Telegram bot, with a command-line interface and a FastAPI HTTP API. Behind those interfaces, each request moves through a staged pipeline (session, continuation, context, routing, plan compilation, tool resolution, then execute and assemble). A layered "DNA" governance model sits above the runtime and keeps user authority, safety boundaries, and capability limits in force. The system also includes self-evolution and autofix tooling, always under that governance.

The project is actively developed and not yet released as a public product.

## Architecture

```mermaid
flowchart TB
  subgraph interfaces [Interfaces]
    TG[Telegram bot]
    CLI[CLI]
    API[HTTP API / FastAPI]
  end

  RP[Request pipeline]

  subgraph core [Core]
    direction LR
    subgraph routing [Routing and planning]
      RT[Routing]
      PL[Plan compile]
    end
    subgraph gov [Governance and safety]
      DNA[DNA layered governance]
      QCP[Quality Control Plane]
    end
  end

  subgraph runtime [Runtime]
    CAP[Capabilities]
    INF[Infrastructure]
  end

  TG --> RP
  CLI --> RP
  API --> RP
  RP --> RT
  RP --> PL
  RP --> DNA
  RP --> QCP
  RT --> CAP
  PL --> CAP
  DNA --> CAP
  QCP --> CAP
  CAP --> INF
```

A slightly longer walkthrough of the pipeline and governance layers is in [docs/architecture.md](docs/architecture.md).

## Quality Control Plane

Quality is a first-class subsystem, not an afterthought.

The Quality Control Plane (QCP) lives in `core/quality`. It provides artifact-oriented contracts and deterministic judge primitives for work such as plans, patches, and evaluation evidence. Decisions are explicit (`pass`, `fail`, or `manual_review`). Around those contracts are an impact graph, mutation and regression adapters, and calibration. A grounding evaluation runner enforces measurement discipline so an empty or substituted measurement cannot be read as a measured success.

This plane is covered by a dedicated test suite, counted in the scale section below.

## Development workflow and Grok

Changes are landed through a multi-model review and acceptance workflow. Grok Build (`grok-4.7` and `grok-4.7-xhigh`, vendor xAI) served as a reviewer and acceptance model on that path, including work on the quality-evaluation stack.

In the private development history, **437 commits** contain a `Reviewed-by: grok` trailer. Those trailers are dated **2026-11-04 through 2026-11-13** (measured with `git log --all --grep='Reviewed-by: grok'`).

Sanitized examples of the trailer lines:

```
Reviewed-by: grok-4.7-xhigh (vendor=xai)
Reviewed-by: grok-4.7-xhigh acceptance (vendor=xai)
Reviewed-by: grok-4.7-high acceptance (vendor=xai)
```

Sanitized examples of commit subjects from that workflow:

- Close the four test gaps the grok acceptance found
- Prove the different-SHA close refusal on its own terms, because the grok acceptance found the test only checked a return code and registry bytes
- Carry cut identity on every status result, because grok acceptance found several paths dropped the identifier

The reviews were useful. Continued use stopped because usage quota was exhausted too quickly to sustain the workflow.

## Scale

Figures below were measured on **2026-12-05** from the private development checkout. Line counts are physical lines (`wc -l` / a Python walk). Virtualenvs, vendor trees, data, caches, and worktrees were excluded.

| Measure | Value |
| --- | --- |
| First commit | 2026-02-28 |
| Commits on the current development checkout | 7,434 (1,184 since 2026-11-01) |
| Product Python (`core/`, `interface/`, `tools/`, `scripts/`, `main.py`) | 996 files, 374,157 lines |
| Tests | 1,233 test modules, 13,352 test functions |
| QCP (`core/quality`) | 59 Python files, 34,404 lines |
| Grounding eval (`core/grounding`) | 13 Python files, 4,921 lines |
| Quality / QCP-related tests | 42 files, 410 test functions |

The development checkout is one active branch, not a claim about every parallel worktree. A default `main` branch in the private repo is older and is not used as the scale baseline.

## Status

**Active, private, and not yet released.** This showcase describes the project; it does not contain the source.

## Why I am applying to Grok for Builders

I already used Grok Build as the reviewer and acceptance model when landing changes in Ozzie AI, including the quality-evaluation workline. That workflow worked, but quota ran out too quickly to continue. A Builders grant would let me keep using Grok for this acceptance process.

## 中文简介

Ozzie AI 是我从 2026 年 2 月 28 日起用 Python（3.11+）在本地开发的私人 AI 助手，目前没有开源发布。主要入口是 Telegram 机器人，同时有命令行和 FastAPI HTTP 接口；请求经过分阶段管线处理，并由分层的 “DNA” 治理模型约束用户主权与安全边界。

仓库内有一套质量管控平面（QCP）：产物合约、确定性评判、影响图、变异/回归适配和校准，以及 grounding 评测运行器。开发落地时采用多模型审核与验收，其中 Grok Build（grok-4.7 / grok-4.7-xhigh）担任过审核和验收模型；私有仓库中有 437 条 `Reviewed-by: grok` 记录（2026-11-04 至 2026-11-13）。后来因为额度消耗太快，这一流程难以持续。本仓库只做公开介绍，不含源代码。

规模数字测于 2026-12-05：当前开发检出 7,434 次提交；产品代码 996 个 Python 文件、374,157 行；1,233 个测试模块、13,352 个测试函数。项目状态为：活跃开发、源码私有、尚未对外发布。
