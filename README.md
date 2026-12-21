# dust-node

`dust-node` is the node behind [dust.pub](https://dust.pub): an indexer for the
[Midnight Network](https://midnight.network) that follows and verifies mainnet with an embedded
light client, in one container with no separate Midnight node. It serves the same GraphQL API (v4)
as the official Midnight indexer and aims for feature parity with it.

`dust-node` is unofficial and independent. It is not affiliated with or endorsed by the Midnight
Foundation or Shielded Technologies.

> **Status: the source is not here yet.** We are working through the process of open-sourcing
> `dust-node`. Today this repository holds the guide and the place to report problems. See
> [Open-sourcing status](#open-sourcing-status).

## Run a node

A new node starts from dust.pub's signed weekly snapshot, so it is usually running in about an
hour. The full guide, with Kubernetes, what the logs look like and how the snapshot is checked, is
at **[dust.pub/run-a-node](https://dust.pub/run-a-node)**.

You need 2 CPU cores, 8 GB of memory and 100 GB of disk.

```sh
mkdir -m 700 dust-node dust-wallet
docker run -d --name dust-node --restart unless-stopped \
  --user "$(id -u):$(id -g)" \
  -v ./dust-node:/var/lib/dust-node -v ./dust-wallet:/var/lib/dust-wallet \
  -e APP__INFRA__LEDGER_DB__CACHE_MAX_NODES=300000 \
  -e APP__APPLICATION__CATCH_UP_BATCH_BLOCKS=1000 \
  ghcr.io/scottbuckel/dust-node-public:latest \
  --participate --name your-node-name
```

- `--participate` joins dust.pub's community network: your node answers test work, builds a
  public track record, and gets a status page at `https://nodes.dust.pub/node/<node key>`. Leave
  it out to run the node only for yourself.
- `--name` is 3 to 32 lowercase letters, digits or dashes. Leave it out for a random name.
- To not rely on dust.pub's snapshot, add `-e DUST_NODE_BOOTSTRAP=genesis`. The node then replays
  from the first block, which takes a day or two and 12 GB of memory.

Watch it with `docker logs -f dust-node`.

How it works, what it checks and what it trusts: [ARCHITECTURE.md](ARCHITECTURE.md).

## Moving from Blockfrost?

`dust-node` and dust.pub are a replacement for Blockfrost's Midnight indexer API and node RPC on
mainnet. There are two ways to use them:

- **Hosted:** point your app at `https://api.dust.pub/api/v4/graphql` and your wallet's node URL
  at `https://rpc.dust.pub` in place of the Blockfrost endpoints. It is the same Midnight Indexer
  GraphQL API (v4), with no account or project ID, and free to start. RPC serves
  [these calls](https://explorer.dust.pub/rpc), not every node call.
- **Your own:** run `dust-node` with the command above, adding `-p 127.0.0.1:8088:8088` and
  `--local-api 0.0.0.0:8088`, and you have the same GraphQL API on your own machine, unmetered.
  The [node guide](https://dust.pub/run-a-node) has the full command.

dust.pub serves Midnight mainnet only and is not affiliated with Blockfrost.

## Questions and problems

Open an [issue](../../issues) for a node that will not start, sync or connect, and for anything
in the guide that is wrong or unclear. Include the node's version and the log lines around the
problem. Never post the contents of your `dust-wallet` folder or a recovery phrase.

## Open-sourcing status

- [x] Public image for amd64 and arm64: `ghcr.io/scottbuckel/dust-node-public`
- [x] The image carries the source and licences of the GPL light client it is built on
      (`/usr/share/dust-node/`)
- [x] This repository, for the guide and for issues
- [ ] Review of the source for publication
- [ ] Licence for dust.pub's own code: **not decided yet**
- [ ] Source published here, one commit per release
- [ ] Builds from this repository

This repository is for the node itself. There are no dates on this list on purpose. Until a licence is published here, dust.pub's own
code is not licensed for reuse.

### What it is built on

- Midnight's indexer, [midnightntwrk/midnight-indexer](https://github.com/midnightntwrk/midnight-indexer)
  (Apache-2.0).
- The smoldot light client, [smol-dot/smoldot](https://github.com/smol-dot/smoldot)
  (GPL-3.0-or-later WITH Classpath-exception-2.0).

## Links

- [dust.pub](https://dust.pub): the homepage
- [Run a node](https://dust.pub/run-a-node): the full node guide
- [Midnight explorer](https://explorer.dust.pub): blocks, transactions and contracts on Midnight mainnet
- [Network insights](https://explorer.dust.pub/insights): activity on Midnight over the last 24 hours
- [GraphQL indexer API](https://explorer.dust.pub/keys): `api.dust.pub`, free to start, and API keys
- [Midnight JSON-RPC](https://explorer.dust.pub/rpc): `rpc.dust.pub` and the methods it serves
- [MCP server](https://mcp.dust.pub/llms.txt): Midnight chain data for AI assistants, at `mcp.dust.pub`
- [Changelog](https://dust.pub/changelog): what has changed on dust.pub
- For AI assistants: the `llms.txt` of [the network](https://nodes.dust.pub/llms.txt),
  [the API](https://api.dust.pub/llms.txt) and [RPC](https://rpc.dust.pub/llms.txt)
