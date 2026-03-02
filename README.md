# shipshitdev/.github

Org-level reusable GitHub Actions workflows for all ShipShit.dev apps.

## Reusable Workflows

### CI (`ci.yml`)
Runs: bun install → biome check → tsc → build

```yaml
jobs:
  ci:
    uses: shipshitdev/.github/.github/workflows/ci.yml@master
    secrets: inherit
```

### Deploy (`deploy.yml`)
Runs: bun install → vercel deploy --prod

```yaml
jobs:
  deploy:
    uses: shipshitdev/.github/.github/workflows/deploy.yml@master
    secrets:
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
```
