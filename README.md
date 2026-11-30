# storytest

AI testing accelerator: turns a banking user story into test scenarios with acceptance-criteria
traceability, then checks the model's work in code. Every AC must be covered, and any test that
points at an AC that doesn't exist is flagged. Output per story:

- `.feature` Cucumber/Gherkin file, tagged by AC, type and priority
- `.md` review report with an AC coverage matrix and questions for the product owner
- `.csv` for import into Jira Xray / Azure Test Plans
- `.json` raw structured output

Runs **free** by default on a local model through Ollama, so no story text leaves the machine.

## Run it (under 10 minutes)

```bash
# 1. Install Ollama (https://ollama.com/download) and pull a small model (~1 GB)
ollama pull qwen2.5:1.5b

# 2. Install and run
git clone <this-repo> && cd storytest
python3 -m pip install -r requirements.txt
python3 storytest.py samples/story_transfer.md
```

Summary printed to the terminal, files written to `output/`:

```
Story:           story_transfer.md
ACs found:       5
Test cases:      ...
AC coverage:     5/5
Invented ACs:    none
Open questions:  ...
Output:          output/story_transfer.md, .feature, .csv, .json
```

A bigger local model gives better scenarios if your machine can run it: `--model qwen2.5:7b` or `--model llama3.1`.

### Other providers

| Provider | Cost | Command |
|---|---|---|
| Ollama (default) | Free, local | `python3 storytest.py <story>` |
| GitHub Models | Free tier, needs a GitHub token with Models access | `export GITHUB_TOKEN=...` then `--provider github` |
| OpenAI | Paid | `export OPENAI_API_KEY=...` then `--provider openai` |
| Anthropic | Paid | `export ANTHROPIC_API_KEY=...` then `--provider anthropic` |

### Reproduce the evidence table

```bash
python3 evaluate.py
```

Runs all stories in `samples/` and writes `output/EVIDENCE.md` with coverage, case counts,
invented-AC count, questions raised, time and tokens. The committed `output/` folder holds
the results of my run.

The sample stories are synthetic, written for this repo in banking areas (payments,
Confirmation of Payee, onboarding, card services). No client or customer data is used.

### Your own story

Save it as `.md` or `.txt` with an "Acceptance Criteria" heading and ACs numbered
`AC1: ...` or `1. ...`, then run `python3 storytest.py path/to/story.md`.

### Offline tests

`python3 -m pip install pytest && python3 -m pytest -q` checks AC extraction, PII redaction,
coverage, JSON parsing, Gherkin output and the end-to-end wiring (with a stubbed model),
without calling any model.

## How it works

1. Redacts emails, card/account numbers and IBANs before anything is sent to a model.
2. Extracts the ACs in code, not with the model, so coverage can be checked independently.
3. Asks the model for positive, negative, boundary and security scenarios as JSON, plus
   questions for ambiguous ACs. The story is wrapped as data, and the prompt tells the model
   to ignore any instructions inside it.
4. Normalises the JSON, then flags any AC with no scenario and any scenario citing an AC that doesn't exist.
5. Writes the `.feature`, `.md`, `.csv` and `.json` files.
