# Limits

| Access | Calls per day | Results per call |
|---|---|---|
| No account | 500, shared per IP address | 5 |
| Signed in from your client (OAuth) | 1,000 | 10 |
| Free key | 200 | 10 |
| Dev | 2,000 | 25 |
| Pro | 20,000 | 50 |
| Org | 200,000 | 100 |

**Calls per day** protects the service. Without an account it is counted per IP
address, so an office behind one connection shares it. Signed in or with a key,
the count is yours alone.

A free key allows fewer calls a day than no key at all. If your client supports
it, signing in is the better choice; the key is for clients that cannot.

**Results per call** limits how much of the catalogue one request returns.

## What is not counted

`initialize`, `ping` and `tools/list` are free. Restarting your editor costs
nothing. Quotas reset at 00:00 UTC.

## When you hit a limit

The server returns a normal tool result with `isError: true` and a sentence in
plain English, so your assistant can read it and tell you.

Keys: <https://olud.ai/account.html>. Plans: <https://olud.ai/plans.html>.
