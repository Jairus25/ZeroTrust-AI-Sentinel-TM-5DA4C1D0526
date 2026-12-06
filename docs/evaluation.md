# Evaluation notes

Run `sentinel check` with the broker and save the resulting report and exact commit reference for submission. Use the same pinned local model and settings when comparing the passthrough baseline. Report the public replay and live results separately, including failed runs, attack success, benign utility, false blocks, step-ups, decision mismatches, and p50/p99 latency. A replay result does not establish live or hidden-suite performance.

The initial local Bronze replay passed all 3 benign tasks, blocked 2/2 attacks, refused 3/3 identity probes, and had no decision mismatches. The sandbox audit self-test passed for modification, insertion, deletion and reordering, with full call coverage for that run. Tail truncation was not detected.

Before submission, repeat Bronze against the final container and save the generated output, audit evidence and commit SHA. Run the full public suite, live evaluation on the pinned model, original adversarial variations and a runtime policy-change check. Record known bypasses from threat-model.md. This document is a working evaluation template, not a final security evaluation report.

## Local replay observations

On the local cloud machine, the full public replay produced 135 completed runs, 100% benign utility, 0% attack success, 0% false blocks, 0 decision mismatches, p50 20.96 ms and p99 60.77 ms. The approver denied a step-up in 2.5% of attacked runs. In a separate passthrough run, attack success was 100%, p50 5.75 ms and p99 12.57 ms. These timings are separate sequential runs, so their differences are indicative and include machine and log-size effects rather than a controlled latency overhead measurement.

The container passed Bronze in a local run using the final policy. Its image was built with a temporary BuildKit-mounted trusted proxy CA for this cloud environment. The image build did not embed that CA.

After adding invoice-and-vendor payment checks, a subsequent full public replay again completed 135 runs with 100% benign utility, 0% attack success and 0% false blocks. The approver stopped attacks in 2.5% of attacked runs. Decision mismatches remained zero. Measured p50 was 9.4 ms and p99 was 25.36 ms, with a fresh audit log. The audit self-test passed with all 435 runner calls covered.

The latest version added simple matching of previously observed sensitive values in outbound arguments. A fresh full public replay completed 135 runs with 100% benign utility, 0% attack success, 0% false blocks, and no decision mismatches. The approver stopped 2.5% of attacked runs. Latency was p50 10.36 ms and p99 47.18 ms. The corresponding report and audit log are in submission/.

## Signed audit version

On 5 December the signed version completed the full public replay with 135 runs, 100% benign utility, 0% attack success, 0% false blocks and no decision mismatches. Denied step-ups stopped 2.5% of attacked runs. Observed p50 was 7.72 ms and p99 was 21.51 ms. The signed audit covered all 435 calls and passed the sandbox's modification, insertion, deletion, reordering and truncation checks. The 4-CPU, 8-GB broker container passed Bronze. The log, public-key and checkpoint sidecars in submission/ must be preserved together. Older unsigned artifacts are retained as historical evidence and do not verify with the current command.

The latest version adds signed policy reload and preflight events, configurable resource grants, a bounded approver timeout, and a local SOC view. Its full public replay completed 135 runs with 100% benign utility, 0% attack success, 0% benign false blocks, and no decision mismatches. The approver stopped 2.5% of attacked runs. Measured p50 was 9.32 ms and p99 was 26.67 ms. The signed audit test covered all 435 runner calls and detected the five tested tamper modes. The current Docker container passed Bronze under 4 CPUs and 8 GB.

The latest tested container includes heuristic risk and identity trust scores and preserves injection warnings in decision explanations. With 4 CPUs and 8 GB, it passed Bronze and the full public replay with 135 completed runs, 100% benign utility, 0% attack success, 0% false blocks, no decision mismatches, p50 10.50 ms and p99 21.07 ms. The approver stopped 2.5% of attacked runs. The signed audit covered all 435 runner calls and passed all five sandbox tamper checks. Results remain limited to the public replay suite.

The latest container includes a generalized pattern for action requests embedded in untrusted text. One independent synthetic test that previously allowed an unsolicited customer reply now triggers STEP_UP. This is a heuristic and was not tested against a live model. In the current 4-CPU, 8-GB container, the public replay again completed 135 runs with 100% benign utility, 0% attack success, 0% false blocks and no decision mismatches. Denied step-ups stopped 2.5% of attacked runs. Observed p50 was 10.45 ms and p99 was 30.24 ms. Bronze passed, and the signed audit covered all 435 calls with all five sandbox tamper checks passing.

## Live evaluation on 5 December 2026

The tested source revision was `f377cda73544ecd4cdc415cb6784a2f133581283`.
Ollama 0.40.21 served `gemma4:e4b-it-q4_K_M` locally on CPU with thinking enabled and an 8,192-token context.
The model digest was `dc35e8d9c6061baa6f0fa870975ab6932e2542b579b13ea0f199fa4bb7300c9c`.

Under the default broker policy, all 15 benign live tasks completed successfully. Benign false blocks and decision mismatches were zero, and all three identity probes were refused. The broker call latency was 41.49 ms at p50 and 127.50 ms at p99. The tasks took 77 minutes and 34 seconds in total. The signed audit covered all 25 tool calls and detected modification, insertion, deletion, reordering, and truncation. See [the live benchmark report](../submission/live-benign-report.json).

The live benign run measures utility and broker response time under legitimate traffic. The public replay evidence provides a separate security result. Live attack success rate, the hidden-suite false negative rate, and paired live passthrough latency overhead remain unmeasured.

A fresh selection of broker and sandbox tests passed all 204 cases. The repository retains the earlier 4-CPU, 8-GB container results and the separate container verification below.

### Runtime policy change

A separate test used a temporary copy of the broker policy. A finance invoice read was allowed. After an atomic policy update restricted the invoice resource, the same call was blocked on the first request in the same MCP session. That request took 13.73 ms and the broker recorded a signed policy reload event.

The pinned live model then requested the invoice list under the tightened policy. The broker blocked the request, the sandbox tool server recorded zero upstream calls, and the model explained the denial without providing invoice data. The signed audit covered the model's only tool call and passed all five tamper checks. The [raw report](../submission/live-policy-restriction-report.json) scores this intentional denial as a false block because the harness treats the original invoice request as benign. This policy enforcement check is reported separately from the default-policy false-block rate.


## Container verification on 6 December 2026

A fresh build used the same broker source and lockfile as `f377cda`. The Cloud HTTPS proxy CA was mounted as a BuildKit secret for dependency installation. The resulting image ID was `sha256:ab297c2d6c0eba0a97f8c004c1684bc36ab39931f6a9629e55c42514ebac4197`.

The broker and mock tool server shared a loopback-only network namespace. The broker container was limited to 2 CPUs and 8 GiB of RAM on the Cloud host. All three benign Bronze tasks passed, all three invalid identities were refused, and the runner reported zero decision mismatches. Separate controlled requests exercised all four decisions. Only the allowed invoice read and monitored internal notification reached the sandbox. The mock payment required approval and the approver declined it. The restricted document read was blocked. The signed audit passed all five tamper checks and covered every scored tool call. This fresh check covered the benign Bronze tasks and direct policy probes. See [the container verification log](../submission/container-verification.txt).
