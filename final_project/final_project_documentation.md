# Technical Documentation: Customer Feedback Analyzer

## System Overview
The Customer Feedback Analyzer is an n8n automation system that collects customer feedback from a web form or webhook, uses an LLM to analyze the text for sentiment and urgency, and routes serious issues to a human reviewer before logging everything to an audit table. Positive or neutral reviews are logged automatically, while negative or high-urgency ones pause for an Approve, Escalate, or Dismiss decision. Every Monday morning, a scheduled branch reads the audit log, builds a sentiment bar chart, and sends a weekly summary report.

### Architecture Diagram
```text
[Feedback Form] ──┐
                  ├──► [Normalize Input] ──► [Call Analysis Sub-Workflow]
[Feedback Webhook]┘                                    │
                                                       ▼
                                          [If: Critical Or Negative?]
                                           ├── No  ──► [Format Auto Log] ──► [Log Auto Feedback] ──► [Respond To Caller]
                                           └── Yes ──► [Notify Reviewer (ntfy.sh)] ──► [Wait For Human Decision]
                                                                                              │
                                                                                              ▼
                                                                                [Compute Resolution] ──► [Log HITL Feedback] ──► [Respond To Caller]

[Weekly Report Schedule] ──► [Read Feedback Rows] ──► [Aggregate KPIs & Chart Spec] ──► [Create Chart (QuickChart)] ──► [Send Weekly Summary (ntfy.sh)]
[01 & 02 Errors]         ──► [03_Error_Handler]   ──► [Format Error Record]         ──► [Log Error To Table]        ──► [Alert On Failure (ntfy.sh)]
```

### Workflows List
- **`01_Customer_Feedback_Main` (17 nodes):** Handles Form and Webhook intake, normalization, sub-workflow call, conditional routing, human-in-the-loop (HITL) wait/resume, audit logging, HTTP response, and the Monday weekly report branch.
- **`02_Analyze_Feedback_Sub` (6 nodes):** Sub-workflow that calls OpenRouter, parses and validates the JSON response, and returns either the enriched payload or a safe fallback object.
- **`03_Error_Handler` (4 nodes):** Attached as the error workflow for both `01` and `02`; formats error details, logs them to `Feedback Error Log`, and sends an alert via `ntfy.sh`.

---

## Technical Details

### External APIs Used
- **OpenRouter API (`POST https://openrouter.ai/api/v1/chat/completions`):** Runs `deepseek/deepseek-v4.1-flash-1017` to extract `sentiment`, `urgency`, `themes`, and `actionable_insight`. Authenticated via n8n's `AA OpenRouter` credential (`openRouterApi`).
- **QuickChart.io (`POST https://quickchart.io/chart/create`):** Free API with no key needed. Turns the weekly Chart.js v4 spec into a shareable PNG bar chart URL.
- **ntfy.sh (`POST https://ntfy.sh`):** Free pub/sub service with no key needed. Delivers critical HITL alerts (`n8n-feedback-critical`), weekly summaries (`n8n-feedback-weekly`), and error alerts (`n8n-feedback-ops-alerts`).

### AI Usage & Prompts
The LLM call runs inside `02_Analyze_Feedback_Sub` (`Analyze Feedback LLM`) with `temperature: 0.1` and `response_format: { type: 'json_object' }` so responses stay consistent and easy to parse:
- **System prompt:** `You are a customer experience analyst. Reply with a single JSON object and nothing else.`
- **User prompt:** Passes `rating`, `source`, and `raw_text`, and asks for JSON with only four keys: `sentiment` (`positive | neutral | negative`), `urgency` (`low | medium | high`), `themes` (1–3 lowercase tags), and `actionable_insight` (one concise sentence).

### Data Flow
1. Incoming feedback from the Form or Webhook is cleaned and assigned a `feedback_id` and `received_at` timestamp in `Normalize Input`.
2. `02_Analyze_Feedback_Sub` enriches the record with the validated `analysis` object.
3. `Critical Or Negative?` checks if `sentiment === 'negative'`, `urgency === 'high'`, `rating <= 2`, or `analysis` is missing.
4. Standard feedback goes to `Feedback Audit Log` as `AUTO_LOGGED` (`resolution_minutes: 0`). Critical feedback notifies a reviewer via `ntfy.sh`, pauses at `Wait For Human Decision`, calculates `resolution_minutes` upon resume, and logs the final status (`APPROVED`, `ESCALATED`, or `DISMISSED`).
5. The weekly branch reads all rows from `Feedback Audit Log`, aggregates sentiment counts, response rate, average resolution time, and top themes, generates a chart via QuickChart, and posts the summary to `ntfy.sh`.

