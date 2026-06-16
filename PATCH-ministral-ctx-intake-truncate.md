# Patch: restore intake-time prompt truncation under `--context-shift`

Branch: `ministral-ctx-intake-truncate`
Base: `master` @ `41ea26144` (already includes Ministral 3 / `mistral3` arch support)
File touched: `tools/server/server-context.cpp`

## Problem

Continue (the IDE client) sends the full, growing chat history on every
request. With `contextLength` misconfigured client-side, or simply due to
tokenizer/template estimation drift between Continue and the real model
tokenizer, the server can receive a prompt at or past `n_ctx`.

`--context-shift` was expected to gracefully trim that down. It doesn't,
for this kind of request. In the current server (`server-context.cpp`),
the shift logic only runs when:

```cpp
slot.state == SLOT_STATE_GENERATING && slot.prompt.n_tokens() + 1 >= slot.n_ctx
```

i.e. only while a request that's already been accepted is generating
output. A *new* prompt that's already too large when it arrives is
handled by an unconditional check earlier in `update_slots()`:

```cpp
if (slot.task->n_tokens() >= slot.n_ctx) {
    send_error(slot, "request (...) exceeds the available context size ...");
    slot.release();
    continue;
}
```

This rejects with HTTP 400 regardless of `--context-shift`. There is no
code path between intake and generation that shifts/truncates an
oversized incoming prompt.

## Root cause (confirmed via upstream git history)

This used to work differently. Up to commit `8328fd4ba`, the equivalent
check was gated behind `!params_base.ctx_shift` — if `--context-shift`
was enabled, an oversized prompt fell through to a truncation block that
kept `n_keep` head tokens + the tail, discarded a middle block (the
classic "erased_blocks" scheme), and continued serving the request
instead of rejecting it.

Commit **`d00cbea63`** ("server : host-memory prompt caching", #16391,
Oct 2025) removed that fallthrough truncation block entirely, leaving
only the unconditional reject. The maintainers had already flagged the
intended direction in an earlier comment (commit `9ca2e6776`):

> TODO: there should be a separate parameter that control prompt
> truncation; context shift should be applied only during the
> generation phase

...but the promised separate parameter was never added — the capability
was just dropped.

**Why we can't simply checkout an older commit instead of patching:**
`mistral3` (Ministral 3) architecture support was added in `cd3c11890`
(#17644), which is *after* `d00cbea63` in history. No commit has both
the old truncation behavior and Ministral 3 support — verified with
`git merge-base --is-ancestor d00cbea63 cd3c11890`.

## What this patch does

In the `else` branch (the `can_split()` / continuous-batching path) of
the intake check in `update_slots()`:

- If `n_tokens() >= n_ctx` and `--context-shift` is **off**: unchanged,
  still rejects with the original error message.
- If `--context-shift` is **on**: instead of rejecting,
  - refuses (with a clear error, not `GGML_ABORT`) if the prompt has
    multimodal chunks (`has_mtmd`) — truncation isn't safe there,
  - otherwise computes `n_keep` / `n_discard` with the same formula the
    existing generation-time shift block already uses, truncates the
    incoming `server_tokens` in place, and lets processing continue
    normally with the smaller prompt.

`slot.task` is `unique_ptr<const server_task>`, so mutating
`slot.task->tokens` requires `const_cast`. This is a deliberate,
narrow workaround — not something to upstream as-is.

## Verified

- Small scale: `-c 2048 --keep 200`, 6820-token prompt →
  truncated to 1282 tokens, served HTTP 200 (was: HTTP 400).
  Confirmed via server log: `input prompt truncated at intake, n_keep =
  201, n_discard = 5538, new n_tokens = 1282`.
- Full production config: `-c 65536 --keep 9500 --context-shift --jinja`
  + custom Ministral chat template — normal requests unaffected.

## Do NOT open a PR to upstream with this as-is

- Relies on `const_cast` against an intentionally-const member.
- Goes against the maintainers' stated direction (separate parameter,
  not reusing `--context-shift` for intake truncation).
- Not tested against multimodal, speculative decoding, or
  parent/child shared-prompt slots beyond the explicit guard added here.

This is a personal/local patch to restore a behavior Continue's usage
pattern depends on, kept on a dedicated branch on a personal fork.

## Rebasing onto newer upstream commits

```bash
cd ~/ai/llama.cpp
git fetch upstream
git checkout ministral-ctx-intake-truncate
git rebase upstream/master
# resolve conflicts in tools/server/server-context.cpp if upstream
# touched the same intake-check block again
git push -f origin ministral-ctx-intake-truncate
```
