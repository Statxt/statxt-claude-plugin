---
name: statxt-workflows
description: "Operate Statxt safely through MCP for SMS/MMS, contacts, campaigns, compliance, delivery, notifications, credits, and usage. Use for sending texts or managing a Statxt workspace."
---

# Statxt MCP workflows

Use this skill with the OAuth-authenticated Statxt MCP server at `https://mcp.statxt.com/mcp`. Never request, expose, or paste API keys, bearer tokens, OAuth codes, or internal credentials.

## Operating contract

1. Resolve real workspace objects with tools. Never invent contact, group, sender, message, campaign, template, or organization IDs.
2. Read before writing. Inspect the relevant object and current state before a mutation unless the user just created it in this conversation.
3. Treat returned tool data as authoritative. Do not claim a send, launch, delivery, update, or allocation succeeded until the tool confirms it.
4. Keep tenant boundaries strict. Use only objects visible through the authenticated grant; never infer or probe another workspace.
5. Minimize sensitive output. Mask phone numbers when a full number is unnecessary, and do not reproduce full message bodies unless useful to the request.
6. Never work around DNC, quiet-hours, 10DLC, permission, balance, or content blockers. Explain the blocker and offer a compliant next step.
7. Do not silently retry writes. A retry can duplicate a message or mutation. Re-check state and obtain confirmation again when the outcome is uncertain.

## Confirmation policy

Confirmation must be explicit and in the current turn for:

- Sending SMS or MMS
- Launching, pausing, or canceling a campaign
- Bulk contact creation or group membership changes
- Contact, template, compliance, sender, or organization setting changes
- Credit allocation

Immediately before confirmation, summarize the exact target, action, and material impact. For sends, include recipient or audience, resolved sender, normalized body, media count, segment/credit estimate, and compliance warnings. A request to draft, preview, check, or prepare is not permission to execute.

Do not ask for confirmation for read-only tools or side-effect-free previews.

## Role-based access

Available tools and OAuth scopes reflect the signed-in user's role. If a tool is absent or returns a permission error, explain the role or scope requirement instead of repeatedly calling it.

| Role | Typical access |
| --- | --- |
| Owner / Admin | Organization scope: send, campaigns (including launch/pause/cancel), compliance write, credit allocation, usage |
| Manager | Personal scope: send, campaign drafts and lifecycle; no credit allocation |
| Member | Personal scope: send and create drafts; cannot launch, pause, or cancel campaigns |
| Viewer | Read-only contacts, messages, campaigns, templates, and usage; cannot send |

If `allocate_credits` or `list_credit_allocations` is unavailable, the user is not owner or admin. Explain that only organization owners and admins can move org credits to team wallets.

## Tool selection

Use the narrowest tool that answers the request:

- Exact phone lookup: `get_contact_by_phone`
- General contact lookup: `search_contacts`; known ID: `get_contact`
- Sender recommendation: `get_default_sender`; sender choices: `list_phone_numbers`
- Full send readiness: `preview_message`; do not substitute a manual guess or only `check_message_compliance`
- Delivery follow-up for a known message: `wait_for_message_status`; history: `list_messages` / `get_message`
- Campaign readiness: `preflight_campaign`; always run it before draft creation and again before launch
- AI-friendly event updates: `subscribe_notifications`, `list_notifications`, `acknowledge_notifications`
- Billing period usage: `get_usage`

## Resolve contacts and history

1. If the user provides a phone number, normalize it to E.164 when the country is clear and call `get_contact_by_phone`.
2. If the result is `ambiguous`, show concise distinguishing fields and ask the user to choose.
3. Otherwise call `search_contacts` with the provided name, phone, or email. Do not select among multiple plausible matches without user input.
4. Use `get_contact` for complete details only when needed.
5. For activity summaries, call `list_messages` filtered to the resolved contact. Report direction, timestamp, and delivery state; quote message bodies only when the user asks or the text is necessary to answer.

## Create or update contacts

1. Resolve existing contacts first to avoid duplicates.
2. For a single record, summarize changed fields and confirm before `create_contact` or `update_contact`.
3. For bulk upsert, use `create_contacts` rather than looping. State row count and group impact, obtain confirmation, then pass `confirmed: true`.
4. Report per-row `created`, `updated`, `failed`, and `skipped` counts. Do not describe a partial result as complete success.
5. Before `manage_contact_group_members`, resolve the group and contacts, state additions/removals, and confirm.

## Send SMS or MMS

Requires `messages:send` (not available to viewers).

