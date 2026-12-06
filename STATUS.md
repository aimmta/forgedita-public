# Product Status

Last reviewed: December 5, 2026

ForgeDITA is in active beta for controlled evaluation. The revised guided evaluation was deployed to the hosted beta environment on December 3. [Beta applications](https://www.forgedita.com/beta.html) opened on December 5. Applying does not grant product access: approved evaluators receive sign-in and workspace setup separately. Controlled availability is not independent customer acceptance, general availability, or production release approval.

## Current Claims

The current public claim boundary is maintained in the [Public Conformance Statement](docs/conformance/public-conformance-statement.md). Beta implementation includes native repository objects, repository and content APIs, validation coordination, graph extraction and contextual resolution, baseline and release operations, queued preview and publish jobs, package-registry operations, workflow APIs, webhooks, search, bulk import, capability discovery, a client-facing web UI, and Oxygen add-on packages. Completed browser and Oxygen checks retain their tested scope; they do not qualify every browser, add-on version, or authoring workflow.

## Completed Beta Foundations

The following implemented foundations retain their existing beta evidence and accepted scope; this list is not an overall release-candidate or production acceptance decision:

- production-oriented authentication and tenant-management contracts
- repository, content, baseline, release, package-registry, workflow, and webhook APIs
- OIDC-capable web UI flows and administrative surfaces
- Docker Compose deployment packaging with Postgres, MinIO/S3, workers, webhook dispatch, metrics, and optional NATS JetStream
- layered validation using tenant toolchain assets
- semantic-registry-backed graph extraction, map context, resolution, and impact analysis
- queued DITA-OT preview and publish with manifests, signed artifacts, retry, cancellation, and runtime confinement
- Postgres search with ranking, highlights, DITA metadata, graph facets, and baseline/release views
- size-aware bulk import with dry-run analysis and post-import graph prompts
- generated conformance statement and evidence publication

## Technical Evidence and Acceptance Boundary

The integrated CI and conformance-publication gate (`R-264`) is closed for its tested scope. It did not close the overall beta release-candidate gate (`R-053`), which remains open. Acceptance of conformance publication does not expand the feature claims in the public statement.

Implementation CI run `46289841298` at source `134de04e8` passed all six jobs that ran:

| Job | Result |
|---|---|
| Core regression and frontend build | Passed |
| Admin Portal production-shaped browser acceptance | Passed |
| Postgres P0 smoke | Passed |
| Postgres provider documentation acceptance | Passed |
| Deployment contract | Passed |
| Conformance publication | Passed |
| Hosted identity-provider smoke | Skipped |

The run and artifacts are in the private implementation repository. This run supports the tested source; it is not a CI result for the December 3 hosted deployment or a formal release decision. Earlier failures remain part of the evidence record. Access for an existing account was verified separately; that does not verify first-time hosted onboarding.

## Remaining Release-Candidate Acceptance

- Independent customer onboarding and pilot acceptance. First-time hosted invitations, first-sign-in multi-factor authentication, and expired-invitation resend are not yet verified.
- Deployment and operating-procedure acceptance beyond the controlled environment, and performance verification on representative workloads. Focused operational checks and approved performance targets do not establish production capacity or service-level guarantees.
- Final candidate-specific QA review, including security and conformance evidence, release notes and limitations, and the product owner's release decision.

## Continuing Beta Limits and Evaluation Work

- deeper contextual DITA scope, filtering, subject-scheme, and specialization coverage
- representative-corpus scale and search relevance evidence
- broader sanitized migration packages and interoperability fixtures
- broader cloud-provider repeatability and deployment-specific sandbox evidence
- accessibility checks, including assistive-technology verification, and adversarial QA within the agreed beta scope

## Explicitly Not Claimed

- universal DITA 1.3 conformance
- DITA 2.0 conformance
- replacement of dedicated regulated approval systems
- complete branch-aware repository semantics
- complete conref, conkeyref, keyref, and key-scope behavior
- production certification or independent security attestation

## Reading Architecture Documents

Architecture documents describe the intended operating model. They are design contracts and review material, not proof that every described behavior is currently implemented.

Beta status means the product is available for controlled evaluation. It does not mean completed release-candidate acceptance, general availability, production release approval, independent security certification, or complete DITA 1.3 conformance.
