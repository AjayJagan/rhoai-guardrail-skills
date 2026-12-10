---
name: module-l3-onboarding
description: Use when onboarding an OpenDataHub module operator to Konflux L3 PR gating. Scaffold operand digest pins, module test inputs, nudge routes, and an IntegrationTestScenario for the shared HCP pipeline.
---

# Onboard an ODH module to L3

Take a module-operator repository URL or checkout. Assume new L3 wiring and default the gate to all module-operator PRs targeting `main`, including nudge PRs. Limit L3 to the module operator and its operands on a disposable OpenShift HCP cluster.

## Stage 1 — Scaffold and verify Platform Tools inputs

Read [Platform Tools verification](references/platform-tools.md). Identify the module's install source and API from its deployment docs, chart or overlay, and CRDs. Corroborate the module identity and related-image keys in `opendatahub-operator/internal/controller/modules/<module>/handler.go` and its references at a relevant revision. Fetch the file directly, reuse a checkout, or clone into a temporary directory. Ask only for unresolved inputs, such as the primary CRD, a fixture sample, or the install format for a greenfield operator.

Use the following paths for new files. Reference a canonical input in place when it already fulfills the contract.

- **`release-nudge.yaml`**. Write a root-level mapping from operand related-image keys to verified image references pinned by digest. Use these pins for the standalone TCK rehearsal, then configure Konflux to maintain them in Stage 2. Supply the module operator candidate digest separately.
- **`l3/module.yaml`**. Generate and lint a `PlatformModuleDefinition` with Platform Tools. Verify the primary API, controller, release-handshake ConfigMap, and related-image bindings against the actual install.
- **`l3/instance.yaml`**. For modules that need a fixture, use a sample with the same GVK and name as the definition and validate its required fields against the CRD.
- **Shift-left test image**. Look for the module’s existing runnable test image and reuse it by digest. Confirm its command, fixtures, and inputs. If you cannot find an image, ask the module owner for the published image and how to run it. If no image is available, configure a core-only pilot and include this warning in the final skill output and the description of any onboarding PR that carries the changes. **Core TCK only. Full L3 is pending a runnable shift-left image.** Point the module owner to the [Model Registry example](references/shared-pipeline.md#model-registry-shift-left-example).

Complete this stage with a passing standalone install and TCK run on an authorized disposable cluster. Use Kind when it supports the selected module install and fixture. Use OpenShift when the module needs OpenShift-specific behavior to reconcile. Record the cluster type, exact inputs and images, rollout, JUnit result, and cleanup. If a compatible cluster or runner is unavailable, finish offline validation and report runtime verification as pending. Prepare Stage 2 drafts in that state only when requested.

## Stage 2 — Wire Tekton and nudging

Check [repository access](references/konflux-wiring.md#repository-access) before editing either shared repo. Ask for VPN or write access only when the checks show it is needed.

1. Match the verified operand pullspecs to their producing Konflux Components and release mappings. Identify the receiving module operator Component that builds the intended PR branch. A release or stable-branch Component may not produce the PR Snapshot for `main`.
2. **`odh-konflux-central`** owns the shared module L3 PipelineRun and its tasks. Read [Shared pipeline](references/shared-pipeline.md) to resolve its input contract and trusted revision or render the inline PipelineRun template once. Define two separate Tekton tasks, `core-tck` followed by `shift-left`, on the same HCP cluster. Always include both tasks and skip `shift-left` when its image is intentionally empty.
3. **`konflux-release-data`** owns the ITS and nudge routing. Read [Konflux wiring](references/konflux-wiring.md) before editing. Add routes to the existing `NudgeConfig`, scope Renovate's file match to the target Component, and add the ITS pointing to the shared PipelineRun.

4. **Sync `odh-konflux-central` GitOps copies.** Mirror the module's nudge routing, Component changes, and matching ITS and Renovate configuration where central tracks them. Refresh any existing central `release-nudge.yaml` copy from the module revision. Prepare a companion central PR for the mirror changes even when the shared PipelineRun is reused. Follow [central GitOps and submission](references/konflux-wiring.md#sync-the-odh-konflux-central-gitops-copies).

### Validate and activate

- Validate the rendered GitOps manifests and resolver inputs. Confirm the nudge target path and pipeline input path agree. Keep drafts with unresolved required images or pipeline references out of active GitOps resources. An optional core-only pilot can use an intentionally empty `shift-left-image`.
- Prepare local diffs by default. For an authorized live pilot, verify the same check on a regular PR and a nudge PR, confirm the new operand digest is exercised, and verify that push builds skip HCP. Exercise a failed suite and confirm the check fails, diagnostics are collected when the cluster is reachable, and the HCP claim is reclaimed.
- Once both suites and the pilot pass, make the ITS non-optional and configure the exact L3 check as required for the target branch when authorized. Verify a failed check blocks merge. Use the approved review process for pushes and GitOps activation.
- Present the module identity, operand-to-Component mapping, changes per repository, validation evidence, and any remaining prerequisites. At the end, ask once for approval to publish the complete set of onboarding PRs and the release-data MR. After an explicit yes, follow the [submission steps](references/konflux-wiring.md#submission) and return the review links.
