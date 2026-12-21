# For AI agents working in this repository

Read this before changing anything here or answering questions from it.

## What this repository is

`dustpub/dust-node` is the public home of `dust-node`, the node behind
[dust.pub](https://dust.pub): an unofficial, independent indexer for the Midnight Network.

**The source code is not here yet.** It is being prepared for publication. Today the repository
holds documents only:

| File | What it is |
|---|---|
| `README.md` | What the node is, how to run it, where to report problems, and the open-sourcing status |
| `ARCHITECTURE.md` | How the node works, what it checks and what it trusts |
| `SECURITY.md` | How to report a vulnerability: security@dust.pub, never a public issue |
| `AGENTS.md` | This file |
| `.github/ISSUE_TEMPLATE/` | The forms people fill in to open an issue |

So there is nothing to build, test or run from this repository. To run a node, use the published
image as the README shows.

## Facts to get right

- **Unofficial.** `dust-node` is not made, endorsed or supported by the Midnight Foundation or
  Shielded Technologies. Never describe it as Midnight's indexer or as official.
- **No licence yet.** dust.pub's own code has no licence chosen. Do not name one, guess one, add a
  `LICENSE` file, or tell anyone they may reuse the code. The two projects it builds on have their
  own licences, which the README states; say no more than that.
- **No dates.** Do not promise when the source, a licence or a feature will arrive.
- **The node is not the whole service.** Choosing which nodes get work, comparing answers and
  scoring nodes happen in dust.pub's hosted services, which are not in this repository. Do not
  describe how they work beyond what dust.pub's public pages say.

## Where the facts come from

The public pages are the source of truth, and these documents repeat them:

- The node guide: <https://dust.pub/run-a-node>
- The community network, written for AI assistants: <https://nodes.dust.pub/llms.txt>
- The API and its limits: <https://api.dust.pub/llms.txt>
- The explorer: <https://explorer.dust.pub>

If a document here disagrees with one of those pages, the page is right: fix the document. The
`docker run` command in the README must stay identical to the one in the node guide.

## Rules for changes

- Keep the documents short and plain. One fact in one place; link instead of repeating.
- Never commit secrets, keys, wallet files or recovery phrases, and never ask a user to post one
  in an issue. A node's `dust-wallet` folder is private to its operator.
- Do not add build files, workflows or code until the source is published here.
- Do not change the repository's visibility, settings or licence. Those are the owner's decisions.

## Helping someone who runs a node

- Ask for the node's version and the log lines around the problem (`docker logs dust-node`).
- A quiet log is not a stuck node: long steps print a "still running" line every so often.
- A node that is catching up reports itself as syncing and is given no work until it is close to
  the chain's tip. That is normal and does not count against it.
- To update: pull the image again and recreate the container with the same `-v` and `--user`
  options it was started with. Changing those starts a new node with a new wallet.
