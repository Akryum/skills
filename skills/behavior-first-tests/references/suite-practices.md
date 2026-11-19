# Suite-Level Practices

Read when reviewing test runners, CI, mutation, selection, test doubles, or snapshot policy. Follow the project's existing commands and limits. For supporting evidence, see [research](research.md).

## Run completion

- Verify that the selected targets and required matrix branches ran to completion. Use the runner's actual results for the declared scope. When a runner emits summaries per binary or shard, account for each required part.
- Account explicitly for intentional skips and ignored tests. Zero selection, unexpected cancellation, setup failure, and truncated output leave required verification incomplete. Keep first-attempt and terminal diagnostics.
- Baselines may tolerate specific completed failures. Preserve evidence of a different failure cause under a known test ID. Handle intentionally bounded repair runs as partial. Keep unseen entries out of pruning decisions and keep partial results out of full-suite approval.

## Mutation testing in CI

- Pilot one small production slice in advisory mode. Verify the unmutated tests pass, and confirm a positive executed test count for a known kill and a known covered survivor. Report actionable missed faults and runtime. Expand scope and cadence using that evidence. Avoid a global score gate.
- **StrykerJS.** With Vitest 5, use a runner containing the test-name filter fix, released in 10.1.0. Check compatibility for the installed runner and any Browser Mode project. Vitest reports test locations for incremental reuse. Invalidate cached results after changes to untracked inputs such as dependencies, environment variables or snapshots. `--force` reruns within the configured scope. Remove scope filters for a full run. [Runner fix](https://github.com/stryker-mutator/stryker-js/pull/6214) · [Release](https://github.com/stryker-mutator/stryker-js/releases/tag/v10.1.0) · [Incremental mode](https://stryker-mutator.io/docs/stryker-js/incremental/)
- **cargo-mutants.** Use `--in-diff` for changed production code. On test-only changes, target the owning production module explicitly. Use `--baseline=skip` only when the equivalent unmutated tests completed green on the same revision and configuration, and supply an explicit timeout. Use `--shard k/n` if a parallel full run is justified. Check whether doctests contain independent behavioral coverage before excluding them. [Diff scope](https://mutants.rs/in-diff.html) · [Baseline](https://mutants.rs/baseline.html)
- Keep a reason for each mutation exclusion in repo configuration. Start from observed noise. Keep logging, timing, retries, flags, and capacity in scope where they affect a contract. A kill from a flaky test needs independent confirmation.

## Coverage and pruning

Use coverage to find unexecuted branches. Keep coverage gains out of acceptance criteria for individual tests. A useful regression may exercise an already-covered path. Compare test deletions against named faults and retain distinct contracts. See [auditing](auditing.md#pruning).

## Test sizes

Budget resources separately from behavior scope. A pure rule may run in-process. A full flow can use local services and a browser, or require a deployed stack. Keep setup isolated, prefer bounded waits, and choose jobs, run cadence and flake budgets using local risk and runtime.

## Flaky tests

- Preserve the first failure and retry outcome. A configured gate can accept a passing retry while still surfacing the flake. A test with flake history can fail persistently on a new change.
- Investigate flaky failures for timing, isolation and production races. Route quarantine to an issue and owner. Keep quarantined tests running visibly off the blocking path and choose expiry and reinstatement criteria locally.

## Test selection

Before gating on a new selector, compare its choices against a full run on the same revision. Inspect omitted reproducible failures for change attribution and measure end-to-end latency. Fall back to the full run for unknown dependencies, fixtures, or configuration changes and retain a regular full-run safety net.

## Fakes and contracts

- Give reusable fakes an owner. Check shared behavior against the real dependency where practical and fail clearly on unsupported operations. Use narrow stubs for specific external responses.
- Codegen drift checks establish consistency with an input schema. Fake validation checks payload shape. Real provider verification checks consumer expectations. Deployment checks establish compatibility of the versions that ship. Choose verification for the claim and deployment risk.

## Snapshots

- Keep checks read-only in CI. Vitest defaults to no writes in CI. Keep explicit update mode off. For Rust suites using `expect_test`, leave `UPDATE_EXPECT` unset for verification. Set it only for an intentional scoped update, inspect the diff, and rerun with it unset. Playwright can write missing snapshots even while failing their tests. Use `updateSnapshots: 'none'` for read-only checks. [Vitest](https://vitest.dev/guide/snapshot#ci-behavior) · [Playwright](https://playwright.dev/docs/api/class-testconfig#test-config-update-snapshots)
- Keep snapshots short and state why the initial or updated output is correct. Use strict structural checks if serialization erases values that matter.

## Ownership

Land appropriate tests with the change. The team relying on product behavior owns its regression check in shared CI, including when an infrastructure change reveals missing coverage. Route failure and quarantine issues to an owner. [Google's ownership rule](https://abseil.io/resources/swe-book/html/ch01.html#policies_that_scale_well)
