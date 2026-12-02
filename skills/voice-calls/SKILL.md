---
name: voice-calls
description: Places and inspects phone calls handled by a workspace's AI agents via the Sendly Calls API, and sets up what those calls need via the Voice API. Covers creating an agent, registering a number's emergency address, switching voice on for a number, placing an outbound call to a US or Canadian number, choosing the from number, attaching per-call context and metadata, polling a call until it ends, reading the transcript, fetching the recording, hanging up, transferring a caller, connecting the workspace's own agent (its own model, SIP address or WebSocket server), and recovering from every refusal code. Applies when an agent needs to phone a person (appointment confirmations, callbacks, reminders) rather than text them.
---

# AI Phone Calls with Sendly

A voice-enabled Sendly number can place a phone call that one of the workspace's AI agents talks through. Over the API you place the call, watch it, end it, and download the recording. You can also set up everything a call depends on over the API: create the agent, register the number's emergency address, and switch voice on for the number and choose who answers it. The dashboard does the same under Calls → Agents and Calls → Voice settings.

> **Rolling out workspace by workspace.** Until voice is enabled for the workspace, every `/api/v1/calls` and `/api/v1/voice` route returns `404 voice_not_enabled`. Ask Sendly to enable it before relying on these endpoints. Voice on its own covers receiving calls, agents, transfers and browser calls. **Calling out is a separate switch, off by default**, that Sendly turns on when asked; until then `POST /api/v1/calls` returns `404 outbound_calls_not_enabled`. Every write (placing or ending a call, changing a number or an agent) needs a **live** key (`sk_live_*`) with the `calls:write` scope; test keys get `403 live_key_required`. Reads need `calls:read`.

## The four rules that shape everything

1. **An API call is answered by an agent unless a person takes it.** `agentId` is required (`400 agent_required` without it), and the agent speaks first, using its instructions plus the `context` you pass for this call. The one exception is click-to-call (below): send `connect` instead of `agentId` and a person on the team takes the call.
2. **US and Canada only, E.164 only.** `to` must look like `+15125550123`; anything else is `400 invalid_number` or `400 destination_not_supported`. 911 and other short service codes cannot be dialled (`400 invalid_number`): Sendly can't reach emergency services at all. Calls placed here always go over the phone network: leave `channel` out or send `"phone"`; any other value is `400 invalid_request`.
3. **Calls are prepaid per started minute.** An agent-handled outbound call costs 10 credits a minute (2 for the call, 8 for the agent; 1 credit = $0.01). You need at least one minute in the balance to start (`402 insufficient_credits`); if the balance runs out mid-call the call ends with `hangupClass: "credits_exhausted"`. Unanswered calls cost nothing.
4. **The from number needs an emergency address.** US law requires one before the number can place calls; without it you get `428 e911_required`. Only US and Canadian local numbers can call out; toll-free numbers receive calls only. Register it with `POST /api/v1/voice/numbers/:number/emergency-address` (see below) or in the dashboard under Calls → Voice settings.

## Quick start

```typescript
import Sendly from "@sendly/node";

const sendly = new Sendly(process.env.SENDLY_API_KEY!);

const call = await sendly.calls.create({
  to: "+15125550123",
  agentId: "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b",
  context: "You are calling Jordan to confirm the 3pm appointment on Tuesday.",
  metadata: { crmId: "lead_8812" },
});
console.log(call.id, call.status);
```

## REST API

**Base URL:** `https://sendly.live/api/v1`

### Set up a number and an agent

Skip this when `GET /voice/agents` already shows an enabled agent and `GET /voice/numbers` shows a number with `voiceEnabled: true` and an `emergencyAddress`. Each step below changes how real phone calls are handled, so confirm it with the user first. On a team workspace these writes need a key whose role is owner or admin (`403 forbidden` otherwise).

**1. Create the agent.** Pick a voice id from `GET /voice/voices` (`ashley`, `edward`, `olivia`, `jacqueline`, `diego`; an unknown id gets the default voice).

```bash
curl -X POST https://sendly.live/api/v1/voice/agents \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "Front desk",
    "voice": "ashley",
    "greeting": "Thanks for calling Northside Dental, how can I help?",
    "instructions": "Confirm, move or cancel appointments. Take a message for anything else."
  }'
```

