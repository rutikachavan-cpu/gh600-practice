name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  github:
    toolsets: [repos]
  web-fetch:
  edit:
network:
  allowed:
    - awesome-copilot.github.com
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers:
      - mona
engine:
  id: copilot-sdk
---

Read `notes/mona-notes.md` before making changes, using GitHub repository API tools—not terminal, CLI, or sandboxed commands. Use web-fetch to read https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/. Update `site/content/github-info.md` with concise, practical updates for readers. Include source context for information from the GitHub Blog, Changelog, or Awesome Copilot workflows. Propose the change in a pull request for Mona to review using the `create-pull-request` safe output; use a pull request title that mentions Mona or GitHub Info. Do not write directly to `main`.
