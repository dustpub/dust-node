# Security

## Reporting a vulnerability

Email **security@dust.pub**. Please do not open a public issue for a security problem.

This covers `dust-node` and dust.pub's own services: `api.dust.pub`, `rpc.dust.pub`,
`mcp.dust.pub`, `nodes.dust.pub`, `snapshots.dust.pub`, the explorer and the homepage.

Say what you found, how to reproduce it, and what an attacker could do with it. If it involves a
node, include the image (`docker inspect dust-node --format '{{.Image}}'`).

Never send a recovery phrase, a private key, an API key or the contents of a `dust-wallet`
folder. We will not ask for them.

dust.pub is a small project. We read every report and will reply, but we do not promise a
response time, and there is no bug bounty.

## Not ours

`dust-node` is unofficial and independent of Midnight. Problems in the Midnight Network itself,
its ledger or its official software belong with the Midnight Foundation, not here.
