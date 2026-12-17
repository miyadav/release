# Next-Gen Lifecycle Suites — release-repo wiring (demo)

Illustrative companion to the origin-side proof-of-concept for
[openshift/enhancements#2080 — Introduce Next Generation Test Suites](https://github.com/openshift/enhancements/pull/2080).

**This directory is a demonstration, not a live config.** It deliberately lives
outside `ci-operator/config/` so it does not require prowgen regeneration and
does not affect any real job. It shows *what* the release-repo change looks like.

## Why the release repo is involved

The enhancement is a **two-repo change**:

| Repo | Responsibility |
|---|---|
| **openshift/origin** | Declares suite membership (`ote.Suites(...)` decorator), registers the lifecycle suites, and runs the promotion agent. |
| **openshift/release** | Wires CI jobs to the new suite *names* — i.e. which suite each job invokes via `TEST_SUITE`. |

A job runs `openshift-tests run <suite>`. Today that `<suite>` is the flat
`openshift/conformance/parallel`; the enhancement points jobs at the ordered
lifecycle suites instead.

## The job plan (from the enhancement)

| Suite | Presubmits | Payloads | Periodics |
|-------|-----------|----------|-----------|
| `candidate` | | | Dedicated candidate jobs |
| `active` | | | Yes |
| `stable` | | Yes | Yes |
| `minimal` | Yes | Yes (with `stable`) | Yes (with `stable`) |

> Existing jobs keep their names. The change is *which suite a job runs*, plus
> new periodics for `candidate`/`active`.

## What changes, concretely

Two phases:

1. **Enabler (early):** add non-gating validation jobs + `candidate`/`active`
   periodics that run the new suites alongside existing jobs, to compare coverage
   and runtime before cutover. `example-test-block.yaml` in this directory is one
   such job (`e2e-gcp-ovn-candidate`, non-gating, `TEST_SUITE=…/candidate-01`).

2. **Cutover (GA):** payload and presubmit jobs switch to `stable` + `minimal`
   (and `minimal` respectively), instead of the flat conformance suite.

## How this would really land

Edit `ci-operator/config/openshift/origin/openshift-origin-main.yaml`, add the
`tests:` entry from `example-test-block.yaml`, then run the repo's generators
(`make update`) to produce the matching prow job YAMLs. That full generation is
out of scope for this demo PR.
