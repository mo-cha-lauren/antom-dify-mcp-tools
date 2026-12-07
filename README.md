# Antom MCP Tools for Dify

[English](README.md) · [Simplified Chinese](readme/README_zh_Hans.md)

Connect Dify workflows and agents to the [Antom developer MCP service](https://docs.antom.com/ac/ref/mcp), using your merchant account's authorized tools.

- **Discover Antom tools** lists available tools, names and input schemas.
- **Call an Antom tool** validates arguments and invokes a selected tool. Available operations depend on your merchant account and may read or change data.

## Get access

**MCP access requires separate merchant allowlist approval.** Registering an account or installing this plugin does not grant access.

1. New merchants: use the [Dify merchant registration entry](https://s.antom.com/joinDify). Existing merchants can use their accounts.
2. Apply for MCP access through [Antom integration support](mailto:pub_antom_integration_service@antom.com) and wait for approval.
3. Have your merchant administrator enable **MCP Access** in Antom Dashboard under **Settings > Team**, for the intended Test or Live mode. Follow the [official access guide](https://docs.antom.com/ac/ref/mcp).

## Install and authorize

Requires Dify **1.14.2 or later**, plugin installation permission, and HTTPS connectivity from the plugin runtime to `mcp.antom.com` and `dashboard-apiv2.antom.com`.

1. Install the available version of [Antom MCP Tools from Dify Marketplace](https://marketplace.dify.ai/plugin/antom/antom_mcp_tools). Open **Integrations > Tools > Tool Plugin** and select **Antom MCP Tools**.
2. Open **OAuth Client Settings**. After installing the source project's dependencies locally, generate a Fernet key:

   ```bash
   python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
   ```

   Paste it into **OAuth state encryption key**. This is not an Antom merchant key. Keep it private and stable: it protects temporary authorization state, and rotating it invalidates pending authorization flows.
3. Click **Authorize**, sign in to Antom, and review the permissions. Each authorization dynamically registers a public OAuth client; PKCE protects the code exchange.

## Use the tools

1. Add **Discover Antom tools** to a workflow and run it with your authorized credential. Read the tool name and `input_schema` from `tools`.
2. Add **Call an Antom tool**, select the same credential, and enter the tool name and an **Arguments JSON** object string matching that schema. The plugin rechecks the server listing and validates arguments before calling.

For example, if your catalog lists `get_antom_merchant_profile` with the corresponding schema, use that name and `{"scopeList":["ONBOARD"]}`. Under **Last run > Output**, inspect `json[0].isError`, `json[0].structuredContent.result.resultCode`, and `json[0].structuredContent.onboardStatus`.

Antom controls the catalog. The plugin applies no local tool-name or read-only filter, including to future tools. An empty catalog returns `no_server_tools`. Review tools and inputs before writes; disable automatic retries. If a call times out, check its result in Antom before repeating it. Existing action identifiers remain `discover_antom_queries` and `query_antom`; workflows upgrading from 0.0.3 must account for the expanded catalog.

## Privacy and limits

Dify stores OAuth credentials. Tool names and arguments go to Antom; results return to your workflow or agent and may reach its configured model. Results can include merchant, transaction, log or billing data. Choose permitted models, workspace access and retention settings. Requests use the two fixed HTTPS destinations above, verified TLS and bounded timeouts; raw upstream errors are suppressed. See [PRIVACY.md](PRIVACY.md).

A historical 0.0.3 Dify Cloud merchant-profile query succeeded. This release adds no new live installation or merchant-call verification. Automatic credential renewal remains unverified after a previous refresh failure; reauthorization restored that workspace. Revoke access through **Antom Dashboard > Settings > Session management > OAuth Sessions**.

## Updates, development and support

**0.0.6** replaces the blue A icon with the Antom logo and provides English and Simplified Chinese guides. OAuth and tool behavior are unchanged. Review release notes before updating; remote schema changes may require workflow adjustments.

[Source repository](https://github.com/mo-cha-lauren/antom-dify-mcp-tools): install `requirements.txt` and `pytest` in an isolated Python 3.12 environment. Run `python -m pytest -q tests` for simulated-service tests. Build with `dify plugin package . -o ../antom_mcp_tools-0.0.6.difypkg`; install through **Integrations > Install > Local package** where permitted. Follow [Dify's package validation guide](https://docs.dify.ai/en/develop-plugin/publishing/marketplace-listing/submit-plugin-to-marketplace).

Contact [the maintainer](mailto:luoxiaofan.lxf@ant-intl.com) or open a [GitHub issue](https://github.com/mo-cha-lauren/antom-dify-mcp-tools/issues) with the version and a redacted error. Keep credentials and merchant data out of public reports.
