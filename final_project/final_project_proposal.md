# Final Project Proposal: Customer Feedback Analyzer

**System Name:** Customer Feedback Analyzer  
**One-Sentence Description:** An automated n8n workflow that collects customer feedback from multiple channels, uses an LLM to extract sentiment and urgency, routes critical reviews to a human for approval, and sends a weekly trend report with a chart.

## Problem Statement
Teams get customer feedback from forms, APIs, and emails, and reading everything by hand takes too much time. When a really angry customer or urgent bug report comes in, it can sit unread for days. Support and product teams benefit from this system because good or neutral reviews are logged automatically, while serious issues trigger an immediate alert for human review.

## Architecture Diagram

```text
[Form Trigger] ──┐
                 ├──► [Normalize Input] ──► [Execute Sub-Workflow: 02_Analyze_Feedback_Sub]
[Webhook Trigger]┘                                    │
                                                      ▼
                                         [OpenRouter LLM + Validation]
                                                      │
                                                      ▼
                                          [If: Critical or Negative?]
                                           ├── No  ──► [Log to Feedback Audit Log] ──► [Respond 200]
                                           └── Yes ──► [ntfy.sh Alert] ──► [Wait: Human Decision]
                                                                               │
                                                                               ▼
                                                                   [Compute Resolution Time]
                                                                               │
                                                                               ▼
                                                                   [Log to Feedback Audit Log]

[Weekly Schedule] ──► [Read Audit Log] ──► [Aggregate KPIs] ──► [QuickChart.io] ──► [ntfy.sh Summary]
[01 & 02 Errors]  ──► [03_Error_Handler] ──► [Log to Feedback Error Log] ──► [ntfy.sh Ops Alert]
```

## API List
- **OpenRouter API (`openrouter.ai`):** Runs `deepseek/deepseek-v4.1-flash-1017` to analyze feedback text and return structured JSON (`sentiment`, `urgency`, `themes`, `actionable_insight`). Managed through n8n's Credential Manager (`AA OpenRouter`).
- **QuickChart.io (`quickchart.io`):** Free API with no key needed. Converts weekly sentiment counts into a shareable PNG bar chart for the Monday report.
- **ntfy.sh (`ntfy.sh`):** Free notification service with no key needed. Sends instant alerts for critical feedback (with Approve/Escalate/Dismiss links), weekly summaries, and error alerts.

## AI Usage
AI is used inside the sub-workflow (`02_Analyze_Feedback_Sub`) to read unstructured feedback text and decide the sentiment, urgency level, main themes, and one short actionable insight. Simple keyword rules can't easily catch sarcasm, context, or polite complaints that are actually urgent, so an LLM is the right fit here. A code node validates the JSON right after so bad outputs never break the flow.

## Risk Assessment
- **LLM API timeout or bad JSON:** Handled with `retryOnFail` (2 tries), `continueRegularOutput`, and a safe fallback branch that sets `sentiment: "neutral"`, `urgency: "medium"`, and `themes: ["unparsed"]` so the item still gets routed for human review.
- **Invalid or empty feedback:** Caught in `Normalize Input`, which throws an error that triggers `03_Error_Handler` and logs the failure in `Feedback Error Log`.
- **Reviewer never clicks a decision link:** The `Wait` node times out after 2 hours and logs the item cleanly as `DISMISSED` with `human_decision: "TIMEOUT"`.

## Timeline
- **Week 8:** Finalize proposal and confirm data table schemas.
- **Week 9:** Build and publish the three n8n workflows (`01_Customer_Feedback_Main`, `02_Analyze_Feedback_Sub`, `03_Error_Handler`).
- **Week 10:** Run end-to-end tests (positive, negative HITL, weekly report, and error case) and fix any edge cases.
- **Week 11:** Export workflow JSONs, write `README.md` and `documentation.md`.
- **Week 12:** Rehearse and present live demo in class.