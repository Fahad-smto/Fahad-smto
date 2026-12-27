name: Generate snake animation

on:
  schedule:
    - cron: "0 0 * * *"   # runs once a day
  workflow_dispatch:       # lets you run it manually
  push:
    branches: [main]

permissions:
  contents: write          # needed to push to the output branch

jobs:
  snake:
    runs-on: ubuntu-latest
    steps:
      # create the light and dark snake images
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/snake.svg
            dist/snake-dark.svg?palette=github-dark

      # save the images to the "output" branch
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
