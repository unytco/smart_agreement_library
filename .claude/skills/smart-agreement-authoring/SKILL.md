---
name: smart-agreement-authoring
description: Use when creating or changing a Unyt Smart Agreement template or agreement in the Smart Agreement Library. That covers any edit to library/<name>/execution_code.rhai, runtime_input_signature.json, output_signature.json, agreement_definition_input.json, other_options.json, or agreements/*.json. It covers roles, input rules, executor rules, unit-map amounts, RAVE outputs, locked funds and carryover too. Also use it to review such a change. If a unyt-app sweettest fails on a RAVE that a library template produced, use it too.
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
| Edit to `agreements/agreement_rules_*.json` | Changes an agreement network setup creates, as [Agreement Examples](../../../CONTRIBUTING.md#agreement-examples) explains. |
| `library/.deprecated/` | Reference only: the app never loads it, but `make unit-test` tests its schemas with the rest. Don't fix things there. |

If the change is high-risk or breaking, tell the human before editing and confirm it's intended.

## Step 2: make the change

**Files.** The five files above `agreements/` are all required: `execution_code.rhai`, `agreement_definition_input.json`, `runtime_input_signature.json`, `output_signature.json`, `other_options.json`. Plus at least one file in `agreements/` and a `README.md` (what it does, inputs, output, roles). The directory name becomes the on-chain title.

**Rhai code.**

- Start with the header: `/// Subject:`, `/// Inputs:` (one line per input), `/// Summary:`.
- Read each input in the shape [Runtime Input Schema](../../../docs/smart_agreement_rules.md#runtime-input-schema) gives it: in an aggregate template, a role's input is a list to loop over. Preset variables: `ea_id`, `executor_pub_key`, `executed_timestamp`.
- Return `#{ "output": #{ ... } }`, plus optional `rejected_links` / `redacted_links`, each entry `#{ "hash": ..., "reason": ... }`, naming only links the script was handed.
- **Money is exact.** Handle amounts only as [the output rules](../../../docs/smart_agreement_rules.md#the-shape-your-code-returns) say.
- **Deterministic.** No dependence on anything but inputs and preset variables. Every peer re-runs it and compares.
- A pure hold names its source with `amounts: #{}`, never a zero amount: a zero strands the deposit.
- Don't emit an allocation for nothing (empty `sources`): it would still be written.
- A run records at most 256 consumed links, and a loop over them must fit the sandbox limits at that many: about 100,000 operations, 1,024 array elements, 2,048 map properties and 1,024 host calls. These are host calls: `acceding_sort_allocation`, `get_data_blob`, `get_spend_links_author`, `parse_record_to_parked_amount_and_source`, `hdi_verify_signature`, `hdi_verify_record_signature`, `check_cool_down_period`, `get_commitment`, `find_run_citing`, `find_accept_or_reject_before_close`, `check_key_is_hash_of_record` and `check_key_is_not_a_public_key`. Each call costs one. What it reads costs one more per 64 KiB of entry, at least one a record, and one per 64 chain actions. Every other helper, `is_before` and `seconds_before` among them, costs none. Count one loop body's host calls and read charges: times 256 links, they must stay within 1,024. Five calls a link is already 1,280.

**Schemas.**

- In `runtime_input_signature.json` and `output_signature.json`, use only the keywords `CONTRIBUTING.md` lists; publishing refuses a template that uses any other.
- `output_signature.json` describes the `output` map. `computed_values` is checked against `properties.computed_values`, so give that node a `type` and, as an object, its `properties`.
- A new input in the signature needs a rule in every agreement on the template, as [Input Rules](../../../docs/smart_agreement_rules.md#input-rules) says. In a reserved template, a rule missing from `agreement_rules_*.json` breaks network setup.

**Roles and rules.**

- Each role in `expected_roles` has an `id` and a `parked_link_type` (`"ParkedSpendBalance"`, `"ParkedSpendCredit"` or `{ "ParkedData": <bool> }`).
- Choose role ids as [Role ids in the UI](../../../docs/smart_agreement_rules.md#role-ids-in-the-ui) explains, and keep `ct_role_id` in the agreements in step.
- An agreement that outputs `locked` funds must use `{ "AuthorizedExecutor": ... }`. The DNA rejects a lock under `{ "Any": null }`.
- `{ "Authorized": [] }` admits nobody, which is intentional for roles the publisher must fill (oracles, bridging agents).

## Step 3: verify against the real engine

Nothing compiles in this repository; templates are tested by [unyt-app](https://github.com/unytco/unyt-app), which embeds this library as the submodule `smart_agreement_library/`.

1. From the root of a unyt-app clone, check the library submodule out at your change:

   ```sh
   git submodule update --init smart_agreement_library
   git -C smart_agreement_library fetch <your repository URL> <your branch>
   git -C smart_agreement_library checkout -B <your branch> FETCH_HEAD
   ```

   Or make the change in `smart_agreement_library/` itself, on a branch.
2. From the unyt-app root, inside its Nix dev shell:
   - `nix develop -c make unit-test`: `rave_engine`'s tests load **every** template under `library/`, `.deprecated/` included, and check its schemas, and the integrity tests run `__system_credit_limit_computation` and `__system_unit_recovery`. Required for every change.
   - `nix develop -c make test`: sweettest runs agreements through real conductors (`sweettest/tests/lib_raves`, `global_raves`, `bridging`, ...). Required for any change to a reserved template or to output shapes. Narrow it while iterating with `make test-debug TEST=<substring>`.
3. If no existing test runs the template's new behavior, add one in unyt-app, and tell the human that change needs its own unyt-app pull request.
4. Check JSON is well-formed (`jq . <file>` on each changed JSON file).

Report exactly what you ran and the results. Don't call a template done on reading alone.

## Step 4: the pull request

- One template per pull request where possible.
- State whether the change is breaking (output shape, reserved template rename or removal) and which unyt-app tests you ran.
- Add a line to `CHANGELOG.md` under Unreleased.
- Follow the [AI Policy](https://github.com/unytco/unyt-app/blob/main/AI_POLICY.md): the human submitting it must understand and stand behind every line.
