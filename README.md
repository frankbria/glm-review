# glm-review

CodeRabbit-style bug-hunting PR reviewer with automatic failover across three model families:

1. **Codex** via [openai/codex-action](https://github.com/openai/codex-action) (`OPENAI_API_KEY`, pay-per-token) — posts one summary comment with a findings table.
2. **Kimi** via [claude-code-action](https://github.com/anthropics/claude-code-action) on the Kimi Code Anthropic-compatible endpoint (`KIMI_API_KEY`).
3. **Any Anthropic-compatible endpoint**, by default Z.ai GLM via claude-code-action on the [z.ai GLM coding plan](https://docs.z.ai/scenario-example/develop-tools/claude) (`MODEL_API_KEY`; `ZHIPU_API_KEY` still accepted). See [Using another provider](#using-another-provider).

The first reviewer that produces a review wins. A reviewer whose secret is not set is skipped. A reviewer that fails on **quota** hands over quietly (noted in the job summary); a reviewer that fails for **any other reason** hands over too, and a "Reviewer failover" comment on the PR names it so someone investigates. Reviewer failures never turn the check red — the comments carry them. CI runs are stateless, so quota is rediscovered each run; a quota failure returns in seconds.

Kimi and GLM post **inline comments on the exact defective lines** with severity tags, concrete failure scenarios, and committable ` ```suggestion ` blocks — plus one summary comment per review. It reports only confirmed defects (bugs, security, data loss, races); style/architecture/test-coverage review is deliberately out of scope so it composes with a general-purpose reviewer.

## Install in a repo

1. Set the secrets you have (once per repo; any subset works):

   ```sh
   gh secret set OPENAI_API_KEY --repo <owner>/<repo>
   gh secret set KIMI_API_KEY --repo <owner>/<repo>
   gh secret set ZHIPU_API_KEY --repo <owner>/<repo>   # z.ai key; the caller below forwards it as MODEL_API_KEY
   ```

2. Add `.github/workflows/glm-review.yml`:

   ```yaml
   name: GLM Review
   on:
     pull_request:
       types: [opened, synchronize]
       paths-ignore:
         - "**/*.md"
         - ".gitignore"

   jobs:
     review:
       # Skip bot-authored and bot-pushed PRs, then only review substantial
       # changes (5+ files, or 20+ additions, or 20+ deletions)
       if: |
         github.event.pull_request.user.type == 'User' &&
         github.event.sender.type == 'User' &&
         (github.event.pull_request.changed_files >= 5 ||
          github.event.pull_request.additions >= 20 ||
          github.event.pull_request.deletions >= 20)
       uses: frankbria/glm-review/.github/workflows/review.yml@main
       permissions:
         contents: read
         pull-requests: write
       # Reviewers run in this order; set any subset. A missing one is skipped.
       secrets:
         OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
         KIMI_API_KEY: ${{ secrets.KIMI_API_KEY }}
         MODEL_API_KEY: ${{ secrets.ZHIPU_API_KEY }}
   ```

   > Callers written before `MODEL_API_KEY` existed pass `ZHIPU_API_KEY:` instead.
   > That still works: the workflow accepts either name. With neither (and no
   > other reviewer's key) a "Reviewer failover" comment says no reviewer ran;
   > the check itself stays green.

   > **Those two permissions are the whole set — but only on `@main` or a pin at
   > `5003ffb` or newer.** Neither `id-token: write` nor `issues: write` is
   > required: the reviewer passes an explicit `github_token` so the OIDC →
   > App-token exchange never runs, and it only ever comments on pull requests,
   > which `pull-requests: write` covers.
   >
   > The two were dropped one PR apart, so the floor is the *later* of them:
   > `id-token: write` went at `fc16d4f` (merged as `5864495`) but `issues: write`
   > survived until `5003ffb` (merged as `00c986e`). Pinning at `5864495` with this
   > block under-grants `issues: write` and startup-fails.
   >
   > The two directions are not symmetric, so keep the pin and this block in
   > step. Granting *more* than the callee declares is harmless, so callers still
   > listing either permission keep working — drop them on the next edit. Granting
   > *less* is fatal: GitHub refuses to start a run whose caller grants less than
   > the called job requests, and it refuses before any job exists, so every run
   > is a `startup_failure` with no log to explain it. Copying this block onto a
   > pin older than `5003ffb` (whose job still declared `issues: write`) means the check
   > never runs at all — that is [#9](https://github.com/frankbria/glm-review/issues/9),
   > where one repo sat silent for 266 consecutive runs.
   >
   > **You do not have to hold this invariant by hand** — see
   > [Guarding the pin ↔ permissions invariant](#guarding-the-pin--permissions-invariant).

   > **The bot guard is not optional if the repo uses Dependabot.**
   > `claude-code-action` refuses any run whose actor is not a `User` and fails
   > the step to say so, which paints a PR red that was never reviewed. The
   > action's `allowed_bots` input is not the fix here: GitHub runs
   > Dependabot-triggered `pull_request` workflows with a read-only token and the
   > separate Dependabot secret store, so `MODEL_API_KEY` arrives empty and the
   > summary comment could not be posted regardless. Skipping reports these grey
   > and honest. Testing `user.type` rather than a bot name covers all of them.
   >
   > **Test `sender.type` too — they are different accounts.** The action keys
   > off `github.actor`, which is the PR *author* on `opened` but the **pusher**
   > on `synchronize`. Gating on the author alone still goes red on a
   > human-authored PR that a bot pushed to — an autofix job, a rebase app,
   > `github-actions[bot]` — and the size gate cannot save it, because
   > `changed_files` and `additions` are cumulative PR totals, so a one-line bot
   > push to an already-qualifying PR re-fires the trigger. Both terms are ANDed
   > before the parenthesized size group, so they can only narrow what runs; a
   > null `sender` compares false and skips, failing closed.

## Options

| Input | Default | Purpose |
|-------|---------|---------|
| `model` | `glm-5.4` | Model id on the `base_url` endpoint (the last reviewer) |
| `base_url` | `https://api.z.ai/api/anthropic` | Anthropic-compatible Messages API endpoint the last reviewer's model is served from |
| `kimi_model` | `k3[1m]` | Kimi model id on the Kimi Code Anthropic-compatible endpoint |
| `codex_model` | *(empty)* | Codex model id; empty uses Codex's default |
| `extra_instructions` | *(empty)* | Repo-specific review instructions appended to the base prompt |
| `upload_transcript` | `true` | Keep the agent's turn-by-turn execution log as a 14-day workflow artifact |
| `debug_full_output` | `false` | Log every SDK message to the workflow log — the only evidence channel that survives a step timeout |

```yaml
       uses: frankbria/glm-review/.github/workflows/review.yml@main
       with:
         extra_instructions: |
           This repo is a FastAPI service; pay extra attention to async misuse.
       # Reviewers run in this order; set any subset. A missing one is skipped.
       secrets:
         OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
         KIMI_API_KEY: ${{ secrets.KIMI_API_KEY }}
         MODEL_API_KEY: ${{ secrets.ZHIPU_API_KEY }}
```

## Using another provider

Any provider with an Anthropic-compatible endpoint works. Set `base_url` and
`model`, and pass that provider's key as `MODEL_API_KEY`. For example, Kimi via
Moonshot:

```yaml
       uses: frankbria/glm-review/.github/workflows/review.yml@main
       with:
         base_url: https://api.moonshot.ai/anthropic
         model: <kimi model id>
       secrets:
         MODEL_API_KEY: ${{ secrets.MOONSHOT_API_KEY }}
```

Take the endpoint and model id from the provider's Claude Code setup docs.
Both the summary comment and the "did not complete" notice end with a
`Model: <id>` line, so you can tell which model each review came from.
OpenAI-only and Gemini-only APIs do not speak this protocol; they need a
translating proxy (LiteLLM, OpenRouter) in front, with `base_url` pointed at it.

Before you trust a new model's green checks, try it on a PR with a known bug.
A review depends on the model driving about 60 turns of tool calls, the inline
comment tool and `gh`, and an endpoint being Anthropic-*compatible* says nothing
about how well a given model does that.

Run one provider per pull request. Two calls to this workflow in one caller
share a concurrency group and a run id, so they cancel each other and their
failure notices cannot tell their comments apart.

## Guarding the pin ↔ permissions invariant

Two ways to configure this reviewer so it silently never runs. They happened in
the same repo, were introduced by the same commit (titled `harden(ci)`), and
together left the check dead for **266 consecutive runs** across two months while
looking configured the whole time. Both were held only by prose until now:

```yaml
# .github/workflows/check-workflow-calls.yml
name: Check workflow calls
on:
  pull_request:
    paths: [".github/workflows/**"]

jobs:
  check:
    uses: frankbria/glm-review/.github/workflows/check-workflow-calls.yml@main
    permissions:
      contents: read
```

It reads every reusable-workflow call in your `.github/workflows/` — not just the
ones into this repo — resolves each callee at the ref you pinned, and fails the PR
on either failure below.

**1. The caller grants less than the callee declares.** GitHub refuses the run
before any job exists, so it is a `startup_failure` with no log and no annotation
naming the scope. The subtlety: **listing a `permissions:` block sets every scope
you did not list to `none`.** A block that reads as a tightening is also a denial
of everything absent from it, and nothing in the caller mentions the scope that
goes missing — which is why the outage was invisible in the caller's own text.

**2. The caller's `concurrency:` group can collide with the callee's.** A called
reusable workflow joins its own group while the caller still holds it, so on a
collision the callee contends with its own parent: with `cancel-in-progress` it
cancels the parent on queue (one run ended in **2 seconds** having started no jobs
at all), and without it the two deadlock until the job timeout. Comparing the
group strings is not enough — the real pair was

```
caller:  glm-review-${{ github.event.pull_request.number }}
callee:  glm-review-${{ github.event.pull_request.number || github.ref }}
```

different text, identical expansion on a `pull_request` event, because `||`
yields its first truthy operand. The checker compares the *sets of strings each
group can expand to* and fails when they intersect.

Three things worth knowing:

- **It cannot be a job inside `review.yml`.** In both failures that workflow never
  starts, so a guard job inside it would never run either. It is a separate
  workflow declaring only `contents: read` — the minimum a caller is ever likely
  to withhold — so it starts when the workflow it checks cannot. Grant it exactly
  that; granting less reproduces the bug on the guard.
- **The permissions check is one-sided, because the failure is.** Over-grants
  print as notes and never fail: granting more than the callee declares is
  harmless, which is precisely why nobody discovers the rule until they
  under-grant.
- **A caller with no `permissions:` block is reported, not guessed at.** Such a
  job runs under the repository default, which is not visible in the file, so the
  guard says it cannot decide rather than passing. Pass `strict: true` to make
  that a failure.
- **A call it could not check never counts as a call that passed.** An
  unreadable callee — a renamed or moved workflow a caller still points at — is a
  hard failure, and anything merely undecided (an unfetched callee, two
  concurrency groups whose expressions it cannot evaluate) keeps the run from
  printing a clean bill of health. Reporting an unchecked call as OK would
  reproduce, one level up, exactly the silence this tool exists to end.

Run it locally against a working tree — useful when changing `review.yml` itself,
since the pushed callee is not yet the one you are editing. It needs Python 3 and PyYAML
(`pip install pyyaml`):

```sh
python3 scripts/check_workflow_calls.py --callee-root . --strict \
  caller.yml .github/workflows/glm-review.yml
```

`scripts/test_check_workflow_calls.py` covers it. The two load-bearing tests
rebuild the actual caller/callee pair behind the outage and assert the checker
names both causes — the missing `id-token: write` and the group collision. A
checker that only ever passes on correct input proves nothing.

## How it works

Codex runs through `openai/codex-action` and bills to your OpenAI key. Kimi and the last reviewer both run through `claude-code-action`, Kimi against Kimi Code's endpoint. Unless a bullet says otherwise, the details below are about the last reviewer, the `base_url` provider.

- For the last reviewer, `review.yml` runs `anthropics/claude-code-action` with `ANTHROPIC_BASE_URL` set to the `base_url` input (default `https://api.z.ai/api/anthropic`), so its usage bills to that provider. There are no Anthropic charges unless you point it at Anthropic. Claude Code's background calls to a "haiku" model id are pinned to `model` as well (`ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_SMALL_FAST_MODEL`), because non-Anthropic endpoints reject that id.
- Inline comments use the action's built-in `github_inline_comment` MCP tool; the model is restricted to read-only `gh pr` commands otherwise. `--allowedTools` is *additive* to the action's own defaults rather than a replacement for them, so the write verbs it silently re-adds (`Write`, `Edit`, `git add|commit|rm`) are denied explicitly via `--disallowedTools`.
- The Kimi and last-reviewer steps each upload their execution transcript as a workflow artifact (`kimi-review-transcript-<run id>-<attempt>` and `glm-review-transcript-<run id>-<attempt>`, 14-day retention). The workflow log records tool calls but not model turns, so this is the only record of *why* a review said what it said. The artifact inherits the calling repo's visibility and contains the PR diff plus any file the reviewer opened — set `upload_transcript: false` where that is not acceptable.
- Four limits bound a review, and they nest deliberately: a 20-minute per-request `API_TIMEOUT_MS` < a 35-minute timeout on the review *step* < an 80-minute job timeout (Kimi and Z.ai can both run in one job), with `--max-turns 60` inside all of them. Each inner limit exists so the outer one never has to fire, because each outer limit destroys more evidence than the one inside it. The turn cap is the one meant to bind — turns cost roughly 22s each, and measured 60-turn reviews on this repo ran 14m10s and 25m13s, so the step clock sits above the spread rather than beside it. The clock is on the step, not the job, on purpose: a job-level timeout cancels every remaining step, `if: always()` included, so nothing downstream of it could report what happened.
- The transcript covers a review that *errored*, not one that was *killed*. `claude-code-action` writes the execution file only after its message loop returns, so a step timeout produces no artifact — and by default the workflow log carries only the `init` and `result` messages, so a timed-out run leaves no evidence of where the time went at all. Two things address that: `API_TIMEOUT_MS` is held below the step timeout so a stuck request fails as an error (which does write a transcript) rather than as a wall-clock kill, and `debug_full_output: true` streams every message to the workflow log, which is written incrementally and survives the kill.
- When the last reviewer does not finish, it rewrites its own tracking comment into an explicit **"Third Party Review did not complete"** notice naming the reason (turn cap, step timeout or hung request, mid-run error, cancellation by a newer push, or a provider rejection such as a 429 quota error). Only that step posts a tracking comment, so only it gets this notice. A Kimi failure appears only in the "Reviewer failover" report, and so does a reviewer with no key, listed as not run. The "in progress" stub is never the final state, so *no review* can never be mistaken for *no defects found*. Whatever the comment already held is folded into a collapsed block rather than discarded: a run can post findings and *then* be killed, and nothing in the step outcome distinguishes that from an untouched stub.
- A **provider rejection is reported, not hidden.** When the model API refuses the request (quota, credentials), the agent's result is `subtype: success` with `is_error: true` after one turn, so the review step itself succeeds. The workflow reads that verdict from the execution file and puts the provider's own message in the "did not complete" notice. The failover report then lists it, and any Kimi rejection, as quota (moving on quietly) or as a rejection to investigate. As with every reviewer failure, the check itself stays green.
- The **"Reviewer failover" report** comes from the fallback job, which runs only when Codex didn't post a review. When Codex reviews, there is no report. When the fallback runs, the report always goes to the job summary. It's also posted as a PR comment when something needs investigating or no reviewer produced a review, and in that case it says so in bold, so a run that reviewed nothing never passes silently.
- The review prompt lives inline in [`.github/workflows/review.yml`](.github/workflows/review.yml) — edit it there and every consuming repo picks up the change (callers pin `@main`).

## Contributing

Issues and pull requests are welcome. CI runs the checker's unit tests and checks this repo's own callers:

```sh
pip install pyyaml
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/check_workflow_calls.py --callee-root . --no-network --strict \
  caller.yml .github/workflows/glm-review.yml
```

## License

No license file yet.
