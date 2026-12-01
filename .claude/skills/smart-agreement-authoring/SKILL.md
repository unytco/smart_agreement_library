---
name: smart-agreement-authoring
description: Use when creating or changing a Unyt Smart Agreement template or agreement in the Smart Agreement Library — any edit to library/<name>/execution_code.rhai, runtime_input_signature.json, output_signature.json, agreement_definition_input.json, other_options.json, or agreements/*.json, including roles, input rules, executor rules, unit-map amounts, RAVE outputs, locked funds or carryover. Also use when reviewing such a change, or when a unyt-app sweettest fails on a RAVE produced by a library template.
---

# Smart Agreement authoring

A template in `library/<name>/` is code every peer re-runs to validate a RAVE. A mistake doesn't just give a wrong answer: it can strand funds, get every execution rejected, or, in a reserved template, break network setup. Work carefully and verify with the real engine.

## Read first

- [`docs/smart_agreement_rules.md`](../../../docs/smart_agreement_rules.md): the parts of a template and the output contract. It is authoritative; this skill only tells you how to work.
- [`CONTRIBUTING.md`](../../../CONTRIBUTING.md): the file layout and the JSON Schema keywords the DNA accepts.
- The engine's own doc, `docs/rave-engine.md` in [unyt-app](https://github.com/unytco/unyt-app/blob/main/docs/rave-engine.md): input shapes, sandbox limits, helper functions, host-call budget.
- Helper function signatures: [docs.rs/rave_engine prelude](https://docs.rs/rave_engine/latest/rave_engine/rhai_engine/rhai_functions/prelude/index.html). Don't guess a helper's name or arguments; only registered helpers exist.

## Step 1: classify the change

| Change | Risk |
| --- | --- |
| New template, no reserved prefix | Low: nothing loads it automatically. |
| Edit to a template whose name starts `__system_`, `_lane_` or `_automation_` | **High.** These load by directory name during network setup. Renaming or removing one is breaking. |
| Any change to what a template outputs (fields, shapes, which `computed_values` keys) | **Breaking** for agreements already running it. Say so in the pull request; it ships with a coordinated release. |
| Edit to `agreements/agreement_rules_*.json` | Changes the live agreement created at setup (the lowest-sorting file). `example_agreement_rules*.json` is documentation only. |
| `library/.deprecated/` | Reference only, never loaded. Don't fix things there. |

If the change is high-risk or breaking, tell the human before editing and confirm it's intended.

## Step 2: make the change

**Files.** The five files above `agreements/` are all required: `execution_code.rhai`, `agreement_definition_input.json`, `runtime_input_signature.json`, `output_signature.json`, `other_options.json`. Plus at least one file in `agreements/` and a `README.md` (what it does, inputs, output, roles). The directory name becomes the on-chain title.

**Rhai code.**

- Start with the header: `/// Subject:`, `/// Inputs:` (one line per input), `/// Summary:`.
- Inputs arrive as `consumed_inputs.<name>.data` (parked links deleted after execution, also `.link_hash`) and `inputs.<name>.data` (everything else). Preset variables: `ea_id`, `executor_pub_key`, `executed_timestamp`.
- Return `#{ "output": #{ ... } }`, plus optional `rejected_links` / `redacted_links`, each entry `#{ "hash": ..., "reason": ... }`, naming only links the script was handed.
- **Money is exact.** Amounts are unit maps of strings, `#{ "0": "100.5" }`. Add and subtract with `add_fuel`, `sub_fuel`, `add_units`, `sub_units`. Use `to_num` only for comparisons. Never route an amount through a float: the RAVE will then fail peer validation.
- **Deterministic.** No dependence on anything but inputs and preset variables. Every peer re-runs it and compares.
- A pure hold names its source with `amounts: #{}`, never a zero amount: a zero strands the deposit.
- Don't emit an allocation for nothing (empty `sources`): it would still be written.
- Stay inside the sandbox: about 100,000 operations, 1,024 array elements, 2,048 map properties, 1,024 host calls a run (Data, Cryptographic and Time helpers count, as do the records they read). Loops over parked links must stay within these at realistic volumes.

**Schemas.**

- Use only the keywords listed in `CONTRIBUTING.md`; a template using any other is refused at publish. `enum` holds at most 256 values, `anyOf` at most 8 schemas.
- `output_signature.json` describes the `output` map. `computed_values` is checked against `properties.computed_values`, so give that node a `type` and, as an object, its `properties`.
- Every input the code reads appears in `runtime_input_signature.json`, and every input rule in the agreements names one.

**Roles and rules.**

- Each role in `expected_roles` has an `id` and a `parked_link_type` (`"ParkedSpendBalance"`, `"ParkedSpendCredit"` or `{ "ParkedData": <bool> }`).
- The UI reads behavior from **substrings** of the role `id`: `spender` parks a spend. `sender`, `spender`, `sender_agent`, `withdrawer` and `oracle` are send actions; `receiver`, `payee`, `depositor` and `receiver_agent` are collect actions. Name roles accordingly and keep `ct_role_id` in the agreements in step.
- An agreement that outputs `locked` funds must use `{ "AuthorizedExecutor": ... }`. The DNA rejects a lock under `{ "Any": null }`.
- `{ "Authorized": [] }` admits nobody, which is intentional for roles the publisher must fill (oracles, bridging agents).

## Step 3: verify against the real engine

Nothing compiles in this repository; templates are tested by [unyt-app](https://github.com/unytco/unyt-app), which embeds this library as the submodule `smart_agreement_library/`.

1. In a unyt-app checkout, point the submodule at your change: work directly in `unyt-app/smart_agreement_library/` on a branch, or `git -C smart_agreement_library fetch <your remote> && git -C smart_agreement_library checkout <your branch>`.
2. From the unyt-app root, inside its Nix dev shell:
   - `nix develop -c make unit-test`: `rave_engine`'s tests load **every** library template and check its schemas, and the integrity tests run the system templates. Required for every change.
   - `nix develop -c make test`: sweettest runs agreements through real conductors (`sweettest/tests/lib_raves`, `global_raves`, `bridging`, ...). Required for any change to a reserved template or to output shapes. Narrow it while iterating with `make test-debug TEST=<substring>`.
3. If no existing test runs the template's new behavior, add one in unyt-app, and tell the human that change needs its own unyt-app pull request.
4. Check JSON is well-formed (`jq . <file>` on each changed file).

Report exactly what you ran and the results. Don't call a template done on reading alone.

## Step 4: the pull request

- One template per pull request where possible.
- State whether the change is breaking (output shape, reserved template rename or removal) and which unyt-app tests you ran.
- Add a line to `CHANGELOG.md` under Unreleased.
- Follow the [AI Policy](https://github.com/unytco/unyt-app/blob/main/AI_POLICY.md): the human submitting it must understand and stand behind every line.
