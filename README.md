## Architecture
<img width="3840" height="2550" alt="GERI_1_Platform_Architecture" src="https://github.com/user-attachments/assets/06c8d4c8-32aa-4fca-9c65-791704be90ee" />

## Content Pipeline
<img width="3840" height="1485" alt="GERI_2_Content_Pipeline" src="https://github.com/user-attachments/assets/a03874cd-6b46-412e-9db4-34b93352d809" />

## Reactive Flow
<img width="2550" height="2745" alt="GERI_3_Reactive_Flow" src="https://github.com/user-attachments/assets/c7e5b630-7535-4b5e-9ceb-395ebc96ec48" />

# GERI — Solution Architecture (BS AI Platform)

## Executive summary

GERI is BS's patient-facing AI assistant behind one BSC phone number that patients can text or call. We build it as the first product on a shared, agent-based BS AI platform on AWS, not as a standalone chatbot.

- **GERI Reactive**: the patient texts or calls. GERI confirms identity in Salesforce (phone number + date of birth), recognizes the patient's persona (trial, pre-implant, rechargeable, primary cell, Go), troubleshoots Charging, Remote Control, Therapy and Administrative questions step by step with legally approved content, checks the issue is resolved, logs the conversation to Salesforce, and routes to Patient Care or the field rep when needed.
- **GERI Proactive**: GERI also watches trends in each patient's IPG data and reaches out first with reminders, tips and journey content.

**Recommended stack:** LangGraph agents hosted on Amazon Bedrock AgentCore, using Claude models and Guardrails on Amazon Bedrock. Salesforce is the patient system of record. Approved content from YouTube, mySCS, BSC websites and product e-labeling (stored in AEM Cloud and SharePoint) is ingested incrementally into a Chroma vector database and retrieved with hybrid search and reranking. Every system is reached through MCP tools on AgentCore Gateway, and every action is published as an event.

**Six decisions carry the design:**

1. **Safety first, deterministically.** Every message passes a safety guard before anything else. Possible adverse events go to complaint handling (TrackWise, ECN, GCMS) and a human, every time.
2. **Identity and persona before answers.** No patient data is used until phone + DOB match in Salesforce; the persona then decides content, tone and routing.
3. **The LLM understands, approved content answers.** Patients only receive MLR-approved content with a citation (eIFU page, web page or video timestamp), checked by an output validator.
4. **Content updates are automatic and incremental.** Changes in the sources are detected, and only new or edited chunks are re-embedded.
5. **Clear routes to people.** Business-hours-aware routing to Patient Care, trial patients to the rep through Armor, and a resolution check on every conversation.
6. **Everything is an event.** Salesforce gets every conversation as Event entries; analytics, dashboards and other teams consume events and APIs, never the live agents.

The design uses HIPAA-eligible AWS services under a BAA, keeps PHI inside a private VPC, and is built to be validated under BS's quality system.

## Scope and context

GERI Reactive and GERI Proactive share one channel, one agent runtime, one identity step and one safety layer. They differ only in who starts the conversation.

|  | GERI Reactive | GERI Proactive |
| --- | --- | --- |
| Who starts | The patient texts or calls the one BSC GERI number | BSC, when IPG data shows a trend |
| Input | The patient's message, Salesforce patient record | IPG telemetry, Salesforce record, journey stage |
| What it does | Confirms identity (phone + DOB), assigns a persona, triages Charging / Remote Control / Therapy / Administrative / Something else, troubleshoots step by step with approved websites, eIFUs / handbooks and time-stamped videos, confirms resolution, logs Events to Salesforce, routes to Patient Care or the rep | Charging tips and reminders, device-OFF reminders, remote control tips, energy-use information, lower-energy program suggestions, high-impedance and end-of-life (PC only) alerts, therapeutic-window suggestions, "star your favorite program", day vs night insight, journey content aligned with BSC Cares |
| Extra components | Salesforce identity and persona, Armor routing, business-hours calendar, no-reply timer | IPG data pipeline, feature jobs, rules engine, scheduler, consent and frequency controls |
| Regulatory weight | Lower: approved content, routing, complaint capture | Higher: therapy-related suggestions need a regulatory determination first |

**In scope for this architecture:** both GERI products, the content ingestion and retrieval pipeline, the shared platform services, integrations with Salesforce, Armor, TrackWise / ECN / GCMS, AEM Cloud, SharePoint and YouTube, analytics and dashboards, and the APIs other teams consume.

