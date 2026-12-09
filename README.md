# Wasil

For this project, I built Wasil, a multilingual public transport assistant that supports Arabic and English. It responds to riders, checks trip status, records complaints as simulated tickets, and answers questions about fares and service policies using the provided policy documents.

When a message is missing information needed to handle a request, Wasil asks for clarification or sends the case to a simulated staff queue. The assistant does not approve refunds; refund decisions remain with staff. The project uses synthetic data and is an educational prototype, not a live transport service.


## Training program

This project was completed for the SDAIA Academy training program **Building AI Agent Systems**.

## What the assistant can do

- Understand and respond in Arabic and English.
- Extract structured details from rider messages and validate required fields.
- Check a trip using get_trip_status.
- Create an in-memory complaint ticket using create_ticket.
- Retrieve relevant passages from Darb policy documents and cite them in policy answers.
- Abstain when the available evidence is insufficient.
- Apply a three-step limit to agent actions, mask sample personal information, and refer cases that need staff review.

## Example requests and responses

The following examples show the intended behavior of the local scripted assistant. Response wording may vary with the selected provider. Fare and transfer details match policy P01.1; trip details are examples from the synthetic trip service.

### Arabic

**Policy question**

- Rider: كم سعر الرحلة المفردة عبر منطقتين؟
- Wasil: أجرة الرحلة المفردة عبر منطقتين أو أكثر هي 6 ريالات، وتشمل التنقل بين المترو والحافلة خلال 90 دقيقة من أول استخدام. [P01.1]

**Trip status**

- Rider: تأخرت رحلة المترو M1 يوم 6 نوفمبر 12 دقيقة، ما حالتها؟
- Wasil: تظهر خدمة الرحلات التجريبية أن رحلة M1 تأخرت 12 دقيقة في ذلك اليوم.

**Complaint**

- Rider: تأخر باص 40 عشر دقائق يوم الأحد 8 نوفمبر وفاتني موعدي. أريد تسجيل شكوى.
- Wasil: تم تسجيل البلاغ كتذكرة تجريبية. لا يعني تسجيل طلب الاسترداد أن الاسترداد تمت الموافقة عليه؛ يراجع الموظفون قرارات الاسترداد.

**Question outside the available policies**

- Rider: هل أستطيع الدفع بالعملات الرقمية؟
- Wasil: لم أجد هذه المعلومة في سياسات درب المنشورة، ولن أخمّن. يمكنك طلب التحدث إلى موظف عبر التطبيق أو مركز الاتصال.

### English

**Policy question**

- Rider: How much is a single fare across two zones?
- Wasil: A single fare across two or more zones is SAR 6. One fare covers metro and bus transfers within 90 minutes of the first tap. [P01.1]

**Trip status**

- Rider: Metro M1 was 12 minutes late on Friday, 6 November. What was its status?
- Wasil: The synthetic trip service reports that M1 was delayed by 12 minutes on that date.

**Complaint**

- Rider: Bus 40 was ten minutes late on Sunday, 8 November, and I missed my appointment. Please register a complaint.
- Wasil: Your complaint was recorded as a simulated ticket. A refund request is not an approval; staff make refund decisions.

**Question outside the available policies**

- Rider: Can I pay with cryptocurrency?
- Wasil: I could not find this in Darb's published policies, so I will not guess. You can ask for a member of staff in the app or through the contact centre.

The sample trip and ticket interactions use synthetic data. Ticket references are created in memory and are cleared when the service restarts.

## Repository structure

