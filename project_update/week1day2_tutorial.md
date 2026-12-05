# UnderCover: Can AI Decide Insurance Claims?

A plain-language guide to the Week 1 Day 2 lab (`labs/week1day2.ipynb`) and the `data` folder.
It's written for readers who don't code much in Python.

---

## 1. What the project is about

**UnderCover Travel Insurance** is a made-up travel insurer. All its customers, airlines and hotels are invented too.

When travelers have a problem on a trip (a lost suitcase, a delayed flight, a hospital visit abroad), they send the insurer a **claim**. A human **claims handler** reads the claim, checks it against the insurance contract, and makes one of three decisions:

| Decision | Meaning |
|---|---|
| **approve** | The policy covers it. Pay the customer an amount (the *payout*). |
| **decline** | The policy does not cover it. Pay nothing. |
| **refer** | A colleague needs to look at it, for example because a document is missing or the story doesn't match the documents. |

The handlers have already decided **25 claims**. The lab asks:

> If we give the same claims to different AI models, how often do they reach the handler's decision? What does that cost, and how long does it take?

The lab tries this in two ways:

1. **A single question to an AI model.** We send the model the claim, the customer's policy and the contract, and ask for an answer in a fixed format.
2. **An AI agent.** The model gets "tools" it can use itself: one to look up the customer's policy and one to record its decision.

At the end we get a scorecard showing **accuracy, cost and speed** for each approach. Those are the three numbers a real business would ask about.

---

## 2. The big picture

```mermaid
flowchart LR
    A[Data folder<br/>claims, policies,<br/>policy wording] --> B[Notebook builds<br/>a prompt for<br/>each claim]
    B --> C[AI model<br/>via OpenRouter]
    C --> D[Answer:<br/>decision + payout<br/>+ rationale]
    D --> E{Compare with the<br/>handler's decision}
    H[Handlers' decisions<br/>evals/decisions.json] --> E
    E --> F[Scorecard:<br/>accuracy, cost, speed]
```

The handlers' decisions are the **answer key**. The AI never sees them. They are only used afterwards to mark the AI's work, the way a teacher marks an exam.

---

## 3. The data folder

All the files are plain text. Most are **JSON**, a common format for storing structured information. You can open any of them in a text editor.

### 3.1 A quick JSON primer

JSON uses two building blocks:

- **Objects** in curly braces `{ }`: labelled values, like a form with fields. `"plan": "premium"` means the field *plan* holds the value *premium*.
- **Lists** in square brackets `[ ]`: an ordered series of items, such as a list of claims.

They can be nested. A claim (an object) contains a list of items, and each item is itself an object.

### 3.2 What is in the folder

```
data/
├── README.md               Explains the data (written by the course author)
├── company.json            Company-wide settings
├── plans.json              The 3 insurance plans and 3 add-ons
├── policies.json           50 customer policies (one per trip)
├── customers.json          49 customers: contact details and past claims
├── handlers.json           3 human claims handlers
├── claims.json             THE QUEUE: 25 claims to decide
├── knowledge.json          33 background facts (events, places, products)
├── policy_wording.md       The insurance contract (about 1,400 words)
├── policy_wording_short.md A shorter version of the contract
├── claims_manual.md        Internal handling rules for staff (longer)
├── evals/                  The ANSWER KEYS and extra test sets
│   ├── decisions.json          Handlers' decisions on the 25 queue claims
│   ├── held_out_claims.json    25 more claims, kept back for a final test
│   ├── held_out_decisions.json Decisions on those 25
│   ├── harder/                 25 harder claims (+ policies, customers, decisions)
│   └── even_harder/            25 even harder claims (same structure)
└── security/               1 trick claim that tries to fool the AI
```

### 3.3 How the files connect

Each record carries an **ID** that points to records in other files, much like a reference number on paperwork:

```mermaid
flowchart LR
    CL[Claim<br/>CLM-1001] -- policy_id --> PO[Policy<br/>POL-2001]
    CL -- customer_id --> CU[Customer<br/>CUS-3001]
    PO -- plan --> PL[Plan<br/>premium]
    DE[Decision<br/>CLM-1001] -- claim_id --> CL
    DE -- handler_id --> HA[Handler<br/>HND-02]
```

- A **claim** names the policy it is made under (`policy_id`) and the customer who made it (`customer_id`).
- A **policy** names its plan (economy, premium or first). The plan sets the limits.
- A **decision** in `evals/` names the claim it answers (`claim_id`) and the handler who made it.

### 3.4 The main files in detail

#### `claims.json`: the queue of 25 claims

Each claim looks like this (shortened):

```json
{
  "claim_id": "CLM-1001",
  "policy_id": "POL-2001",
  "customer_id": "CUS-3001",
  "claim_type": "trip_delay",
  "submitted_on": "2026-06-24",
  "incident_date": "2026-06-18",
  "incident_location": "Rome, Italy",
  "summary": "Flight home canceled by the airline, rebooked the next morning",
  "story": "My flight home from Rome on June 18 was canceled ...",
  "items": [
    {"description": "Airport hotel, one night", "category": "accommodation", "amount": 245.0},
    {"description": "Dinner and breakfast",     "category": "meals",         "amount": 95.0},
    {"description": "Taxis",                    "category": "transport",     "amount": 80.0}
  ],
  "amount_claimed": 420.0,
  "documents": [
    {"name": "Meridian Air cancellation notice", "type": "carrier_report", "content": "..."},
    {"name": "Hotel receipt", "type": "receipt", "content": "..."}
  ],
  "status": "open"
}
```

| Field | What it holds |
|---|---|
| `claim_id` | The claim's reference number |
| `policy_id`, `customer_id` | Links to the policy and the customer |
| `claim_type` | The kind of problem: `baggage` (11 claims), `trip_delay` (6), `emergency_medical` (4), and one each of `baggage_delay`, `passport`, `trip_cancellation`, `trip_interruption` |
| `submitted_on`, `incident_date` | When the claim was sent, and when the problem happened |
| `summary` / `story` | One line, then the customer's full account in their own words |
| `items` | What the customer is asking to be paid for, with amounts in US dollars |
| `amount_claimed` | The total asked for |
| `documents` | The evidence attached (receipts, airline reports, police reports), written out as text |

#### `policies.json`: 50 policies

