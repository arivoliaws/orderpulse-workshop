# OrderPulse workshop: AI-driven development with Codex

This repo contains `orderpulse-clean.zip`: the OrderPulse practice codebase (FastAPI orders API, DuckDB revenue pipeline, Strands/Bedrock support agent) plus the lab guides.

## Get started

Run these in your normal terminal (not through Codex):

```bash
cd /workshop/practice                       # or any working folder
git clone https://github.com/arivoliaws/orderpulse-workshop.git
unzip -q orderpulse-workshop/orderpulse-clean.zip   # creates ./orderpulse next to the clone
cd orderpulse

# Make it a git repo with a clean starting point (the labs branch from main)
git init -q -b main

# The following line may be optional.  First, try without this.  If there is an error, then add this.  Either way, the "git add" line needs to be re-run  
git config user.name  "Participant"

# The following line may be optional.  First, try without this.  If there is an error, then add this.  Either way, the "git add" line needs to be re-run  
git config user.email "participant@example.com"

git add -A && git commit -qm "Baseline"

# Python 3.11+ environment
python3.12 -m venv .venv && source .venv/bin/activate
python -V                                   # must show 3.11 or newer
python -m pip install --upgrade pip
pip install -e ".[dev,agent]"
make seed
make test                                   # expect 13 passed, 1 failed
```

The one failing test (`test_daily_revenue_applies_tier_discount`) is intentional. You fix it in Lab 3.

**Unzip next to the clone, not inside it.** `orderpulse/` must be its own git repo. If you unzip inside `orderpulse-workshop/`, every `git` command goes to the outer repo and the branch, restore and diff steps in the labs break.

## Then start the labs

- Full-day workshop: `orderpulse/orderpulse-workshops/codex-workshop/README.md`
- 2-hour workshop: `orderpulse/orderpulse-workshops/codex-workshop/labs/2hr/README.md`

Start every lab on a new branch: `git switch main && git switch -c <lab>`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `pip install` hangs on "looking at multiple versions of httpcore" | The venv uses Python 3.9. Run `deactivate; rm -rf .venv` and recreate it with `python3.12` |
| `python3.12: command not found` | `sudo dnf install -y python3.12 python3.12-pip` (Amazon Linux) or `brew install python@3.12` (macOS) |
| `unzip` asks to replace files | `orderpulse/` already exists. Run `rm -rf orderpulse` and unzip again |
| `make: command not found` | `sudo dnf install -y make`, or run `python -m pytest -q` instead |
| `fatal: not a git repository` in a lab | You skipped the `git init` block. Run it from inside `orderpulse/` |
