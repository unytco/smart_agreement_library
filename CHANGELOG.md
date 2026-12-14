# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- `_automation_bridging_hot_blockchain` and `_lane_bridging_unyt`: a run pays 256 withdrawals within its operation budget.
- `__system_credit_limit_adjustment` and `_lane_credit_limit_adjustment_unyt`: a deposit proof whose method is neither `deposit` nor `withdraw` stops the run with "Invalid method", naming it.
- `_lane_bridging_*`, `_automation_bridging_*` and both credit limit adjustments: a deposit proof missing `method`, `contract_address`, `amount` or `depositor_wallet_address`, or holding one that is not a string, is refused.
- `_lane_credit_limit_adjustment_unyt` and `__system_credit_limit_adjustment`: the `oracle` role admits nobody until the agreement's publisher authorizes one.
- `_lane_bridging_*` and `_automation_bridging_*`: the `bridging_agent` role admits nobody until the agreement's publisher authorizes one.
- `__system_transaction_fee_collection`: one allocation to the collector, its amounts summed per unit across every parked spend it sweeps and its `sources` naming all of them. It returns no `computed_values`.
- `ioen_rec`: emit `amounts` as a unit map (`#{ "0": total }`), not an array — the array shape does not deserialize into `UnitMap` and contradicted the template's own `output_signature.json`. Its example agreement now uses the real `AuthorizedExecutor` variant and an array-valued `Authorized` qualification.
- Docs: the output contract had allocations as `amount` arrays and `credit_limit` as an `{ agent, amount }` object; both are unit maps. Executor rules are `AuthorizedExecutor` with one key, not `AuthorizedExecutors` with a list.
- Docs: dead links — `docs/rave_rules.md` and `unytco/unyt-releases` in `README.md`, the `RAVEOutput` docs.rs path in `CONTRIBUTING.md`.

### Changed

- The library is licensed under MIT.
- `_automation_bridging_hot_blockchain` and `_lane_bridging_unyt`: `coupons` is provided per link, so a run records the coupon of each withdrawal it consumes and no other.
- `__system_credit_limit_computation_holofuel`: takes the Fixed map `special_agents`, from an agent key to the HF credit added to that agent's limit, and its signature requires it.
- `__system_credit_limit_adjustment` and `_lane_credit_limit_adjustment_unyt`: a run must name `call_method`, `bridge` or `reserve`.
- `_automation_bridging_hot_blockchain` and `_lane_bridging_unyt`: each takes its one lock vault from the Fixed input `lock_vault_address`, and their network values ship as placeholders.
- `_automation_bridging_hot_blockchain` and `_lane_bridging_unyt`: a vault that is not a lower case address, or that the carried state does not hold, stops the run.
- `__system_credit_limit_computation_holo_hosting` is now `__system_credit_limit_computation_holofuel`, and its agreement is titled "Global: credit check (HoloFuel)".
- `holo_hosting_proof_of_service`: gossip is credited to unit `2` and storage to unit `3`.
- The bridging and credit limit adjustment definitions name the unit HoloFuel and the network HoloFuel Network.
- Docs: documented the `#{ "output": … }` return shape with `rejected_links` / `redacted_links`, the `locked` and `carryover` outputs, `other_options.json`, and which template files are required. Which role ids each UI list offers is folded in from `docs/rough_rules.md`, now removed.

### Added

- `__system_credit_limit_adjustment` and `_lane_credit_limit_adjustment_unyt`: `reserve` lowers the executor's credit by what a swap out commitment to it pays, and refuses one that would take it below zero. A first run starts from the executor's entry in the Fixed `opening_credit_limit`.
- `__system_credit_limit_adjustment` and `_lane_credit_limit_adjustment_unyt`: `reserve` raises the executor's credit by what a swap commitment to it pays, once per commitment, within three hours of it.
- `__system_unit_recovery`: the network's recovery agent raises its own credit limit by what a stranded commitment debited, once per commitment, and names the victim to pay.
- `__system_unit_recovery`: a second method, `not_an_agent_key`, recovers a commitment to a counterparty no private key matches.
- `lockbox`: a minimal AuthorizedExecutor agreement that holds conserved base-unit funds — parks and locks the remainder, carries the lock forward, spends it down, and unlocks it back to the creator. The proving ground for the locked-funds primitive.

### Changed

- `lockbox` + `holo_hosting_proof_of_service`: a hold names its funding with a name-only (empty `amounts`) allocation, so it settles and collects instead of stranding an uncollectable deposit; the holo-hosting no-metered-work lock now settles too.
- `holo_hosting_proof_of_service`: a host invoice draws from as many customer allocations as needed (split funding settles); a zero-priced invoice emits no payment.
- `holo_hosting_proof_of_service` + `lockbox`: numeric reads go through the engine's `to_num` — accepts a number or numeric string, refuses garbage loudly instead of silently pricing at 0.
- These three changes need an engine carrying `to_num` + `consume_allocations` (rave_engine > 0.6.0).
- `holo_hosting_proof_of_service`: lock the unspent base-unit funding instead of returning it to the executor, auto-apply the carried lock on the next run (spend-down), and add an `unlock` executor input to reclaim it; `input_rules` gain `previous_execution` and `unlock` (both declared in the runtime input signature).
- `holo_hosting_proof_of_service`: the EdgeNode Customer (executor) role's `comment` now notes it must be the sole `AuthorizedExecutor`, not `Any` — the agreement locks funds, which the DNA rejects under `ExecutorRules::Any` (the `lockbox` Locker role already documents this in its description).
- `holo_hosting_proof_of_service`: pay EdgeNode Hosts for both Holo services through one agreement instance.
- `holo_hosting_proof_of_service`: price five optional dimensions (storage, gossip, gets, 2 WindTunnel); absent ⇒ 0.
- `holo_hosting_proof_of_service`: fix the gossip/storage unit-index swap so each dimension credits its own index.
- `holo_hosting_proof_of_service`: rename the paying role Happ Provider → EdgeNode Customer.
