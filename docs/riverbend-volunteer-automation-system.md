# Riverbend Food Alliance — Volunteer Scheduling & Messaging Automation

Lightweight, low-cost automation that replaces manual volunteer texting with a rules-driven pipeline: Airtable as the system of record, Make.com as the orchestrator, Claude as the decision layer, Twilio as the SMS channel. No custom backend, no servers to maintain.

```mermaid
flowchart TD
    A["Volunteer<br/>Google Form"] -->|"new signup"| B[("Airtable<br/>Volunteers / Shifts / Signups / Message Logs")]

    B --> C{"Make.com trigger"}
    C -->|"new Signup record"| D["Validate required fields"]
    C -->|"hourly: shift starts in ~24h"| D
    C -->|"daily: shift ended"| H["Mark Shift + Signup Completed<br/>(no Claude call — pure data hygiene)"]
    H --> B

    D -->|"fields OK, not overridden"| E["Claude API<br/>decision engine<br/>(strict JSON output)"]
    D -->|"missing data"| G

    E -->|"action + message + sms_required"| F{"sms_required?"}
    F -->|"true"| I["Twilio<br/>Send SMS"]
    F -->|"false"| B

    I -->|"To: Volunteer.Phone from Airtable"| J["Volunteer's phone"]
    I --> B
    I -->|"delivery failed"| G

    G["Slack #volunteer-ops<br/>+ Airtable 'Needs Attention' view"] --> K["Staff"]
    K -->|"Manual Override checkbox"| B
```

**Read order:** volunteer signs up on the same Google Form used today → Make writes a Signup record to Airtable → a trigger (new record, or an hourly 24-hour-before scan) fires → Make validates the record has what it needs → Claude decides *what to say and whether to send it* → Make sends the SMS via Twilio using the phone number **it already has from Airtable** (never from Claude) → every outcome is logged back to Airtable → anything that fails or is missing data lands in a Slack channel and an Airtable view a staff member checks once a day. Staff can disable automation for any single volunteer with one checkbox, or kill the whole pipeline by turning off the Make scenario.

---

## 1. Architecture Diagram

| Component | Role | Why this tool |
|---|---|---|
| **Google Forms** | Volunteer-facing signup — unchanged from today | Zero retraining for volunteers; they already have the link |
| **Airtable** | Source of truth for volunteers, shifts, signups, and message history | Relational-enough, staff can view/edit directly, native forms/views for the "needs attention" workflow |
| **Make.com** | Orchestration — owns *timing* (when to check, when to call Claude, when to send) | Cheaper per-operation than Zapier at this volume (see §7); native Airtable/Twilio/HTTP modules |
| **Claude (Haiku 4.5)** | Decision layer — decides *what* to say and *whether* it's eligible to send | Cheap, fast, sufficient for a bounded rule-following task; never touches PII beyond a first name |
| **Twilio** | SMS delivery | Standard programmable SMS; phone number supplied by Airtable, not by Claude |
| **Slack** (optional) | Failure/escalation channel for staff | Free tier is sufficient; keeps humans in the loop without doing the texting themselves |

**Design principle:** Claude is a stateless decision function, not the system of record and not the scheduler. It receives one record, returns one strictly-typed JSON decision, and never sees a phone number. Every side effect (send SMS, update status) is executed by Make using data pulled directly from Airtable. This bounds the blast radius of any single bad output to "wrong message text," never "wrong recipient" or "wrong send time."

---

## 2. Data Model (Airtable Schema)

One base, four tables. Field types are Airtable field types.

### `Volunteers`
| Field | Type | Notes |
|---|---|---|
| Name | Single line text (primary) | |
| Phone | Phone number | Store E.164 (`+15551234567`) |
| Email | Email | |
| Opt-In SMS | Checkbox | TCPA consent — automation checks this before every send |
| Status | Single select: `Active`, `Inactive`, `Do Not Contact` | |
| Notes | Long text | Staff-only |
| Created At | Created time | Auto |

