# Observations

## What changed between runs and why

**Initial issue:** early testing showed the model producing visible <thinking> chain-of-thought tags in customer-facing replies, and in one case fabricating a nonexistent tool call ("file_operations") when trying to answer an FAQ question, instead of reading the FAQ content already embedded in its own system prompt.

**Fix applied to system_prompt.txt:**
1. Added an explicit statement that the FAQ document is already provided in full in the prompt, and the model must never call a tool or search to answer a platform question.
2. Strengthened the no-<thinking>-tags rule to explicitly forbid any internal notes, tags, or meta-commentary anywhere in the reply.
3. Tightened the out-of-scope handoff rule so the model gives a short, clean redirect to the support line rather than arguing or trying to keep helping.
4. Explicitly stated that create_bug_report is the only available tool, to prevent hallucinated tool calls.

**Result:** after rebuilding the harness, a clean three-route test (FAQ, bug report, out-of-scope) showed no hallucinated tool calls and a clean handoff on the out-of-scope case. Some <thinking> tag leakage still occasionally appears (e.g. in the final bug-report transcript used as evidence); this is a known remaining issue rather than fully eliminated, despite the explicit prompt rule against it.

## Disclosed script edits

- setup_gateway.py: added a get-or-create check before calling create_gateway and create_gateway_target, so re-running the script against already-existing AgentCore resources does not throw a ConflictException.
- create_harness.py: added memory={"disabled": {}} to the create_harness call and memory={"optionalValue": {"disabled": {}}} to the update_harness call (the two operations use different parameter shapes), per the course's instruction to disable harness memory so test cases do not contaminate each other across runs.
