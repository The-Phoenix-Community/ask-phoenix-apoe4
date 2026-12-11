# Ask Phoenix APOE4.com

<img src="icon.png" alt="Phoenix" width="96" align="right">

**The APOE4 specialist your AI assistant can call.**

Ask Phoenix APOE4.com is the official MCP server of [Phoenix](https://apoe4.com), the APOE4 community and app built by a carrier for carriers. It gives Claude, ChatGPT, Grok, Gemini, Perplexity and any other MCP client what general assistants are missing for people who carry APOE4, the biggest genetic risk factor for Alzheimer's:

- **APOE4-specific biomarker targets**, often stricter than a standard lab's "normal", and a lab check with unit conversion (mmol/L, g/L, nmol/L).
- **Evidence graded A to D** for supplements, foods, habits and medications, with sources.
- **What other carriers actually do**: aggregated, observational data from the Phoenix community.
- **Recruiting Alzheimer's prevention trials** matched to genotype, age and location, each with a plain-English APOE4 verdict.
- **For Phoenix members**: sign in to ask about your own labs, Biology Score, supplement stack and studies, and log your daily check-in.

The Phoenix community counts 6,500+ identified APOE4 carriers, 750+ of them actively tracking and optimizing their health in our app.

Education, not medical advice. Prescription options are things to discuss with your doctor, and no drug doses are given.

## Connect

| Use | Address | Sign-in |
|---|---|---|
| Most assistants and directories | `https://thephoenix.community/mcp` | Public tools need none; member tools ask you to sign in (OAuth 2.1) |
| Never asks for sign-in | `https://thephoenix.community/mcp/public` | None (4 public tools) |
| Phoenix members only | `https://thephoenix.community/mcp/member` | Required |

Transport: Streamable HTTP. Step-by-step setup for each assistant: https://apoe4.com/ai

**Claude Code plugin** (connector plus the APOE4 answer-style skill):

```
/plugin marketplace add The-Phoenix-Community/ask-phoenix-apoe4
/plugin install ask-phoenix-apoe4@phoenix-apoe4
```

**Any MCP client** (JSON config):

```json
{
  "mcpServers": {
    "phoenix-apoe4": { "type": "http", "url": "https://thephoenix.community/mcp" }
  }
}
```

## Tools

| Tool | What it answers | Sign-in |
|---|---|---|
| `phoenix_what_works` | "I'm 60, APOE4, in menopause with high cholesterol. What should I do?" | No |
| `phoenix_check_biomarkers` | "Here are my labs. How am I doing as a carrier?" | No |
| `phoenix_intervention_evidence` | "Is berberine worth it for APOE4?" | No |
| `phoenix_find_trials` | "Prevention trials for a healthy 58-year-old 4/4 woman in Massachusetts?" | No |
| `phoenix_my_summary` | "How am I doing on Phoenix?" | Member |
| `phoenix_my_labs` | "Did my ApoB improve since my last test?" | Member |
| `phoenix_my_stack` | "What am I taking, and how consistent am I?" | Member |
| `phoenix_what_moved_my_numbers` | "What moved between my last two tests?" | Member |
| `phoenix_my_studies` | "Which trials did I sign up for?" | Member |
| `phoenix_log_checkin` | "Log my check-in: slept 7, energy 6..." | Member (writes your own check-in) |

All tools are read-only except `phoenix_log_checkin`. Every result also renders as an interactive card in clients that support MCP Apps.

## Privacy and security

- Nothing you type into the public tools is stored, logged or used for training. Logs hold only the method, the latency and whether a member was signed in.
- Community statistics come from at least 20 members per group and are rounded, so no individual can be identified.
- Sign-in runs on Phoenix's own OAuth 2.1 server (issuer `https://thephoenix.community`, PKCE, dynamic client registration, tokens bound to the resource). Member data is read under the same access rules as the Phoenix app.
- Privacy policy: https://apoe4.com/privacy-policy#ai-assistants · Terms: https://apoe4.com/terms

## What is in this repository

This repository holds the public listing files for the hosted server, not its source code:

- `server.json`: the entry for the [official MCP Registry](https://registry.modelcontextprotocol.io), published by `.github/workflows/publish-registry.yml` after a schema check.
- `.claude-plugin/marketplace.json` and `plugins/ask-phoenix-apoe4/`: the Claude Code plugin (connector config and the `apoe4-answer-style` skill).

## Contact

Dr. Kevin Tran, founder of Phoenix: kevin@apoe4.com · https://apoe4.com
