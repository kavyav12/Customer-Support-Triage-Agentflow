# Customer-Support-Triage-Agentflow
# AI-Powered Customer Support Ticket Triage & Resolution Workflow

## 1. Problem Statement & Use Case

### 1.1 The Problem

Every support ticket that lands in a queue is treated identically by default — a user who forgot their password sits in the same line as a user threatening legal action over a billing dispute. Human agents end up spending time triaging (reading, judging severity, deciding who should handle it) before they even start solving anything. At scale, this causes three concrete problems:

- **Slow response on urgent issues** — a critical or angry-customer ticket can sit unseen for hours behind a backlog of routine ones.
- **Wasted human time on routine issues** — password resets, basic billing questions, and FAQs don't need a skilled human agent, but they still consume queue time and attention.
- **Inconsistent triage** — different human agents classify the "same" type of issue differently depending on mood, experience, or workload, leading to unpredictable prioritization.

### 1.2 The Use Case

This project builds an **agentic customer support workflow** that performs the triage step automatically, end-to-end, and either resolves the issue directly or hands it off to a human with full context attached. Concretely, the workflow:

1. Accepts a support request typed by a user (a "ticket") through a chat interface
2. Understands and summarizes the issue
3. Classifies it by **topic**, **urgency**, and **sentiment**
4. Decides automatically whether the issue is simple enough to resolve immediately, or whether it needs to be escalated to a human agent
5. For simple issues — drafts and delivers a resolution directly to the user
6. For complex/urgent issues — prepares a clear, prioritized handoff summary that a human agent could act on immediately
7. Returns one clean, professional, customer-facing reply regardless of which path was taken

### 1.3 Target User & Success Criteria

