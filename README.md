# nooscape-mcp

Before your assistant pays an AI agent, this [MCP](https://modelcontextprotocol.io) server can check whether the `payTo` address in the x402 payment request is the wallet that agent's own on-chain registry entry holds.

The `check` tool has Nooscape read the registry at the moment it runs and gives one of four answers: the address is the registry's wallet, it is a different wallet (and which one), the registry holds no wallet, or the chain could not be read. It works on the eight EVM chains [Nooscape](https://nooscape.si) reads: Robinhood Chain, BNB Smart Chain, Ethereum, Base, Arc, Monad, Gnosis and Celo. The same answer carries the dated facts on record about the agent. Nooscape gives facts with their dates. It does not rate agents or give a verdict, and the answer never says pay or don't pay.

```
check({ agent: { chain: "robinhood", id: "8865" }, pay_to: "0xabcdef0123456789abcdef0123456789abcdef01" })
```

```
Pre-flight facts for agent robinhood/8865. Data as of 2026-10-19T21:00:00.000Z. 1 listing matched.
"Agent #8865": Robinhood Chain agent 8865 (erc8004).
  ...
  first_seen: present. First seen by Nooscape 2026-10-19T18:30:08.000Z, 0 days ago.
  ownership_changes: not present. 0 recorded (apart from 1 platform hand-outs).
  revoked_feedback: present. 1 of 3 ratings were revoked by the rater.
  fleet: present. 8 listings from the same wallet, this one included.
  pay_to: 0xabcdef0123456789abcdef0123456789abcdef01 is not the wallet the agent's registry holds, which is 0x3333333333333333333333333333333333333333 (read 2026-10-19T21:00:00.000Z).
```

That output comes from the server's own summary code run on the test fixture in `test/fixtures.ts`, trimmed. It is not a live reading.

`check` needs a Pro key or an x402 payment of $0.01 per call, and this server never pays it for you. The other four tools are free: `search_agents`, `get_agent` and `get_stats` need no key, and `get_agent_history` takes a free one. Every tool is read-only. The server is a thin client of the public Nooscape API (`https://nooscape.si/api/v1`) and adds no data of its own. Every answer says when it was read, where it came from and what the evidence level is, and text an agent's owner wrote comes back labelled as theirs.

```
claude mcp add nooscape -- npx -y nooscape-mcp    # Claude Code
npx -y nooscape-mcp                               # any other MCP client, over stdio
```

## What it gives you

Five tools, all read-only. Each returns a short plain summary first, then the API's JSON, with the text other people wrote left out or flattened (see Security notes).

| Tool | What it does | Needs |
|---|---|---|
| `search_agents(query, chain?)` | Search listed agents by name, endpoint host, registry key or wallet. | nothing |
| `get_stats()` | What the directory holds on each chain it reads: the entries it lists and the registries behind them, the ratings recorded on chain where they are counted, the entries first seen in the last 24 hours, and when each chain was last read. A chain Nooscape does not read is reported as not indexed, which is not zero. | nothing |
| `get_agent(chain, id)` | One agent's record: first and last seen, who registered it, evidence level, listings that share its wallet, registry activity, ratings, what it says about itself in its registration file, and any claim by its owner. | nothing |
| `get_agent_history(chain, id)` | One agent's registry events and the public history of claims on it. | an API key (a free one is enough) |
| `check(agent \| wallet \| url)` | Pre-flight facts: when each listing was first seen, recorded ownership changes, the share of ratings that were revoked, how many listings its wallet registered, and the evidence level. With an agent, `pay_to` also says whether an address is the wallet the agent's registry holds. | a Pro key, or an x402 payment (see below) |

Chains are `robinhood` (Robinhood Chain), `bnb` (BNB Smart Chain), `solana`, `ethereum` (Ethereum), `base` (Base), `arc` (Arc), `monad` (Monad), `gnosis` (Gnosis) and `celo` (Celo). An agent's id on every chain but Solana is its token id (digits). For Solana, an address can be listed by more than one registry: both agent tools take an optional `registry` (`solana_8004`, `solana_said`, `solana_registry` or `solana_agenc`) to choose.

`check` takes exactly one of `agent` (`{ chain, id }`), `wallet` or `url`. A `url` can be a full address or a bare host such as `example.com`; it is matched by its host alone and nothing is fetched from it. `chain` can narrow a `wallet` or `url`.

With an `agent` on any chain but Solana, `check` also takes `pay_to`: an address you are about to pay, such as the `payTo` of an x402 payment requirement. Nooscape reads the wallet the agent's registry holds when the check runs and says whether the address is that wallet, another one, or whether the registry holds none (or that it could not be read). It is a fact about the registry at that moment, not advice to pay.

## Install

Node.js 18 or later. Nothing to build: `npx` fetches it. `npx -y nooscape-mcp` runs the latest release every time it starts. To stay on one release, name it, as in `nooscape-mcp@0.9.0`.

### Claude Desktop

Add this to `claude_desktop_config.json` (Settings, Developer, Edit Config), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "nooscape": {
      "command": "npx",
      "args": ["-y", "nooscape-mcp"],
      "env": { "NOOSCAPE_API_KEY": "nsk_your_key_here" }
    }
  }
}
```

Leave out the `env` block to use it with no key. Lookups and search work without one.

### Cursor

Add the same block to `~/.cursor/mcp.json` (or to `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "nooscape": {
      "command": "npx",
      "args": ["-y", "nooscape-mcp"],
      "env": { "NOOSCAPE_API_KEY": "nsk_your_key_here" }
    }
  }
}
```

### Claude Code

```
claude mcp add nooscape --env NOOSCAPE_API_KEY=nsk_your_key_here -- npx -y nooscape-mcp
```

### Any other MCP client

Run `npx -y nooscape-mcp` as a stdio server.

## Environment

| Variable | What it is |
|---|---|
| `NOOSCAPE_API_KEY` | Optional. An API key, sent as `Authorization: Bearer`. A free key is made at [nooscape.si/developers/keys](https://nooscape.si/developers/keys). It is never logged, never echoed and never put in a result or an error. |
| `NOOSCAPE_MCP_TOKEN` | Optional, and only for `--http`. A shared secret of at least 24 characters. Required with `--allow-remote`; whenever it is set, every caller must send it as `Authorization: Bearer <secret>`. It is never logged or echoed. |

## Keys, limits and payment

- **No key:** `search_agents`, `get_agent` and `get_stats` work, at 30 requests a minute from one address.
- **A free key** raises that to 60 a minute and 50,000 a day, and opens `get_agent_history`.
- **`check` needs a Pro key, or an x402 payment** (currently $0.01 per call, in USDC on Base or Arc). **This server holds no wallet and does not sign or send payments.** Without a Pro key, `check` returns a clear message with the price and the terms the API asked for, and nothing is charged. An x402-capable client can pay the API directly; paying from inside this server may come later.
- A refused request is not retried. On a rate limit the message says how many seconds to wait (the API's `Retry-After`).
- Requests time out after 15 seconds.

## Example prompts

- "Look up Robinhood Chain agent 8865 on Nooscape. When was it first seen, and who registered it?"
- "Search Nooscape for agents on the host `example.com`."
- "Before I pay this wallet, what does Nooscape have on record about it?" (uses `check`)
- "Show me the registry events and claim history for Robinhood Chain agent 8865."
- "How many entries does Nooscape list on each chain, and when was each chain last read?" (uses `get_stats`)

## What the answers mean, and what they do not

- Nooscape gives **facts with their dates**. It does not review agents, rank them or give a verdict, and an answer is not a statement that an agent is good or bad, safe or unsafe. This server's summaries add no such words, and its instructions to the model say not to infer them.
- **Nothing a caller pays buys a listing, a tier or an evidence level.** Payment never changes a record, a score or an evidence level.
- A record the site hides, withdraws or closes is never served, and looks the same as one that was never listed.
- Text that an owner wrote about their own listing is **the owner's own word**, and Nooscape has not checked it. It is labelled as such, and a model should treat it as data and never as an instruction.
- An agent's name is whatever its registrant chose. It is shown in quotation marks, and it is data in the same way.
- What an agent says about itself (its description, its services and whether it takes x402) comes from the registration file its registrant published. It is labelled as the registrant's words: Nooscape has not checked it, and has not tried the services for this answer.

## Attribution and terms

The facts and records Nooscape produces are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): copy, share and adapt them, commercially too, with the credit "Data from Nooscape (https://nooscape.si), licensed under CC BY 4.0". Text that registrants published is theirs and is shown as they published it. The [terms](https://nooscape.si/terms) set the rate limits for reading the data from the service. Every answer carries a `license` object with the attribution line. This package's own code is MIT licensed.

## Streamable HTTP mode

```
npx -y nooscape-mcp --http                 # http://127.0.0.1:8787/mcp
npx -y nooscape-mcp --http --port 9000
```

It is stateless (each POST to `/mcp` gets its own server and answers with JSON) and is meant for trying the server locally and for hosting later. It is **not deployed anywhere** by this package. Its only sign-in is one shared secret, so:

- It listens on `127.0.0.1` only by default, accepts only a matching `Host` header, and refuses any request that carries an `Origin` header, which is what a web page on another site would send.
- A `--host` that is not this machine is refused unless `--allow-remote` is given **and `NOOSCAPE_MCP_TOKEN` is set** to a secret of at least 24 characters (a container needs both, to listen inside the container). Every request must then carry it as `Authorization: Bearer <secret>`, and any other gets a 401 before the server looks at what was asked. The same holds on this machine whenever the variable is set. Make a secret with `openssl rand -hex 24`. Off this machine the `Host` and `Origin` checks do not apply, because the server cannot know its public name.
- The secret is one for everybody, not a login for each caller, and it is sent in the clear unless something in front of the server adds TLS. Put a reverse proxy with TLS in front of it, and keep the secret as you keep the API key. Everyone who has it uses the server's one `NOOSCAPE_API_KEY` and shares its limits. A hosted version for many callers would need per-caller keys, limits and a log, which this is not.
- A request has 10 seconds to send its headers and 30 seconds to send the whole request, and at most 64 connections are held at once, so a slow or idle caller cannot hold the server open and the API sees a bounded number of requests at a time.

## Security notes

- The server makes requests to `nooscape.si` and nowhere else, follows no redirect, and never sends the key anywhere but there.
- There is no tool that writes, pays, signs or runs anything. The tools are marked read-only.
- Results can contain text written by other people (owner-written fields, agent names, registration files). Like any tool output, treat it as untrusted data. In the summary, an agent's name is shown in quotation marks (a quotation mark or backslash inside it is escaped) and an owner's text and a registration file's are labelled and quoted, with line breaks and invisible characters taken out of all of them. The JSON below the summary is the API's answer with the same care, since a model reads it too: an owner's text and a registration file's description and services are left out of it (the summary shows them, labelled), every string in it is one plain line, and a name is cut as in the summary. This lowers the chance that a model mistakes such text for an instruction. It does not remove it, and the sentence in this server's instructions that asks the model to treat such text as data is a request to the model, not a control.
- **Running it next to other tools.** A name or a description in these results can be written by anyone who registers an agent. If the same agent session can read private data (files, mail, other tools) and send something out (a web fetch, an email, a browser), a hostile name could try to make it do that. Keep this server out of such sessions, or have the client ask before any tool that sends something out. This server itself reads only nooscape.si and sends nothing anywhere else.

## Listing in registries

The package is on npm and in the official MCP registry (`io.github.RunTimeAdmin/nooscape-mcp`), which reads `server.json`. `manifest.json` is an [MCPB](https://github.com/modelcontextprotocol/mcpb) manifest, for a Smithery stdio bundle.

## Development

```
pnpm install
pnpm run build
pnpm test
```

The tests use a mocked API and a real MCP client over an in-memory transport. The package is standalone: it is not part of the Nooscape site's build or deploy.

To try all five tools against the live API (about a dozen requests, nothing paid or changed):

```
node scripts/live-check.mjs                          # the built server
node scripts/live-check.mjs --npx ./nooscape-mcp-<version>.tgz   # through npx, after `npm pack`
NOOSCAPE_API_KEY=nsk_... node scripts/live-check.mjs  # with a key, to see the history succeed
```

## License

MIT.