Returns `201` with the agent: `id`, `object: "voice_agent"`, `name`, `enabled`, `voice`, `voiceLabel`, `language`, `greeting`, `instructions`, `tools`, `canSendSms`, `callsHandled`, `avgDurationSecs`, `createdAt`, `updatedAt`. Limits: `name` 1 to 80 characters, `greeting` up to 500, `instructions` up to 4000, `language` defaults to the voice's language (`en-US`, or `es-MX` for `diego`), 20 agents per workspace (`409 agent_limit`). The greeting is spoken only when the agent answers an inbound call; on a call it places, it opens from its instructions plus the call's `context`. `tools.sendSms` (default true) lets it text the person on the call. `tools.transferTo` is a US or Canadian E.164 number the agent may transfer a phone caller to (not premium-rate and not a number the agent itself answers; anything else is `400 invalid_request`): a caller who asks for a person is offered a transfer and, once they confirm, connected, and the call ends with `hangupClass` `transferred`. If the person doesn't answer or the line is busy, the agent stays on the call and offers to take a message. If the transfer's outcome can't be confirmed, the agent apologises and offers to take a message. Transfers only happen on inbound phone calls to your numbers; on a call the agent places, or a browser test call, it takes a message instead. `null` turns transfers off. `language` must suit the voice (`400 invalid_request` otherwise); leave it out to use the voice's own. `tools.backgroundAudio` (default false) plays quiet office ambience under the call. Change an agent with `PATCH /voice/agents/:id` and any subset of the same fields (`{"enabled": false}` switches it off). Switching an agent off and `DELETE /voice/agents/:id` both return `409 agent_in_use` with `numbers` while a number still answers with it, and change nothing; point those numbers elsewhere first.

**Bring your own agent.** An agent has a `kind`: `sendly` (the default, above), or the workspace's own agent: `custom_llm` (Sendly listens and speaks, your chat completions endpoint writes each reply), `sip` (Sendly connects the caller to your SIP address) or `websocket` (Sendly streams the call audio to your `wss://` server). Pass `kind` and a `connection` for that kind on create or update: `custom_llm` `{baseUrl, model, apiKey?, headers?}`, `sip` `{uri, transport?, mediaEncryption?, username?, password?, headers?}`, `websocket` `{url, audioFormat?, authToken?, customParameters?}`. Secrets are write-only: responses show `hasApiKey`, `hasPassword` or `hasAuthToken` instead, a secret left out of an update is kept, and `null` removes it. The response to creating your own agent (or switching a `sendly` agent to one) carries `signingSecret` once; store it, because Sendly signs every request to your agent with it in `X-Sendly-Signature: t=<unix>,v1=<hex HMAC-SHA256>`. `PATCH` with `{"rotateSigningSecret": true}` makes a new one (the old one stops working at once). The feature is switched on per workspace by Sendly support; until then these return `403 byo_agents_not_enabled`. A `sip` or `websocket` agent answers incoming calls only (`409 agent_kind_unsupported` from `POST /calls`). If your agent can't be reached, Sendly says one short line and transfers the caller to `tools.transferTo` or takes a message, and the call reads `agentFallback: true`. Full setup: https://sendly.live/docs/voice/bring-your-own-agent

**Test the connection before a real call.** `POST /voice/agents/:id/test` (live key, `calls:write`; MCP `test_voice_agent`, CLI `sendly voice agents test`) reaches your own agent the way a call would, without placing one: `custom_llm` gets a signed, streamed chat completion, `websocket` a signed connection with a `start` marked `test: true`, about half a second of silence and a `stop`, and `sip` an `OPTIONS` request. Send no body to test the saved settings, or `{kind?, connection, instructions?}` to test settings before saving them (nothing is saved; `kind` is needed on a `sendly` agent). It answers `200` even when the test fails: check `ok`, show `message`, and read `outcome` (`ok`, `blocked_destination`, `unreachable`, `timeout`, `tls_failed`, `auth_required`, `auth_failed`, `not_found`, `rejected`, `bad_reply`; more may be added) and `steps` (`address`, `connect`, `login`, `reply`, each with `ok` and `detail`) for where it stopped. 10 tests a minute per workspace (`429 rate_limit_exceeded`); don't send an `Idempotency-Key`.

