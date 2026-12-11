# pytest-api-automation

基于 Python、pytest、Requests 和 YAML 的接口自动化测试项目，包含单接口测试、业务场景测试、接口参数关联及 Allure 报告。

## 在线测试报告

[查看 Allure 在线报告](https://heaven12499.github.io/pytest-api-automation/)

现有本地测试报告的公开脱敏快照：19 条用例，全部通过。保留结果、耗时及图表；原始请求响应、日志附件和参数值已隐藏。该页面不会重新运行测试。

## 测试覆盖

| 模块 | 主要场景 | 报告中的用例数 |
| --- | --- | ---: |
| 用户管理 | 新增、修改、查询、删除，以及缺少必填字段等异常场景 | 10 |
| 商品管理 | 获取商品列表、查询详情、提交订单、支付 | 4 |
| 电商业务场景 | 商品列表 → 商品详情 → 下单 → 支付 → 校验订单状态 | 5 |
| **合计** | **现有报告中全部通过** | **19** |

## 框架如何执行用例

1. pytest 加载 YAML，将同一接口的多组输入展开为独立用例。
2. 会话开始时执行登录。后续请求可读取登录响应中提取的字段。
3. Requests 发送请求，框架根据 YAML 中的预期结果校验状态码和响应字段。
4. JSONPath 或正则提取响应字段，结果写入本地 `extract.yaml`，供后续接口使用。
5. Allure 按模块展示测试结果、耗时和附件。GitHub Actions 将已生成的脱敏报告发布到 GitHub Pages。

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

## 编写一条 YAML 用例

以用户查询为例。`baseInfo` 定义接口，`testCase` 可以包含多组输入和断言。

```yaml
- baseInfo:
    api_name: 用户查询
    url: /dar/user/queryUser
    method: POST
    header:
      Content-Type: application/x-www-form-urlencoded;charset=UTF-8
  testCase:
    - case_name: 有效查询用户
      data:
        user_id: 10001
      validation:
        - contains: {msg: 查询成功}
        - eq: {msg_code: 200}
```

`url` 填相对路径，主机地址由配置文件提供。对查询参数使用 `params`，对表单使用 `data`，对 JSON 请求体使用 `json`。登录用例通过 `extract` 保存响应中的 token，后续用例可用 `${get_extract_data(token)}` 引用。商品列表用例通过 `extract_list` 提取一组商品 ID，供后续用例使用。

[用户查询 YAML](testcase/Single%20interface/queryUser.yaml) · [登录模板](data/loginName.example.yaml) · [商品列表 YAML](testcase/ProductManager/getProductList.yaml)

## 本地运行

在项目根目录执行（Windows PowerShell）：

```powershell
git clone https://github.com/Heaven12499/pytest-api-automation.git
cd pytest-api-automation
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item conf/config.example.ini conf/config.ini
Copy-Item data/loginName.example.yaml data/loginName.yaml
```

根据自己的测试环境编辑 `conf/config.ini` 的服务地址和数据库配置，以及 `data/loginName.yaml` 中的测试账号。仓库中的账号、密码及收货地址均为示例占位值。

本仓库包含测试客户端，不包含被测后端服务。请先启动对应测试服务，并按实际接口修改 YAML 用例。示例包含新增、修改、删除及订单操作，应连接专用测试环境。

```powershell
# 仅检查用例能否被 pytest 加载
.\.venv\Scripts\python.exe -m pytest --collect-only -q

# 执行全部用例并保存 Allure 原始结果
.\.venv\Scripts\python.exe -m pytest .\testcase -v --alluredir=report/temp --clean-alluredir

# 安装 Allure CLI 并加入 PATH 后，打开本次报告
allure serve report/temp
```

也可运行 `.\.venv\Scripts\python.exe run.py`，由项目统一执行测试并打开 Allure。默认报告类型在 `conf/setting.py` 设置。遇到登录失败时，先检查 `conf/config.ini` 中 `[api_envi]` 的 `host`、登录 YAML 和测试账号。

## 可选功能

- 钉钉通知默认关闭；启用前设置 `DINGTALK_ACCESS_TOKEN` 和 `DINGTALK_SECRET` 环境变量，再修改 `conf/setting.py` 中的 `dd_msg`。
- Excel 工具依赖 `xlrd`、`xlwt`、`xlutils`；本地测试表格需自行准备，原始 Excel 测试数据未公开。
- Jenkins 工具需要 `python-jenkins` 及对应环境配置；tmreport 需要相应 pytest 插件。可选集成需按实际环境完善。
- 依赖尚未锁定版本；原项目报告模板记录 Python 3.8.2，其他版本请在自己的环境验证兼容性。

## 公开版本说明

不包含虚拟环境、缓存、原始日志及报告、运行时提取的令牌及原始本地配置。连接配置和登录信息提供模板；请勿把真实凭据提交到 Git。

上传前已进行 Python 语法检查及敏感信息检查；未执行真实接口测试，运行结果取决于被测服务和测试数据。