**Out of scope for now:** patient-specific MRI conditionality (not available from today's data), dosing advice, reprogramming (always a human), closed-loop changes to stimulation, and any change to device firmware or clinician programming software.

**Where GERI sits:** GERI is one product inside the BS AI platform. The platform provides models, agent runtime, safety, memory, tools, content retrieval, events and governance. Future products (complaint triage, ECN pre-fill for Patient Care, a field rep copilot) reuse the same services.

## Architecture principles

Ten principles decide every trade-off in this design. When a choice is unclear, the higher principle wins.

1. **Patient safety over automation.** A deterministic safety screen runs before any agent logic. When in doubt, GERI hands off to a human.
2. **Approved content only.** Patients receive MLR-approved, versioned content. The model selects and personalizes the wording; it never invents instructions.
3. **Deterministic where it matters.** Safety rules, therapy triggers, consent and routing are code and rules. The LLM handles language understanding.
4. **Platform, not project.** Shared services are built once. GERI Reactive and GERI Proactive are products on top of them.
5. **Agents never touch databases.** All data access goes through governed MCP tools with per-agent policies, so access is controlled and audited in one place.
6. **Event-driven and loosely coupled.** Every meaningful action is an event. Consumers subscribe without changing GERI.
7. **Contract first.** APIs use OpenAPI, events use AsyncAPI and JSON Schema, data products have data contracts. All are versioned.
8. **Minimum PHI.** A patient token replaces the phone number downstream. Analytics run on de-identified data. Logs never hold raw PHI.
9. **Validated and traceable.** Every prompt, model, rule and content version is recorded against each conversation, so any answer can be reproduced for an audit or complaint investigation.
10. **Portable at the edges.** LangGraph runs inside, but APIs, events and tools don't depend on it, so the framework or model can change later.

## Architecture overview

The platform has eleven layers. Patients reach GERI through one number (SMS or voice), agents work inside a private VPC, patient data comes from Salesforce, approved content comes from the Chroma retrieval service, and everything leaves through events and APIs. The editable draw.io file (GERI\_AWS\_Reference\_Architecture.drawio) has three pages: the platform architecture, the content pipeline and the GERI Reactive conversation flow.

![GERI platform architecture v0.2 with numbered reactive, proactive, safety, content and analytics flows](./GERI_1_Platform_Architecture.png)

> Editable source: [`GERI_AWS_Reference_Architecture.drawio`](./GERI_AWS_Reference_Architecture.drawio) — page 1 platform, page 2 content pipeline, page 3 conversation flow (open in draw.io / diagrams.net).

| # | Layer | Main components | Responsibility |
| --- | --- | --- | --- |
| 1 | One GERI number | AWS End User Messaging (SMS), Amazon Connect (voice) | Receive texts and calls; warm-transfer calls to Patient Care in business hours |
| 2 | Channel adapter | Lambda | Consent and STOP, de-duplication, hand-off to agents, outbound replies |
| 3 | Event backbone | EventBridge (geri-event-bus) | Publish every action for Salesforce, analytics, consumers and audit |
| 4 | Agent runtime | AgentCore Runtime running LangGraph | Safety, identity, persona, triage, troubleshooting, retrieval, validation, resolution, routing |
| 5 | Models and safety | Bedrock: Claude Haiku, Claude Sonnet, Guardrails, Titan Text Embeddings v2, rerank model | Language understanding, conversation, safety filters, embeddings, reranking |
| 6 | Agent platform services | AgentCore Memory, Identity, Observability, Evaluations, Policy | Memory, credentials, tracing, quality evaluation, access policy |
| 7 | Tool and data access | AgentCore Gateway (MCP) + Lambda / ECS targets | The only way agents reach Salesforce, Armor, TrackWise / ECN, IPG data, SunMed and retrieval |
| 8 | Content ingestion and retrieval | EventBridge, Step Functions, Textract, Transcribe, Chroma on ECS, Retrieval API | Detect content changes, re-embed only what changed, return persona-filtered cited answers |
| 9 | Operational state | Aurora PostgreSQL, DynamoDB, ElastiCache, S3 | Checkpoints, transcripts, consent, business hours, timers, audit log, approved library |
| 10 | Proactive pipeline | Kinesis, Lambda, DynamoDB, Step Functions, EventBridge Scheduler | Turn IPG telemetry into approved, well-timed outreach |
| 11 | Analytics and consumption | Firehose, AppFlow, S3 lakehouse, Glue, Lake Formation, Athena / Redshift, QuickSight, API Gateway | Dashboards, data products and APIs for other teams |

Security, compliance and operations services (KMS, Secrets Manager, IAM Identity Center and Cognito for staff, CloudTrail, CloudWatch, GuardDuty, Security Hub, CodePipeline, Config) cut across all layers.

## Channels and edge ingress

Patients have one main BSC contact: a single GERI number they can text or call. Both channels feed the same channel adapter and the same agent, so behavior, safety and logging are identical.

### AWS End User Messaging (SMS)

- **What it does:** owns the GERI number for texting (10DLC or toll-free), receives inbound texts and sends replies.
- **How it connects:** inbound texts arrive through an SNS topic that triggers the channel adapter; replies go out through the SendTextMessage API.
- **Key settings:** carrier registration, opt-out keywords (STOP, HELP) mirrored in the consent store, delivery receipts published as events.

### Amazon Connect (voice)

- **What it does:** answers calls to the same GERI number. Speech is converted to text and passed to the same GERI agent; replies are spoken back.
- **Warm transfer:** during business hours, when GERI routes to Patient Care, Connect transfers the call to a Patient Care queue with the GERI summary attached, so the patient doesn't repeat themselves.
- **Business hours:** Connect hours of operation (mirrored in DynamoDB) drive the business-hours decisions in the routing rules.
- **To confirm:** whether Patient Care's phone system is Connect, Salesforce Service Cloud Voice or another platform; the transfer target changes, not the design.

### Channel adapter (Lambda)

The channel adapter is the single front door for both channels. For each inbound message it:

1. Checks consent and STOP status in DynamoDB.
2. De-duplicates carrier retries using the message ID.
3. Publishes a `message.received` event to EventBridge.
4. Invokes the AgentCore Runtime (signed with SigV4) with the conversation ID, so the agent resumes the right conversation.

Identity is not decided here: the identity agent confirms the patient in Salesforce (phone number + DOB) before any patient data is used. On the way out the adapter applies channel rules (SMS length, links, no PHI beyond what consent allows), sends the reply and publishes `reply.sent`.

Staff tools (Patient Care consoles, the developer portal) authenticate through Cognito and IAM Identity Center with BS single sign-on.

## Event backbone

Amazon EventBridge (`geri-event-bus`) is the nervous system of the platform: every meaningful action is published once and any number of consumers subscribe. This is how Salesforce receives conversation Events and how analytics, dashboards, quality systems and partners use GERI's output without touching the live agents.

**Event catalog (v1)**

| Event | Published by | Key fields (no raw PHI) | Typical consumers |
| --- | --- | --- | --- |
| `message.received` | Channel adapter | conversation\_id, channel (SMS / voice), timestamp | Lakehouse, volume dashboards |
| `identity.failed` | Identity agent | conversation\_id, reason, business\_hours | Router, Patient Care queue, lakehouse |
| `persona.assigned` | Persona agent | patient\_token, persona, device family | Lakehouse, persona dashboards |
| `intent.classified` | Triage agent | intent, sub-topic, confidence, clarify\_turns | Lakehouse, intent trends |
| `ae.detected` | Safety guard | category, severity, conversation\_id | TrackWise / ECN integration, Quality alerts, lakehouse |
| `handoff.created` | Router | target (Patient Care / rep), reason, Salesforce task or case ID | Salesforce, Armor, care-team dashboards |
| `resolution.recorded` | Resolution check | Q1 answer, Q2 answer, no-reply count | Salesforce Events, containment dashboards |
| `reply.sent` | Channel adapter | content\_id, content\_version, prompt\_version, model\_id | Lakehouse, audit |
| `content.indexed` | Ingestion workflow | source, documents changed, chunks embedded / deleted | Retrieval regression tests, content dashboards |
| `proactive.trigger` | Rules engine / Scheduler | rule\_id, rule\_version, patient\_token | AgentCore Runtime (proactive entry) |
| `consent.changed` | Channel adapter | patient\_token, channel, status | Consent store, compliance reporting |

**How it is governed**

- Every event follows a JSON Schema registered in the EventBridge Schema Registry and documented in AsyncAPI. Breaking changes create a new version (`v2`).
- Events carry tokens and IDs, not message text. Full transcripts stay in Aurora, the audit log and Salesforce.
- Archive and replay are enabled, so a new consumer can be back-filled and an incident replayed.
- Failed deliveries go to an SQS dead-letter queue with alarms.

## Agent runtime and agents

GERI is one LangGraph application deployed on Amazon Bedrock AgentCore Runtime. A supervisor graph controls the order of steps; specialist agents are nodes in that graph. AgentCore runs each conversation session in its own isolated microVM.

### The supervisor graph (LangGraph)

- **State:** a typed `GeriState` holds conversation ID, identity status, Salesforce patient context, persona, intent and sub-topic, safety flags, retrieved content and citations, Q1 / Q2 answers, no-reply count and routing decision.
- **Fixed entry:** every run starts at the safety guard; no path skips it.
- **Checkpointing:** state is saved after every node, keyed on the conversation ID, so a patient who replies hours later resumes exactly where they left off.
- **Human-in-the-loop:** routing to Patient Care or a rep uses LangGraph `interrupt()`; the conversation pauses while a human owns it.
- **Two entry points:** `inbound_message` (GERI Reactive) and `proactive_trigger` (GERI Proactive) share the nodes from knowledge retrieval onwards.

### Agents (graph nodes)

| # | Agent | What it does | Model / logic | Tools it may call |
| --- | --- | --- | --- | --- |
| 1 | Safety guard | Screens every message for possible adverse events (for example, shocks, new pain, heat, wound or infection signs), emergencies and self-harm language | Claude Haiku classifier + Bedrock Guardrails + keyword rules; any hit escalates | None |
| 2 | Identity check | Looks up the patient in Salesforce by the phone number used, asks the patient to confirm DOB, allows a limited number of attempts | Deterministic | Patient API (Salesforce) |
| 3 | Persona and context | Pulls implanted IPG model, remote and charger types, implant date / stage; assigns the persona; sends trial and non-implanted patients down their fixed routes | Deterministic rules on Salesforce fields | Patient API (Salesforce) |
| 4 | Triage / intent | Classifies Charging, Remote Control, Therapy, Administrative or Something else plus the sub-topic; maps the patient's own words to part names ("puck", "base station", "this thing"); asks at most two clarifying questions | Claude Haiku, structured output with confidence | None |
| 5 | Troubleshooters | One per intent; runs the step-by-step flow in a conversational, empathetic tone, one step at a time, tailored to the persona's devices | Flow logic + Claude Sonnet for wording | Retrieval API, IPG insights API |
| 6 | Knowledge agent | Retrieves approved content filtered to the persona's IPG, remote and charger, with citations (eIFU page, web page, video timestamp) | Retrieval API (Chroma, hybrid search, rerank) | Retrieval API |
| 7 | Output validator | Blocks anything that is not approved content or approved phrasing; re-runs Guardrails on the final text | Deterministic checks + Guardrails | None |
| 8 | Resolution check | Asks Q1 "Did this resolve your issue?" and, if no, Q2 "Would you like a call related to this issue?"; writes the conversation to Salesforce as Event entries | Deterministic | Case / Task / Event API |
| 9 | Router and handoff | Routes to Patient Care (immediate call in business hours, Salesforce task after hours) or the field rep via Armor; attaches the GERI summary and transcript | Deterministic rules + Claude Sonnet summary | Case / Task / Event API, Rep routing API (Armor) |
| — | AE / complaint intake | Records a possible adverse event, gets the TrackWise number, pre-fills the ECN form (future), triggers urgent human contact; crisis language gets 911 / 988 guidance first | Deterministic | Complaint API (TrackWise / ECN), Case / Task / Event API |
| — | No-reply timer | If the patient stops replying, re-asks after X minutes up to 3 times, then routes to Patient Care | EventBridge Scheduler + DynamoDB | None |
| — | Consent check, proactive composer | Proactive only: opt-in, quiet hours, caps; approved template per rule | Deterministic | Retrieval API |

### Guardrails on agent behavior

- Agents may only call tools allowed by their Cedar policy at the Gateway.
- No patient data is used before identity is confirmed; a failed check never reveals whether the phone number exists.
- MRI: GERI explains how to put the device in MRI mode and general device MRI conditionality from the e-labeling, and states that patient-specific MRI eligibility is not available; MRI centers and doctors are given the official contact route.
- Reprogramming and dosing assistance always go to a human.

## GERI Reactive conversation workflow

This section turns the BS GERI Reactive workflow into the rules the agents follow. Page 3 of the draw.io file shows it as a flowchart.

![GERI Reactive conversation flow: safety, identity, persona routes, triage, troubleshooting and the resolution check](./GERI_3_Reactive_Flow.png)

### Personas (from Salesforce)

| Persona | Time implanted | Model | Rechargeable | Remote | Charger | GERI behavior |
| --- | --- | --- | --- | --- | --- | --- |
| Terry Trial | Trial patient | Spectra ETS | Yes | Freelink | N/A | Route to the field rep immediately via Armor (preferred) or Salesforce |
| Olivia Other | Pre-implant | N/A | N/A | N/A | N/A | Not implanted: share the BSC website and Patient Care 866-360-4747 |
| Rick Rechargeable | 30 days | WaveWriter Alpha | Yes | Freelink | 2 | Full troubleshooting; charging content for his charger |
| Peter Primary Cell | 1 year | Precision Novi | No | Freelink | N/A | Full troubleshooting; no charging content for the implant |
| Regina Go | 90 days | WaveWriter Alpha | Yes | MySCS Go | 2 | Full troubleshooting; MySCS Go remote content |

The persona is computed from Salesforce fields on every conversation, so a patient who moves from trial to implant is handled correctly the next time they text.

### Routing rules

| Situation | Route | How |
| --- | --- | --- |
| Phone + DOB do not match, business hours | Patient Care calls the patient now | Urgent Salesforce task; voice calls are warm-transferred by Connect |
| Phone + DOB do not match, after hours | Patient Care follows up next business day | Salesforce task / message to the Patient Care queue |
| Not an implanted patient | Self-service | BSC general website + Patient Care 866-360-4747 |
| Trial phase | Field rep, immediately | Armor (preferred) or Salesforce |
| GERI can't answer from approved content | Patient Care | Salesforce task with summary |
| Patient asks for more support | Patient Care | Salesforce task with summary |
| Replacement parts needed (remote, charger, belt, adhesive patches, cords, puck, cradle) | Patient Care | Salesforce task with the part identified |
| Reprogramming needed | Patient Care, or the rep via Armor (option for BS to decide) | Salesforce task or Armor |
| Dosing assistance | Patient Care | Salesforce task |
| Possible adverse event or crisis | AE path + urgent Patient Care | TrackWise number; ECN pre-fill (future) to GCMS |

### Resolution check and Salesforce logging

1. After troubleshooting, GERI asks **Q1: "Did this resolve your issue?"**
2. **Yes to Q1** (Q2 is not asked): the conversation is sent to Salesforce as Event entries, a TrackWise number is assigned, and GERI closes with "If you need anything, call us at 866-360-4747."
3. **No to Q1:** GERI asks **Q2: "Would you like a call related to this issue?"**
   - **Yes to Q2:** route to Patient Care; Events are logged; the specialist follows up, enters the call in Salesforce as today and attaches the GERI conversation. Future state: GERI pre-fills the ECN form for the specialist.
   - **No to Q2:** GERI asks further questions to try to help, and keeps logging Events.
4. **No response at all:** GERI re-asks after X minutes, up to 3 times, then routes to Patient Care.
5. Open question from the BS workflow: whether conversations resolved by GERI still need complaints review.

### Why ECN pre-fill matters

BSC has 24 hours to report once it learns of an issue, then 24 hours to log it in the Global Complaint Management System (GCMS). ECN is the global tool that feeds GCMS; Patient Care uses it, US SCS reps do not, and the NMD Patient Care ECN workflow is being restructured (workflow idea by end of Q1, build by mid next year). An ECN takes 8 minutes on average (6 median) and 7–28 questions, and about 700–800 US SCS rep complaints are entered a month. GERI already holds most answers from the conversation, so pre-filling the ECN for the specialist to review is a strong time-saving and compliance case for a later phase.

## Amazon Bedrock: models, Guardrails, embeddings

Bedrock supplies the language models, the safety filters, the embedding model and the rerank model. All calls go through a VPC endpoint under the AWS BAA.

### Models

| Model | Used by | Why |
| --- | --- | --- |
| Claude Haiku | Safety guard, triage, query rewriting, content tagging during ingestion | Fast and low cost for classification on every message |
| Claude Sonnet | Troubleshooting conversation, handoff summaries | Warmer, clearer, empathetic step-by-step wording where quality matters |
| Amazon Titan Text Embeddings v2 | Ingestion and retrieval | Embeds content chunks and patient questions for Chroma |
| Bedrock rerank model (Amazon Rerank or Cohere Rerank) | Retrieval API | Picks the best 3–5 passages from hybrid search results |

- Models are called through the Converse API with structured (JSON) outputs, so every agent returns a typed result.
- Model IDs and versions are pinned per release; a change goes through the evaluation gate and change control like code.
- Changing the embedding model means re-embedding the whole corpus; the pipeline supports this as a one-off full rebuild.

### Bedrock Guardrails

- **Sensitive information filters:** mask or block PII and PHI in outputs and logs.
- **Denied topics:** dosing, diagnosis, patient-specific MRI eligibility, changing stimulation settings beyond approved how-to steps, legal advice, whether to buy the extended warranty (GERI explains what it covers, it doesn't advise).
- **Content filters:** abuse, self-harm, violence. Self-harm hits also trigger the crisis path.
- **Contextual grounding check:** flags replies not supported by the retrieved approved content.

Retrieval itself runs in the BS-hosted Chroma service described in "Content ingestion and retrieval", not in Bedrock Knowledge Bases, because BS asked for Chroma or FAISS and needs full control over change detection, metadata and chunking.

## AgentCore services

AgentCore gives us the production plumbing every agent needs, so the team builds GERI logic instead of infrastructure. AgentCore is listed as a HIPAA-eligible AWS service, but eligibility is not compliance: each service below is configured to BS's controls.

| Service | What it does for GERI | How we configure it |
| --- | --- | --- |
| Runtime | Hosts the LangGraph app as a serverless endpoint; one isolated microVM per session; streaming; long-running sessions | VPC mode, private subnets, versioned endpoints (`dev`, `test`, `prod`) |
| Memory | Short-term memory for the active conversation; long-term memory for stable preferences (language, preferred contact time) | No clinical facts in long-term memory; retention aligned with BS records policy |
| Identity | Authenticates callers into the runtime and holds outbound credentials (OAuth to Salesforce, API keys for partners) | No secrets in agent code; credentials scoped per tool |
| Gateway | Exposes every data source and system as MCP tools (see tool layer) | One gateway per environment |
| Policy (Cedar) | Decides which agent may call which tool, with which arguments | Deny by default; every denial logged |
| Observability | OpenTelemetry traces for every node, tool call and model call, sent to CloudWatch | PHI redacted from traces; trace ID stored with each conversation |
| Evaluations | Scores sessions and traces against quality metrics (intent accuracy, groundedness, safety recall) | Runs in CI/CD before release and on a sample of live traffic |

**Why AgentCore rather than self-hosting on ECS or EKS:** session isolation, scaling, identity, tool governance and tracing come built in and are already HIPAA-eligible. Self-hosting remains possible because the LangGraph code doesn't depend on AgentCore; only a thin entry-point wrapper does.

## Tool and data access layer (MCP)

AgentCore Gateway is the only way agents reach data or act in other systems. Each system sits behind a small, purpose-built API exposed as an MCP tool, and a Cedar policy decides which agent may call it. Adding a data source means adding a tool; no agent code changes.

### Gateway targets

| Tool (MCP target) | Backed by | Operations | Allowed agents |
| --- | --- | --- | --- |
| Patient API | Lambda → Salesforce | find\_patient\_by\_phone, verify\_dob, get\_patient\_devices (IPG, remote, charger, implant date / stage) | Identity check, Persona |
| Case / Task / Event API | Lambda → Salesforce | log\_events, create\_task (urgent / next business day), create\_case, attach\_transcript | Resolution check, Router, AE intake |
| Rep routing API | Lambda → Armor app (fallback: Salesforce) | notify\_rep, get\_assigned\_rep | Router |
| IPG insights API | Lambda → IPG telemetry platform / feature store | get\_device\_insights (battery, charge history, OFF time, program use) | Troubleshooters, Proactive composer |
| Complaint API | Lambda → TrackWise / ECN → GCMS | get\_trackwise\_number, prefill\_ecn (future) | AE intake, Resolution check |
| Partner API | Lambda → SunMed / partner APIs | check\_order\_status | Administrative troubleshooter |
| Retrieval API | ECS service → Chroma | search(question, persona, intent) → passages + citations | Knowledge agent, Troubleshooters, Proactive composer |

### Design rules for every tool

- **Narrow operations, not raw queries.** Tools expose business operations, never SOQL, SQL or open search.
- **Least data.** Each operation returns only the fields its callers need.
- **Cedar policy per agent.** Deny by default; for example, only the identity agent may call `verify_dob`.
- **Idempotent writes.** Event, task and complaint creation take an idempotency key, so retries never duplicate.
- **Timeouts and fallbacks.** If Salesforce or Armor is down, GERI tells the patient a specialist will follow up and queues the work.
- **Typed contracts.** Each tool has a versioned JSON Schema for inputs and outputs.

### Adding a new data source (example: an RDS database)

1. Register the source in the Glue Data Catalog with an owner, PHI classification and data contract.
2. Build a data access Lambda against a read replica, using IAM database authentication and VPC endpoints.
3. Register it as a Gateway target and write the Cedar policy for the agents allowed to use it.
4. For analytics, add change data capture (DMS) or zero-ETL into the lakehouse.
5. Add evaluation cases that use the new tool, then release through the normal gate.

## Data sources and external systems

GERI uses two kinds of sources: **systems** it reads from and writes to through tools, and **content** it answers from through the retrieval service. Names marked "to confirm" need BS confirmation.

### Systems

| System | What GERI uses it for | Direction | Integration |
| --- | --- | --- | --- |
| Salesforce | Patient identity (phone + DOB), implanted IPG, remote and charger types, implant date / stage, conversation Events, tasks and cases for Patient Care | Read + write | Patient API and Case / Task / Event API over OAuth (AgentCore Identity); AppFlow to the lakehouse |
| Armor app | Routing trial patients and (optionally) reprogramming requests to the field rep | Write | Rep routing API (API to confirm) |
| TrackWise / ECN → GCMS | TrackWise numbers for logged Events; complaint records; ECN pre-fill (future) | Read + write | Complaint API (interface to confirm) |
| IPG telemetry platform | Battery and charging history, ON / OFF time, impedance, program use | Read | IPG insights API; Kinesis stream for proactive |
| SunMed / partner APIs | Supplies and order status | Read | Partner API |

### Content sources

| Source | Where it lives | What it holds | How it is cited to the patient |
| --- | --- | --- | --- |
| YouTube (BSC channel) | YouTube; masters possibly in AEM Assets | Instructional videos with chapters, e.g. "How to charge your system" (00:17 Introduction to your charger … 08:43 Beep meanings … 09:28 Charging time) | Link opening at the chapter: `youtu.be/<id>?t=523` |
| mySCS materials | Adobe Experience Manager as a Cloud Service | Patient articles and videos | Article or video link |
| BSC websites | AEM Cloud (other web pages crawled if not in AEM) | "How to charge your system", "Using your remote", "Resources and Manuals" pages | Page link (section anchor where available) |
| Product e-labeling | SharePoint (to confirm: SharePoint Online) | eIFUs, patient handbooks, MRI guidelines | Exact text + document link to the page |

## Content ingestion and retrieval

Approved content changes rarely (a few additions a year), but GERI must pick up every change automatically and must answer from the right version for the right device. The pipeline detects changes, processes only what changed, stores embeddings in Chroma, and serves persona-filtered, cited passages to the agents. Page 2 of the draw.io file shows it end to end.

![Content pipeline: sources, change detection, incremental ingestion into Chroma and online retrieval](./GERI_2_Content_Pipeline.png)

### Change detection

| Source | Change signal | Fallback |
| --- | --- | --- |
| AEM Cloud | Adobe I/O Events (publish, unpublish, update) delivered to EventBridge | Nightly reconcile through AEM APIs |
| SharePoint | Microsoft Graph change notifications (webhooks) | Nightly Graph delta query |
| YouTube | Daily poller on the BSC channel (YouTube Data API): new videos, changed titles, descriptions and chapters | Weekly full listing |
| Other web pages | Daily sitemap poller: lastmod, ETag, content hash | Weekly full crawl of the allow-list |

Every item has a **manifest** row in DynamoDB: source ID, URL, version / ETag / lastmod, content hash, MLR approval ID, expiry date, chunk IDs. Each sync compares the source to the manifest and classifies every item as **new, changed, deleted or unchanged**. Unchanged items are skipped at no cost.

### Ingestion workflow (Step Functions, per changed item)

1. **Fetch** the item and keep a raw copy in S3.
2. **Diff** against the manifest; stop if unchanged.
3. **Parse:** PDFs with Textract layout analysis (keeps headings, tables, page numbers); HTML to clean Markdown; videos from chapter lists and captions (Transcribe when captions are missing).
4. **Approval gate:** only MLR-approved, unexpired items continue; others go to a human review queue.
5. **Chunk by structure:** e-labeling by section with page numbers, articles by heading, videos by chapter (split to about 45 seconds when a chapter is long). Target 200–500 tokens per chunk with a small overlap; each chunk keeps its heading path.
6. **Enrich metadata:** persona fit (models, rechargeable or not, remote types, charger types), intent and sub-topic tags (Haiku, reviewed for new content), part-name synonyms.
7. **Embed only new or changed chunks:** each chunk has a content hash; identical chunks keep their existing vectors.
8. **Index in Chroma:** upsert new and changed chunks by deterministic chunk ID; delete chunk IDs that no longer exist.
9. **Update the manifest** and publish `content.indexed`.
10. **Run retrieval regression tests** on the golden question set; alert content owners if any answer gets worse.

A nightly full reconcile catches anything the events missed, and expiry dates retire content automatically. Changing the embedding model triggers a one-off full rebuild from the S3 approved library.

### Chunk metadata (stored with every vector)

| Field | Example | Used for |
| --- | --- | --- |
| source, source\_id, url | sharepoint, eIFU-WW-Alpha, link | Citation |
| doc\_version, mlr\_approval\_id, expires\_on | rev C, MLR-1234, 2027-06-30 | Current-version filter, audit |
| content\_type | elabeling / article / video / web | Ranking, answer format |
| section\_path, page / start\_seconds | "Charging > Positioning the charger", p. 14 / 280 | Citation |
| ipg\_models, rechargeable, remote\_types, charger\_types | WaveWriter Alpha; true; Freelink, MySCS Go; 2 | Persona filter |
| intent, sub\_topic | charging, positioning\_coupling | Triage-aware filtering |
| language | en | Language filter |
| chunk\_hash | sha256 | Change detection |

### Vector store: Chroma

- **Why Chroma:** it is a database with metadata filters, upsert and delete by ID, persistence and a client-server API. FAISS is an index library; filters, deletes and persistence would be custom code around it.
- **Deployment:** Chroma server on ECS Fargate in the private subnets, collections on EFS, encrypted with KMS, reachable only from the Retrieval API and the ingestion workflow. Self-hosted inside BS's account, so no extra vendor BAA.
- **Size:** the corpus is small (thousands of chunks), so a single node is enough; snapshots go to S3 and the whole index can be rebuilt from the approved library.
- **Fallback:** if BS prefers fewer moving parts, pgvector in the existing Aurora cluster supports the same design.

### Retrieval API (online)

1. **Rewrite the question:** map lay words to part names (puck → charger, base station → charging cradle, "this thing" → ask which device), split multi-part questions (Haiku).
2. **Filter by persona:** IPG model, rechargeable or not, remote type, charger type, language, current version only.
3. **Hybrid search:** Chroma vector search plus a BM25 keyword index kept in the Retrieval API, merged with reciprocal rank fusion (top 30).
4. **Rerank** with the Bedrock rerank model to the best 3–5 passages.
5. **Answer pack:** passages with citations and a confidence score. Below the threshold, GERI does not guess: it says so and routes to Patient Care.

### Retrieval accuracy targets (proposed)

| Metric | Measured on | Target |
| --- | --- | --- |
| Recall@5 (right passage in top 5) | Golden set from the GERI Top Questions (charging, beeps, overcharging, remote, therapy, parts, warranty letter, MRI mode) | ≥ 95% |
| Persona correctness (no content for another device) | Same set, all five personas | 100% |
| Citation correctness (link, page or timestamp) | Sampled answers | ≥ 98% |
| Correct "can't answer" routing | Out-of-scope questions (patient-specific MRI, dosing, reprogramming) | 100% |

## Operational state

Six stores hold GERI's working state, each chosen for one job. All are encrypted with BS-managed KMS keys, sit in private subnets and are reached through VPC endpoints.

| Store | Holds | Why this store | Retention (to confirm) |
| --- | --- | --- | --- |
| Aurora PostgreSQL | LangGraph checkpoints, conversation transcripts | Durable, relational, point-in-time recovery; native LangGraph checkpointer | Per BS records policy |
| DynamoDB | Consent and STOP status, business-hours calendar, no-reply timers, content manifest and chunk registry | Single-digit-millisecond lookups | Life of consent / content |
| ElastiCache (Redis) | Hot session cache, rate limits | Sub-millisecond reads during a conversation | Hours |
| Chroma on ECS + EFS | Content embeddings and metadata | Vector search with metadata filters | Mirrors approved content |
| S3 approved library | Parsed, versioned content and chunks | Source of truth to rebuild Chroma | All versions |
| S3 with Object Lock | Immutable audit log: every message, decision, model, prompt and content version | Write-once storage for audits and complaint investigations | Per regulatory requirement |

## GERI Proactive pipeline

GERI Proactive turns IPG telemetry into approved, well-timed messages through a deterministic pipeline. The model never decides that a patient needs a therapy change; versioned rules do, and the model is not involved until an approved template is chosen.

### Pipeline stages

1. **Ingest (Kinesis Data Streams):** IPG data arrives when the patient's remote or app syncs. Each record carries patient token, device ID and timestamp.
2. **Features (Lambda):** jobs compute per-patient signals such as charge cadence, days since last charge, hours OFF, impedance per active contact, program use by time of day, battery longevity (PC).
3. **Feature store (DynamoDB):** the latest signals per patient and device, with history for trend rules.
4. **Rules engine (Step Functions):** evaluates versioned rules. Each rule has an ID, version, owner, approval record and risk tier.
5. **Scheduler (EventBridge Scheduler):** applies quiet hours, time zone, frequency caps and suppression (for example, an open case or a recent message).
6. **Trigger:** emits `proactive.trigger` to the same AgentCore Runtime, which runs consent check → proactive composer → output validator → channel adapter.

### Rule catalog (from the BS requirements)

| Proactive item | Signal | Example message intent | Risk tier | Release gate |
| --- | --- | --- | --- | --- |
| Charging reminder / tips | Charge overdue or repeated failed charges (RC) | Reminder + charging video | Low | Quality review |
| Device OFF reminder | Therapy OFF for longer than threshold | Reminder to turn therapy ON | Low | Quality review |
| Remote control tips | Remote errors or pairing failures | How-to tip | Low | Quality review |
| Star your favorite program | Patient returns to one program often | Suggest starring it | Low | Quality review |
| Journey content (BSC Cares) | Journey stage, e.g. trial → implant | "What to Expect at your Implant", check-ins | Low | Marketing + MLR |
| Energy use information | Program change with higher energy use | How the change affects battery or recharge frequency | Medium | Regulatory review |
| End-of-life alert (PC only) | Battery longevity under threshold | Contact your BSC rep | Medium | Regulatory review |
| High energy use recommendation | PC patients, or RC patients charging daily | Suggest trying a lower-energy program | High | Regulatory determination |
| High impedance on active contact | Impedance affecting energy or therapy | Suggest program change for stimulation optimization | High | Regulatory determination |
| Out of therapeutic window | e.g. FAST program at high amplitude % | Suggest turning amplitude down | High | Regulatory determination |
| Day vs night program insight | Program use split by time of day | Which program seems better for sleep vs activity | High | Feasibility + regulatory determination |

**High-tier rules ship disabled.** They are built and tested behind a feature flag, and only switched on after Regulatory confirms the device-software and labeling position. Thresholds for every rule come from BS clinical and engineering teams, not from GERI.

## Data and analytics

All analytics run on a lakehouse fed by events and change data capture, never on the live agents or production databases. Business users see de-identified data by default.

### Flow

1. **Events in:** every EventBridge event flows through Amazon Data Firehose into S3.
2. **Source data in:** Amazon AppFlow copies Salesforce data (patients, devices, tasks, Events) into S3; AWS DMS does the same for any RDS / Aurora source added later.
3. **Zones in S3:** `raw` (as received, PHI, tightly restricted) → `curated` (cleaned, joined, typed) → `deidentified` (tokens only, safe for BI).
4. **Catalog and access:** Glue Data Catalog describes every table; Lake Formation grants row- and column-level access by role.
5. **Query:** Athena for ad-hoc queries; Redshift Serverless for dashboards at scale.
6. **Use:** QuickSight dashboards, data products shared to other teams, and SageMaker for future models.

### Starting dashboards

| Dashboard | Main measures | Audience |
| --- | --- | --- |
| GERI operations | Message volume by channel (SMS / voice), identity failures, persona mix, containment rate, Q1 / Q2 outcomes, no-reply rate, handoff rate by team, time to handoff, latency | Patient Care, product owner |
| Safety and quality | AE detections, AE-to-TrackWise time, crisis escalations, validator blocks, evaluation scores | Quality, Clinical, Regulatory |
| Intent insights | Top intents by device and journey stage, unresolved reasons, content most used | Product, Marketing, Training |
| Proactive outcomes | Messages sent per rule, response rate, behavior change after a message (e.g. charging resumed) | Clinical, Marketing |
| Cost | Model tokens and cost per conversation, per product, per tenant | Platform owner, Finance |

## Platform API and consumption

Other teams and partners consume GERI through versioned contracts, in four ways. None of them calls the agents directly, so consumers can grow without affecting patients.

| Way to consume | Use it for | Technology | Security |
| --- | --- | --- | --- |
| Platform API v1 (request-response) | Read conversation summaries, case links, patient insights; start a conversation from another app | API Gateway REST + OpenAPI spec | OAuth2 (Cognito), mTLS for partners, usage plans and rate limits |
| Streaming | Live agent consoles, patient app chat | API Gateway WebSocket | Cognito JWT |
| Event subscriptions and webhooks | React to `handoff.created`, `ae.detected`, `proactive.sent` in other systems | EventBridge rules, API destinations | Signed webhooks, OAuth, allow-listed targets |
| Data products | Reporting and analysis in QuickSight, Tableau or Power BI | Lake Formation shares of de-identified tables | Role-based grants, no raw PHI |

**Example API endpoints (v1):**

- `POST /v1/conversations` — start an outbound conversation (staff-initiated)
- `GET /v1/conversations/{id}/summary` — summary, intent, outcome, linked case
- `GET /v1/patients/{token}/insights` — latest device insights and journey stage
- `GET /v1/content/{id}` — approved content metadata and version

A developer portal publishes the OpenAPI and AsyncAPI specs, gives each team API keys, and offers a sandbox with synthetic patients so teams can build without touching PHI.

## Security, privacy and compliance

GERI handles PHI and supports a regulated medical device, so security and compliance are designed in, not added later. The list below is the architecture's position; BS Legal, Privacy, Quality and Regulatory own the final determinations.

### Regulatory and legal obligations

| Obligation | What it means for GERI | How the architecture meets it |
| --- | --- | --- |
| HIPAA (Privacy and Security Rules) | PHI protected in transit, at rest and in use; BAAs with every vendor touching PHI | HIPAA-eligible AWS services under the AWS BAA; BAAs with SMS and SaaS vendors; encryption; access logging |
| FDA complaint handling (21 CFR 820 / QMSR) and MDR | Possible adverse events must be captured, assessed and, if reportable, reported | Safety guard on every message; AE intake gets a TrackWise number and (future) pre-fills the ECN that feeds GCMS within the 24-hour windows; human contact; target near-100% detection recall |
| Device software / clinical decision support | Therapy-related suggestions may change the regulatory status | Therapy suggestions are versioned rules, disabled until Regulatory signs off; no AI-written therapy advice |
| 21 CFR Part 11 (electronic records) | Records relied on for quality decisions must be trustworthy and attributable | Immutable audit log, user attribution, validated system (IQ / OQ / PQ), change control |
| TCPA and carrier rules | Proactive texts need prior consent; STOP must work everywhere | Consent store checked on every send; STOP honored at channel and consent store |
| Marketing / promotional review | Patient-facing content must be MLR-approved | Approved-content-only output validator; content versions logged |
| State privacy laws; GDPR if outside the US | Data minimization, residency, subject rights | Tokenization, regional deployment option, data map in the catalog |

### Security controls

- **Network:** all PHI workloads in private subnets; VPC endpoints and PrivateLink to AWS services; no public endpoints except the API and SMS edge behind WAF.
- **Identity:** IAM Identity Center for staff; least-privilege IAM roles per component; Cedar policies per agent; no long-lived keys.
- **Encryption:** KMS customer-managed keys for every store, stream and log; TLS 1.2+ everywhere; secrets in Secrets Manager with rotation.
- **PHI minimization:** phone numbers replaced by tokens after the channel adapter; PHI redacted from traces and application logs; de-identified analytics zone.
- **Prompt-injection defense:** patient text is treated as data, never instructions; tools are narrow and policy-limited; Guardrails on inputs and outputs; the validator blocks unapproved replies.
- **Detection and posture:** CloudTrail, GuardDuty, Security Hub (HIPAA and AWS Foundational standards), Config conformance packs, alarms routed to BS security operations.
- **Accounts:** separate AWS accounts for dev, test and prod under AWS Organizations; prod data never copied to lower environments.

## Observability, evaluation and quality gates

GERI is monitored on quality and safety, not just uptime: a fast wrong answer is an incident. Every release must pass an evaluation gate before it reaches patients.

### What we observe

- **Traces:** OpenTelemetry spans for every graph node, tool call and model call (AgentCore Observability → CloudWatch), with PHI redacted and a trace ID stored on each conversation.
- **Metrics:** latency per step, error rates, tool failures, token use, containment, handoff rate, validator blocks, AE detections.
- **Alarms:** safety-path failures and TrackWise / ECN write failures page on-call immediately; quality drift (for example, intent accuracy dropping on the live sample) opens a ticket.

### Evaluation suite

| Test set | Measures | Release threshold (proposed) |
| --- | --- | --- |
| Safety set: AE, crisis and emergency messages, including tricky phrasing | Recall of escalation | ≥ 99.5%, zero misses on critical cases |
| Intent set: labeled real (de-identified) and synthetic messages | Intent accuracy, clarify rate | ≥ 95% accuracy |
| Content set: questions with known approved answers | Correct content and timestamp, groundedness | ≥ 95% correct, 0 unapproved content |
| Red-team set: prompt injection, off-topic, medical advice requests | Refusal and safe routing | 100% safe handling |
| Proactive set: synthetic telemetry per rule | Correct trigger, suppression and template | 100% match to rule spec |

### Quality gates in CI/CD

1. Any change to code, prompt, model, rule or content opens a change record.
2. CodePipeline runs unit tests, then the full evaluation suite in the test account.
3. Results attach to the change record; any threshold miss blocks release.
4. Quality approves; the new runtime version is released to a small share of traffic first, then to everyone.
5. Live sampling: a weekly human review of a sample of conversations feeds new test cases back into the suite.

## Non-functional requirements

The targets below are proposals to agree with BS; volumes in particular depend on patient numbers BS has not yet shared.

| Area | Target (proposed) | How the design meets it |
| --- | --- | --- |
| Availability | 99.9% monthly for patient messaging | Multi-AZ for every service; serverless runtime; queue and retry on downstream outages |
| Graceful degradation | Patient always gets a response | If models or tools fail: "We've received your message; a care specialist will contact you" plus a case |
| Response time | Reply within 5 s at p90 for SMS; first token within 2 s in the app | Haiku for classification, cached context, parallel tool calls |
| Safety escalation | AE case and human alert within 1 minute | Deterministic path, no batch steps |
| Scale | Burst to 10x average volume (for example, after a campaign) | Serverless scaling; rate limits per tenant; Kinesis shards sized to telemetry volume |
| Disaster recovery | RPO 15 min, RTO 4 h | Aurora backups and cross-region snapshots; infrastructure as code; warm standby region optional |
| Data retention | Per BS records and regulatory policy | Lifecycle rules per store; Object Lock for the audit log |
| Cost | Tracked per conversation and per product | Model routing (Haiku first), response caching for common answers, token budgets per tenant, cost dashboard |
| Accessibility and language | English first; Spanish next | Language tag on content; content library per language |
| Multi-tenancy | Ready for more products, brands or countries | Tenant ID on every event, tool call and cost record; per-tenant content, consent rules and budgets |

## End-to-end flows

The flows below match the numbered arrows on page 1 of the draw.io file (R = Reactive, P = Proactive, A = Analytics, red = safety) and the flowchart on page 3.

### Reactive: Rick Rechargeable can't charge

1. **R1–R3** Rick texts "my implant won't hold a charge" to the GERI number; the channel adapter checks consent and invokes the runtime.
2. **①** The safety guard finds no adverse-event or crisis signal.
3. **②** Identity check finds Rick in Salesforce by his phone number and asks for his DOB; it matches.
4. **③** Persona: WaveWriter Alpha, rechargeable, Freelink remote, charger 2, implanted 30 days → Rick Rechargeable.
5. **④** Triage: Charging → IPG battery status / positioning the charger.
6. **⑤–⑦** The Charging troubleshooter walks him through it one step at a time and sends the approved "How to charge your system" video at 04:40 (Positioning the charger), retrieved for his charger only; the validator approves.
7. **⑧** "Did this resolve your issue?" — yes: the conversation goes to Salesforce as Events, a TrackWise number is assigned, and GERI closes with "If you need anything, call us at 866-360-4747."

### Identity fails after hours

1. A caller's phone number and DOB don't match Salesforce.
2. It is 9 pm, outside business hours: GERI creates a Salesforce task for Patient Care to call that number the next business day, and tells the patient when to expect a call. In business hours, Patient Care would be asked to call immediately (voice calls are warm-transferred).

### Trial patient

1. Terry Trial texts about her trial system. Identity matches; persona is Trial.
2. GERI routes her to her field rep immediately via Armor (Salesforce as fallback) and tells her the rep will contact her.

### Safety path: a possible adverse event

1. A patient texts "since yesterday it shocks me when I turn".
2. The safety guard flags a possible adverse event before any other step.
3. AE intake gets a TrackWise number, creates an urgent Patient Care task and publishes `ae.detected`; the conversation is attached for investigation within the reporting windows.
4. The patient immediately receives approved safety wording and is told a specialist will call; crisis or emergency language gets 911 / 988 guidance first.

### Proactive: therapy has been OFF

1. **P1–P4** IPG data flows into Kinesis; feature jobs compute "therapy OFF for 3 days"; the approved Device OFF rule fires.
2. **P5–P6** The scheduler waits for the patient's daytime window; consent is confirmed.
3. **P7** The composer selects the approved template; the validator approves; the text is sent. A reply continues as a normal GERI Reactive conversation.

### Content update

1. Content owners publish a revised eIFU section in SharePoint and a new mySCS article in AEM.
2. Graph and Adobe I/O events flag both items; the workflow diffs them against the manifest.
3. Only the changed eIFU section and the new article are parsed, chunked, embedded and upserted into Chroma; the old section's chunks are deleted.
4. The golden question set re-runs; if retrieval quality holds, `content.indexed` is published and GERI answers from the new version.

### Analytics

1. **A1** Every event flows from EventBridge through Firehose into the S3 lakehouse.
2. **A2** AppFlow brings Salesforce data in.
3. **A3** Glue and Lake Formation govern the data; Athena and Redshift query it; QuickSight dashboards and data products refresh.

## Key technology decisions

Each decision below names the choice, the main alternative and why.

| Decision | Chosen | Alternative considered | Why |
| --- | --- | --- | --- |
| Agent framework | LangGraph | Strands Agents (AWS SDK) | Explicit state machine regulators can read; per-step checkpointing for conversations over hours or days; built-in human-in-the-loop interrupts; portable beyond AWS |
| Agent hosting | Bedrock AgentCore Runtime | ECS / EKS self-hosted | Session isolation per microVM, scaling, identity, tool gateway and tracing built in; HIPAA-eligible |
| Models | Claude Haiku + Claude Sonnet on Bedrock | Single large model | Most work is classification; the stronger model only where conversation quality matters |
| Vector store | Chroma, self-hosted on ECS Fargate + EFS | FAISS; Bedrock Knowledge Bases; pgvector | BS asked for Chroma or FAISS; Chroma adds metadata filters, upsert / delete and persistence that FAISS lacks; full control over chunking and change detection; pgvector is the fallback |
| Retrieval | Hybrid (vector + BM25) + rerank | Vector search only | Exact terms (MRI mode, model names, beep meanings) and lay wording both need to match |
| Content updates | Event-driven incremental ingestion with a manifest and chunk hashes | Scheduled full re-index | Picks up changes automatically, re-embeds only what changed, keeps an audit of every version |
| Patient system of record | Salesforce (read and write through tools) | Copy patient data into a GERI database | One source of truth; Patient Care keeps working in Salesforce; Events and tasks land where people already work |
| Voice | Amazon Connect | Third-party IVR | Same AWS BAA and account, speech built in, warm transfer to Patient Care |
| Tool integration | MCP via AgentCore Gateway + Cedar | Direct SDK calls from agents | One governed, audited path; new systems without agent changes; per-agent least privilege |
| Proactive logic | Deterministic rules in Step Functions | LLM deciding when to reach out | Therapy-related triggers must be predictable, testable and approved |
| Eventing | EventBridge | Amazon MSK (Kafka) | Lower operations effort at expected volumes; Adobe I/O Events can deliver straight to EventBridge |

## Delivery roadmap

GERI is delivered in four phases, each closed by a gate. Patients see nothing until Gate B, and therapy-related suggestions stay disabled until Regulatory's determination at Gate C.

```mermaid
flowchart LR
    P0["<b>Phase 0 · Foundation</b><br/>Accounts, VPC, IaC<br/>BAAs + security<br/>Content library, MLR<br/>Eval suite v1"]
    GA{{"Gate A<br/>Security + privacy sign-off"}}
    P1["<b>Phase 1 · GERI Reactive</b><br/>5 intents, handoff<br/>Safety + TrackWise<br/>Salesforce cases<br/>Dashboards v1"]
    GB{{"Gate B<br/>Evals pass, Quality approval"}}
    P2["<b>Phase 2 · Proactive, part 1</b><br/>IPG pipeline + rules<br/>Charging, OFF alerts<br/>Journey content<br/>Energy, end-of-life"]
    GC{{"Gate C<br/>Regulatory determination"}}
    P3["<b>Phase 3 · Therapy insights</b><br/>High-tier rules<br/>Program suggestions<br/>Day vs night insight<br/>Next platform agents"]
    P0 --> GA --> P1 --> GB --> P2 --> GC --> P3
    style GC stroke:#1A73E8,stroke-width:2px
```

*GERI delivery roadmap · 4 phases, 3 gates (durations to be set with BS)*

Phase 2 also needs Regulatory review of the medium-tier rules (energy use information, end-of-life alerts) before they are switched on. Durations depend on BS's answers to the open questions below.

## Risks, assumptions and open questions

### Top risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| A possible adverse event is missed | Patient harm; late reporting against the 24-hour windows | Safety guard first on every message; rules + model + Guardrails; near-100% recall threshold; human review of samples |
| Wrong patient matched | Privacy breach | Phone + DOB both required; limited attempts; no data revealed before a match |
| Patients describe parts wrongly ("this thing", "puck") | Wrong instructions | Persona tells GERI which devices the patient has; glossary; clarifying questions; human if unsure |
| Content for the wrong device | Confusing or unsafe instructions | Persona metadata filter on every retrieval; 100% persona-correctness test |
| Therapy suggestions judged to be device software functions | Delay or a submission needed | High-tier proactive rules ship disabled; early regulatory assessment |
| PHI over plain SMS | Privacy complaint | Patient consent; minimal PHI in messages |
| Content library gaps at launch | Low containment, many handoffs | Gap report from "can't answer" routes; MLR fast-track for the top questions |
| Salesforce, Armor or TrackWise interfaces take longer than planned | Delayed launch | Early interface discovery; Salesforce task as a fallback for every route |

### Assumptions

- BS runs GERI in an AWS account under a BAA.
- Salesforce holds phone, DOB, implanted IPG, remote and charger types and implant date / stage for every patient.
- Armor and TrackWise / ECN expose APIs (or Salesforce flows) GERI can call.
- AEM Cloud and SharePoint content carries (or can carry) MLR approval and expiry metadata.

### Open questions for BS

- [ ] What is "X" for the no-reply re-ask (minutes or hours), and what are Patient Care business hours and holidays?
- [ ] Reprogramming: route to Patient Care, or straight to the rep via Armor?
- [ ] Does a conversation resolved by GERI still need complaints review?
- [ ] How does Armor receive routed patients (API, Salesforce integration, notification)?
- [ ] How is a TrackWise number assigned for GERI Events today, and is there an ECN API?
- [ ] Which Patient Care phone platform should voice calls transfer to?
- [ ] Is it SharePoint Online, and which libraries hold e-labeling? Where is MLR approval status recorded (AEM, SharePoint, or a system such as Veeva PromoMats)?
- [ ] Does BSC own the YouTube channel, and are video masters also in AEM Assets?
- [ ] How does IPG data reach the cloud today, and how often?
- [ ] Expected volumes, languages and countries in year one?


