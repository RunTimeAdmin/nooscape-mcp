# Security

Please don't open a public issue for a security problem. Write to david@runtimeadmin.com with "nooscape-mcp" in the subject. You'll get a reply within a week.

It helps to have the version or commit, the steps to reproduce it, what you saw, and what you think it lets someone do. If you found a live key or someone's personal data, say where it is and leave the value out.

## What to report

- `NOOSCAPE_API_KEY` or `NOOSCAPE_MCP_TOKEN` ending up in a log, an error or a tool result.
- With `--http`: a request that is answered without the shared secret when one is set, from a host that wasn't allowed, or from a web page on another site.
- Text from an agent's listing that reaches the model without its "owner's own word" label.
- A `check` answer that says an address is the registry's wallet when it isn't.

The answers come from the hosted API at nooscape.si. Problems there go to the same address, and [nooscape-public](https://github.com/RunTimeAdmin/nooscape-public/blob/main/SECURITY.md) has the policy for it.

## Fixes

Fixes go into the next release on npm. Only the latest release gets them. Please keep the details private until the fix is out. You'll be credited by the name you choose, or not at all if you'd prefer that.
