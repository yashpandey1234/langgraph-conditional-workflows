# LangGraph Conditional Workflows — Branching Logic & Decision-Based Routing

A follow-up learning repo exploring **conditional edges** in LangGraph — graphs that dynamically choose which path to take next based on computed state, instead of always following a fixed sequence — applied to both a deterministic (quadratic equation solver) workflow and an LLM-powered (customer review triage) workflow.

## 📌 Why this repo

The earlier repos covered sequential chains and parallel fan-out/fan-in. Real systems also need to **make decisions** — "if X, go here; if Y, go there." This repo documents learning `add_conditional_edges`, the LangGraph mechanism for building graphs whose execution path branches based on runtime state, not just a fixed structure.

## 🧠 Concepts Learned

- **Conditional edges (`add_conditional_edges`)** — routing execution to different nodes based on a router function's return value, instead of a single fixed `add_edge`.
- **Router functions with `Literal` return types** — writing a function like `check_condition(state) -> Literal["real_roots", "repeated_roots", "no_real_roots"]` so the graph knows exactly which named node to jump to next.
- **Multiple terminal branches converging to `END`** — different paths through the graph, each independently reaching `END` (e.g., real roots / repeated roots / no real roots all end the graph, but via different logic).
- **Mathematical branching logic** — using the discriminant of a quadratic equation to decide between three qualitatively different outcomes (two real roots, one repeated root, no real roots).
- **Sentiment-based LLM routing** — classifying a customer review as `positive`/`negative` (via structured output) and routing to a completely different downstream node depending on that classification.
- **Nested/chained conditional + structured output** — combining a router (`check_sentiment`) with structured Pydantic schemas (`SentimentSchema`, `DiagnosisSchema` using `Literal` fields for issue type, tone, urgency) to build a multi-stage decision pipeline.
- **Two-stage negative-path handling** — for negative reviews, first running a diagnosis node (extracting issue type/tone/urgency as structured data) and only then generating a tailored empathetic response — decision logic feeding into generation, not just a single LLM call.

## 🛠️ Tech Stack

| Category | Tools/Libraries |
|---|---|
| Orchestration | [LangGraph](https://pypi.org/project/langgraph/) (`add_conditional_edges`) |
| LLM Framework | [LangChain](https://python.langchain.com/) (`langchain-core`, `langchain-groq`) |
| LLM Provider | [Groq API](https://groq.com/) — `llama-3.3-70b-versatile` |
| Structured Output | [Pydantic](https://docs.pydantic.dev/) (`BaseModel`, `Field`, `Literal` types) |
| Language | Python 3.11+ (`typing.Literal` for type-safe routing) |
| Env Management | `python-dotenv` |
| Notebook Environment | Jupyter Notebook |

## 📂 Notebooks in this repo

| Notebook | What it demonstrates |
|---|---|
| `6_quadratic_equation.ipynb` | A **deterministic branching** graph: computes a quadratic's discriminant, then conditionally routes to one of three nodes (`real_roots`, `repeated_roots`, `no_real_roots`) depending on the discriminant's sign. |
| `7_review_reply_workflow.ipynb` | An **LLM-powered branching** graph: classifies a customer review's sentiment, then routes positive reviews straight to a thank-you response, while negative reviews go through a diagnosis step (issue type/tone/urgency extraction) before generating an empathetic, context-aware resolution message. |

## 🚀 Real-World Problems This Pattern Can Solve

The **conditional routing / decision-based branching** pattern is one of the most broadly applicable in workflow automation — anywhere the "next step" depends on a computed condition rather than being fixed:

- **Customer support triage & auto-response systems** — direct extension of the review-reply notebook: route happy customers to thank-you flows and unhappy customers to diagnosis → tailored resolution, cutting response time and improving consistency.
- **Automated form/application processing** — route an application to "approve," "reject," or "needs manual review" based on computed eligibility criteria (like the quadratic's three-way branch).
- **Chatbot/IVR-style conversational routing** — deciding which conversational branch to follow based on detected user intent, sentiment, or urgency.
- **Content moderation pipelines** — classify content severity, then route to auto-approve, auto-remove, or human-review queues.
- **Alerting/incident-response systems** — classify an incoming alert's severity/urgency (like `DiagnosisSchema`'s urgency field), then route to different escalation paths (page on-call, log for later, auto-resolve).
- **E-commerce order handling** — branch on payment status, inventory availability, or fraud-risk score to route orders to fulfillment, hold, or manual review.
- **Medical/insurance triage assistants** — route based on computed severity of symptoms or claim complexity to the appropriate next step (self-care advice, appointment booking, escalation to a specialist).
- **Educational adaptive learning systems** — route a student to remedial content, standard content, or advanced content based on a computed performance/mastery score.

The common thread: **whenever the correct next action depends on evaluating a condition (mathematical, classification-based, or rule-based) rather than always doing the same thing next**, `add_conditional_edges` is the right building block.

## ⚙️ Setup

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the root (use `.env.example` as a template) and add your own key:

```
GROQ_API_KEY="your-groq-api-key-here"
```

Then run any notebook via Jupyter:

```bash
jupyter notebook
```

## 📦 requirements.txt

```
langgraph
langchain-core
langchain-groq
python-dotenv
pydantic
```

## 🗺️ Next Steps / Roadmap

- [ ] Add cyclical graphs (loops) — e.g., retry a diagnosis until confidence is high enough
- [ ] Combine conditional edges with parallel fan-out (branch, then run multiple parallel checks within a branch)
- [ ] Add human-in-the-loop approval before executing certain branches (e.g., "needs manual review")
- [ ] Persist routing decisions (checkpointing) for audit/debugging of why a particular path was taken
- [ ] Build a full support-ticket system combining this repo's routing with the earlier repos' parallel evaluation pattern

---

*This repo is a continuation of my LangGraph learning log, focused on conditional/branching workflow patterns.*