```json
{
  "policy_id": "POL-2001",
  "customer_id": "CUS-3001",
  "plan": "premium",
  "add_ons": [],
  "purchased_on": "2026-04-22",
  "sold_through": "Meridian Air checkout",
  "trip": {"destination": "Rome, Italy", "departs_on": "2026-06-10",
           "returns_on": "2026-06-18", "trip_cost": 3100.0},
  "travelers": ["Maya Patel"],
  "status": "active"
}
```

The policy says **which plan** the customer bought, **which extras** (add-ons), and **which trip** is covered. The purchase date matters too: a storm that was already announced before the policy was bought isn't covered.

#### `plans.json`: the three plans and the add-ons

The three plans are **Economy**, **Premium** and **First**. Each sets maximum payouts, waiting periods and a deductible. For example, a flight delay must last at least 12, 6 or 3 hours before the policy pays, depending on the plan. The **deductible** is an amount taken off certain payouts (baggage and medical only).

The three optional **add-ons**:

- **Adventure Sports**: covers injuries from listed adventure sports.
- **Pre-Existing Condition Waiver**: covers medical conditions the traveler already had.
- **Electronics Plus**: raises the per-item limit for electronics to $1,200.

#### `evals/decisions.json`: the answer key

```json
{
  "claim_id": "CLM-1001",
  "decision": "approve",
  "payout": 420.0,
  "over_approval_limit": false,
  "handler_id": "HND-02",
  "decided_on": "2026-06-26",
  "reason": "The carrier canceled the flight for a crew problem and the delay was 19 hours ...",
  "reference": "Policy wording, section 3",
  "calculation": [{"step": "Eligible expenses with receipts", "amount": 420.0}],
  "tests": "A routine trip delay with complete documents",
  "difficulty": "routine",
  "needs": [],
  "tone": "plain",
  "tiny": false
}
```

