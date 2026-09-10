# Linter action example

```yml
name: Lint Workflow

on:
  pull_request:
    branches: [ "main" ]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      # checkout repo
      - uses: actions/checkout@v6

      # run lint
      - name: Run Meow Linter
        uses: Neko-vecter/meow-lint@v1.0.4
        with:
          github_token: ${{ github.token }}
```