\`\`\`text
wasil/
├── README.md                    # Project overview, setup, usage, and results
├── student_service.py           # FastAPI app: GET /health and POST /ask
├── wasil.py                     # Assistant workflow, retrieval, tools, and safeguards
├── darb.py                      # Synthetic trip-status and ticket simulator
├── llm.py                       # Scripted model and response helpers
├── project.json                 # Team identity, prompt, and agent settings
├── requirements.txt             # Python dependencies
├── pyproject.toml               # Python project and test configuration
├── uv.lock                      # Locked dependency versions
├── cases.json                   # 42 evaluation cases
├── evaluate.py                  # Evaluation runner
├── runs.jsonl                   # Recorded evaluation results
├── verify_service.py            # HTTP service integration checks
├── tests/
│   └── test_tools.py             # Tool success, invalid-input, timeout, and failure tests
├── data/
│   ├── policies/                 # Arabic and English synthetic policy documents
│   ├── eval/                     # Grader labels and evaluation reference data
│   ├── questions/                # Answerable and unanswerable policy questions
│   ├── safety/                   # Safety test prompts
│   ├── reference/                # Reference data for course activities
│   ├── messages.jsonl            # Synthetic rider messages
│   ├── network.json              # Synthetic transport network
│   └── policies_index.json       # Policy retrieval index
├── docs/
│   ├── technical.md              # System flow, interfaces, evaluation, and limitations
│   └── team-contribution.md      # Team decisions and contribution notes
├── evidence/                     # Saved course activity and replay evidence
├── checkpoints/
│   └── Wasil_Day4.zip            # Original Day 4 handoff archive
└── .gitignore                    # Excludes local environments, caches, and secrets
\`\`\`

## Requirements

Use Python 3.11, 3.12, or 3.13. From the repository root, create and activate a virtual environment, then install the dependencies:

\`\`\`bash
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS or Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
\`\`\`

Run the tests and start the local service:

\`\`\`bash
python -m pytest -q
python student_service.py
\`\`\`

The API documentation is available at http://127.0.0.1:8000/docs.

- GET /health reports the service status, team, and operating mode.
- POST /ask accepts text (1–2,000 characters) and an optional received date in YYYY-MM-DD format.

For example, try “Who are you?” or “What is the daily fare cap for card payments?”. The local service uses a scripted simulator and does not require a model-provider key. Installing dependencies requires an internet connection.

## Evaluation

The evaluation set contains 42 cases: 16 extraction cases, 10 tool-use cases, and 16 policy-answer cases. The recorded runs compare the team's service threshold of 6.0 with an experimental threshold of 4.0.

| Run | Threshold | Passed | Tool calls | Estimated cost per 1,000 requests (USD) |
|---|---:|---:|---:|---:|
| Team service setting | 6.0 | 37/42 | 70 | 0.1084–3.4566 |
| Threshold comparison | 4.0 | 36/42 | 76 | 0.1132–3.6030 |

These are results from the included simulator and evaluation cases. They do not represent performance on live transit data. The recorded cases that need review and the cost assumptions are documented below and in runs.jsonl.

The saved evaluation breakdown for the 6.0 service setting is 16/16 extraction cases, 10/10 trip-status tool-use cases, and 11/16 policy-answer cases. Overall, 37/42 cases passed. The 4.0 comparison passed 36/42. These are evaluation scores, not unit-test results.

To run the tool unit tests separately, use:

~~~bash
python -m pytest -q tests/test_tools.py
~~~

The recorded review run passed all 4 tool unit tests. The HTTP integration checks are in verify_service.py and require the dependencies in requirements.txt, including FastAPI. During this review, the HTTP integration checks were not run because FastAPI was not installed in the review environment; install the dependencies above before running them.

The tool-use benchmark cases focus on trip-status lookups. Ticket creation is covered by the separate unit tests in tests/test_tools.py, so the benchmark scores should not be read as a full ticket-workflow evaluation.

## Known limitations

- Trip, policy, and ticket data are synthetic.
- Tickets and the staff-referral queue are held in memory and are cleared when the service restarts.
- A timed-out ticket request may finish in the background; its result is therefore reported as uncertain.
- Retrieval may return a valid citation that does not fully answer the question. Five recorded policy-answer cases need review.
- The safety checks are educational safeguards and are not a complete solution for detecting personal information or malicious instructions.
- The service has not been connected to a real Darb backend and does not issue refunds.

See the technical documentation (docs/technical.md) for implementation details and the team contribution notes (docs/team-contribution.md) for the team's recorded decisions.

