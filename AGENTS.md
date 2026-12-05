# smart_agreement_library — Agent Instructions

## Skill

For any change to a template or agreement, follow [`.claude/skills/smart-agreement-authoring/SKILL.md`](./.claude/skills/smart-agreement-authoring/SKILL.md): it covers classifying the change, the output and schema rules, and verifying against `rave_engine` and the unyt-app sweettests.

## Purpose

`library` is a content library of **Smart Agreement** code templates (pure template/data, no code of its own). Each is a Rhai execution script, JSON Schemas for its inputs, outputs and agreement-definition form, and `other_options.json`. The `rave_engine` crate in [unyt-app](https://github.com/unytco/unyt-app) loads them at runtime. Executing one produces a **RAVE** (Record of Agreement Verifiably Executed), the record of that execution. unyt-app holds this repo as the git submodule `smart_agreement_library/`.

## Stack

- **Rhai** scripts (`execution_code.rhai`), executed by unyt-app's `rave_engine`.
- **JSON Schema** for input / output / definition signatures.
- No Rust/Cargo, no `flake.nix`, no JS/TS, no WASM/DNA build in this repo.

## Build

n/a — static data. Templates are read at runtime by `rave_engine` in the parent app; nothing compiles here.

## Format

No tooling enforced. Rhai files carry the documented header comments (`/// Subject:`, `/// Inputs:`, `/// Summary:`); JSON stays standard-formatted. Conventions are in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Test

No suite here. Test a change in unyt-app as the skill's [Step 3](./.claude/skills/smart-agreement-authoring/SKILL.md#step-3-verify-against-the-real-engine) says.

## Deploy

n/a (library): ships as part of unyt-app.

## Repo-specific rules

- **Rhai runs sandboxed.** Only the helper functions registered by `rave_engine` are callable — no arbitrary Rust. Don't author scripts assuming host access.
- **Outputs are a typed contract.** A script returns `#{ "output": … }` holding any of `unyt_allocation`, `credit_limit`, `locked`, `carryover`, `computed_values`; the DNA checks `computed_values` against `output_signature.json`'s `properties.computed_values` schema, and the other keys by its own rules. Amounts are unit maps (`{ "<unit index>": "<amount>" }`) of exact strings — never floats.
- **Each role declares a `parked_link_type`** used by the UI for link creation; keep it in sync with the agreement definition.
- **Changing a template's output shape is a breaking change for consumers** — coordinate with the parent app and run its sweettests before merging.
