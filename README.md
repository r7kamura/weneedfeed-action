# weneedfeed-action

GitHub Action to generate RSS feeds from [weneedfeed](https://github.com/r7kamura/weneedfeed).yml.

## Usage

This is an example `.github/workflows/publish.yml` that generates RSS feeds from `weneedfeed.yml` then publish them to GitHub Pages.

```yaml
name: publish

on:
  push:
    branches:
      - main
  schedule:
    - cron: "0 0 * * *"

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: r7kamura/weneedfeed-action@v3
        with:
          base_url: https://user.github.io/repo
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: output
```

## Inputs

- `base_url`: Required. Base URL for weneedfeed (e.g. `"https://user.github.io/repo"`).
- `schema_path`: Path to weneedfeed YAML schema file. Defaults to `"weneedfeed.yml"`.
