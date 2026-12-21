# Architecture

A short description of how `dust-node` works. It will grow when the source is published here.

## In one paragraph

`dust-node` is Midnight's indexer with the full node taken out. Where the official indexer reads
blocks from a Midnight node you run beside it, `dust-node` embeds a light client that joins
Midnight's peer-to-peer network itself, follows finality, and fetches the blocks and state it
needs from public peers, checking each answer against cryptographic proofs. It replays those
blocks through Midnight's own ledger code, stores the result in SQLite, and serves it over the
same GraphQL API (v4) as the official indexer. It is one process in one container.

```mermaid
flowchart LR
  peers[Midnight peers]
  users[People and apps]

  subgraph yours["YOUR NODE: one dust-node container, on your machine"]
    direction TB
    lc[Light client] -->|finalized blocks| idx[Indexer and ledger replay]
    idx --> db[(SQLite databases)]
    db --> local[GraphQL API and JSON-RPC, for you]
    db --> agent[Community agent]
  end

  subgraph hosted["HOSTED BY dust.pub"]
    direction TB
    net[Network service, nodes.dust.pub]
    ref[Reference node: the same dust-node]
    front[Public API, api.dust.pub and rpc.dust.pub]
    snap[Snapshots, snapshots.dust.pub]
    front --> net
    front --> ref
    net --- ref
  end

  peers -->|blocks, state, proofs| lc
  snap -.->|first start only| db
  agent <-->|one outbound connection| net
  users --> front
```

## Your node, and what dust.pub hosts

**Your node** is everything in the left box, and it is all one program: the `dust-node` container
you start with the command in the README. It talks to Midnight's peers directly, keeps its own
copy of the chain on your disk, and verifies it itself. It needs nothing from dust.pub to do that
(the snapshot at first start is optional). You can run it only for yourself and query it locally.

With `--participate`, your node also opens one outbound connection to dust.pub's network and
answers the work it is sent.

**dust.pub hosts** the right box:

| What | Where | What software it is |
|---|---|---|
| Reference node | not public | The same `dust-node` you run, without `--participate`. Nodes' answers are checked against it. |
| Snapshots | `snapshots.dust.pub` | Plain files on a static host, made each week with `dust-node snapshot export` and signed. You can make and host your own the same way. |
| Network service | `nodes.dust.pub` | dust.pub's own service. It registers nodes, hands out work, compares answers with the reference node, and keeps each node's public track record. Not part of this repository. |
| Public API | `api.dust.pub`, `rpc.dust.pub` | dust.pub's own service. It meters public access and sends each query to the reference node or to a community node. Not part of this repository. |

So the node decides nothing about who gets work or how answers are scored: it follows the chain
and answers what it is asked.

## The parts

- **Light client.** Built on [smoldot](https://github.com/smol-dot/smoldot), with support for
  Midnight added: GRANDPA finality checked with Midnight's weighted votes, and an archive
  interface that gives proof-checked access to any finalized block (headers, bodies, storage and
  runtime calls run locally). It keeps an index of every finalized block's height and hash.
- **Indexer.** Midnight's [indexer](https://github.com/midnightntwrk/midnight-indexer), reading
  from the light client instead of a node. It applies every transaction to its own copy of the
  ledger state and checks the outcome against the chain's.
- **Storage.** Three SQLite databases in the node's state folder: the indexed chain, the ledger
  state, and the height index. About 49 GB in total in December 2026.
- **GraphQL API.** The indexer's v4 API over HTTP and WebSocket, including wallet sync. Off unless
  you ask for it with `--local-api ADDR:PORT`; it has no login, so keep it on a private address.
- **JSON-RPC.** A subset of Midnight's node RPC, answered from the node's own data, with
  `--rpc ADDR:PORT`. It has no login either.
- **Snapshots.** A new node can fill its empty storage from a signed snapshot of the three
  databases instead of replaying from the first block. The signature, every piece and each
  finished database are checked before anything is used. Anyone can make and host their own.
- **Community agent.** With `--participate`, the node registers with dust.pub's network and keeps
  one outbound connection to `nodes.dust.pub`. Work arrives over it (for example "block at this
  height"), and the node answers from its own databases and signs the answer. Nothing listens for
  inbound connections. A node that is still catching up says so and is given no work.

## What a node checks, and what it trusts

**Checked:**

- The starting point: the genesis block and authority set from Midnight's chain specification.
- Every handover of power from one validator committee to the next, each signed by more than two
  thirds of the previous committee's voting weight.
- Every block against a finalized header, and every storage read and runtime call against that
  header's state root.
- Every transaction's effect, by replaying it through Midnight's ledger code.
- The whole ledger state after every block, old and new: the node computes it from its own replay
  and compares it with the commitment to that state which the chain itself stores. If they differ
  at any block, the node stops.

**Trusted:**

- **An honest supermajority of validators.** This is the standard light-client assumption.
- **The link to Cardano.** Midnight chooses its validator committees from Cardano data. A full
  node has to check that against Cardano, because it takes part in consensus. `dust-node` does
  not produce or validate blocks, and it takes no part in consensus: it only follows the blocks
  the validators have already finalized, so it does not make that check. The consequence is the
  same as the line above: if a supermajority of validators finalized something that contradicted
  Cardano, the node would follow it.
- **That old transactions were rightly accepted.** While catching up, for blocks more than 14,400
  behind the finalized tip (about a day), the node does not repeat the validators' check of each
  transaction's zero-knowledge proof and signature. This cannot make the node's data differ from
  the chain's, because every block's resulting state is still compared with the chain's own
  commitment (above). What it leaves to the validators is the question of whether a finalized
  transaction should have been accepted in the first place, which is the honest-supermajority
  assumption again, not a new one. Within that distance the node repeats the check in full, and
  it can be set to repeat it for every block.
- **The snapshot's signer, if you start from a snapshot,** for history up to the snapshot's block.
  Everything after it the node verifies itself. Starting with `DUST_NODE_BOOTSTRAP=genesis`
  removes this trust and takes a day or two.
