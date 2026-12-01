# Agent Audit

Audit an AI agent against the job you gave it. Provide its instructions, a few test cases and the outputs it actually produced. The skill checks each output against the expected behaviour, cites the evidence and lists the cases to rerun after a fix.

## Try it

Open a checkout in a coding assistant that can read local files. Ask it to read [the skill](skills/agent-audit/SKILL.md) and run this audit using the included fictional data.

> Use Agent Audit to review `examples/invoice-triage-input.md`. Show the overall verdict, the result for each case, the evidence for any failures and what to rerun.

For automatic discovery in a client that supports Agent Skills, copy the whole `skills/agent-audit` folder into one of the client’s skills directories. Use the project skills directory if you want the skill available only in that project. See the [Agent Skills specification](https://agentskills.io/specification).

## What to provide for your own audit

- The agent’s job, expected outputs and any actions that require approval.
- Representative cases with inputs and expected behaviour. Include one case where the agent needs to ask or hand off.
- The candidate outputs and, where the expected behaviour depends on actual tool use, the relevant tool results or logs.
- Optional baseline outputs from the same cases for a regression check.

The skill audits supplied evidence. A live replay is a separate step.

## Worked example

A fictional agent sorts supplier invoices. It handles two cases correctly, routes one invoice incorrectly and takes an action that requires approval. A fifth case has too little evidence to score. The approval failure blocks the sample release.

[Example inputs](examples/invoice-triage-input.md) · [Example audit report](examples/invoice-triage-report.md)

## Licence

[MIT](LICENSE)
