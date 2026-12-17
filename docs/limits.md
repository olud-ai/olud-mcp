# Limits

Two separate limits apply, and they are easy to confuse.

| Plan | Calls per day | Results per call |
|---|---|---|
| No key (anonymous) | 500, shared per IP | 5 |
| Free key | 200 | 10 |
| Dev | 2,000 | 25 |
| Pro | 20,000 | 50 |
| Org | 200,000 | 100 |

**Calls per day** bounds the load on the service. Without a key it is counted
per IP address, so an office behind one connection shares a budget. Note the
consequence: on your own connection a free key gives you fewer daily calls
(200) than no key at all (500), because those 500 are shared with everyone
else on that address while the 200 are yours alone and cannot be exhausted
by a neighbour.

**Results per call** bounds how much of the catalogue one request can pull.
This is the one most people meet first: without a key, a search returns 5
results, not the whole list. The response says so explicitly, so the assistant
knows it is looking at a sample rather than at everything we have.

## What is not counted

`initialize`, `ping` and `tools/list` are free and never counted. Restarting
your editor, or a client reconnecting, costs nothing.

Quotas reset at 00:00 UTC.

## When you hit a limit

The server returns a normal tool result with `isError: true` and a sentence in
plain English saying which limit was reached and when it resets. It is not a
protocol error: your assistant can read it and tell you.

## Getting more

A free key at <https://olud.ai/account.html> gives you an allowance counted
for you alone instead of one shared with every caller on your IP address, and
doubles the results per call. Paid plans are at <https://olud.ai/plans.html>.
