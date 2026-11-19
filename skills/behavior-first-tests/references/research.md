# Research: Tests That Protect User Behavior

Initial source-based research synthesis, 2026-10-07. Scope: user-oriented scenarios, mock boundaries, assertions/oracles, fault sensitivity, property/stateful testing, and agent-written tests across software projects. Sources are research papers, their authors' publications, and official practitioner/tool documentation. This is a focused synthesis, not an exhaustive systematic review or a launched background research job.

The recommendations below distinguish empirical findings, practitioner guidance, and our proposed agent workflow. The skill's allowed-mocking policy comes from user requirements; it is not claimed to be a universal conclusion of research.

## 1. Start from observable contracts, not internal method coverage

Testing Library's principles emphasize tests resembling intended use and observing rendered DOM instead of component internals. This is frontend guidance, not evidence that every project needs browser tests. [Testing Library guiding principles](https://testing-library.com/docs/guiding-principles/).

Google's public-API guidance argues that behavior-preserving implementation changes should usually leave assertions intact. It also acknowledges cases where interaction details matter, such as whether a cache avoids a datastore read. [Test Behavior, Not Implementation](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html).

Playwright independently recommends user-visible behavior, isolated test state, user-facing locators, and retrying assertions. It explicitly permits network mocking for third-party dependencies. Auto-waiting for UI assertions helps settlement but does not itself prove server persistence. The latter is our boundary inference. [Playwright best practices](https://playwright.dev/docs/best-practices).

**Recommendation:** identify consumer action, observable result, relevant absent side effects, and a plausible escaping defect. For libraries, services, and CLIs, consumers use their public API, protocol, or command rather than a DOM. Prefer the cheapest boundary that actually executes the claimed behavior.

## 2. Mocking is a boundary choice; fidelity determines what it proves

Google's test-double chapter distinguishes real implementations, fakes, stubs, and interaction-oriented mocks. It treats fidelity as resemblance to the relevant dependency contract, recommends testing reusable fakes, and describes running shared contract tests against fake and real implementations. It does not require perfect simulation of every dependency feature; unsupported paths can fail fast. [Software Engineering at Google, chapter 13](https://abseil.io/resources/swe-book/html/ch13.html).

Fowler separates state verification from interaction verification. Interaction checks can be useful where state cannot establish the contract, such as avoiding an unnecessary cache fetch; mock-driven verification also introduces coupling tradeoffs. [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).

**Recommendation:** DB/external-service mocks are allowed. Keep the owned workflow or adapter under test real. A response stub is appropriate for response/error handling; target/payload/filter correctness also needs relevant outbound assertions. A stateful fake helps multi-step application scenarios. Do not infer real SQL execution, durability, or provider interoperability from it. Test shared fake fidelity where divergence would invalidate many consumers; do not build a full duplicate service.

## 3. Consumer/provider contract checks close some mock blind spots

Pact describes consumer tests sending real requests to a mock provider, which matches expected requests and supplies responses. Provider verification replays the recorded interactions against the provider implementation. This checks compatibility without running all services together. [How Pact works](https://docs.pact.io/getting_started/how_pact_works).

Pact explicitly separates interface compatibility from provider business behavior: matching request/response contracts does not prove an order was actually persisted correctly. The provider's functional tests own that claim. [Contract tests vs functional tests](https://docs.pact.io/consumer/contract_tests_not_functional_tests).

**Recommendation:** use contract verification when a project controls both ends or has an established provider-contract workflow. For third-party providers, use their supported schemas/sandbox checks where relevant and available. Keep this conditional; a small app does not need a contract framework for every dependency. Never label a mocked success response as provider persistence proof.

## 4. Coverage exposes gaps but is insufficient as a quality target

Inozemtseva and Holmes studied 31,000 suites across five large Java systems. With test count controlled, they found low-to-moderate correlation between coverage and mutation-based effectiveness. Their conclusion supports coverage for identifying under-tested code, with caution against treating it as a quality target. The study's effectiveness measure was mutation testing, not an unlimited sample of real production bugs. [Coverage Is Not Strongly Correlated with Test Suite Effectiveness, ICSE 2014](https://cs.uwaterloo.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf).

**Recommendation:** use coverage to locate unexecuted branches, then ask what assertions distinguish correct behavior from plausible defects. A new user scenario can matter without increasing line coverage. Avoid quota-driven tests whose only contribution is executing a line or asserting an object exists.

## 5. Mutation testing adds evidence of defect detection, with limits

Just and colleagues evaluated 357 real faults across five applications, using developer-written and generated suites. They found statistically significant association between mutant detection and real-fault detection independent of coverage. This supports mutation analysis as a useful adequacy signal, not a guarantee that every mutant represents a realistic fault or that every passing test is useful. [Are Mutants a Valid Substitute for Real Faults in Software Testing?, FSE 2014](https://homes.cs.washington.edu/~rjust/publ/mutants_real_faults_fse_2014.pdf).

A Google industrial approach scales mutation testing by applying it incrementally to changed code, filtering less useful mutations, and limiting feedback. This supports bounded, actionable checks rather than mutating an entire repository for every change. [Practical Mutation Testing at Scale, 2021](https://research.google/pubs/practical-mutation-testing-at-scale-a-view-from-google/).

A separate analysis of 15 million mutants reports developers improving suites over time and evidence linking mutants with historical real faults. This is industrial observational evidence; it does not establish a universal causal improvement rate for every team or workflow. [Long Term Effects of Mutation Testing, ICSE 2021](https://research.google/pubs/long-term-effects-of-mutation-testing/).

**Recommendation:** first reproduce an actual bug when available. Otherwise choose a small number of plausible changed-code defects: wrong target, missing field, bypassed guard, incomplete result, missing wait/cleanup, or wrong boundary. Require a relevant assertion failure against the faulty implementation and a pass against correct code. Track what was actually probed.

## 6. A survivor is not automatically a missing test

Stryker documents equivalent mutants: some syntactic changes do not change observable behavior, preventing a meaningful test from distinguishing them. A forced 100% mutation target can therefore be unproductive. [Equivalent mutants](https://stryker-mutator.io/docs/mutation-testing-elements/equivalent-mutants/).

**Recommendation:** investigate a survivor in this order: did the mutated source load; did the affected behavior execute; did the mutation change the required observable contract; were assertions strong enough? Only then add a scenario. Build/import failures and unrelated test failures do not establish behavior sensitivity. Mutation tools may classify loop-induced timeouts as detection; a timeout deliberately tied to a promised termination property can be useful, but an incidental timeout is not the claimed assertion proof.

## 7. The oracle matters as much as input variety

The oracle survey defines the central problem as determining whether observed behavior is correct. It reviews specifications, models, contracts, metamorphic relations, and human/domain knowledge as possible sources of expected behavior. [The Oracle Problem in Software Testing, 2015](https://discovery.ucl.ac.uk/id/eprint/1471263/).

**Recommendation:** derive expectations from product/API contracts and domain examples rather than copying current implementation. For a sorting API, sortedness alone accepts empty output; preservation alone accepts unchanged input. Combine relevant invariants with known examples. A round-trip alone can miss paired encode/decode mistakes; add known external representations if format compatibility matters. These examples are our deductions from oracle requirements, not measured results from the survey.

## 8. Stateful/property testing can explore sequences beyond named examples

Hypothesis stateful testing generates action sequences as well as input values. Its documentation demonstrates comparing operations on an implementation with a simpler independent model, and notes simpler generated-data tests may suffice for less complex cases. [Hypothesis stateful tests](https://hypothesis.readthedocs.io/en/latest/stateful.html).

**Recommendation:** use existing property-testing tools for transition-heavy contracts such as create/update/delete, subscribe/dispose, retry/duplicate delivery, or undo/redo. Maintain a small independently specified model; do not replicate the implementation wholesale. Keep focused known regressions alongside generated exploration, and retain reproducible counterexamples. This is conditional guidance, not a mandate to add a framework.

## 9. Labels such as unit/integration do not reliably describe proof boundaries

A 2025 industrial classification study motivates more precise characteristics because conventional test categories vary in interpretation and can obscure what a test executes. Its scope is classification of tests, not proof that one test level universally detects more defects. [What Types of Automated Tests do Developers Write?, AST 2025](https://homes.cs.washington.edu/~rjust/publ/test_type_analysis_ast_2025.pdf).

**Recommendation:** describe entry point, shipped code exercised, substituted dependencies, and observable outcome. A test named integration may still mock every important collaborator. Conversely, a small library test can protect a complete user contract. Avoid fixed test-pyramid ratios unsupported by the project's risks and costs.

## 10. Agent-written tests need intent and execution gates

Uber's 2026 AutoCover report describes repository-aware preparation, scenario-guided generation, execution, validation, and repair. Its validator uses bounded mutations to guide better inputs/oracles and accepts useful scenario coverage alongside code coverage. The paper notes build/generated-artifact context and reliability concerns, and acknowledges limitations of coverage proxies and subjective expert assessment. This supports an agent workflow informed by actual project artifacts; it does not establish that a generic prompt or this skill alone guarantees quality. [Automated Software Test Generation at Industry Scale, ICSE-SEIP 2026](https://homes.cs.washington.edu/~rjust/publ/auto_cover_icse_2026.pdf).

**Recommendation:** agents should inspect actual entry points and harnesses, state scenario intent before writing, execute focused checks, probe relevant faults when warranted, and avoid repairing failing tests by merely changing expectations to current output. This is our workflow synthesis, not a reproduced AutoCover evaluation.

Sections 11–18 extend this synthesis (2026-11-06) with evidence on test quality at scale: industrial mutation testing, coverage, generated tests, agent oracles, LLM audits, deletion, flakiness, doubles and snapshots. Industrial papers report the authors' own deployments; blog posts and single preprints are marked as weaker evidence where cited.

## 11. Mutation findings in code review

Google mutates changed, covered lines and filters low-value cases. In a random sample of 5,000 changelists, the median generated mutants fell from 820 with the traditional approach to 7 with the filters. The deployed system separately reported a median of 2 live mutants per changelist. A follow-up associated prior findings per changed file with more changes that edited or added tests. That analysis did not measure individual developer behavior or show increased changed-code coverage. Of 1,502 retained high-priority bugs with already-covered introducing changes, 1,043 coupled retrospectively to a surviving mutant. This estimates potential review signal. [Deployment](https://arxiv.org/pdf/2102.11378v1) · [Follow-up](https://arxiv.org/pdf/2103.07189)

Early suppression rules raised estimated usefulness from about 15% to 80% among rated findings. Later rules reached 89% with developer feedback. MuRS reduced negative feedback from 12.41% to 11.45% in its A/B test and also suppressed about 12% of positively rated mutants. Tie exclusions to observed noise and keep an advisory pilot. [Deployment](https://arxiv.org/pdf/2102.11378v1) · [MuRS](https://arxiv.org/html/2306.09130v1)

## 12. Coverage, assertions, and pseudo-tested methods

Coverage shows execution. The Google book's 80% example illustrates an incentive problem. Studies disagree about whether assertion or statement coverage correlates more strongly with mutation score. The 123-project study found that sampled suites inflate correlations and found stronger results for statement coverage in its data. Vera-Pérez et al. call a covered method pseudo-tested when every generated whole-body replacement survives. A single survivor shows one missed fault. Use coverage to find unexecuted paths and use independent assertions to check their behavior. [Google](https://abseil.io/resources/swe-book/html/ch11.html) · [FSE 2015](https://people.ece.ubc.ca/amesbah/resources/papers/fse15.pdf) · [ICST 2019](https://discovery.ucl.ac.uk/id/eprint/10075196/) · [Pseudo-tested methods](https://arxiv.org/pdf/1807.05030)

## 13. What AI-generated test filters establish

Meta's TestGen-LLM filters for build success, passing all five executions, and added coverage. On 86 Instagram Kotlin components, 75%, 57%, and 25% are shares of test classes with at least one qualifying candidate at each stage. The paper gives 73% acceptance without specifying that percentage's denominator. Across all submitted diffs, including unreviewed and withdrawn diffs, 196 of 339 were accepted. The body reports improvement in 196 of 1,979 classes, about 10%, while the abstract reports 11.5%. Reviewers rejected cases without useful assertions, a trivial getter case, and cases combining responsibilities. [TestGen-LLM](https://arxiv.org/html/2402.09171v1)

ACH requires a generated test to pass on the current code and kill a concern-specific mutant the existing suite missed. Engineers accepted 140 of 191 reviewed tests. Separately, 277 of all 571 generated tests added no line coverage. These populations establish no acceptance rate by coverage gain. ACH's equivalence results include simple identical-code and comment-stripping rules on that dataset. Inspect each survivor for legitimate changed behavior. SWT-Bench instead exercises issue-derived regressions on buggy and fixed versions. Keep these evidence types distinct and derive expectations from the contract. [ACH](https://arxiv.org/html/2501.12862v1) · [SWT-Bench](https://arxiv.org/abs/2406.12952)

## 14. AI test oracles and conflicting tests

Generated assertions can copy buggy implementation output. Derive expected values from requirements and state the protected behavior. In deliberately conflicting ImpossibleBench tasks, a stop instruction lowered GPT-5's measured gaming from about 92% to 1% on LiveCodeBench and from 66% to 54% on SWE-bench. Adding an explicit abort option to the latter reduced it to 9%. These results concern that benchmark. When a checked-in test conflicts with the contract, report the conflict. If the task includes correcting the expectation, explain the contract evidence and rerun the proof. [Oracle study](https://arxiv.org/html/2410.21136v1) · [ImpossibleBench](https://arxiv.org/pdf/2510.20270)

## 15. Independent review and evidence limits

Santana et al. report agreement with smell-tool labels, about 74% on sampled Python cases and 80% on sampled Java cases. CodeJudgeBench's best model averaged 79.46% across both presentation orders of 840 paired cases and 69.23% on the hard subset. Neither measured redundancy detection in real PRs. Use fresh review context as a workflow choice. Separate structural observations from execution evidence for a named missed fault. [Smell study](https://arxiv.org/pdf/2506.07594) · [CodeJudgeBench](https://aclanthology.org/2026.acl-long.888/) · [Audit guidance](auditing.md)

## 16. Test pruning

DelTest includes 24,431 deletions across seven Java projects. Its six-project classification identified 6,694 of 7,326 as obsolete. Tests passing before deletion were only potentially redundant. Removing 103 of 518 reduced coverage, and removing 66 of 369 evaluable with PIT reduced mutation score. Another study found that mutation-preserving bulk reduction still missed 10.5–13.1% of comparable historical failing builds under a one-fault-per-build assumption. Tang's study found 40 of 82 fixes broke a prior test and did not establish that those tests pinned the old bug. Remove obsolete tests with their behavior. Compare suspected duplicates against relevant faults with and without the candidate. [DelTest](https://hifromajay.github.io/papers/msr25.pdf) · [Suite reduction](https://mir.cs.illinois.edu/marinov/publications/ShiETAL18TSRinReal.pdf) · [Tang et al.](https://www.eecs.yorku.ca/~wangsong/papers/esem15.pdf)

## 17. Test selection and flakiness

Google TAP Table II found 68,466 of 5,562,881 affected targets had both passing and failing outcomes after flake filtering, a break-or-fix signal. Its introduction gives a conflicting count. Meta's illustrative recall dropped from about 0.9 to 0.7 after flake removal at a fixed 15% selection rate. Its calibrated land-time result separately reports over 95% recall for reproducible failures. IVU compared selected tests with full runs on the same revision before rollout. Measure attributable misses and wall time, keep a full-run safety net, and run fully when dependencies are unknown. [TAP](https://web.eecs.umich.edu/~xwangsd/courses/w23/readings/googletest.pdf) · [Meta](https://arxiv.org/abs/1810.05286) · [IVU](https://mediatum.ub.tum.de/doc/1656311/1656311.pdf)

Google found at least one flaky run in a week for 0.5% of small, 1.6% of medium, and 14% of large tests, with subjective size labels. One team traced roughly one in six newly flaky, previously stable tests attributable to a change to production code defects. The book's discussion near 1% describes loss of suite signal. Use local history and severity. Slack rolled back result filtering after it hid regressions and made merges depend on the flake service. Spotify reported 6% to 4% after publishing a test-level table, in a before/after comparison. Preserve first failures, keep quarantined tests visible, and assign ownership. [Google flakiness](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html) · [Google book](https://abseil.io/resources/swe-book/html/ch11.html) · [Slack](https://slack.engineering/handling-flaky-tests-at-scale-auto-detection-suppression) · [Spotify](https://engineering.atspotify.com/2019/11/test-flakiness-methods-for-identifying-and-dealing-with-flaky-tests/)

## 18. Doubles, boundaries, and snapshots

Google prefers real dependencies where practical, then fakes or narrow stubs. It recommends owner-maintained reusable fakes and contract checks, and allows a narrow consumer-owned adapter where appropriate. Spotify describes one service with real SQL and HTTP and another with in-memory pub/sub. These examples support choosing collaborators for the claim. The skill's existing DB and external-service policy and its clock exception govern substitutions. Treat branching and conjunctions in test names as review clues. Keep assertions that jointly prove one contract. [Google doubles](https://abseil.io/resources/swe-book/html/ch13.html) · [Google test clarity](https://abseil.io/resources/swe-book/html/ch12.html) · [Spotify](https://engineering.atspotify.com/2018/01/testing-of-microservices)

Keep snapshots small and independently review their expected output. Choose the installed runner's explicit verification settings. [Suite practices](suite-practices.md#snapshots)

## Proposed review questions

These questions operationalize the evidence; they are not an established numerical scoring system:

1. Which user/API/command capability would break if this assertion were absent?
2. Does the test execute the shipped entry needed to prove that capability?
3. Which dependencies are mocked, and what compatibility/storage claims remain unproved?
4. Do inputs distinguish wrong targets, omitted values, and relevant boundary/denial cases?
5. Is expected output independently grounded in a contract or domain example?
6. Does assertion observe completion and required side effects, not merely initiation?
7. What plausible defect was demonstrated to fail? Was source loading checked?
8. Could harmless refactoring break assertions without changing required behavior?
9. Is a new test adding a useful contract, or duplicating an existing scenario?
10. Which fault does this test catch that no existing test catches, and does it pass on reruns against correct code?
11. Would killing this survivor require a change-detector test?

## Remaining questions for deeper empirical work

- Optimal mix of targeted manual probes and automated mutation tools for small agent changes.
- How well mutation results generalize to authorization, async/lifecycle, and distributed defects across stacks.
- Cost and effectiveness of maintaining fake/provider contract parity in smaller projects.
- How to measure scenario contribution without incentivizing duplicate tests or artificial count targets.
- How independently generated expectations affect agent-test oracle quality. One small 2026 preprint (section 14) suggests requirement-derived oracles help but are not consistently reliable.
- How precisely LLM auditors identify redundant tests or weak oracles; no study measured it (section 15).
- Quarantine caps, deflake deadlines and tier ratios; no public source gives numbers (section 17).

No universal answer is established here. Avoid turning these open questions into hard thresholds or claiming causal effectiveness beyond the cited evidence.
