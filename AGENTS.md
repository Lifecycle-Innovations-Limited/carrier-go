# carrier-go — Go client for Carrier

The Go SDK for the Carrier API, the hosted MCP server, and the `carrier` CLI.
It's a flat package (`client.go`, `intents.go`, `mcp.go`, `cli.go`,
`signature.go`, and friends) plus `data/operations.json` and `data/cli.json`,
which describe the API surface the client exposes. Go 1.22, no dependencies
beyond the standard library. Keep it that way; a new dependency in an SDK is
a cost every consumer pays.

## Build and test

```sh
go vet ./...
go test ./...
```

That's exactly what CI runs as the required "Go tests" check. The tests are
offline. If you need a live check, use the practice plan `test_global_1gb`,
which succeeds with `Livemode` false and doesn't touch the network.

## The part you must not break

Issuance safety, documented in the README and covered by `issuance_test.go`.
An issuance call that loses its transport returns `outcome_unknown` with the
original idempotency key, and the SDK must never retry it or mint a new key,
because a silent retry can issue a second eSIM and debit a real wallet.
Idempotency keys are never trimmed or replaced, redirects and body replay stay
disabled for issuance, and `WithHTTPClient` must not mutate the caller's
client. `surface_test.go` guards the public surface, so a deliberate API
change updates `data/operations.json` and that test together.

## Branches and merging

`main` only, and releases are version tags that consumers pull with `go get`,
so a breaking change needs a version bump and a README note. Pull requests
don't need a human, external, or second reviewer. Green CI, including the AI
reviewer once this repo has one (it doesn't yet, and adding it is welcome),
mergeable, and no open comments means you merge it yourself. Never commit a
`CARRIER_API_KEY` or an OCS token, not even a test one.
