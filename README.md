# 한국AI통신 (KAT) for Claude

![한국AI통신](.claude-plugin/icon.png)

KAT connects Claude to telecommunications infrastructure for AI, provided by 한국AI통신 (TeamLearners Inc.). This plugin bundles a workflow skill and the existing remote KAT MCP connector. It can help inspect account phone numbers, call records, authoritative metered usage, and voice agents, and prepare explicitly authorized telephone tasks.

## Connect

Install the plugin, open its Connectors tab, connect KAT, and sign in through the service OAuth flow. Each user connects their own KAT account. Service permissions, telecom identity requirements, supported coverage and account limits still apply. Number provisioning and live telephone service may require a KAT subscription and can incur charges. This package does not grant a subscription or provide a telephone number.

## Examples

- Show the phone numbers in my KAT account.
- Show my usage for an explicit date range.
- List available public Korean voices without changing my agent.
- Show a sample call screen without making a real call.
- After I authorize a specific destination and task, help me place and monitor that call.

A sample panel uses synthetic data and is not evidence of a completed live call. Claude widget compatibility and live calling must be tested separately before claiming support.

## Calls

Every call placed through this plugin opens with the assistant telling the person who answers that it is an AI calling on behalf of the user. In the same opening, the assistant tells them that the call may be recorded and transcribed. The skill puts both notices into each call's CallContext, so they are given before the purpose of the call.

## Data and privacy

The plugin sends requests only to KAT's own MCP server at `https://api.koreaaitel.com/mcp`, operated by 한국AI통신 (TeamLearners Inc.), and sign-in goes through `https://auth.koreaaitel.com`. No data is sent to any other host. The remote connector accesses only the authenticated KAT workspace, subject to OAuth scopes. Requests may include telephone numbers, call task context, call records, transcripts and agent settings, depending on the tools used. The skill itself has no separate storage or analytics service. Never put passwords, tokens or customer call data into this repository.

- Service and support: https://koreaaitel.com/
- Privacy: https://koreaaitel.com/privacy
- Terms: https://koreaaitel.com/terms
- Documentation: https://platform.koreaaitel.com/docs

## License

This distribution draft is proprietary. See LICENSE. The license covers only these plugin files and grants no rights to backend source code, trademarks, telephone resources or third-party voices.
