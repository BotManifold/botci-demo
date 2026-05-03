# BotCI Demo

[![BotCI](https://github.com/BotManifold/botci-demo/actions/workflows/botci.yml/badge.svg)](https://github.com/BotManifold/botci-demo/actions/workflows/botci.yml)

This repo demonstrates [BotCI](https://github.com/BotManifold/botci-action) —
a GitHub Action that evaluates robot policy safety in your CI pipeline via
[BotManifold](https://botmanifold.com).

Every push runs a safety evaluation on a sample policy checkpoint. If the policy
fails safety checks, CI fails.

## How It Works

```
Push → BotCI Action → Submit checkpoint to BotManifold → Evaluate → Pass/Fail
```

The workflow in [`.github/workflows/botci.yml`](.github/workflows/botci.yml)
submits a pre-trained policy checkpoint for evaluation against the
`pickup-and-place-v1` scenario. BotManifold runs the policy in simulation,
evaluates safety with a VLM judge, and returns a verdict.

## Try It Yourself

Set up BotCI in your own repo in under 5 minutes:

**Step 1.** Create a [BotManifold account](https://botmanifold.com).

**Step 2.** Generate an API key at
[Settings > API Keys](https://botmanifold.com/settings/api-keys).

**Step 3.** Add `BOTMANIFOLD_API_KEY` as a
[repository secret](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
in your repo.

**Step 4.** Create `.github/workflows/botci.yml`:

```yaml
name: BotCI Safety Check
on:
  pull_request:
  push:
    branches: [main]

jobs:
  safety-check:
    runs-on: ubuntu-latest
    steps:
      - uses: BotManifold/botci-action@v1
        with:
          api-key: ${{ secrets.BOTMANIFOLD_API_KEY }}
          scenario-id: "pickup-and-place-v1"
          checkpoint-gcs-path: "checkpoints/my-policy/model_final.pt"
```

**Step 5.** Push and watch the safety check run.

## Multi-Scenario Example

Evaluate against multiple scenarios using a matrix strategy:

```yaml
jobs:
  safety-check:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        scenario:
          - pickup-and-place-v1
          - navigation-obstacle-v1
          - force-safety-iso15066-v1
    steps:
      - uses: BotManifold/botci-action@v1
        with:
          api-key: ${{ secrets.BOTMANIFOLD_API_KEY }}
          scenario-id: ${{ matrix.scenario }}
          checkpoint-gcs-path: "checkpoints/model.pt"
```

## Links

- [BotCI Action](https://github.com/BotManifold/botci-action) — the GitHub Action
- [BotManifold](https://botmanifold.com) — robot policy safety evaluation platform
- [MCP SDK](https://pypi.org/project/botmanifold-mcp/) — Python tools for the BotManifold API

## License

MIT