### `Shifts`
| Field | Type | Notes |
|---|---|---|
| Shift Name | Single line text (primary) | e.g. "Sat AM Produce Sort" |
| Location | Single line text | |
| Start DateTime | Date (with time) | |
| End DateTime | Date (with time) | |
| Capacity | Number | |
| Role Needed | Single select: `Sorter`, `Driver`, `Greeter`, … | |
| Status | Single select: `Open`, `Full`, `Completed`, `Cancelled` | |
| Signups | Link to `Signups` | Reverse link, auto-populated |

### `Signups`
| Field | Type | Notes |
|---|---|---|
| Signup ID | Autonumber (primary) | |
| Volunteer | Link to `Volunteers` | |
| Shift | Link to `Shifts` | |
| Signup Time | Created time | |
| Status | Single select: `Pending`, `Confirmed`, `Reminded`, `Completed`, `No-Show`, `Cancelled` | |
| Manual Override | Checkbox | **Staff kill-switch** — automation skips this record entirely while checked |
| Confirmation Sent At | Date (with time) | Empty until sent; used for idempotency |
| Reminder Sent At | Date (with time) | Empty until sent; used for idempotency |

### `Message Logs`
| Field | Type | Notes |
|---|---|---|
| Log ID | Autonumber (primary) | |
| Signup | Link to `Signups` | |
| Timestamp | Created time | |
| Action | Single select: `confirm_signup`, `send_reminder`, `no_action_needed` | Mirrors Claude's output enum |
| Message Sent | Long text | Exact SMS body |
| SMS Required | Checkbox | Mirrors Claude's output |
| Delivery Status | Single select: `Sent`, `Failed`, `Skipped`, `Manual Override` | |
| Twilio SID | Single line text | For delivery-status lookups |
| Claude Raw Output | Long text | Full JSON response, for audit/debugging |
| Error | Long text | Populated only on failure |

Two Airtable **views** carry the operational weight: a *Needs Attention* filtered view (`Status = Needs Info` OR any `Message Logs.Delivery Status = Failed`) is the one thing staff check daily; a *Today's Shifts* view gives a live roster without needing the automation at all.

---

## 3. Claude Decision Engine

Claude receives one record per call and returns one decision. It never receives a phone number, never picks the send time, and never writes to Airtable directly — Make does all of that using Claude's output plus data it already pulled.

### Input format

```json
{
  "trigger_type": "new_signup",
  "signup_id": "recSIGNUP123",
  "shift_id": "recSHIFT456",
  "shift_name": "Sat AM Produce Sort",
  "shift_start": "2026-07-18T09:00:00-05:00",
  "shift_status": "Open",
  "volunteer_first_name": "Jordan",
  "volunteer_opt_in_sms": true,
  "signup_status": "Pending",
  "manual_override": false,
  "current_time": "2026-07-13T14:00:00-05:00"
}
```

`trigger_type` is one of `new_signup`, `reminder_check`, `shift_completed`. No phone number, email, or last name is ever included — the message only needs a first name, and Twilio's `To` field is filled by Make from Airtable, not by Claude.

### Output format (strict JSON, enforced by schema)

```json
{
  "shift_id": "recSHIFT456",
  "action": "confirm_signup",
  "message": "Hi Jordan! You're confirmed for Sat AM Produce Sort on 7/18 at 9:00 AM. Reply STOP to opt out.",
  "sms_required": true
}
```

Enforce this with **Structured Outputs**, not prompt instructions alone — pass it as `output_config.format` on the Messages API call:

```json
{
  "type": "object",
  "properties": {
    "shift_id": { "type": "string" },
    "action": { "type": "string", "enum": ["confirm_signup", "send_reminder", "no_action_needed"] },
    "message": { "type": "string", "maxLength": 300 },
    "sms_required": { "type": "boolean" }
  },
  "required": ["shift_id", "action", "message", "sms_required"],
  "additionalProperties": false
}
```

(Equivalently, define a single forced tool with `strict: true` and `tool_choice: {"type": "tool", "name": "emit_decision"}` — either approach guarantees the response validates against the schema instead of relying on Claude to *choose* to reply in JSON. Most no-code Claude/Anthropic modules in Make or Zapier expose one of these two; use whichever the module supports, or a raw HTTP action if neither is exposed.)

### Decision rules (fixed, not left to model judgment)