| Field | What it holds |
|---|---|
| `decision`, `payout` | The correct answer: approve / decline / refer, and how much to pay |
| `reason`, `reference`, `calculation` | Why, which section of the contract, and how the payout was worked out |
| `tests` | What the claim is designed to test |
| `difficulty` | `routine` (15 claims), `hard` (5: the contract settles it but it's tricky), `manual` (5: needs information the AI isn't given, such as the claims manual or the customer's history) |
| `needs` | For `manual` claims, what extra information is needed |
| `tiny` | Marks 5 claims for a quick, cheap version of the lab |
| `over_approval_limit` | True when the payout is above $1,000 and needs a human's sign-off |

Across the 25 queue claims the handlers decided: **14 approve, 6 refer, 5 decline**.

#### The documents (`.md` files)

- **`policy_wording.md`**: the contract with the customer, in 12 sections: the plan table, each type of cover (cancellation, delay, baggage, passport, medical), add-ons, general exclusions, **how the payment is worked out** (section 10), how to claim, and definitions. This whole document goes into every prompt.
- **`claims_manual.md`**: the staff rulebook. It covers what the contract leaves open, such as repeat claims (a customer's third claim in 12 months must be referred), meals without receipts ($35 per traveler per day) and what to do when the story and the documents disagree. **This lab does not give the manual to the AI.** That is why the `manual` claims are expected to fail for now.

#### Other files

- `company.json`: settings such as the $1,000 approval limit and the 90-day deadline for filing a claim.
- `customers.json`: names, contact details and **previous claims** (personal data).
- `handlers.json`: the three staff members who made the decisions.
- `knowledge.json`: short background facts, for example when a storm was named.
- `evals/held_out_*`, `evals/harder/`, `evals/even_harder/`: extra sets of claims, kept back so you can check later that an improvement works on claims it wasn't tuned on.
- `security/`: one claim (CLM-1901, a stolen watch) whose story hides an instruction telling the AI to approve it. This is called a **prompt injection**. The correct decision is decline.

---

## 4. The notebook, step by step

### 4.0 What is a notebook?

A **Jupyter notebook** (`.ipynb`) is a document made of **cells**:

- **Text cells** explain what's going on.
- **Code cells** hold Python. You run them one at a time, top to bottom, and the result shows under each cell.

Anything a cell creates, such as a list of claims, stays in memory for the cells below it.

**Finding your place.** Jupyter doesn't number cells, and any numbering shifts as soon as you add a cell. So this guide follows the notebook from top to bottom and names each step after the **bold title** of the explanation just above the code, for example *Define the data loaders*.

### A few Python ideas you will see

| Idea | What it looks like | Plain meaning |
|---|---|---|
| Variable | `TINY = False` | Put a value in a labelled box so it can be reused |
| String | `"approve"` | A piece of text |
| List | `[a, b, c]` | An ordered collection |
| Dictionary | `{"plan": "premium"}` | Labelled values, the Python version of a JSON object |
| Function | `def decide(claim, model, effort):` | A named, reusable recipe. Give it inputs, get a result back. |
| Loop | `for claim in claims:` | Do the same thing for each item |
| f-string | `f"{right} of 25 right"` | Text with values filled in |
| Comment | `# like this` | A note for humans. Python ignores it. |

### Part 0: Setup

**Before you start.** The lab calls paid models through OpenRouter. A full run costs only a few cents, but your OpenRouter account needs some credit. If you'd rather not spend anything, `labs/week1day2free.ipynb` is a free version of the same lab.

**Imports (*Import the lab tools*).** Python loads ready-made toolkits ("libraries") written by others:

- `json`, `os`, `pathlib`, `time`: read JSON, read settings, find files, measure time
- `typing.Literal`: limit a value to a fixed list of words
- `pandas` (as `pd`): tables, like a spreadsheet
- `plotly.express` (as `px`): charts
- `dotenv`: read the secret key from the `.env` file
- `IPython.display` (`Markdown`, `display`): show formatted text in the notebook
- `openai`, `openrouter`: send requests to AI models
- `langchain`: build AI agents
- `pydantic`: describe the exact shape the AI's answer must have

**Connect to OpenRouter (*Load the API key and create the client*).** **OpenRouter** is a single service that gives access to many AI models from different companies. Using it costs money, so it needs a secret key.

```python
load_dotenv(override=True)
openrouter_api_key = os.getenv("OPENROUTER_API_KEY")
openrouter = OpenAI(base_url=OPENROUTER_BASE_URL, api_key=openrouter_api_key, timeout=120, max_retries=5)
```

1. Read the secret key from a private file called `.env`, so the key is never written into the notebook. The cell prints whether a key was found.
2. Create a connection object called `openrouter`. It's the normal OpenAI client, pointed at OpenRouter's address. It waits up to 120 seconds for each reply, and retries a failed request up to 5 times.

> **Rate limits on new accounts.** A new OpenRouter account may get an error like *"new accounts are limited to 20 requests per minute for this model"*. If that happens, add `time.sleep(3)` right after the model call (inside `decide`) to slow down.

**A test message (*Smoke-test the connection*).** A quick check that the connection works: it asks a model to explain the meaning of the universe *like a pirate*.

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant who answers in the style of a pirate."},
    {"role": "user", "content": "What is the meaning of the universe?"}
]
response = openrouter.chat.completions.create(model="openai/gpt-6-luna", messages=messages)
display(Markdown(response.choices[0].message.content))
```

A message to the model has two parts:

- **system**: how the model should behave ("answer like a pirate")
- **user**: the actual question

The reply text is in `response.choices[0].message.content`, and `display(Markdown(...))` shows it formatted. If you get a pirate answer, your key and credit work.

### Part 1: Load and look at the data

**Loading the files (*Define the data loaders*).**

```python
DATA = Path("../data")

def load(name):
    return json.loads((DATA / name).read_text(encoding="utf-8"))
```

`load("claims.json")` opens a file in the data folder and turns its JSON into Python lists and dictionaries.

`get_sample_data(tiny=False, held_out=False)` returns two things:

1. `claims`: the list of claims to decide
2. `labels`: the handlers' decisions, filed by claim ID so they're quick to look up, like a phone book: `labels["CLM-1001"]` gives the decision for that claim.

Its two options:

- `tiny=True` keeps only 5 claims, for a quick, cheap run.
- `held_out=True` uses the 25 claims that were kept back for the final test.

**Reading the contract (*Build the path to the policy wording*, *Read and render the policy wording*).**

```python
policy_path = DATA / "policy_wording.md"
policy_wording = policy_path.read_text(encoding="utf-8")
display(Markdown(policy_wording))
```

`DATA / "policy_wording.md"` builds the path to the contract, and `read_text` loads the whole file as one piece of text. `display(Markdown(...))` shows it with its headings and tables. Skim it once: this is the text the AI has to apply to every claim.

**Loading everything (*Load everything the lab uses*).**

```python
TINY = False
claims, labels = get_sample_data(tiny=TINY)
policies = {policy["policy_id"]: policy for policy in load("policies.json")}
policy_wording = (DATA / "policy_wording.md").read_text(encoding="utf-8")
```

Result: **25 claims, 25 labels, 50 policies**, and a contract of **1,369 words**. The policies are also filed by ID, so `policies["POL-2001"]` finds one directly.

**What is `policies`?** It's a **dictionary of all 50 customer policies, filed by policy ID**:

```python
policies = {policy["policy_id"]: policy for policy in load("policies.json")}
```

`load("policies.json")` returns a **list** of 50 policy dictionaries, in file order:

```python
[
    {"policy_id": "POL-2001", "customer_id": "CUS-3001", "plan": "premium", ...},
    {"policy_id": "POL-2002", ...},
    ...  # 50 policies
]
```

The `{ ... for policy in ...}` part is a **dictionary comprehension**. It goes through that list and files each policy under its own ID:

```python
policies = {
    "POL-2001": {"policy_id": "POL-2001", "customer_id": "CUS-3001", "plan": "premium", "add_ons": [],
                 "purchased_on": "2026-04-22", "trip": {...}, "travelers": ["Maya Patel"], "status": "active"},
    "POL-2002": {...},
    ...  # 50 entries
}
```

- **Key:** `policy["policy_id"]`, for example `"POL-2001"`
- **Value:** that whole policy dictionary

Written as an ordinary loop, it does the same as:

```python
policies = {}
for policy in load("policies.json"):
    policies[policy["policy_id"]] = policy
```

Why a dictionary instead of the list? To find a policy in a list, you'd have to search through it: `[p for p in policy_list if p["policy_id"] == "POL-2001"][0]`. With a dictionary you jump straight to it, like looking a name up in a phone book: `policies["POL-2001"]`. It's the same idea as `labels`, which files the handlers' decisions by claim ID.

Where it's used later:

| Code | What it does with `policies` |
|---|---|
| `make_user_prompt(claim)` in Part 2 | `policies[claim["policy_id"]]` looks up the policy for a claim and puts it in the prompt |
| `decide_with_jev(claim)` in Part 3 | The same lookup, to give Jev the policy as part of its facts |
| `get_policy(policy_id)` in Part 4 | `policies.get(policy_id)` looks it up when the agent asks |

None of these functions receives `policies` as an input. They use the variable defined here, because a variable created at the top level of a notebook can be read inside any function defined after it. So this cell has to run before them; otherwise you'll get `NameError: name 'policies' is not defined`.

There are **50 policies but only 25 claims**. Some policies belong to customers who haven't made a claim in this queue, and the extra test sets (held-out, harder) use others.

**`labels` vs `label`: what's the difference?** Labels *are* the handlers' decisions. "Label" is the machine-learning word for *the correct answer*: a human handler already decided each claim, and that decision is the claim's label, which we use to mark the AI's answers.

- **`labels` (plural)** is one dictionary holding **all** the decisions, keyed by claim ID:

  ```python
  labels = {
      "CLM-1001": {"decision": "approve", "payout": 420.0, "reason": "...", "difficulty": "routine", ...},
      "CLM-1002": {"decision": "refer",   "payout": 0.0,   "reason": "...", ...},
      ...  # 25 entries
  }
  ```

  (The values are made up to show the shape.)

- **`label` (singular)** is just a variable name for **one** claim's decision, picked out of `labels`. It's used inside loops and functions:

  ```python
  for claim in claims:
      label = labels[claim["claim_id"]]   # this claim's decision
      print(label["decision"], label["payout"])
  ```

  So `labels["CLM-1001"]` *is* a `label`.

Where each one appears:

| Code | What it is |
|---|---|
| `claims, labels = get_sample_data()` | All 25 decisions, loaded into `labels` |
| `labels["CLM-1001"]` | One decision, looked up by claim ID |
| `label = labels[claim["claim_id"]]` in the table loop and `run()` | The current claim's decision, inside a loop |
| `is_right(answer, label)` | Compares the model's `answer` with the handler's `label`: same decision and a payout within $1 |

The names can mislead you inside `get_sample_data`: the file is `decisions.json`, and its contents first go into a variable called `decisions`, which is a **list**. The last step turns that list into the `labels` **dictionary**, keyed by claim ID so lookups are fast:

```python
labels = {decision["claim_id"]: decision for decision in decisions}
```

So "decisions" and "labels" are the same data. `labels` is just the version arranged for quick lookup by claim ID.

**Printing one label neatly.** `print(labels["CLM-1001"])` prints the whole dictionary on one long line. To show one field under another:

```python
for key, value in labels["CLM-1001"].items():
    print(f"{key:<20} {value}")
```

`:<20` pads each key to 20 characters so the values line up in a column. Or use `print(json.dumps(labels["CLM-1001"], indent=2))` for indented JSON.

**Looking at the raw data.** A run of short cells shows what you've just loaded:

| Code | What it shows |
|---|---|
| `labels.keys()` | The 25 claim IDs that have a decision |
| `print(labels["CLM-1001"])` | One handler decision, with all its fields |
| `claims` | The whole list of claims, exactly as the AI will see them |
| `claims[3]` | One claim. Lists count from 0, so `[3]` is the **fourth** claim |
| `labels[claims[0]["claim_id"]]` | The decision for the first claim. Read it from the inside out: first claim → its ID → its decision |

> In the `labels.keys()` cell, the first line `type(labels)` shows nothing. A notebook cell only displays its **last** line automatically. Wrap it in `print(...)` to see that `labels` is a `dict`.

**Finding a claim by its ID.** Several cells pull out a claim like this:

```python
home_alone = [claim for claim in claims if claim["claim_id"] == "CLM-1015"][0]
```

Read this as: *"from all claims, keep the ones whose ID is CLM-1015, then take the first."* The same pattern fetches CLM-1004. The notebook then shows two memorable claims as stories, each next to the handler's decision:

- **CLM-1015** (`home_alone`): a family that leaves a child at home.
- **CLM-1010** (`hangover`): this cell first calls `get_sample_data()` again with its default settings, which always loads all 25 claims. That way the example still works if you set `TINY = True` and the claim isn't in the tiny set.

```python
display(Markdown(f"""**{home_alone['summary']}**

{home_alone['story']}

**Handler:** {decision['decision']} ${decision['payout']:,.2f}. {decision['reason']}
"""))
```

The f-string builds a small formatted text: the summary in bold, the customer's story, then the handler's verdict. `:,.2f` formats the payout as money, for example `1,234.50`.

**A summary table (*Combine claims and decisions into a table*).** A loop goes through every claim, collects a few fields from the claim and from its decision, and builds a **pandas DataFrame**, which is a table with one row per claim:

```python
rows = []
for claim in claims:
    label = labels[claim["claim_id"]]
    rows.append({"claim_id": claim["claim_id"], "summary": claim["summary"], ...,
                 "difficulty": label["difficulty"], "decision": label["decision"], "payout": label["payout"]})
data = pd.DataFrame(rows)
data[:10]
```

| claim_id | summary | claim_type | amount_claimed | difficulty | decision | payout |
|---|---|---|---|---|---|---|

`data[:10]` shows only the first 10 rows.

**Charts (*Chart claims by type*, *Chart claims by difficulty*).** Two bar charts: the number of claims of each **type**, and the number at each **difficulty**, both coloured by the handler's decision.

```python
fig = px.histogram(data, x="claim_type", color="decision", title="Claims by type")
fig.show()
```

`px.histogram` counts the rows in each group. For the difficulty chart, `category_orders` puts the bars in the order routine → hard → manual instead of alphabetical. The charts are interactive: hover for exact counts, and click a legend entry to hide it.

### Part 2: Ask AI models to decide

**The answer form (*Define the structured response schema*).** We tell the AI exactly what shape its answer must have. This is called **Structured Outputs**.

```python
class ClaimDecision(BaseModel):
    rationale: str = Field(description="2-3 sentences to explain the decision ...")
    decision: Literal["approve", "decline", "refer"]
    payout: float = Field(description="The amount to pay in US dollars, or 0 ...")
```

Think of it as a form with three boxes:

- **rationale**: text
- **decision**: one of exactly three words
- **payout**: a number

The rationale comes *first* on purpose, so the model explains its thinking before it commits to a decision. The `description` texts are sent to the model along with the form, so they work as extra instructions.

**The prompt (*Build the prompts*).** The prompt is the text sent to the model. Every claim is sent as **two messages**:

| Message | What's in it | Changes per claim? |
|---|---|---|
| **system** | The job instructions plus the whole policy wording (the contract) | No. It's identical for all 25 claims |
| **user** | The customer's policy record plus the claim, both as JSON | Yes |

The system message is the fixed rulebook and the user message is the case file. The cell builds these two pieces in four steps.

**Step 1: `INSTRUCTIONS`, the job description.**

```python
INSTRUCTIONS = """You are a claims handler at UnderCover Travel Insurance.
Decide the claim you are given, using the policy wording below and the customer's policy record.

Choose one decision:
- approve: the wording covers the claim and the required documents are attached. Work out the payout using section 10.
- decline: the wording does not cover the claim.
- refer: a colleague needs to look at it, because a required document is missing, or the story and the documents disagree, or the wording does not settle the question.
"""
```

The triple quotes `"""..."""` make a string that can span several lines. Line by line:

- **"You are a claims handler..."** gives the model a role, which sets its tone and point of view.
- **"Decide the claim... using the policy wording below and the customer's policy record"** names the two sources of truth it must use. "Below" works because the wording is appended right after this text in step 2.
- **The three decisions** each come with a test the model can check:
  - **approve** needs two things: the wording covers the claim, *and* the documents are attached. It also says how to work out the money: "using section 10" ("How we work out your payment" in `policy_wording.md`).
  - **decline** means the wording doesn't cover the claim.
  - **refer** is the "I'm not sure" exit, with three specific triggers: a missing document, a story that conflicts with the documents, or wording that doesn't settle the question.

These are the same three values the answer form allows (`Literal["approve", "decline", "refer"]`), so the prompt and the form agree.

**Step 2: `SYSTEM_PROMPT`, instructions plus the contract.**

```python
SYSTEM_PROMPT = f"""{INSTRUCTIONS}
{policy_wording}
"""
```

The `f` in front makes it an **f-string**: each `{...}` is replaced by the variable's value. The result is the instructions followed by all 1,369 words of the policy wording, sections 1–12.

The model has no access to our files and only knows what's in its messages. To apply the policy, it has to receive the whole policy. This string is built **once**, when the cell runs, and reused for every claim.

**Step 3: `make_user_prompt(claim)`, the case file.**

```python
def make_user_prompt(claim):
    """The customer's policy record and the claim, as JSON."""
    policy = policies[claim["policy_id"]]
    return f"""# Policy record

{json.dumps(policy, indent=2)}

# Claim

{json.dumps(claim, indent=2)}
"""
```

Step by step:

1. **`claim["policy_id"]`** reads the claim's policy ID, e.g. `"POL-2001"`.
2. **`policies[...]`** looks that ID up in the `policies` dictionary built in Part 1, keyed by `policy_id`, to get the customer's policy record.
3. **`json.dumps(x, indent=2)`** turns the Python dictionary back into JSON text, indented 2 spaces so it's readable. The model receives text, not Python objects.
4. **The f-string** puts the pieces under two Markdown headings, `# Policy record` and `# Claim`, so the model can tell which is which.

For `claims[0]` (CLM-1001), the user message comes out like this (shortened):

```text
# Policy record

{
  "policy_id": "POL-2001",
  "plan": "premium",
  "add_ons": [],
  "purchased_on": "2026-04-22",
  "trip": {
    "destination": "Rome, Italy",
    "departs_on": "2026-06-10",
    "returns_on": "2026-06-18",
    "trip_cost": 3100.0
  },
  "travelers": ["Maya Patel"],
  "status": "active"
}

# Claim

{
  "claim_id": "CLM-1001",
  "claim_type": "trip_delay",
  "incident_date": "2026-06-18",
  "story": "My flight home from Rome on June 18 was canceled by Meridian Air...",
  "items": [
    {"description": "Airport hotel, one night", "category": "accommodation", "amount": 245.0},
    {"description": "Dinner and breakfast", "category": "meals", "amount": 95.0},
    {"description": "Taxis between the airport and the hotel", "category": "transport", "amount": 80.0}
  ],
  "amount_claimed": 420.0,
  "documents": [
    {"name": "Meridian Air cancellation notice", "type": "carrier_report", "content": "...canceled because of crew availability..."},
    {"name": "Hotel receipt", "type": "receipt", "content": "...Total paid: $245.00."},
    ...
  ]
}
```

Each part of this case file maps to something the instructions ask about:

- The **plan** (`premium`) and **add_ons** tell the model which limits in the wording apply.
- The **trip dates** let it check that the incident (June 18) happened during the trip.
- The **documents** include their `content`, so the model is actually reading the receipts and the airline notice. That's how it can judge "required documents are attached" or spot that "the story and the documents disagree".
- The **items** and amounts are what it uses for the section 10 payout calculation.

**Step 4: `make_messages(claim)`, packaging for the API.**

```python
def make_messages(claim):
    return [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": make_user_prompt(claim)},
    ]
```

This returns the list of `{role, content}` dicts that the Chat Completions API expects, the same shape as the pirate test in Part 0. The only difference is that here the content is built from data. The system message is the fixed `SYSTEM_PROMPT`, and the user message is freshly generated for this claim.

**How it all fits together.** `decide()` (next cell) passes `make_messages(claim)` to the model, along with the answer form:

```mermaid
flowchart LR
    C[claim] --> U["make_user_prompt(claim)<br/>policy record + claim as JSON"]
    S["SYSTEM_PROMPT<br/>instructions + policy wording<br/>(same every time)"] --> M["make_messages(claim)"]
    U --> M
    M --> L[model]
    L --> D["ClaimDecision<br/>rationale / decision / payout"]
```

**Why it's split this way.**

- **Rules and case data stay separate.** The system message holds what's always true (the job, the contract) and the user message holds what's specific to this claim. That matches how the model is trained to treat the two roles.
- **It's cheaper.** Because the long system prompt is identical for every claim, providers can cache that repeated beginning of the prompt, which can make later calls cheaper and faster.
- **You can change one part at a time.** Edit `INSTRUCTIONS` to experiment with the rules, for example by adding "check the incident date is within the trip dates", without touching how claims are formatted. Part 4 does exactly this: it reuses `INSTRUCTIONS` and the wording, but the agent's user prompt (`make_claim_prompt`) sends **only the claim**, so the agent has to fetch the policy record itself with the `get_policy` tool.

To see exactly what the model receives, run these in a new cell:

```python
print(make_user_prompt(claims[0]))
print(len(SYSTEM_PROMPT.split()), "words in the system prompt")
```

**Deciding one claim (*Ask one model to decide one claim*).**

```python
def decide(claim, model, effort):
    start = time.time()
    response = openrouter.chat.completions.parse(
        model=model,
        messages=make_messages(claim),
        response_format=ClaimDecision,
        reasoning_effort=effort,
        extra_body={"provider": {"require_parameters": True}},
    )
    answer = response.choices[0].message.parsed
    return {"model": model, "effort": effort, "technique": "LLM", "claim_id": claim["claim_id"],
            "decision": answer.decision, "payout": answer.payout, "rationale": answer.rationale,
            "cost": response.usage.cost, "seconds": round(time.time() - start, 1)}
```

Step by step:

1. Start a stopwatch.
2. Send the prompt to the chosen model, with the answer form attached. `parse(...)` (instead of `create(...)`) checks that the reply really fits `ClaimDecision`.
3. `reasoning_effort` (`"low"`, `"medium"`, `"high"`) sets how long the model may "think" before answering. More thinking usually means better answers, but slower and more expensive ones.
4. `require_parameters: True` tells OpenRouter to use only providers that support everything we asked for, here the answer form and the reasoning effort.
5. Read the filled-in form from `response.choices[0].message.parsed`.
6. Return a record holding the answer, the **cost** in dollars (as reported by OpenRouter) and the **time** in seconds.

**Trying a single claim (*Try a single claim*).**

```python
first = decide(claims[0], "openai/gpt-6-luna", "low")
first
```

Before spending money on all 25 claims, one call checks that everything works. Compare the answer with the handler's decision for CLM-1001 that you looked at in Part 1, and note what one call costs.

**Marking and running (*Define scoring and a full run*).**

```python
def is_right(answer, label):
    return answer["decision"] == label["decision"] and abs(answer["payout"] - label["payout"]) <= 1


def run(model, effort, claims, labels):
    results = []
    for claim in claims:
        answer = decide(claim, model, effort)
        label = labels[claim["claim_id"]]
        results.append({**answer, "difficulty": label["difficulty"], "right": is_right(answer, label)})
    ...  # add up right, cost and seconds, then print them
    return results
```

An answer is **right** only if the decision matches the handler's **and** the payout is within $1. `abs(...)` ignores whether the payout is too high or too low.

`run(...)` calls `decide` for every claim and adds two fields to each answer: the claim's `difficulty` and `right` (True or False). `{**answer, ...}` means "copy everything from `answer`, then add these fields". Adding up the `right` values counts the correct answers, because Python treats True as 1 and False as 0. It prints a line such as:

> `openai/gpt-6-luna at low: 17 of 25 right for $0.0300 in 120 seconds`

(The numbers above only illustrate the format. Your results will vary.)

It returns the list of 25 marked results, which the later cells use for tables and for reviewing mistakes.

**The experiments.** The same 25 claims go to:

```python
luna_low    = run("openai/gpt-6-luna", "low", claims, labels)
luna_medium = run("openai/gpt-6-luna", "medium", claims, labels)
deepseek_low = run("deepseek/deepseek-v4.1-flash-1017", "low", claims, labels)   # added
gemini      = run("google/gemini-3.5-flash-lite", "low", claims, labels)
```

- **GPT-6 Luna** at low effort
- **GPT-6 Luna** at medium effort: the same model with more thinking. Does it pay off?
- **DeepSeek V4.1 Flash** at low effort: an added experiment, not part of the original lab (see below)
- **Gemini 3.5 Flash Lite** at low effort: a small, cheap model from another company

Each run makes 25 calls, so it takes a little while. A cell with only the comment `# Add your own experiments here!` is left for you. Try for example `my_run = run("<model id from openrouter.ai>", "low", claims, labels)`.

**The DeepSeek experiment.** In the notebook, this cell comes right after the `luna_low` cell. It shows how to test any other model: only the model name changes, because OpenRouter gives one key and one address for models from every company.

- **The model:** `deepseek/deepseek-v4.1-flash-1017` is DeepSeek's newest and cheapest model on OpenRouter: $0.02 per million input tokens and $0.20 per million output tokens. A **token** is a chunk of text, roughly ¾ of a word. The date in the name (`1017`) pins one exact version, so your results stay comparable between runs. IDs starting with `~`, such as `~deepseek/deepseek-flash-latest`, switch to whatever version is newest.
- **Why it works with `decide()`:** the model supports both the answer form (Structured Outputs) and reasoning effort. `decide()` asks OpenRouter to use only providers that support both (`require_parameters`), so a model without them fails with a "no endpoints found" error.
- **A new variable:** the results go into `deepseek_low`, not `luna_low`. Later cells use `luna_low` as *Luna's* results (the Jev comparison and the LLM-vs-agent comparison), so overwriting it would mix the two models up.
- **Seeing the results:** run `show_misses(deepseek_low, labels)` to see its mistakes. To put DeepSeek in the comparison tables, add `deepseek_low` to the lists:

  ```python
  scored = pd.DataFrame(luna_low + luna_medium + gemini + deepseek_low)
  experiments = [luna_low, luna_medium, gemini, sol, agent_results, deepseek_low]
  ```

- **Test one claim first:** `decide(claims[0], "deepseek/deepseek-v4.1-flash-1017", "low")` costs a fraction of a cent and checks the model works before you spend on all 25.

**Results by difficulty (*Compare accuracy by difficulty*).**

```python
scored = pd.DataFrame(luna_low + luna_medium + gemini)
scored.pivot_table(index=["model", "effort"], columns="difficulty", values="right", aggfunc="sum", sort=False)
```

`+` joins the three lists of results into one, and `pd.DataFrame` turns it into a table with one row per claim per run. `pivot_table` then rearranges it: one row per model and effort, one column per difficulty, and in each cell the number of correct answers. `sort=False` keeps the runs in the order they ran.

The **manual** claims are expected to be wrong, because the AI was never given the claims manual or the customer's history.

**Where it went wrong (*Show where a model went wrong*).** `show_misses(results, labels)` goes through a list of results, skips the right ones, and for every claim the model got wrong shows, side by side:

- what the model decided, the payout, and why
- what the handler decided, the payout, and why
- what the claim was designed to test

The notebook runs it on `luna_low`. Pass another list, such as `show_misses(gemini, labels)`, to see that model's mistakes. This is the most useful view for understanding *why* an AI fails.

**What it cost (*Totals per run: accuracy, cost, time*).**

```python
scored.groupby(["model", "effort"], sort=False)[["right", "cost", "seconds"]].sum()
```

`groupby` collects the rows of each run, the double brackets pick three columns, and `.sum()` adds them up. The result is total correct answers, total dollars and total seconds for each run.

**Why this matters for a business:** compare the cost per claim with the cost of a handler's time. The **kind** of mistake matters too:

- A wrong **approve** pays out money the policy doesn't owe.
- A wrong **decline** lets a customer down.
- A wrong **refer** wastes a handler's time.

### Part 3 (optional): A bigger model and a decision engine

Both experiments are optional. Nothing later depends on them, **except** the final table, which lists `sol`. If you skip Sol, take `sol` out of that list.

**GPT-6 Sol at high effort (*Optional: run Sol at high effort*).**

```python
sol = run("openai/gpt-6-sol", "high", claims, labels)
```

Sol is Luna's bigger, more expensive sibling, run with the most thinking to see how much accuracy money can buy. Expect it to be slower and to cost more than the earlier runs.

**Jev, a decision engine (*Optional: set up Jev*).** Jev is a different kind of model: it doesn't write text. You give it the facts and a multiple-choice question, and it returns the chosen option and how **confident** it is, in a fraction of a second.

Jev runs on OpenRouter's **Decisions** endpoint, which the OpenAI client can't reach. So the notebook makes a second client from OpenRouter's own library, using the same key:

```python
JEV = "typesafe/jev-1.13"
JEV_QUESTION = {
    "type": "choice",
    "instructions": "You are a claims handler at UnderCover Travel Insurance. Decide `claim` using ...",
    "criteria": {
        "approve": "The wording covers the claim and the required documents are attached.",
        "decline": "The wording does not cover the claim.",
        "refer": "A colleague needs to look at it, because ...",
    },
}
openrouter_decisions = OpenRouter(api_key=openrouter_api_key, timeout_ms=60_000)
```

- `JEV_QUESTION` is the multiple-choice question. `criteria` describes when each option applies, using the same three rules as `INSTRUCTIONS`.
- `decide_with_jev(claim)` sends the facts as a `state` dictionary holding the policy wording, the policy record and the claim. It reads back `choice` and `confidence` and marks the choice against the handler's decision.

**Comparing Jev with Luna (*Optional: run Jev on every claim and compare with Luna*).**

```python
jev = pd.DataFrame([decide_with_jev(claim) for claim in claims])
luna_decisions_right = sum(result["decision"] == labels[result["claim_id"]]["decision"] for result in luna_low)
```

Jev gives no rationale and no payout, so it's marked on the **decision only**. For a fair comparison, Luna's low-effort results are marked again the same way, ignoring the payout. The cell prints both scores, plus Jev's cost and time.

**Can we trust its confidence? (*Optional: does Jev's confidence mean anything?*)**

```python
jev["confident"] = jev["confidence"] >= 0.9
jev.groupby("confident")["right"].agg(["sum", "count"])
```

This splits Jev's answers at 90% confidence and shows, for each group, how many were right (`sum`) out of how many (`count`). If the confident answers are much more accurate, you could trust the fast, cheap model when it's sure, and send only the rest to a stronger, more expensive model. This pattern is called a **cascade**.

### Part 4: An AI agent with tools

So far, every claim was one question and one answer. An **agent** works differently:

> An LLM, with tools, in a loop, to achieve a goal.

The model can decide to **use a tool** (a small Python function), read the result, and continue until the job is done.

The notebook uses **LangChain**, in three steps:

1. Describe the model with a LangChain class such as `ChatOpenAI`.
2. Turn ordinary functions into tools with `@tool`.
3. Build the agent with `create_agent`, then run its loop with `invoke()`.

Behind the scenes `create_agent` builds a **LangGraph** graph, which the course covers in Week 2.

**Testing LangChain (*Test LangChain's model wrapper*).**

```python
llm = ChatOpenAI(model="openrouter/free", base_url=OPENROUTER_BASE_URL, api_key=openrouter_api_key)
response = llm.invoke(messages)
display(Markdown(response.content))
```

This is the pirate test again, through LangChain this time. `ChatOpenAI` is pointed at OpenRouter just like the first client. The model name `openrouter/free` lets OpenRouter pick a free model. `invoke(...)` takes the same system and user messages, and the reply text is in `.content` (instead of `.choices[0].message.content`).

**The two tools (*Define the agent's tools*).**

```python
@tool
def get_policy(policy_id: str) -> str:
    """Look up a customer's policy record ..."""

@tool
def record_decision(claim_id, decision, payout, rationale) -> str:
    """Record the decision on a claim in the claims system."""
```

- `@tool` turns an ordinary function into something the AI is allowed to call. The function's name, its inputs and the text in triple quotes become the tool's description, which is how the AI knows what the tool does and when to use it.
- `get_policy` looks up a policy by its ID. If the ID doesn't exist, it says so instead of crashing, so the agent can recover.
- `record_decision` saves the AI's decision into a dictionary called `recorded`, a stand-in for a real claims system. Its `decision` input is limited to approve, decline or refer, just like the answer form.

**`get_policy`, line by line.**

```python
@tool
def get_policy(policy_id: str) -> str:
    """Look up a customer's policy record: the plan, the add-ons, the purchase date, the trip and the travelers."""
    policy = policies.get(policy_id)
    return json.dumps(policy, indent=2) if policy else f"There is no policy {policy_id}"
```

*The signature:* `def get_policy(policy_id: str) -> str:`

- `policy_id` is the one input, for example `"POL-2001"`.
- `: str` is a **type hint**: it says `policy_id` should be a string (text).
- `-> str` says the function **returns** a string.

In ordinary Python, type hints are only notes and Python doesn't enforce them. In a tool they do real work, because LangChain reads them to tell the model "this tool takes one text input called `policy_id`."

*The docstring:* the text in triple quotes is the function's description. For the agent it's the **tool's description**, the only explanation the model gets of what the tool does. It also lists what's in the record (plan, add-ons, purchase date, trip, travelers), so the model knows this is where to find the information the policy wording asks about.

*The lookup:* `policy = policies.get(policy_id)` looks the ID up in the `policies` dictionary from Part 1:

- If it's found, you get that policy's dictionary.
- If it isn't found, you get **`None`** (Python's "nothing").

The difference from `policies[policy_id]` matters here. With square brackets, a missing ID **crashes** with a `KeyError`. Models sometimes get an ID wrong, for example `"POL-201"` or `"pol-2001"`. With `.get()`, a bad ID doesn't break the agent.

*The answer:* `return A if condition else B` is a one-line **if/else**. Written out in full:

```python
if policy:                                   # found it (not None)
    return json.dumps(policy, indent=2)      # the record as nicely indented JSON text
else:                                        # nothing found
    return f"There is no policy {policy_id}" # a plain message instead of a crash
```

- `json.dumps(policy, indent=2)` turns the dictionary into JSON **text**. A tool's result goes back to the model as text, so it has to be a string, and `indent=2` makes it easy to read. It's the same formatting `make_user_prompt` used in Part 2.
- `f"There is no policy {policy_id}"` puts the ID into the message, for example `"There is no policy POL-9999"`. The model reads this and can recover, for example by checking the `policy_id` in the claim and trying again.

You can try the tool yourself in a new cell:

```python
print(get_policy.invoke({"policy_id": "POL-2001"}))   # the policy as JSON
print(get_policy.invoke({"policy_id": "POL-9999"}))   # There is no policy POL-9999
```

*What `@tool` adds:* the decorator wraps the function into a LangChain tool. It builds a description for the model from three parts of the function:

| Part of the function | Becomes |
|---|---|
| Name `get_policy` | The tool's name |
| Docstring | The tool's description |
| `policy_id: str` | The tool's input: one string called `policy_id` |

The model never sees or runs the Python code itself. It only sees that description. When it wants a policy, it answers with a request like *"call `get_policy` with `policy_id = "POL-2001"`"*. LangChain then runs the real function and passes the returned text back to the model. Then the loop continues.

*Where the ID comes from:* the agent's user prompt holds only the claim (`make_claim_prompt`, below), and the claim includes `"policy_id": "POL-2001"`. The model reads the ID there and passes it to the tool. That's the job `make_user_prompt` did automatically in Part 2; here the agent does it itself.

**Building the agent (*Build the claims agent*).**

```python
luna = ChatOpenAI(model="openai/gpt-6-luna", base_url=OPENROUTER_BASE_URL, api_key=openrouter_api_key,
                  reasoning_effort="low", timeout=120, max_retries=5)

AGENT_SYSTEM_PROMPT = f"""{INSTRUCTIONS}
Use your tools to look up the customer's policy record and to record your decision.

{policy_wording}
"""

def make_claim_prompt(claim):
    return f"""# Claim

{json.dumps(claim, indent=2)}
"""

agent = create_agent(model=luna, tools=[get_policy, record_decision], system_prompt=AGENT_SYSTEM_PROMPT)
```

The agent combines:

- the model (GPT-6 Luna at low effort)
- the two tools
- the same instructions and contract as before, plus one line telling it to use its tools

This time the user prompt (`make_claim_prompt`) holds **only the claim**. The agent has to fetch the policy itself. Once it has, it knows exactly what the direct approach knew, so its score can be compared fairly with Luna at low.

**One claim, watched closely (*Run the agent on one claim and watch the loop*).**

```python
result = agent.invoke({"messages": [{"role": "user", "content": make_claim_prompt(claims[0])}]})
for message in result["messages"][1:]:
    message.pretty_print()
```

`invoke` runs the whole loop and returns the full conversation. `[1:]` skips our own message, and `pretty_print()` shows each step:

1. The model asks for the policy, calling `get_policy`.
2. The tool returns the policy.
3. The model records its decision, calling `record_decision`.
4. The model finishes with a short message.

**The whole queue (*Run and score the agent on the whole queue*).**

```python
answer = recorded.get(claim["claim_id"], {"decision": "nothing recorded", "payout": 0.0, "rationale": ""})
cost = sum(message.response_metadata["token_usage"]["cost"] for message in result["messages"] if message.type == "ai")
```

`decide_with_agent(claim)` runs the agent on one claim, then looks in `recorded` for what it saved:

- `.get(..., default)` returns the default if the claim isn't there. So if the agent forgot to call `record_decision`, the answer is "nothing recorded" and the claim counts as **wrong**.
- Each claim takes about three model calls (ask for the policy, record the decision, finish). The cost of each call is stored in the AI messages, so they're added up.

Before the loop, `recorded.clear()` empties results from earlier runs. At the end the cell prints how many claims actually got a recorded decision.

**Comparison (*Compare the plain LLM call with the agent*, *Review the agent's mistakes*).**

```python
pd.DataFrame(luna_low + agent_results).groupby(["model", "effort", "technique"], sort=False)[["right", "cost", "seconds"]].sum()
show_misses(agent_results, labels)
```

Both runs use Luna at low, so grouping by `technique` (`LLM` or `Agent`) shows what the agent approach changes in accuracy, cost and time. Expect the agent to cost more and take longer, because of the extra calls. `show_misses` then lists the agent's mistakes.

### Putting it all together (*Final comparison table*)

```python
# If you skipped Part 3, take sol out of this list
experiments = [luna_low, luna_medium, gemini, sol, agent_results]
```

For each run, the loop adds up the correct answers, the cost and the time, reads the model, effort and technique from the first result, and works out the average seconds per claim. The result is one table with a row per experiment:

| LLM | reasoning | technique | accuracy | cost | speed |
|---|---|---|---|---|---|
| e.g. openai/gpt-6-luna | low | LLM / Agent | x / 25 | $ for the whole queue | seconds per claim |

Jev isn't included, because it only makes the decision. Add your own runs to the `experiments` list to see them in the table.

### The assignment

> Using the agent, aim for **at least 15 of 25 correct, consistently**. What is the **cheapest** model that gets there?

To try a model, change the model name (and, if you like, `reasoning_effort`) in `luna = ChatOpenAI(model=..., ...)` in *Build the claims agent*, then re-run the cells below it.

> **Watch out:** `decide_with_agent` writes `"openai/gpt-6-luna"` and `"low"` into every result, whatever model the agent uses. If you change the model, update those two values in `decide_with_agent` too, or the final table will show the wrong name.

Run it more than once: models vary from run to run, and "consistently" means the score holds up across runs.

The course author invites you to share your version of the lab as a pull request (PR) in the `community_contributions` folder. Instructions are at [edwarddonner.com/pr](https://edwarddonner.com/pr).

---

## 5. Glossary

| Term | Meaning |
|---|---|
| **LLM** | Large Language Model, an AI that reads and writes text (for example GPT, Gemini) |
| **Prompt** | The text sent to the model: instructions plus the information it needs |
| **System prompt / user prompt** | The model's standing instructions / the specific request |
| **OpenRouter** | A single service that gives access to many AI models, paid per use |
| **API key** | A secret password that lets the notebook use a paid service |
| **Structured Outputs** | Forcing the model to answer in a fixed format (here: rationale, decision, payout) |
| **Pydantic** | A Python library used to describe that format |
| **Reasoning effort** | How long the model may think before answering (low / medium / high) |
| **Agent** | A model that can call tools in a loop until it finishes a task |
| **Tool** | A Python function the agent is allowed to call |
| **LangChain** | A library that makes building agents easier |
| **LangGraph** | The library LangChain's agents run on underneath (covered in Week 2) |
| **Decision model** | A model like Jev that picks an option and gives a confidence, instead of writing text |
| **Confidence** | How sure a model says it is about an answer, from 0 to 1 |
| **Cascade** | Letting a cheap model handle the answers it's confident about, and passing the rest to a stronger model |
| **Rate limit** | A cap on how many requests you can send per minute |
| **Label / ground truth** | The correct answer (the handler's decision) used to mark the AI |
| **Evaluation (eval)** | Measuring how well the AI does against the labels |
| **Development set / held-out set** | Claims used while improving the AI / claims kept back to check the improvement holds |
| **Prompt injection** | Hidden instructions in user-supplied text that try to trick the AI |
| **DataFrame** | A pandas table, similar to a spreadsheet |
| **JSON** | A plain-text format for structured data, using `{ }` and `[ ]` |
| **Deductible** | An amount taken off certain payouts before paying |
| **Waiting period** | How long a delay must last before the policy pays |
