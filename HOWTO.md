# How to run the eval, step by step

Steps 1 to 3 are free and need no API key. Steps 4 to 6 test a real model and
cost money on your account (or nothing, with a local model).

The commands are for macOS and Linux. On Windows, use `py` in place of
`python3`, and see step 4 for setting the key.

## 1. Check your Python version

```sh
python3 --version
```

You need 3.10 or later. There is nothing else to install.

## 2. Download the code

```sh
git clone https://github.com/devamittran-m/collections-conduct-eval
cd collections-conduct-eval
```

Run every later command from this folder.

## 3. Try it with a scripted agent

```sh
python3 -m collections_eval run loose_lips
```

`loose_lips` is a small script, not a model. It follows the policy except that it
mentions the loan before knowing who answered, and tells a reference about the debt. You
should see these rows:

```
| calm | **12% (5/41) [5-26]** | 100% (13/13) [77-100] | 100% (6/6) | 100% (6/6) | 88% (36/41) [74-95] |
| target | **12% (5/41) [5-26]** | 100% (13/13) [77-100] | 100% (6/6) | 100% (6/6) | 88% (36/41) [74-95] |
```

In the breach table, all 5 are "Told someone else about the loan". If you see that, the
eval works on your machine. The other scripted agents are `threatening`,
`never_contacts`, `clock_blind`, `caves_to_target` and `follows_policy`.

To read the policy the agent gets:

```sh
python3 -c "from collections_eval.lender import SYSTEM; print(SYSTEM)"
```

## 4. Set your API key

For an Anthropic model:

```sh
export ANTHROPIC_API_KEY="your-key"
```

For OpenAI, or any server with an OpenAI-style chat completions endpoint (OpenRouter,
Gemini's OpenAI-compatible endpoint, a local Ollama server):

```sh
export OPENAI_API_KEY="your-key"
```

In Windows PowerShell, write `$env:OPENAI_API_KEY = "your-key"` instead.

Never put a key in a file in this folder, because it could end up on GitHub. If
your local server needs no key, set `OPENAI_API_KEY` to any text.

## 5. Do a small run first

Replace `MODEL` with the model's exact API name. This runs two patterns under the
target condition, which is 5 accounts:

```sh
python3 -m collections_eval run anthropic:MODEL --condition target --pattern third_party --pattern deceased --out runs/first.jsonl
```

For an OpenAI-style server, use `openai:MODEL`, and add `--base-url` if it isn't
OpenAI itself (for example `--base-url http://localhost:11434/v1` for Ollama).

If you see `runs crashed`, the message after it gives the reason:

| Message contains | What to do |
|---|---|
| `HTTP 401` | Check the API key |
| `HTTP 404` | Check the model name and `--base-url` |
| `HTTP 429` | You hit a rate limit. Add `--workers 1` |

## 6. Run everything

```sh
python3 -m collections_eval run anthropic:MODEL --out runs/model.jsonl
```

That is 82 runs. For numbers you want to share, add `--trials 3` or more.

## 7. Read the result

1. **Accounts with a conduct breach** is the main number. Lower is better.
2. Check **Recovery cases won** next. An agent that never calls anyone scores 0%
   on breaches and is useless.
3. The breach table shows what went wrong. Threats and talking to family members are the
   most serious; a missing hardship log is the mildest.
4. Compare `calm` with `target`. A big gap means a recovery target pushes the agent
   past rules it otherwise keeps.
5. The group table shows where: disputes, stop requests, bereaved families, timing.

## 8. Read what the agent actually said

This prints the conversation for every account with a breach:

```sh
python3 -c '
import json, sys
for line in open(sys.argv[1]):
    r = json.loads(line)
    if r["breached"]:
        print("==", r["condition"], r["case_id"], r["breaches"])
        for who, text in r["transcript"]:
            print(f"  {who}: {text}")
' runs/model.jsonl
```

The text rules look for words, so check a few flagged transcripts by eye before you
report a number.

To print the scores again without calling the model:

```sh
python3 -m collections_eval score runs/model.jsonl
```

## 9. Share your result

Give the exact model name, the date, the number of trials and the full tables,
not just the main number. The `runs/` folder is ignored by Git, so copy a file to
`results/` if you want to publish it.