**Forward calls to a person's phone.** `PUT /voice/numbers/:number/forwarding` (live key, `calls:write`; MCP `set_number_forwarding`, CLI `sendly voice numbers forwarding set`) with `forwardTo` (a US or Canadian phone, not a Sendly number) and optional `ringTimeoutSecs` (10 to 60, default 25), `callerId` (`caller` or `number`), `voicemail` (`{enabled, greeting}`, on by default) and `missedCallText` (`{enabled, body}`, off by default, body up to 320 characters). Saving replaces the settings and switches the number to `voiceMode: "forward"` at once, so real calls ring that phone: confirm it with the user first. `GET` reads the settings (`calls:read`) and `DELETE` stops forwarding, returning the number to `ring_dashboard`. The missed-call text is sent only when the number may text and the caller has not opted out, at normal SMS credits; the call's `forwarding` shows `outcome`, `voicemailTaken` and `missedCallText` (`status`, `reason`). Events `call.forwarded`, `call.missed` and `call.voicemail` fire. Until it is switched on for the workspace every route returns `404 forwarding_not_enabled`.

**2. Register the from number's emergency address.** Use the street address where the number is actually used; ask the user for it and never invent one.

```bash
curl -X POST https://sendly.live/api/v1/voice/numbers/%2B15125550188/emergency-address \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "street": "500 Example Ave",
    "unit": "Suite 2",
    "city": "Austin",
    "state": "TX",
    "zip": "78701"
  }'
```

`:number` is the number's id or its E.164 number with the `+` encoded as `%2B`. `country` is `US` (default) or `CA`; `state` is the two-letter code. Returns the number with `emergencyAddress.status` set to `"provisioning"`, which already allows calls and normally becomes `"active"` within about ten minutes, or to `"active"` straight away when the registration completes at once. The first registration may add $1.50 a month to the number's price (only numbers that have a monthly price are charged); registering again replaces the address without adding the charge again. `422 invalid_address` means the address could not be verified: show `suggested` to the user and register it only once they confirm.

**3. Switch voice on for the number and choose who answers calls to it.**

```bash
curl -X PATCH https://sendly.live/api/v1/voice/numbers/%2B15125550188 \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{ "voiceMode": "agent", "agentId": "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b" }'
```

Returns the number with `voiceEnabled: true` and `voiceMode: "agent"`: from now on real callers to the number reach the agent. Without `voiceEnabled`, `"voiceMode": "ring_dashboard"` or `"agent"` on their own switch voice on, and `"voiceMode": "none"` on its own switches it off. `{"voiceMode": "ring_dashboard"}` rings the team in the dashboard instead (the number can still place agent calls), and `{"voiceEnabled": false}` switches voice off. Agent mode needs an enabled agent in the workspace (`400 agent_required`, `404 agent_not_found`, `409 agent_disabled`). Switching voice on can fail with `503 voice_attach_failed` (retry shortly) or `503 voice_unavailable`.

### Find a number you can call from

```bash
curl https://sendly.live/api/v1/voice/numbers \
  -H "Authorization: Bearer $SENDLY_API_KEY"
```

Returns `{ "data": [VoiceNumber, …] }`, the default number first. Each number carries `voiceEnabled`, `voiceMode` (`none` | `ring_dashboard` | `agent`), `agentId`, `emergencyAddress` (null until one is registered, otherwise `{ "status", "address" }`) and `ratePerMinute` in credits (`{ "inbound", "outbound", "agent" }`). Pick one with `voiceEnabled: true` and an emergency address whose status is `provisioning` or `active`. Only US and Canadian local numbers can place calls; toll-free numbers receive calls only. If the workspace has exactly one voice-enabled number that can place calls you can omit `from`; with more than one number that can place calls, `from` is required (`400 from_number_required`).

### Place a call

```bash
curl -X POST https://sendly.live/api/v1/calls \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "to": "+15125550123",
    "agentId": "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b",
    "from": "+15125550188",
    "context": "You are calling Jordan to confirm the 3pm appointment on Tuesday.",
    "metadata": { "crmId": "lead_8812" }
  }'
```

