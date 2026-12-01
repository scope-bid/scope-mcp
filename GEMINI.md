# Scope (legal)

The `scope-legal` MCP server connects to Scope at https://scope.bid/api/mcp/legal. Scope lets a law firm order the outside work a case needs, done by a qualified professional: for example court reporting, interpreters, forensic collection, court runs or serving papers.

- Sign-in is OAuth. The first call opens Scope's sign-in page; run `/mcp auth scope-legal` if it does not.
- Nothing is awarded until a person at the firm approves it. When an award waits for approval, say so and point the user to the approval link Scope returns. Do not retry the award.
- Reads (matters, quotes, status, proof, spend) are safe to call. Writes (dispatching a matter, awarding, sending messages) act on the firm's account: confirm with the user first.
- Setup and docs: https://scope.bid/connect. Privacy: https://scope.bid/privacy. Support: info@scope.bid
