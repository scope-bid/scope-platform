---
name: order-outside-work
description: Use when a lawyer, paralegal or legal assistant wants outside work done for a case by a qualified professional (for example a court reporter, interpreter, forensic collection, a court run or serving papers), wants quotes for that work, or asks about the status, proof, messages or cost of work already ordered through Scope.
---

# Order outside work through Scope

Scope lets a law firm order the outside work a case needs from Claude. A qualified professional does the work, a person at the firm approves it before it is awarded, and Scope returns the status, proof, delivered files and cost record to the case.

All tools come from the `scope-legal` MCP server in this plugin. The first call asks the user to sign in to Scope (OAuth).

## How to work

1. Find the case first. List or search the firm's matters before ordering anything, and ask the user which matter when more than one fits.
2. Say what will be ordered before you call a write tool: the kind of work, the case, the place and the date. Ask for anything missing instead of guessing it.
3. Show the quotes Scope returns as Scope returns them: price, turnaround and what the professional states about the work. Do not rank them with your own judgment unless the user asks for a comparison, and then say what the comparison is based on.
4. Awarding work always waits for a person at the firm. When Scope answers that an award is waiting for approval, tell the user who approves it and pass on the approval link or next step Scope gives. Do not retry the award and do not try another route around the approval.
5. For status, proof and cost, read what Scope returns and quote it. Never invent a status, a delivery, a price or a receipt.

## Safety

- Reads (matters, quotes, status, proof, spend) are safe to call. Writes (ordering, awarding, cancelling, sending a message to a professional) act on the firm's account: confirm with the user first.
- Medical records orders: the connection carries order status only, never the records. Do not ask the user to paste medical records into the chat.
- If Scope returns an error, show its message and the next step it names. An uncertain result is not a failure: check the order's status before trying again so nothing is ordered twice.
