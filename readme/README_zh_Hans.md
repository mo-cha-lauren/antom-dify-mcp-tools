# Antom MCP 工具：在 Dify 中调用商户工具

[English](../README.md) · [简体中文](README_zh_Hans.md)

将 Dify 工作流和 Agent 连接到 [Antom 开发者 MCP 服务](https://docs.antom.com/ac/ref/mcp)，使用你的商户账户已获授权的工具。

- **Discover Antom tools（发现 Antom 工具）**：列出当前可用工具、名称和输入参数定义。
- **Call an Antom tool（调用 Antom 工具）**：校验参数并调用选定工具。可用操作由商户账户权限决定，可能读取或修改数据。

## 开通访问权限

**MCP 需要单独申请商户白名单并获批。** 注册商户或安装插件不会自动获得 MCP 访问权限。

1. 新商户请使用 [Dify 专属商户注册入口](https://s.antom.com/joinDify)。已有商户可沿用现有账户。
2. 联系 [Antom 集成支持](mailto:pub_antom_integration_service@antom.com)申请 MCP 访问权限，并等待审批。
3. 获批后，由商户管理员在 Antom Dashboard 的 **Settings > Team** 中，为所需的 Test 或 Live 模式开启 **MCP Access**。具体步骤见[官方接入指南](https://docs.antom.com/ac/ref/mcp)。

## 安装与授权

需要 **Dify 1.14.2 或更高版本**、插件安装权限，以及插件运行环境通过 HTTPS 访问 `mcp.antom.com` 和 `dashboard-apiv2.antom.com` 的能力。

1. 从 [Dify Marketplace 安装 Antom MCP Tools 的可用版本](https://marketplace.dify.ai/plugin/antom/antom_mcp_tools)。进入 **Integrations > Tools > Tool Plugin（集成 > 工具 > 工具插件）**，选择 **Antom MCP Tools**。
2. 打开 **OAuth Client Settings（OAuth 客户端设置）**。在本地安装源码项目依赖后，生成 Fernet 密钥：

   ```bash
   python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
   ```

   将结果填入 **OAuth state encryption key（OAuth 状态加密密钥）**。这不是 Antom 商户密钥。请妥善保管并保持稳定：它用于保护临时授权状态，更换后会使尚未完成的授权流程失效。
3. 点击 **Authorize（授权）**，自行登录 Antom 并确认权限。每次授权会动态注册一个公共 OAuth 客户端，授权码交换使用 PKCE 保护。

## 使用工具

1. 在工作流中添加 **Discover Antom tools**，选择已授权凭据并运行，从 `tools` 输出中查看工具名称和 `input_schema` 参数定义。
2. 添加 **Call an Antom tool**，选择同一凭据，填写工具名称及符合参数定义的 **Arguments JSON** 对象字符串。插件会在调用前重新检查服务端工具目录并校验参数。

例如，若你的目录中包含 `get_antom_merchant_profile`，且参数定义相符，可填写该名称和 `{"scopeList":["ONBOARD"]}`。在 **Last run > Output（上次运行 > 输出）** 中检查 `json[0].isError`、`json[0].structuredContent.result.resultCode` 和 `json[0].structuredContent.onboardStatus`。

工具目录由 Antom 决定。插件不会按工具名称或只读标记过滤工具，新加入的工具也遵循这一规则。目录为空时返回 `no_server_tools`。执行写操作前，请核对工具和参数，并关闭自动重试；调用超时时，先在 Antom 确认结果，再决定是否重试。既有动作标识 `discover_antom_queries` 和 `query_antom` 保持不变；从 0.0.3 升级的工作流需评估工具目录扩大的影响。

## 隐私与使用边界

OAuth 凭据由 Dify 存储。工具名称和参数会发送给 Antom，结果返回调用它的工作流或 Agent，并可能传递给所配置的模型。结果可能包含商户、交易、日志或账单数据，请选择组织允许的模型，并设置合适的工作区访问权限和数据保留规则。请求仅发送到上述两个固定 HTTPS 域名，使用 TLS 校验和有界超时，并隐藏原始上游错误。详情见[隐私说明](../PRIVACY.md)。

历史 0.0.3 版本已在 Dify Cloud 成功查询一次商户资料。本次版本没有新增线上安装或真实商户调用验收。此前一次凭据刷新失败后，通过重新授权恢复了该工作区；令牌到期后的自动续期仍待验证。撤销授权可前往 **Antom Dashboard > Settings > Session management > OAuth Sessions**。

## 更新、开发与支持

**0.0.6** 将蓝底 A 图标替换为 Antom Logo，并提供英文和简体中文使用说明。OAuth 和工具行为保持不变。更新前请阅读版本说明；服务端参数定义变化可能需要同步调整工作流。

[源码仓库](https://github.com/mo-cha-lauren/antom-dify-mcp-tools)：在隔离的 Python 3.12 环境中安装 `requirements.txt` 和 `pytest`，运行 `python -m pytest -q tests` 执行模拟服务测试。使用 `dify plugin package . -o ../antom_mcp_tools-0.0.6.difypkg` 打包，再在工作区允许时通过 **Integrations > Install > Local package（集成 > 安装 > 本地插件包）** 安装。提交前按 [Dify 包校验指南](https://docs.dify.ai/en/develop-plugin/publishing/marketplace-listing/submit-plugin-to-marketplace)验证。

需要插件支持时，请联系[维护者](mailto:luoxiaofan.lxf@ant-intl.com)，或提交 [GitHub Issue](https://github.com/mo-cha-lauren/antom-dify-mcp-tools/issues)，附上插件版本和脱敏错误信息。请勿在公开反馈中提供凭据或商户数据。