| `trigger_type` | Condition | `action` | `sms_required` |
|---|---|---|---|
| `new_signup` | `opt_in_sms=true` AND `manual_override=false` | `confirm_signup` | `true` |
| `new_signup` | `opt_in_sms=false` OR `manual_override=true` | `no_action_needed` | `false` |
| `reminder_check` | `signup_status=Confirmed`, shift starts within ~24h, `opt_in_sms=true`, `manual_override=false` | `send_reminder` | `true` |
| `reminder_check` | already reminded, cancelled, opted out, or overridden | `no_action_needed` | `false` |
| `shift_completed` | always | `no_action_needed` | `false` |

The system prompt states this table directly — Claude's job is to *apply* it and phrase a short, friendly message from the fields it was given, not to exercise open-ended judgment about whether someone should be messaged.

### Guardrails against hallucination

1. **Schema-enforced output** — Claude cannot return prose, a missing field, or an out-of-enum `action`; malformed responses simply don't happen at the API level.
2. **No PII in, no PII out** — Claude never sees a phone number, so it cannot invent or mistarget one. The `To` field for Twilio comes from Airtable via Make, never from Claude's response.
3. **Passthrough validation** — Make checks the returned `shift_id` matches the `shift_id` it sent. A mismatch is treated as a failure and routed to manual review (§6), not trusted.
4. **Message length cap** — `message` is capped at 300 characters (~2 SMS segments) in the schema itself, bounding both cost and the chance of a rambling or off-task response.
5. **Claude decides *what*, never *when*** — Make's schedule alone decides when the 24-hour reminder check runs. Claude cannot self-initiate a send.
6. **Explicit "don't guess" instruction** — the system prompt states: *if any required field is missing or inconsistent, return `no_action_needed` rather than inferring a value.*

### Model

**Claude Haiku 4.5** (`claude-haiku-4-5`). This is a bounded classification-plus-templated-message task with a fixed rule table — exactly the profile Haiku is built for, and it keeps the per-call cost negligible (see §7). Sonnet 5 is a drop-in upgrade path if message tone ever needs to get more nuanced; at this call volume the cost difference is still under a few dollars a month either way.

---

## 4. Automation Logic

| Trigger | Fires when | Calls Claude? | Result |
|---|---|---|---|
| **New signup** | Volunteer submits the Google Form → new `Signups` record created | Yes (`trigger_type=new_signup`) | Confirmation SMS, if eligible |
| **24h-before-shift** | Hourly schedule finds `Shifts` starting in the next 23–25 hours with a `Confirmed`, un-reminded `Signup` | Yes (`trigger_type=reminder_check`) | Reminder SMS, if eligible |
| **Shift completed** | Daily schedule finds `Shifts` whose `End DateTime` has passed | **No** — pure data hygiene | Status update only, no SMS |

### Scenario A — New Signup → Confirmation

1. Trigger: new row in the Google Sheet backing the Form (or new record if switched to an Airtable form later).
2. Airtable — Find or Create `Volunteer` record, matched on phone number.
3. Airtable — Create `Signup` record (link Volunteer + Shift, `Status = Pending`).
4. HTTP/Claude module — call the Messages API with the `new_signup` payload and forced JSON schema.
5. Filter — continue only if the HTTP call returned 200 and the JSON validates against the schema and `shift_id` matches.
6. Router:
   - `sms_required=true` and `action=confirm_signup` → Twilio "Send SMS" (`To` = the Volunteer's `Phone` field looked up in step 2, `Body` = Claude's `message`).
   - otherwise → skip Twilio, continue to logging.