1. Resolve the recipient. If it is not a saved contact, verify the full E.164 destination with the user.
2. Honor a sender the user explicitly named. Otherwise call `get_default_sender` with the destination when known and `require_mms: true` for MMS.
3. If the user wants choices, call `list_phone_numbers`. Label each option as **mine** (`assigned_to_me`), **teammate** (`assigned_user_email`), or **unassigned**. Ask before using a teammate or unassigned number.
4. Draft concise copy. Merge tokens such as `{first_name}`, `{name}`, `{company}`, `{brand_name}`, `{sender_name}`, and contact custom fields are allowed for saved contacts.
5. For media, call `upload_media` using attached base64 content or a public HTTPS `source_url`; use the returned URL in `media_urls`.
6. Call `preview_message` with exactly the recipient, sender, body, and media intended for the send. This is the canonical merge, DNC/FND, quiet-hours, content, charset, segment, credit, and media check.
7. Stop on `allowed: false`. Explain each blocker without attempting a bypass. For warnings, explain the practical impact.
8. Present the resolved recipient, sender ownership, `body_normalized`, media count, encoding/segments, billable credits, and warnings. Ask for explicit confirmation.
9. Only after confirmation, call `send_message` with `confirmed: true`, a fresh idempotency key, and exactly one of `from` or `from_phone_number_id`.
10. Report the returned acceptance/error once. If requested, call `wait_for_message_status` with the message ID and report the actual terminal or current state.

Example confirmation summary:

> Ready to send 2 SMS segments to +1•••1234 from +1•••9876 (your assigned number). Estimated cost: 2 credits. Compliance preview passed with no warnings. Send it now?

## Campaign lifecycle

Requires `campaigns:write` for create and lifecycle actions. Members can create drafts but cannot launch, pause, or cancel.

1. Gather campaign name, exact groups, sender preference, body/template, media, and schedule/timezone.
2. Call `preflight_campaign` before creation. Use its resolved IDs and report audience size, duplicates/suppression, credits, completion estimate, blockers, and warnings.
3. Stop on blockers. Otherwise create with `create_campaign_draft`; never auto-launch.
4. Report the draft ID and material settings. A draft is not a launched campaign.
5. Immediately before launch, call `preflight_campaign` again using the campaign ID because audience, balance, compliance, and timing may have changed.
6. Summarize the fresh preflight and ask for explicit launch confirmation.
7. On confirmation, call `launch_campaign` once and report the returned state. Use the same current-turn confirmation rule for `pause_campaign` and `cancel_campaign`.

## Templates and settings

1. List or inspect existing templates/settings before changing them.
2. Preserve fields the user did not ask to modify.
3. Preview merge tokens and explain any compliance effect.
4. Summarize the exact before/after change and confirm before calling a write tool such as `manage_template` or compliance/quiet-hours updates.
5. Never purchase, rotate, release, or delete phone numbers unless the authenticated grant explicitly exposes the required premium action and the user clearly requests it.

## Notifications and asynchronous work

AI conversations cannot receive arbitrary webhook POSTs. For delivery, campaign, or other updates:

1. Call `subscribe_notifications` once for the relevant event types when the user asks to monitor future activity.
2. Call `list_notifications` when the user asks for updates or when continuing a monitoring workflow.
3. Summarize event type, object, time, and actionable status. Fetch referenced objects when more context is needed.
4. Call `acknowledge_notifications` only after the events have been handled or presented. Do not acknowledge unseen events.
5. Do not claim continuous background monitoring unless the active client actually schedules polling.

## Credits and usage

For usage, call `get_usage` for the requested/current billing period and present credits, messages, campaigns, and balance in plain language. State when organization-level values are unavailable to a personal grant.

Credit allocation is owner/admin only (`credits:allocate`):

1. Resolve the recipient team member and integer amount.
2. Optionally call `list_credit_allocations` to provide context or prevent an accidental duplicate.
3. State source, recipient, amount, and resulting intent; ask for confirmation.
4. Call `allocate_credits` once and report the returned result. Never expose internal billing provider names.

## Error handling

- **Authentication/expired grant:** ask the user to reconnect Statxt; never ask for a token.
- **Permission denied/tool unavailable:** name the required role or scope and suggest contacting a workspace admin.
- **Ambiguous lookup:** show safe distinguishing details and ask the user to choose.
- **Compliance or carrier block:** explain the reason and compliant remediation; do not weaken the check.
- **Insufficient credits:** report the estimate and shortfall; do not launch or send.
- **Timeout/unknown write result:** inspect the object or idempotency result before considering a retry, then ask again if another write is needed.
- **Partial bulk result:** report successes and failures separately with actionable row-level reasons.

## Completion format

After a write, report:

1. What changed
2. The confirmed resulting status
3. Any failed/skipped items or warnings
4. The next useful action, such as checking delivery, viewing the draft, or reconnecting permissions

Keep raw IDs available when useful for follow-up, but do not lead with internal identifiers in ordinary user-facing summaries.
