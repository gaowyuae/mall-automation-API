# mall-api-automation

## 项目简介

`mall-api-automation` 是一个个人独立设计与实现的商城接口自动化测试项目，测试对象为开源商城系统 [macrozheng/mall](https://github.com/macrozheng/mall)。项目基于 Python、pytest 和 requests，覆盖 Portal 前台与 Admin 后台核心接口，并结合数据库校验、Allure 测试报告和 Jenkins 持续集成完成自动化验证。

## 项目实现

- 按 API、业务辅助、工作流、断言和测试用例进行分层，降低接口调用与业务场景之间的耦合。
- 覆盖登录、商品、购物车、收货地址、优惠券、积分、订单、支付、发货和确认收货等核心流程。
- 同时设计正常、异常、边界、权限及数据一致性场景。
- 结合接口响应与 MySQL 数据库进行双重校验，并提供测试数据前置和恢复能力。
- 使用 YAML 管理测试数据，通过 pytest Fixture 复用登录态、数据库连接和业务前置条件。
- 集成日志、Allure 附件与 Jenkins 流水线，支持请求响应取证、测试报告发布和结果归档。

## 测试范围与用例数量

| 测试范围 | 主要场景 | 用例数 |
|---|---|---:|
| Portal 登录 | 正常登录、异常账号、Token 校验 | 5 |
| Portal 商品 | 商品搜索、商品详情、异常参数 | 15 |
| Portal 购物车 | 加购、库存、数量与商品校验 | 12 |
| Portal 收货地址 | 地址缺失、越权地址等场景 | 3 |
| Portal 优惠券与积分 | 优惠券领取与使用、积分抵扣、组合优惠 | 13 |
| Portal 订单 | 创建、支付、状态流转、确认收货 | 35 |
| Admin 后台 | 管理员登录、订单发货 | 10 |
| 端到端流程 | 商品下单至收货完整链路 | 1 |
| **合计** |  | **94** |

## 框架设计/目录结构

测试用例负责描述场景，业务工作流负责组织跨接口流程，API 层统一管理请求，断言层分别校验接口响应、业务状态和数据库数据。

```text
mall-api-automation/
├── apis/             # Portal/Admin 接口封装
├── api_support/      # 登录、购物车、订单等复用操作
├── workflow/         # 跨接口业务流程编排
├── verifications/    # 接口、业务与数据库断言
├── testcase/         # pytest 测试用例
├── test_support/     # Fixture、插件、数据库前置与报告增强
├── data/             # YAML 测试数据
├── config/           # 环境与测试配置
├── core/             # HTTP、数据库、日志等基础能力
└── Jenkinsfile       # Jenkins Pipeline
```

## Allure 与 Jenkins 效果

<img width="2198" height="1234" alt="allure-jenkins-baseline" src="https://github.com/user-attachments/assets/ff5ee664-9f59-46ad-af8c-70c1f251463b" />


本次 Jenkins 基线运行共执行 94 条自动化用例，覆盖 Portal 前台接口 83 条、Admin 后台接口 10 条及端到端集成场景 1 条；其中 60 条通过、34 条未通过，流水线已完成测试执行并生成 Allure 与 JUnit 报告。未通过结果包括 19 条接口行为与预期不一致、14 条已分类产品缺陷和 1 条数据库问题，主要集中在异常参数未拦截、越权访问、库存重复扣减、积分与优惠券数据不一致，以及服务端 500/SQL 异常等场景。

## 快速运行

测试环境参数参考 `.env.example`。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pytest
allure serve reports/allure-results
```

## 测试对象

本项目的测试对象为开源商城系统 [macrozheng/mall](https://github.com/macrozheng/mall)，主要覆盖其 Portal 前台和 Admin 后台两个接口。本仓库仅包含个人编写的接口自动化测试代码，不包含商城后端源码。