7. Airtable — Create `Message Logs` record.
8. Airtable — Update `Signup` (`Status=Confirmed`, `Confirmation Sent At=now`).
9. Optional: Slack post to `#volunteer-ops`, failures only (not a success log — staff don't need a ping for things that worked).

### Scenario B — 24-Hour Reminder (scheduled, hourly)

1. Trigger: Make scheduler, every hour.
2. Airtable — Search `Shifts` where `Start DateTime` falls 23–25 hours out and `Status=Open`.
3. For each matching shift, search linked `Signups` where `Status=Confirmed`, `Manual Override=false`, `Reminder Sent At` is empty.
4. Claude call per signup (`trigger_type=reminder_check`).
5. Router: `sms_required=true` → Twilio send; else skip.
6. Airtable — Create `Message Logs` record; update `Signup` (`Status=Reminded`, `Reminder Sent At=now`).

The hourly cadence with a 23–25h window plus the `Reminder Sent At` empty-check is the idempotency guard — even if the hourly job's window overlaps itself, a signup only gets reminded once.

### Scenario C — Shift Housekeeping (scheduled, daily)

1. Trigger: Make scheduler, once daily.
2. Airtable — find `Shifts` where `End DateTime < now` and `Status=Open`.
3. Airtable — update `Shift.Status=Completed`, and all linked `Signups.Status=Completed`.

No Claude call here — the outcome (`no_action_needed`) is fixed regardless of input, so it's cheaper and simpler to encode it directly as Airtable logic than to pay for a round trip that can only ever return one answer.

---

## 5. SMS Layer (Twilio)

- **How the message is sent:** Make's native Twilio "Send SMS" action, triggered only when the Router step evaluates `sms_required=true`. No custom code.
- **Where the phone number comes from:** the linked `Volunteer.Phone` field on the `Signup` record, resolved by Make/Airtable — **never from Claude's output**. Claude's JSON has no phone field; this is a deliberate boundary, not an oversight, so a bad model output can produce a wrong *message*, never a wrong *recipient*.
- **What field is used from Claude's output:**
  - `message` → Twilio `Body`
  - `sms_required` → gates whether the Twilio step runs at all
  - `action` → written to `Message Logs.Action` and used to pick which `Signup` status fields to update
- **Compliance:** send only if `Volunteer.Opt-In SMS = true` — enforced both in Claude's rule table and as a second, independent Filter step directly in front of the Twilio action (belt-and-suspenders: a Claude bug can't bypass the Make-side check). First confirmation message includes "Reply STOP to opt out"; Twilio handles STOP/START keyword compliance on the number automatically.
- **Delivery tracking:** Twilio's response (`sid`, `status`) is written into `Message Logs`. A status-callback webhook updating `Delivery Status` to `Delivered`/`Failed` asynchronously is a reasonable v2 addition, not required for launch.

---

## 6. Failure Handling

Every failure mode fails **closed** — the default on any uncertainty is "don't send," never "guess and send."

**Claude fails** (timeout, non-200, malformed or schema-invalid JSON, `shift_id` mismatch):
- The Filter step (Scenario A/B, step 5) catches it. No SMS is sent. A `Message Logs` record is created with `Delivery Status=Failed` and the error text; `Signup.Status` stays at its prior value so it's visible and re-triggerable.
- Make auto-retries transient failures (timeouts, 5xx) up to 3× with backoff — standard platform behavior, no custom code. Validation failures (bad schema, 4xx) are **not** retried — a malformed response won't fix itself — they go straight to the manual-review path below.

**Airtable is missing required data** (no phone, no shift start time, volunteer not linked):
- A Filter step *before* the Claude call checks required fields exist. If anything is missing, skip the Claude call entirely (no wasted spend), set `Signup.Status = Needs Info`, and notify staff. Never send with a guessed or missing value.

**Twilio fails** (bad number format, carrier rejection, outage):
- Same fallback branch as a Claude failure: log `Delivery Status=Failed` with Twilio's error code, notify staff, leave the `*Sent At` timestamp empty so the record stays visibly unresolved and will be picked up again on the next run.

**Backstop, always on:**
- **Needs Attention view** (Airtable): everything with `Status=Needs Info` or a failed `Message Logs` entry lands here. One staff member scans it once a day — a couple of minutes, replacing the *entire* old manual process rather than adding to it.
- **Manual Override checkbox**: staff can pull any single signup out of the pipeline instantly — Claude and Twilio never touch that record again until it's unchecked.
- **Kill switch**: turning off the Make scenario reverts the whole system to 100% manual with zero code changes and zero data loss — Airtable keeps working as a plain spreadsheet-like tool regardless of whether the automation is running.

---

## 7. Cost Estimate

