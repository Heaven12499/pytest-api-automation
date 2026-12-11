# pytest-api-automation

基于 Python、pytest、Requests 和 YAML 的接口自动化测试项目，包含单接口测试、业务场景测试、接口参数关联及 Allure 报告。

## 在线测试报告

[查看 Allure 在线报告](https://heaven12499.github.io/pytest-api-automation/)

现有本地测试报告的公开脱敏快照：19 条用例，全部通过。保留结果、耗时及图表；原始请求响应、日志附件和参数值已隐藏。该页面不会重新运行测试。

## 功能

- 使用 YAML 管理接口信息、测试数据和断言。
- 支持表单、JSON、查询参数及文件上传请求。
- 支持 JSONPath / 正则提取响应参数，供后续接口使用。
- 提供数据库连接、SQL 断言、日志及可选钉钉通知工具。
- 包含 PyQt5 用例生成工具及用户管理、商品管理示例。

## 项目结构

```text
base/          请求及业务场景封装、用例生成工具
common/        请求、断言、数据读取、数据库和通知工具
conf/          配置模板及全局设置
data/          示例数据、登录模板及 SQL 模板
testcase/      单接口与业务场景用例
conftest.py    pytest 全局 fixture 与测试摘要
run.py         测试与报告入口
```

## 开始使用

在项目根目录执行（Windows PowerShell）：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item conf/config.example.ini conf/config.ini
Copy-Item data/loginName.example.yaml data/loginName.yaml
```

根据自己的测试环境编辑 `conf/config.ini` 的服务地址和数据库配置，以及 `data/loginName.yaml` 中的测试账号。仓库中的账号、密码及收货地址均为示例占位值。

本仓库包含测试客户端，不包含被测后端服务。请先启动对应测试服务，并按实际接口修改 YAML 用例。示例包含新增、修改、删除及订单操作，应连接专用测试环境。

```powershell
python -m pytest --collect-only -q
python run.py
```

默认使用 Allure 报告；运行 `run.py` 前需安装 Allure 命令行工具并加入 PATH。报告选项位于 `conf/setting.py`。

## 可选功能

- 钉钉通知默认关闭；启用前设置 `DINGTALK_ACCESS_TOKEN` 和 `DINGTALK_SECRET` 环境变量，再修改 `conf/setting.py` 中的 `dd_msg`。
- Excel 工具依赖 `xlrd`、`xlwt`、`xlutils`；本地测试表格需自行准备，原始 Excel 测试数据未公开。
- Jenkins 工具需要 `python-jenkins` 及对应环境配置；tmreport 需要相应 pytest 插件。可选集成需按实际环境完善。
- 依赖尚未锁定版本；原项目报告模板记录 Python 3.8.2，其他版本请在自己的环境验证兼容性。

## 公开版本说明

不包含虚拟环境、缓存、原始日志及报告、运行时提取的令牌及原始本地配置。连接配置和登录信息提供模板；请勿把真实凭据提交到 Git。

上传前已进行 Python 语法检查及敏感信息检查；未执行真实接口测试，运行结果取决于被测服务和测试数据。
