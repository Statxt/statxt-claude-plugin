# Security Policy

## Reporting a vulnerability

Report security issues to **security@statxt.com**. If you do not receive a response within five business days, contact **support@statxt.com** with subject line "Security".

Please include:

- Description of the issue and potential impact
- Steps to reproduce
- Affected component (Claude plugin vs. `mcp.statxt.com` gateway)

Do not open public GitHub issues for undisclosed vulnerabilities.

## Plugin security model

- This repository contains **no secrets**, API keys, or bearer tokens.
- MCP authentication uses OAuth 2.1 with PKCE; tokens are managed by Claude and the Statxt authorization server.
- Do not commit Statxt integration keys (`intx_public_*`) or OAuth tokens into plugin files, skills, or prompts.

## Scope

This policy covers the Claude plugin package only. The `mcp.statxt.com` gateway and Statxt application security are handled under Statxt's main security program.
