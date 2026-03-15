# gh-actions-kit

Reusable GitHub Actions workflows and composite actions.

## Reusable Workflows

### Node.js CI
```yaml
jobs:
  build:
    uses: robwestz/gh-actions-kit/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: '20'
      build-command: 'npm run build'
      test-command: 'npm test'
```

### Electron Build
```yaml
jobs:
  build:
    uses: robwestz/gh-actions-kit/.github/workflows/reusable-electron-build.yml@main
    with:
      platforms: 'win,mac,linux'
      pre-build-command: 'npm run build:cm'
```

### Security Scan
```yaml
jobs:
  security:
    uses: robwestz/gh-actions-kit/.github/workflows/reusable-security.yml@main
    with:
      audit-level: 'high'
```

## Templates

Copy from `templates/` into your repo:
- `templates/node-app/` — Node.js CI starter
- `templates/electron-app/` — Electron build starter
- `templates/static-site/` — Static site deploy starter
