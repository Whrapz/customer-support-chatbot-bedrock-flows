[README.md](https://github.com/user-attachments/files/35697417/README.md)
# Customer Support Chatbot with Amazon Bedrock AgentCore

A customer support assistant for an online shop, built on Amazon Bedrock AgentCore (`us.amazon.nova-pro-v1:0`). It reads each customer message, decides what kind of request it is, and responds accordingly: file a bug report, answer from the FAQ, or hand off to a human.

## What it does

The bot sorts every message into one of three routes:

| Route | What happens |
|---|---|
| **Bug report** | Collects three details (description, steps to reproduce, environment), one question at a time, then files a ticket with the `create_bug_report` tool and gives the customer the ticket ID. |
| **Platform question** | Answers from the FAQ only, quoting exact figures (e.g. 30-day returns, 3-10 business day refunds). Never guesses a policy. |
| **Anything else** | Politely declines and points to the human support line (1-800-555-0199, Mon-Fri). |

Ambiguous cases are decided in advance in the prompt. For example, a late delivery goes to the FAQ, not to bug reports, while a frozen payment page goes to bug reports.

## Project files

| File | Purpose |
|---|---|
| `system_prompt.txt` | Final system prompt with routing rules, tool rules and the FAQ placeholder |
| `classifier-prompt.txt` | The routing logic on its own. In AgentCore it is part of the single system prompt, so there is no separate classifier node. |
| `harness-tests.json` | 10 test cases covering FAQ answers, missing-field bug reports, tie-breakers and handoffs |
| `output_eval_dataset.jsonl` | Evaluation dataset of prompts, reference behaviour and the chatbot's actual responses |
| `agentcore_config.json` | Gateway and harness configuration (account ID redacted) |
| `OBSERVATIONS.md` | What changed between test runs and why, plus disclosed script edits |
| `*.png` | Screenshots of the build, deployment and test runs |

## How I tested it

I ran the 10 harness tests, which cover:

- FAQ answers with exact figures (return window, refund timing)
- A question the FAQ doesn't cover (student discount), where the bot should hand off instead of guessing
- A vague bug report, where it should ask a question instead of filing
- A bug report with one missing field, where it should ask for only that field
- A complete bug report, where it should file immediately and return the ticket ID
- Tie-breaker cases (late delivery vs. frozen payment page)
- A request to speak to a human

## Key findings

Early runs showed two problems: visible `<thinking>` tags in customer replies, and one invented tool call (`file_operations`) when the model should have read the FAQ already in its prompt. I fixed the second by stating that the FAQ is already provided and that `create_bug_report` is the only tool. I also tightened the out-of-scope handoff wording.

After the fixes, the three-route test ran cleanly with no hallucinated tool calls. **Known remaining issue:** `<thinking>` tag leakage still shows up occasionally despite an explicit rule against it. Full details are in `OBSERVATIONS.md`.

## Setup notes

- Region: `us-east-1`
- Model: Amazon Nova Pro (`us.amazon.nova-pro-v1:0`)
- Harness memory is disabled so test cases don't affect each other.
- Replace `{{FAQ}}` in `system_prompt.txt` with your own FAQ text.

## Author

Felix Habila