**Assumptions:** ~50 active volunteers/week, ~75 shift signups/week (~325/month; some volunteers take multiple shifts). ~90% of confirmed signups reach their shift without cancelling, so reminders run ≈290/month. Total SMS ≈ 600–650/month. Messages kept to a single SMS segment (§3 length cap). Pricing below is current as of mid-2026 — confirm exact rates before committing budget, since all four are commercial platforms that reprice periodically.

| Line item | Plan | Monthly cost | Basis |
|---|---|---|---|
| **Airtable** | Team, 1 editor seat | **$20** | Free tier's 1,000-records-per-base ceiling gets crossed within 1–2 months once `Signups` + `Message Logs` are logging ~600+ new records/month; Team's 50,000-record cap has years of headroom. Only staff who edit Airtable need a seat — volunteers never touch it. |
| **Make.com** | Core | **$9** | ≈3,750 operations/month at this volume (≈6 ops per confirmation/reminder flow when SMS sends, fewer when it doesn't) — well inside Core's 10,000-credit/month allowance. Make is meaningfully cheaper than Zapier at this task-count (Zapier's per-task pricing would put the same volume in a $40–$70/month tier); use Zapier instead only if staff already know it and the price difference is acceptable. |
| **Twilio** | Pay-as-you-go | **≈$15** (range $11–$19) | SMS: $0.0083/segment + $0.005/segment A2P 10DLC carrier surcharge (required for US business messaging) ≈ $0.0133/segment × ~650 messages ≈ $8.65. Local number: $1.15/month. A2P 10DLC campaign registration: small monthly fee, roughly $2–$10/month depending on campaign type — confirm exact figure at registration. |
| **Claude API** (Haiku 4.5) | Pay-as-you-go | **< $2** | ≈700 decision calls/month (confirmations + reminders + edge cases), ~600 input + ~150 output tokens each. At $1.00 / $5.00 per million tokens: ≈$0.42 input + $0.53 output ≈ $1/month. |
| **Slack** | Free | **$0** | One internal ops channel with basic notifications needs no paid features. |
| **Google Forms** | Free | **$0** | Existing signup form, unchanged. |
| **Total** | | **≈ $45–$65/month** | Comfortably inside the $50–150 target, with room to grow. |

**Headroom:** the two fixed platform costs (Airtable, Make) don't scale with volume until usage roughly doubles or triples. At 2× current volume (~100 volunteers/week), Twilio rises to ~$25–35/month and Claude to ~$3/month, but Airtable and Make stay on the same plans — total lands around **$60–90/month**, still well under $150. The system's cost is dominated by flat platform fees, not by usage, which is the right shape for a program that grows gradually.

---

## 8. Executive Summary (for Diane)

**The problem today:** every volunteer who signs up gets a confirmation text and a reminder text before their shift — and right now, a staff member sends both, by hand, for every single shift. That's hours of repetitive texting every week, and when someone's busy or out sick, texts get delayed or missed entirely — which means volunteers show up confused, or don't show up at all.

**What this changes:** volunteers sign up exactly the way they do today — same form, same link, no change for them. From there, everything is automatic: the moment someone signs up, they get a confirmation text within minutes. The day before their shift, they get a reminder automatically. No staff member has to remember, type, or send anything.

**What stays in staff's hands:** all volunteer and shift information still lives in one place (Airtable) that staff can see and edit anytime, exactly like a shared spreadsheet. If something looks wrong for one volunteer, staff can flip a single switch to take over that person's messaging by hand. If the whole system ever needs to be paused, that's one click, and nothing about how volunteers sign up changes. A staff member spends about two minutes each morning glancing at one list of anything that needs a human look — that's the entire ongoing workload, replacing what used to be an hour or more a day of manual texting.

**Cost:** roughly **$50–90 per month total**, all four tools combined — less than the value of one part-time staff-hour. The cost barely moves even if the volunteer program grows, since most of it is a flat monthly fee rather than a per-text charge.

**Bottom line:** this eliminates manual volunteer texting without changing anything volunteers experience, while keeping a human in charge of anything unusual, at a cost that's a rounding error next to the staff time it saves.