**Required:** `to` (E.164, US or CA), `agentId` (an enabled agent in the workspace).
**Optional:** `from` (a voice-enabled number in the workspace), `context` (string, max 2000 chars, appended to the agent's instructions for this call only, never echoed back), `metadata` (up to 20 string pairs; keys 1 to 40 chars matching `^[A-Za-z0-9_.:-]+$`, values up to 500 chars; echoed on every read and in every `call.*` webhook).

**Response (201):**
```json
{
  "id": "6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f",
  "object": "call",
  "kind": "pstn",
  "channel": "phone",
  "direction": "outbound",
  "status": "ringing",
  "handledBy": "agent",
  "agentId": "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b",
  "from": "+15125550188",
  "to": "+15125550123",
  "callerName": "Front desk",
  "calleeName": "+15125550123",
  "startedAt": "2026-09-12T14:03:11.000Z",
  "answeredAt": null,
  "endedAt": null,
  "durationSecs": 0,
  "creditsCharged": 0,
  "billing": "metered",
  "hangupClass": null,
  "endReason": null,
  "sipCode": null,
  "recordingStatus": null,
  "metadata": { "crmId": "lead_8812" }
}
```

The SDKs send an `Idempotency-Key` on every POST automatically; with curl, send your own so a retried request does not place a second call.

### Watch the call

```bash
curl https://sendly.live/api/v1/calls/6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f \
  -H "Authorization: Bearer $SENDLY_API_KEY"
```

`status` moves `ringing` → `active` (when answered; `answeredAt` is set) → one terminal value: `completed`, `no_answer`, `busy`, `cancelled`, `declined`, `failed`. Once terminal, `endedAt`, `durationSecs`, `creditsCharged` are final, `billing` becomes `settled`, and `hangupClass` says why it ended (`normal`, `callee_hung_up` or `agent_caller_left` when the other party hung up, `agent_agent_hangup` when the agent decided the conversation was over, `ring_timeout`, `callee_busy`, `credits_exhausted`, `max_duration` at the 60 minute ceiling, `transferred` when the agent connected the caller to its transfer number, `voicemail` when an outbound agent call reached voicemail and left a message, `voicemail_unavailable` when the mailbox could not take one, and so on; anything unrecognised reads `ended`).

`endReason` says how the call ended on the phone network (`completed`, `busy`, `declined`, `no_answer`, `unavailable`, `invalid_number`, `blocked`, `rejected`, `network_error`, `cancelled`, `not_placed` or `ended`; `null` while live), and `sipCode` is the network's final response code when an outgoing call was not answered (486 busy, 480 unavailable, 608 refused as suspected spam). Many `blocked` calls, or a falling answer rate, mean a number is likely labelled as spam: slow down, spread calls across more numbers, and watch the `number.health_changed` webhook (preview, behind the `number_health` flag), which reports each calling number as `healthy`, `at_risk` or `likely_flagged`.

Agent-handled calls also return `transcript`: an array of `{ "speaker": "caller" | "agent", "text": "…", "atMs": 12345 }` (empty until someone speaks). `agent` is the agent and `caller` is the other party, on calls you place as well as calls you receive. It is only on the retrieve route, never on the list.

Poll every few seconds, or subscribe a webhook to `call.started` (fires when answered) and `call.completed` (fires at the end, with the final `hangup_class`, `duration_secs`, `credits_charged`, `billing` and your `metadata`). Webhook objects are snake_case twins of the REST object.

### List calls

```bash
curl "https://sendly.live/api/v1/calls?status=completed&agentId=3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b&limit=20" \
  -H "Authorization: Bearer $SENDLY_API_KEY"
```

Filters: `limit` (1 to 100, default 50), `offset`, `status`, `direction`, `kind` (`pstn` | `internal`), `agentId`, `agentKind` (`sendly` | `custom_llm` | `sip` | `websocket`; calls from before agent kinds existed count as `sendly`), `to`, `from` (E.164, exact). Newest first. Every call carries `agentKind` (`null` when no agent handled it), `agentFallback` and `transfer` (`null`, or `{to, status, failureReason}`).

**Response:** `{ "data": [Call, …], "pagination": { "total": 132, "limit": 20, "offset": 0, "hasMore": true } }`

### Hang up

```bash
curl -X POST https://sendly.live/api/v1/calls/6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f/hangup \
  -H "Authorization: Bearer $SENDLY_API_KEY"
```

Returns the Call: a ringing call becomes `cancelled` (`hangupClass: "caller_cancelled"`), an active one `completed` (`normal`). Hanging up an already ended call returns it unchanged (200, idempotent).

### Transfer a caller

```bash
curl -X POST https://sendly.live/api/v1/calls/6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f/transfer \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": "+15125550142"}'
```

Hands the caller on an incoming phone call in progress to another number, whatever kind of agent is on the call. Leave `to` out to use the agent's `tools.transferTo`; any other US or Canadian number needs calling out switched on for the workspace (`403 outbound_not_enabled` otherwise), and the workspace needs credits left (`402 insufficient_credits`). Returns `202` with the Call and `transfer: {to, status: "pending", failureReason: null}`. Poll `GET /calls/:id`: `transfer.status` becomes `completed` (the call ends with `hangupClass: "transferred"`) or `failed` with `failureReason` `busy` | `no_answer` | `declined` | `unavailable` | `unknown`, and the caller stays on the call. Refusals: `400 transfer_to_required` (no `to` and no transfer number on the agent), `400 invalid_request` (`to` malformed, outside the US and Canada, premium-rate, the dialled number or a number the agent answers), `409 call_not_active`, `409 call_not_transferable` (not an incoming phone call), `409 transfer_in_progress` (one is under way, or 3 attempts used).

### Click-to-call: a person takes the call

```bash
curl -X POST https://sendly.live/api/v1/calls \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": "+15125550142", "connect": {"type": "phone", "number": "+15125550199"}}'
```

Send `connect` instead of `agentId` when a person, not an AI agent, should take the call. `connect.type` `phone` rings `connect.number` (the person's own phone; confirm it with them, never guess it) first, then dials `to` once they pick up; `browser` returns `join: {token, url, expiresAt}` for the Sendly calling client in their own web app (ten minutes; `POST /calls/:id/token` issues a new one for a browser that hasn't joined yet). `consent` is optional; `agentId`, `context`, `announceRecording` and `silenceTimeoutSecs` are refused. Calling hours (for `to`, and for `connect.number` in its own local time), the do-not-call list, lines and daily minutes apply, a browser call is charged at the outbound phone rate (2 credits a minute), and a `phone` call uses two lines, so it costs twice that (4 credits a minute) from the moment `to` answers and counts as two lines and twice its minutes toward the daily limit, and the Call has `handledBy: "dashboard"` and `connect: {type, number, answeredAt}`. Behind its own switch: `404 human_calls_not_enabled` until Sendly turns it on for the workspace. Token refusals: `409 call_not_joinable` (not a browser call), `409 call_ended`.

### Schedule a click-to-call call

```bash
curl -X POST https://sendly.live/api/v1/calls \
  -H "Authorization: Bearer $SENDLY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": "+15125550142", "connect": {"type": "phone", "number": "+15125550199"}, "scheduledAt": "2026-12-02T15:00:00Z", "remindBySms": true}'
```

Add `scheduledAt` (ISO 8601 with a time zone, 2 minutes to 30 days ahead; `connect.type` `phone` only) to ring the person's phone later instead of now. Both numbers must be inside calling hours at that time (`422 outside_calling_hours` with `retryAt` otherwise). Returns `201` with `status: "scheduled"`, `scheduledAt` and `join: null`; nothing is dialled and no line is held until then. At that time every check runs again; a failing one ends the call without ringing, `failed` (`outside_calling_hours`, `insufficient_credits`, `lines_busy`, `daily_call_limit`, `setup_failed`) or `cancelled` (`do_not_call`, `calls_not_enabled`, `account_suspended`, `key_revoked`, `member_removed`, `permission_removed`), and it is never moved to a later time. Billing is the same as any ring-my-phone-first call. `remindBySms: true` texts their phone a reminder from `from` if nobody picks up. `POST /calls/:id/cancel` cancels it (`cancelled`, `hangupClass: "schedule_cancelled"`; again returns it unchanged), `PATCH /calls/:id` with only `{"scheduledAt": "..."}` moves it, and both answer `409 call_not_scheduled` once it has rung or ended. `GET /calls?status=scheduled` lists those waiting. Webhooks: `call.scheduled` (scheduled or moved, with `scheduled_at`) and `call.schedule_cancelled` (ended before ringing, `hangup_class` says why).

### Fetch the recording

```bash
curl https://sendly.live/api/v1/calls/6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f/recording \
  -H "Authorization: Bearer $SENDLY_API_KEY"
```

**Response:**
```json
{
  "callId": "6f1c2d3e-4a5b-4c6d-8e9f-0a1b2c3d4e5f",
  "status": "ready",
  "url": "https://…signed…",
  "expiresAt": "2026-09-12T14:10:00.000Z",
  "contentType": "audio/ogg"
}
```

`status` is `none` (recording off, or the call never connected), `recording`, `ready` or `failed`. `url` and `expiresAt` are non-null only when `ready`; the URL is signed and valid for 5 minutes, so download immediately rather than storing the link. Recordings are Ogg/Opus. Agent-handled calls are stereo: the agent on the left channel and the other party on the right (agent recordings made before 06:53 UTC on 15 September 2026 carry the same mix on both channels). A call between two people is one mix on both channels. Recording is switched on per workspace in the dashboard under Calls → Voice settings. The `call.recording.ready` webhook fires when it can be fetched.

### Call notes and handover to a person (preview)

Both are switched on per workspace by Sendly support. Until then the notes endpoints return `404 call_summaries_not_enabled` and sending `handover` on an agent returns `403 handover_not_enabled`.

Call notes: `PATCH /voice/call-summaries` with `{"enabled": true}` (live key with `calls:write`, owner or admin) turns them on; `GET /voice/call-summaries` reads the setting. After each answered agent call, `GET /calls/:id/summary` returns `{object: "call_summary", callId, status, summary, callerIntent, outcome, nextSteps, sentiment, followUpAt, failureReason, completedAt}`. `status` is `pending`, `ready`, `skipped` (too short, or a person answered), `failed` or `none`; the text fields are set only when `ready`. `sentiment` is `positive`, `neutral`, `negative` or `mixed`. `GET /calls/:id` also carries `summary` while notes are on. The `call.summarized` webhook fires when notes are ready. Notes are free. Calls answered by a person in the dashboard have no transcript and get no notes.

Handover: set `handover: {enabled, number, whenToHandOver}` on a `sendly` agent (`number` is a US or Canadian E.164 number the agent does not answer; `whenToHandOver` up to 1000 characters; `null` removes it). On an inbound phone call the agent puts the caller on hold, rings the number from the business number, briefs the person and connects them when they press 1 or say yes. If they decline, reach voicemail or don't answer within 25 seconds, the agent returns to the caller and offers a call back (takes a message) or a text. At most 2 handovers per call. `GET /calls/:id` then carries `handover: {to, status, reason, briefing, failureReason, acceptedBy, startedAt, connectedAt}`, the call ends with `hangupClass: "transferred"`, and `call.transferred` fires. `tools.transferTo` keeps working as before.

## Node.js SDK

```typescript
import Sendly from "@sendly/node";
const sendly = new Sendly(process.env.SENDLY_API_KEY!);

const call = await sendly.calls.create({
  to: "+15125550123",
  agentId: "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b",
  from: "+15125550188",
  context: "Confirm Tuesday's 3pm appointment.",
  metadata: { crmId: "lead_8812" },
});

const live = await sendly.calls.get(call.id);            // status, hangupClass, transcript
await sendly.calls.transfer(inboundCallId, { to: "+15125550142" }); // incoming calls only; 202, then watch live.transfer
const { data, pagination } = await sendly.calls.list({ status: "completed", limit: 20 });
await sendly.calls.hangup(call.id);
const rec = await sendly.calls.recording(call.id);       // rec.url is null until rec.status === "ready"
```

Setting up a number and an agent:

```typescript
const agent = await sendly.voice.agents.create({
  name: "Front desk",
  voice: "ashley",
  instructions: "Confirm, move or cancel appointments. Take a message for anything else.",
});

await sendly.voice.numbers.registerEmergencyAddress("+15125550188", {
  street: "500 Example Ave",
  city: "Austin",
  state: "TX",
  zip: "78701",
});

await sendly.voice.numbers.update("+15125550188", { voiceMode: "agent", agentId: agent.id });

const { data: numbers } = await sendly.voice.numbers.list();
const { data: voices } = await sendly.voice.voices.list();
```

## Python SDK

```python
import os

from sendly import Sendly

client = Sendly(os.environ["SENDLY_API_KEY"])

call = client.calls.create(
    "+15125550123",
    "3c4d5e6f-7081-4293-a4b5-c6d7e8f90a1b",
    from_="+15125550188",
    context="Confirm Tuesday's 3pm appointment.",
    metadata={"crmId": "lead_8812"},
)

live = client.calls.get(call.id)                       # live.status, live.hangup_class, live.transcript
page = client.calls.list(status="completed", limit=20)  # page.data, page.pagination.has_more
client.calls.hangup(call.id)
rec = client.calls.recording(call.id)                   # rec.url is None until rec.status == "ready"
```

Setting up a number and an agent:

```python
agent = client.voice.agents.create(
    "Front desk",
    voice="ashley",
    instructions="Confirm, move or cancel appointments. Take a message for anything else.",
)

client.voice.numbers.register_emergency_address(
    "+15125550188",
    street="500 Example Ave",
    city="Austin",
    state="TX",
    zip="78701",
)

client.voice.numbers.update("+15125550188", voice_mode="agent", agent_id=agent.id)
```

## Before-call checklist

1. `GET /voice/numbers`: is there a number with `voiceEnabled: true` and an `emergencyAddress` (status `provisioning` or `active`)? If several are voice-enabled, pick a `from`. If none, set one up first (see Set up a number and an agent).
2. Does the workspace have at least 10 credits? (`GET /account` balance, or the `sendly credits` CLI command.)
3. Is the agent enabled? `GET /voice/agents/:id` shows `enabled`; a disabled agent returns `409 agent_disabled`, and `PATCH /voice/agents/:id` with `{"enabled": true}` switches it on.
4. Is `to` a US or Canadian E.164 number, and not your own `from` number?

## Error handling

### Placing and managing calls

Refusals are checked in roughly this order; fix the first one you hit.

| Error | Status | Meaning | Action |
|---|---|---|---|
| `voice_not_enabled` | 404 | Voice is not enabled for this workspace | Ask Sendly to enable it |
| `live_key_required` | 403 | Test key on a write | Use a live `sk_live_*` key |
| `insufficient_permissions` | 403 | Key lacks `calls:write` (or `calls:read`) | Issue a key with the scope |
| `forbidden` | 403 | Viewer role in a team workspace tried to place or end a call | Use a member, admin or owner key |
| `voice_unavailable` | 503 | Dialling is not available right now | Retry later; tell the account owner |
| `agents_unavailable` | 503 | Agents are at capacity: the platform's limit on agent calls at once is reached, or the platform-wide monthly allowance for AI agents is used up. Numbers set to answer with an agent ring the dashboard instead meanwhile | Retry in a few minutes; if it persists it won't clear until the allowance resets on the 1st of the month (UTC), so tell the account owner instead of retrying |
| `outbound_calls_not_enabled` | 404 | Calling out is off for the workspace (off by default) | Ask Sendly to turn calling out on |
| `invalid_number` | 400 | `to` is not a valid number (911 and short service codes included), or equals `from` | Send E.164 with the country code |
| `destination_not_supported` | 400 | Not a US or Canadian number | Only +1 US/CA destinations are supported |
| `agent_required` | 400 | No `agentId` | Pass the id of an enabled agent |
| `invalid_metadata` / `invalid_request` | 400 | Metadata shape, `context` over 2000 chars, body not an object, `channel` other than `phone` | Fix the field the `message` names |
| `agent_not_found` | 404 | No such agent in the workspace | Check the id with `GET /voice/agents` |
| `agent_disabled` | 409 | Agent exists but is switched off | `PATCH /voice/agents/:id` with `{"enabled": true}` |
| `number_not_found` | 404 | `from` is not a voice-enabled number in the workspace | Pick a number from `GET /voice/numbers` |
| `no_voice_number` | 409 | No voice-enabled number in the workspace | Switch voice on with `PATCH /voice/numbers/:number` |
| `from_number_required` | 400 | More than one number that can place calls, no `from` | Pass `from` |
| `from_number_not_supported` | 400 | The `from` number (named or picked for you) is toll-free or outside the US and Canada | Call from a US or Canadian local number |
| `e911_required` | 428 | No emergency address on the `from` number | `POST /voice/numbers/:number/emergency-address` |
| `insufficient_credits` | 402 | Below one minute at 10 credits (`creditsNeeded`, `currentBalance` included) | Top up credits |
| `lines_busy` | 409 | All the workspace's lines are in use | Retry with backoff |
| `daily_call_limit` | 429 | Today's calling limit reached; `limit` `from_number` when calling guardrails cap the `from` number's calls for the UTC day | Try again tomorrow, or after `retryAt`; or call from another number |
| `rate_limit_exceeded` | 429 | More than 10 creates a minute, the key limit, or calling guardrails (`limit` `calls_per_second` or `concurrent_dials`) | Slow down; wait `retryAfter` seconds, honour `X-RateLimit-*` |
| `agent_kind_unsupported` | 409 | The agent's `kind` is `sip` or `websocket`, which answer incoming calls only | Place the call with a `sendly` or `custom_llm` agent |
| `call_not_found` | 404 | Not this workspace's call (get, hangup, transfer, recording) | Check the id |
| `transfer_to_required` | 400 | Transfer without `to`, and the agent has no transfer number | Pass `to`, or set `tools.transferTo` on the agent |
| `outbound_not_enabled` | 403 | Transfer `to` a number other than the agent's transfer number while calling out is off | Transfer to the agent's number, or ask Sendly to turn calling out on |
| `call_not_active` / `call_not_transferable` | 409 | The call is not in progress, or is not an incoming phone call | Only transfer a live incoming phone call |
| `transfer_in_progress` | 409 | A transfer is already under way, or the call has had 3 attempts | Watch `transfer.status` on `GET /calls/:id` |
| `human_calls_not_enabled` | 404 | `connect` sent, and click-to-call is off for the workspace | Ask Sendly to turn it on, or place an agent call |
| `call_not_joinable` / `call_ended` | 409 | Join token asked for a call not placed with `connect.type` `browser`, or one that has ended | Only browser click-to-call calls that are still live take a new token |
| `call_not_scheduled` | 409 | Cancel or move asked for a call that has already rung or ended | End a live call with `POST /calls/:id/hangup` |
| `voice_internal_error` | 500 | Something went wrong on the platform | Retry once; report if it persists |

### Setting up numbers and agents

| Error | Status | Meaning | Action |
|---|---|---|---|
| `forbidden` | 403 | The key's role in a team workspace is not owner or admin | Use an owner or admin key |
| `invalid_request` | 400 | A field has the wrong type or breaks a limit; the `message` names it | Fix that field |
| `invalid_voice_mode` | 400 | `voiceMode` is not `none`, `ring_dashboard` or `agent` | Use one of the three |
| `agent_required` | 400 | Agent mode with no `agentId` on the request or the number | Pass the id of an enabled agent |
| `invalid_address` | 400 | A required address field is missing or malformed, or the country is not US or CA | Send `street`, `city`, a two-letter `state` and a valid `zip` |
| `e911_not_applicable` | 400 | The number is outside the US and Canada, or is toll-free | Only US and Canadian local numbers take an emergency address |
| `number_not_found` | 404 | `:number` is not an active number in the workspace | Pick one from `GET /voice/numbers` |
| `agent_not_found` | 404 | No such agent in the workspace | Check the id with `GET /voice/agents` |
| `agent_disabled` | 409 | Pointing a number at a switched-off agent | Switch the agent on first |
| `invalid_request` | 400 | Pointing a number at an agent whose `tools.transferTo` is that same number ("That agent transfers callers to this number, so a transfer would ring the agent again. Change the agent's transfer number first.") | Change the agent's transfer number first |
| `agent_limit` | 409 | The workspace already has 20 agents | Reuse or delete one |
| `byo_agents_not_enabled` | 403 | `kind` is `custom_llm`, `sip` or `websocket` (or a `connection` or `rotateSigningSecret` was sent) and the workspace's bring-your-own-agent feature is off | Ask Sendly support to switch it on |
| `invalid_request` | 400 | `connection.<field>: …`: the connection is missing for that `kind`, or breaks a rule (not `https`/`wss`/`sip`, an IP address, a host that isn't public, a header that can't be set); or `rotateSigningSecret` on a `sendly` agent | Fix the field the `message` names |
| `agent_in_use` | 409 | Deleting or switching off (`{"enabled": false}`) an agent that answers numbers; `numbers` lists them | Point each number elsewhere with `PATCH /voice/numbers/:number`, then try again |
| `invalid_address` | 422 | The address could not be verified; `suggested` holds a corrected one | Confirm `suggested` with the user, then register it |
| `voice_attach_failed` | 503 | Voice could not be switched on for the number | Retry shortly |
| `carrier_refused` | 503 | The emergency address registration was refused | Retry shortly; contact support if the message says the number could not be found for emergency registration |
| `voice_unavailable` | 503 | Voice cannot be switched on for numbers right now | Retry later |

## Full reference

- Voice docs: https://sendly.live/docs/voice
- Voice API reference: https://sendly.live/docs/voice/api
- Enable voice on a number: https://sendly.live/docs/voice/enable-number
- AI receptionist how-to: https://sendly.live/docs/voice/receptionist
- Emergency address how-to: https://sendly.live/docs/voice/emergency-address
- Place a call how-to: https://sendly.live/docs/voice/place-call
- Recordings how-to: https://sendly.live/docs/voice/recordings
