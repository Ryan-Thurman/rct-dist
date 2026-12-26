# RCT — beta

RCT builds a queryable graph of your codebase — files, functions, classes, calls,
routes, constraints — and serves it as a dashboard you can explore. This is a private
beta: run it on your own machine and tell me what's useful and what's confusing.

## Install or update (macOS on Apple Silicon, Linux on x86_64 or arm64)

The same command installs and updates. No login and no Python setup needed: `uv` fetches a
matching interpreter and picks the wheel for your machine. Linux needs glibc 2.28 or later.

```bash
uv tool install --reinstall --python 3.13 \
  --find-links https://github.com/Ryan-Thurman/rct-dist/releases/expanded_assets/v0.6.0 \
  "ryans-context-toolbelt[langs,docs]==0.6.0"
```

`[langs]` adds the Go, Rust, Java and Ruby parsers. Without it those files are skipped
(Python, JS/TS and shell are always included). `[docs]` adds the PDF, Word, PowerPoint and
Excel readers of `rct to-markdown`.

> Need `uv`? `curl -LsSf https://astral.sh/uv/install.sh | sh`
> After an update, run `rct index` on your repos and restart open agent sessions.

### Upgrading from v0.2.0 or earlier

Graphs are now stored in SQLite (faster, no native database engine). Graphs built by
an older version can't be read without the old engine, so start them over once:

```bash
rct clear --name <workspace>     # or delete ~/.rct/<workspace>.lbug*
rct index /path/to/your/repo
```

## Use it

```bash
rct index /path/to/your/repo     # build the graph (give it a minute on a big repo)
rct dashboard                    # serve the explorer
```

Then open the printed URL (default <http://localhost:8000>). Start on **Overview**, try
the **Graph** and **Layers** views, search in the left rail, and click a node to inspect
its callers/callees/usages/constraints.

## What needs what

| Feature | Requirement |
|---|---|
| Dashboard, graph, lexical search | nothing — works offline |
| AI prose summaries | an LLM API key (optional) |

## Feedback

Just message me on **Slack or email** — what did you expect a click to do, what would
you want to see, was it helpful? Rough notes are perfect.

---

*Internal evaluation build. Not for redistribution. All rights reserved.*