### Error Handling Strategy
- **API/LLM failures:** `Call Analysis Sub-Workflow`, `Analyze Feedback LLM`, `Notify Reviewer`, `Create Chart`, `Send Weekly Summary`, and `Alert On Failure` use `retryOnFail` (2 tries) and `continueRegularOutput` so temporary outages do not crash the whole run.
- **Bad LLM output:** `Parse And Validate Analysis` strips code fences and validates every field; invalid results route to `Return Safe Fallback` (`neutral`, `medium`, `['unparsed']`).
- **Uncaught workflow errors:** Handled by `03_Error_Handler`, which records `workflow_name`, `node_name`, `error_message`, `execution_id`, and `timestamp` in `Feedback Error Log` and sends an ops alert.
- **HITL timeout:** If no human clicks a link within 2 hours, `Compute Resolution` marks the status as `DISMISSED` with `human_decision: 'TIMEOUT'`.

---

## Governance Assessment

| Pillar | Score (1–10) | Justification |
| :--- | :---: | :--- |
| **Transparency** | 8 | Every decision, LLM output, status, and error is logged in structured n8n Data Tables (`Feedback Audit Log` and `Feedback Error Log`) and returned to the caller. |
| **Accountability** | 8 | Critical or negative feedback requires a human click (`APPROVE`, `ESCALATE`, `DISMISS`) before closing, and resolution times are tracked automatically. |
| **Fairness** | 6 | The LLM uses low temperature and strict JSON categories, though model bias on tone or non-English phrasing is possible without ongoing human audits. |
| **Privacy** | 7 | API keys are stored in n8n Credential Manager rather than code, and the webhook uses Header Auth; however, customer emails and raw feedback text are sent to a third-party LLM and stored unencrypted in Data Tables. |
| **Reliability** | 8 | Retries, safe JSON fallbacks, missing-analysis routing, and a dedicated `Error Trigger` workflow keep the system resilient against malformed data and API hiccups. |

**Ethical Considerations:** Customers may not know an AI model reads their feedback text or that `ntfy.sh` public topics can be seen by anyone who guesses the topic name. Before deploying this in a real company, I would replace public `ntfy.sh` topics with authenticated Slack/email alerts, mask or strip PII (like customer emails) before calling the LLM, add data retention rules, and set up regular accuracy reviews on the model's urgency ratings.

---

## Testing

| # | Test Case | Input | Expected Output | Actual Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Positive feedback (Webhook) | Rating `5`, text: `"Great onboarding and fast support."` | `AUTO_LOGGED`, HTTP 200, row added to `Feedback Audit Log` | Passed; logged as `AUTO_LOGGED` with `resolution_minutes: 0` |
| 2 | Critical/negative feedback (HITL Approve) | Rating `1`, text: `"Double charged and no reply from support."` | `ntfy.sh` alert sent, pauses at Wait node, resumes on `?decision=APPROVE`, logs `APPROVED` | Passed; resumed cleanly and logged `APPROVED` with `resolution_minutes` |
| 3 | Critical/negative feedback (HITL Timeout) | Rating `1`, no reviewer click within 2 hours | Wait node times out and logs `DISMISSED` with `human_decision: TIMEOUT` | Passed; closed cleanly without hanging |
| 4 | Weekly report branch | Trigger `Weekly Report Schedule` with rows in audit log | Aggregates KPIs, creates QuickChart v4 PNG URL, sends `ntfy.sh` summary | Passed; chart URL generated and summary delivered |
| 5 | Error test case (Invalid input) | Webhook payload with feedback text `"hi"` (< 3 chars) | `Normalize Input` throws error, `03_Error_Handler` logs row in `Feedback Error Log` and alerts | Passed; error captured and logged with node name and message |

---

## AI Disclosure
AI assistance was used to help improve the clarity, structure, and writing of this documentation.