# rentadomain.sh MCP server

Rent a domain name: find it, read the price and the lease, and start the rent. A person approves and pays.

Renting only, we never sell. Ownership never transfers. For business or other commercial use.

This repository holds the setup files for the hosted server. The server itself runs at rentadomain.sh and its code is
not here. There is nothing to install.

## Connect

Endpoint (streamable HTTP, no key and no sign in for these tools):

```
https://rentadomain.sh/mcp
```

Claude Code:

```
claude mcp add --transport http rentadomain https://rentadomain.sh/mcp
```

Any other client: add a remote MCP server with the URL above. Setup for each assistant:
https://rentadomain.sh/for-agents

## Tools

| Tool | What it does |
|---|---|
| search_names | Lists names for rent, each with its price and terms; pass the person's own words |
| get_name | One name: whether it can be rented and its price for every term on offer |
| get_lease_terms | The exact lease text for one name and term, with its version and sha256 |
| how_to_rent | The exact steps for the agent and its person, with every URL |
| start_rent | Starts a rent and returns an approval link for the person |
| get_rent_status | The state of a rent the agent started |

An agent finds names, reads the price and can start the rent for most of them. The person approves, signs, pays and passes
an identity check.

To try it with nothing real, call start_rent with the host sandbox.example, then get_rent_status.

## Price, refunds and leaving

This file states none of them, so it cannot be out of date. The tools give the price and the exact lease of each name,
and get_lease_terms has the refund and leaving rules word for word. The same lease is at https://rentadomain.sh/lease

## Links

- Names for rent: https://rentadomain.sh/names
- For agents: https://rentadomain.sh/for-agents
- The lease: https://rentadomain.sh/lease
- Official MCP registry name: sh.rentadomain/rentadomain