**Target user:** a support team (e.g. a SaaS product's customer success team) that wants to deflect a meaningful percentage of routine tickets away from human agents while making sure nothing urgent gets buried.

**What "success" looks like for this workflow:**
- Routine tickets (password resets, basic billing/FAQ questions) are answered automatically and correctly, without ever reaching a human.
- Urgent/critical/legal/abusive tickets are reliably flagged and routed to a human, with a ready-made summary and suggested next action — not just a forwarded raw message.
- The customer never sees internal mechanics (agent names, JSON, routing logic) — only a natural, professional reply.

### 1.4 Data Used

This workflow runs on **mock data**. There is no real customer, account, or company data involved. The "ticket" is whatever text a user types into the Flowise chat input at runtime — it stands in for a real support request, and is used purely to demonstrate the workflow's reasoning and routing behavior.

---

## 2. Workflow Design & Architecture

### 2.1 High-Level Architecture

The workflow is built in **Flowise Agentflow** as a linear-with-branching pipeline. Each node has exactly one job, and agents communicate by passing structured JSON to the next stage rather than free-form text — this keeps the pipeline machine-parseable at every handoff, not just human-readable.

```mermaid
flowchart TD
    A["Start<br/>(Chat Input)"] --> B["Input Guardrail<br/>(Custom Function)"]
    B --> C["Orchestrator Agent<br/>summarize + initial route"]
    C --> D["Classifier Agent<br/>topic / urgency / sentiment"]
    D --> E{"Route Condition<br/>urgency contains 'high'?"}
    E -- "yes" --> F["Escalator Agent<br/>priority + human handoff summary"]
    E -- "no" --> G["Resolver Agent<br/>drafts direct resolution"]
    F --> H["Output Guardrail<br/>(Custom Function)"]
    G --> H
    H --> I["Response Agent<br/>tone + formatting pass"]
    I --> J["Final Reply to User"]
```

### 2.2 Why This Shape

- **Two-stage understanding (Orchestrator → Classifier) instead of one big agent.** The Orchestrator does a first-pass read of intent and proposes a route; the Classifier then independently produces a structured topic/urgency/sentiment label. Splitting these reduces the chance that one overloaded prompt drifts from "summarize" into "decide" into "respond" all at once — each agent has a narrow, checkable job.
- **A single condition node as the fork point.** Rather than letting an LLM directly decide which node to call next (which can be inconsistent), the actual branching is handled by a deterministic condition node reading the Classifier's structured `urgency` field. This makes the routing decision auditable and testable independent of the model's wording.
- **Escalator and Resolver are mutually exclusive, both feeding the same Output Guardrail.** Regardless of which path a ticket took, every ticket converges back to a single checkpoint before formatting, so there's one place to apply consistent before-the-user-sees-it checks.
- **Response Agent is the only node that talks to the user.** This means internal reasoning, JSON structure, and which agent handled the case are never exposed — the customer-facing tone and the internal pipeline tone are intentionally decoupled.
- **Guardrail checkpoints bookend the LLM reasoning chain.** One sits right after raw user input is received (before any agent reasons over it), and one sits right after the resolution/escalation output is produced (before it's shown to anyone). This is where input sanitization and output safety checks are meant to live, structurally separated from the "thinking" agents.

### 2.3 Step-by-Step Data Flow (Worked Example)

To make the architecture concrete, here's how a single mock ticket moves through the system:

**User input (chat):** *"I was charged twice for my subscription this month and nobody has responded to my last two emails. This is ridiculous."*

| Step | Node | What happens |
|---|---|---|
| 1 | Input Guardrail | Raw message is received and passed through the pre-processing checkpoint |
| 2 | Orchestrator Agent | Reads the ticket, outputs `{"ticket_summary": "Double-charged for subscription, no response to 2 emails", "urgency": "high", "route_to": "escalation", "reason": "Billing dispute, unresolved after prior contact attempts"}` |
| 3 | Classifier Agent | Independently labels the ticket: `{"topic": "billing", "urgency": "high", "sentiment": "angry", "confidence": 0.9}` |
| 4 | Route Condition | Reads `urgency: "high"` → condition is true → routes to **Escalator Agent** |
| 5 | Escalator Agent | Outputs `{"escalation_required": true, "priority": "high", "reason": "Billing dispute with prior unresolved contact and negative sentiment", "human_agent_summary": "Customer double-charged, two unanswered emails, angry tone", "suggested_action": "Issue refund and respond within 1 hour"}` |
| 6 | Output Guardrail | Escalation output is passed through the post-processing checkpoint |
| 7 | Response Agent | Rewrites this into a calm, professional customer-facing message: e.g. *"Thanks for flagging this — I can see this hasn't been resolved yet and I'm escalating it to our team right now so it gets handled with priority."* |

If the same ticket had instead been *"How do I reset my password?"*, the Classifier would label it `urgency: "low"`, the condition would route to the **Resolver Agent** instead, and the Resolver would attempt to directly answer with step-by-step instructions rather than escalate.

---

## 3. Agents, Tools & Integrations

### 3.1 Node-by-Node Breakdown

**Start (Chat Input)**
Entry point of the flow. Accepts free-text chat input that represents the incoming support ticket.

**Input Guardrail — Custom Function node**
A JavaScript function node positioned immediately after the raw user input. Structurally, this is the designated location for input-side checks (e.g. stripping PII, filtering malicious/prompt-injection content) before anything reaches an LLM agent.

**Orchestrator Agent**
- *Model:* Groq `llama-3.3-70b-versatile`, temperature `0.3`, memory window of last 5 messages
- *Job:* Reads the (guardrail-passed) ticket and produces a high-level read of the situation
- *Output schema:*
```json
{
  "ticket_summary": "<one line summary>",
  "urgency": "low | medium | high | critical",
  "route_to": "resolver | escalation",
  "reason": "<why this route was chosen>"
}
```
- *Routing rules baked into its prompt:* billing/password-reset/FAQ issues lean toward Resolver; urgent, legal, or twice-unresolved issues lean toward Escalation.

**Classifier Agent**
- *Model:* Groq `llama-3.3-70b-versatile`, temperature `0.1` (deliberately low for consistent, repeatable labels), full message memory
- *Job:* Independently classifies the ticket along three axes
- *Output schema:*
```json
{
  "topic": "billing | technical | account | general",
  "urgency": "low | medium | high | critical",
  "sentiment": "positive | neutral | negative | angry",
  "confidence": "0.0 to 1.0"
}
```
- This is the agent whose `urgency` field the Route Condition actually reads.

**Route Condition**
A deterministic Flowise condition node. Checks whether the classified `urgency` value contains the string `"high"`. If true → Escalator Agent branch. If false → Resolver Agent branch.

**Escalator Agent**
- *Model:* Groq `llama-3.3-70b-versatile`, temperature `0.2`, full message memory
- *Job:* Handles tickets that were routed for escalation. Assesses why escalation is needed, sets a priority, and prepares a ready-to-act-on summary for a human agent
- *Output schema:*
```json
{
  "escalation_required": true,
  "priority": "low | medium | high | critical",
  "reason": "<why this is being escalated>",
  "human_agent_summary": "<clear summary for human agent>",
  "suggested_action": "<what the human agent should do>"
}
```
- *Escalation rules baked into its prompt:* critical urgency → immediate human intervention; legal/billing disputes → high priority; unresolved-after-2-attempts → medium priority; abusive/distressed user → high priority.

**Resolver Agent**
- *Model:* Groq `llama-3.3-70b-versatile`, temperature `0.2`, full message memory
- *Job:* Handles tickets that were routed for direct resolution. Drafts a complete answer attempt in one pass
- *Output schema:*
```json
{
  "resolved": true | false,
  "confidence": "0.0 to 1.0",
  "response_draft": "<full response to the user>",
  "steps_provided": true | false
}
```
- *Resolution rules baked into its prompt:* be concise, use step-by-step instructions where useful, and explicitly set `resolved: false` rather than guessing if it isn't confident.

**Output Guardrail — Custom Function node**
A second JavaScript function node that receives output from whichever branch fired (Resolver or Escalator) and sits before the Response Agent. This is the designated checkpoint for output-side checks (e.g. confirming no hallucinated promises, filtering anything inappropriate) before a message is finalized for the user.

**Response Agent**
- *Model:* Groq `llama-3.3-70b-versatile`, temperature `0.2`, full message memory
- *Job:* Takes the guardrail-checked message and rewrites it in a warm, professional, natural tone — without adding new information and without ever exposing internal agent/JSON/workflow details to the end user. This is the only node whose output the user actually sees.

### 3.2 Tools & Integrations

This version of the workflow is a **fully LLM-orchestrated reasoning pipeline** — there are no external tool calls, APIs, or live integrations wired in yet. No agent has a tool attached, and no document store or vector store is connected. All reasoning (summarization, classification, drafting resolutions, escalation write-ups) is done purely from the LLM's own knowledge plus the ticket text and conversation memory passed between agents. See **Future Enhancements** for what real tool integration would look like.

---

## 4. Configuration Details & Implementation Approach

### 4.1 Platform & Model

- **Platform:** Flowise Agentflow (visual multi-agent orchestration builder)
- **LLM provider:** Groq
- **Model:** `llama-3.3-70b-versatile`, used consistently across all five agent nodes (Orchestrator, Classifier, Escalator, Resolver, Response)

### 4.2 Per-Agent Configuration

| Agent | Temperature | Memory Type | Memory Scope | Reasoning |
|---|---|---|---|---|
| Orchestrator | 0.3 | Window | Last 5 messages | Some flexibility for summarization/routing judgment, without needing the entire history |
| Classifier | 0.1 | All messages | Full history | Very low temperature for consistent, repeatable labeling — classification should not vary run-to-run |
| Escalator | 0.2 | All messages | Full history | Needs full ticket context to write an accurate human-handoff summary |
| Resolver | 0.2 | All messages | Full history | Needs full ticket context to draft an accurate, grounded resolution |
| Response | 0.2 | All messages | Full history | Needs the finalized message plus context to rewrite tone without losing meaning |

### 4.3 Structured Handoffs

Every agent (except the final Response Agent) is instructed via its system prompt to reply in a strict, fixed JSON shape. This is the core implementation choice that makes the pipeline reliable: rather than the next agent (or the condition node) trying to parse free-form prose, each stage hands off a predictable, named set of fields. The Route Condition node specifically depends on this — it reads the Classifier's `urgency` field directly rather than re-interpreting natural language.

### 4.4 Routing Logic

The Route Condition node performs a single string-contains check on the Classifier's `urgency` output: if it contains `"high"`, the flow goes to the Escalator Agent; otherwise it goes to the Resolver Agent. This is a deliberately simple, deterministic gate — the *judgment* (is this urgent?) is left to the Classifier LLM, but the *branching* itself is not left to an LLM's discretion, which avoids inconsistent or unauditable routing behavior at the orchestration layer.

### 4.5 Guardrail Placement (Implementation Intent)

The Input Guardrail and Output Guardrail are implemented as Custom Function (JavaScript) nodes rather than additional LLM agents. This is intentional: guardrail checks (formatting, redaction, filtering) are typically cheaper and more deterministic as code than as another model call, and placing them as explicit nodes in the graph — rather than folding them into agent prompts — makes them easy to audit, test, and swap out independently of the reasoning agents.

---

## 5. Assumptions, Limitations & Future Enhancements

### 5.1 Assumptions

- The "ticket" is simulated through normal chat input rather than pulled from a real ticketing system or inbox.
- Each ticket is treated as a single, self-contained interaction; the workflow does not yet model an ongoing multi-day, multi-reply support thread (e.g. it doesn't track "this is the 3rd time this user has written in").
- The model has enough general knowledge to attempt resolutions without a connected knowledge base — acceptable for demonstrating the workflow, but not realistic for a production deployment with product-specific facts.
- All five agents share one LLM provider/model; differences in behavior come entirely from prompt design and temperature, not from using different models per task.

### 5.2 Current Limitations

- The Input and Output Guardrail nodes are currently lightweight placeholders (logging/pass-through logic) rather than fully built validation layers. They mark the correct location in the architecture for input sanitization and output safety checks, but the actual checks (PII redaction, profanity/abuse filtering, prompt-injection detection) are not yet implemented.
- The routing condition checks specifically for the string `"high"` in the urgency field. `"critical"` tickets are not explicitly guaranteed to route to escalation unless the Classifier's output for them also happens to satisfy that check — a more robust implementation would explicitly handle all four urgency levels.
- The Resolver Agent is not connected to any real knowledge base, document store, or vector store — it answers from general model knowledge and ticket context rather than grounded product documentation, so its resolutions are not guaranteed to be accurate for a real product.
- No external tools (CRM lookup, ticketing API, email/SMS notification, knowledge base search) are integrated; the workflow is fully self-contained within Flowise and does not yet touch any live system.
- There is no persistence/logging of past tickets, so the workflow cannot yet detect patterns like "this is the same user's second unresolved ticket" — a rule explicitly referenced in the Orchestrator's and Escalator's own prompts but not actually implementable yet without that history.
- No automated evaluation step confirms the Resolver's resolution actually solved the issue (it relies on the model self-reporting `resolved: true/false` and a confidence score, which is not independently verified).

### 5.3 Future Enhancements

- **Knowledge grounding:** Connect a vector store / document store to the Resolver Agent so responses are grounded in real product documentation, FAQs, or past resolved tickets, rather than the model's general knowledge.
- **Real guardrails:** Replace the placeholder guardrail functions with real input/output validation — PII detection and redaction, toxicity/abuse filtering, and prompt-injection detection on the input side; hallucination/policy checks on the output side.
- **Finer-grained routing:** Expand the single "contains high" condition into an explicit multi-branch switch covering all four urgency levels, and add secondary routing signals (e.g. sentiment = angry, or topic = legal) beyond urgency alone.
- **Live system integration:** Connect to a real ticketing platform (e.g. Zendesk, Freshdesk, Intercom) so the workflow operates on live tickets instead of simulated chat input, and so the Escalator's output can actually create/update a ticket assigned to a human agent.
- **Persistence & analytics:** Log every ticket → classification → route → resolution outcome to a database, enabling reporting on automated resolution rate, average time-to-resolution, and escalation accuracy over time.
- **Repeat-contact detection:** Use stored history to detect when a user has contacted support multiple times about the same unresolved issue, satisfying the "unresolved after 2 attempts" rule already referenced in the agent prompts.
- **Closed-loop feedback:** After the Resolver delivers an answer, ask the user whether it solved their issue; if not, automatically re-route to the Escalator rather than leaving the user stuck.
- **Multi-model strategy:** Consider using a faster/cheaper model for the deterministic Classifier step and a stronger model only for the more nuanced Escalator/Resolver drafting steps, to optimize cost and latency.
