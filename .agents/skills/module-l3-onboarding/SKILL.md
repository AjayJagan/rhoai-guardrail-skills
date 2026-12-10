---
name: module-l3-onboarding
description: Use when onboarding an OpenDataHub module operator to Konflux L3 fresh-install PR gating. Scaffold operand digest pins, module test inputs, nudge routes, and a module-specific IntegrationTestScenario for the module's HCP PipelineRun.
---

# Onboard an ODH module to L3

Take a module-operator repository URL or checkout. Assume new L3 wiring. Prefer `main` for the gate when it exists. If it is absent, use the repository's default branch. Reuse the existing PaC PR build for the selected branch, whether it lives in the module repo or is configured centrally. If no build matches, ask the user to set up the PR build for that branch before wiring the ITS. Limit L3 to the module operator and its operands on a disposable OpenShift HCP cluster.

## Stage 1 — Scaffold and verify Platform Tools inputs

Read [Platform Tools verification](references/platform-tools.md). Identify the module's install source and API from its deployment docs, chart or overlay, and CRDs. Corroborate the primary ODH module CRD, module identity, and related-image keys in `opendatahub-operator/internal/controller/modules/<module>/handler.go` and its references at a relevant revision. Fetch the file directly, reuse a checkout, or clone into a temporary directory. Ask only for unresolved inputs, such as the primary CRD, a fixture sample, or the install format for a greenfield operator.

Use the following paths for onboarding. Reuse existing module definitions and fixtures that fulfill the contract.

- **`release-nudge.yaml`**. Use the repository-root `release-nudge.yaml` for the operand related-image keys and verified digest pins. Use these pins for the standalone TCK rehearsal, then configure Konflux to maintain them in Stage 2. Supply the module operator candidate digest separately.
- **`l3/module.yaml`**. Generate and lint a `PlatformModuleDefinition` with Platform Tools. Verify the primary API, controller, release-handshake ConfigMap, and related-image bindings against the actual install.
- **`l3/instance.yaml`**. For modules that need a fixture, use a sample with the same GVK and name as the definition and validate its required fields against the CRD.
- **Shift-left test image**. Look for the module’s existing runnable test image and reuse it by digest. Confirm its command, fixtures, and inputs. If you cannot find an image, ask the module owner for the published image and how to run it. If no image is available, configure a core-only pilot and include this warning in the final skill output and the description of any onboarding PR that carries the changes. **Core TCK only. Full L3 is pending a runnable shift-left image.** Point the module owner to the [Model Registry example](references/shared-pipeline.md#model-registry-shift-left-example).

Complete this stage with a passing standalone install and TCK run on an authorized disposable cluster. Use Kind when it supports the selected module install and fixture. Use OpenShift when the module needs OpenShift-specific behavior to reconcile. Record the cluster type, exact inputs and images, rollout, JUnit result, and cleanup. If a compatible cluster or runner is unavailable, finish offline validation and report runtime verification as pending. Prepare Stage 2 drafts in that state only when requested.

## Stage 2 — Wire Tekton and nudging

Check [repository access](references/konflux-wiring.md#repository-access) before editing either shared repo. Ask for VPN or write access only when the checks show it is needed.

1. Match the verified operand pullspecs to their producing Konflux Components and release mappings. Identify the receiving module operator Component that builds the intended PR branch. Inspect `.tekton/` on the chosen branch and any centrally supplied build definition, then evaluate the effective PaC event and branch filters. Confirm the Component and PaC configuration can produce a PR Snapshot for the same branch.
2. **`odh-konflux-central`** owns the module's fresh-install PipelineRun. Read [Fresh-install PipelineRun](references/shared-pipeline.md) to find or render it under `integration-tests/<module>/` using the onboarding template and verified ODH examples. Define two separate Tekton tasks, `core-tck` followed by `shift-left`, on the same HCP cluster. Always include both tasks and skip `shift-left` when its image is intentionally empty.
3. **`konflux-release-data`** owns the ITS and nudge routing. Read [Konflux wiring](references/konflux-wiring.md) before editing. Add routes to the existing tenant `NudgeConfig`, scope Renovate's file match to the target Component, and add the module's own fresh-install ITS pointing to its PipelineRun in `odh-konflux-central`.

4. **Sync `odh-konflux-central` GitOps copies.** Mirror the module's nudge routing, Component changes, and matching ITS and Renovate configuration where central tracks them. Refresh any existing central `release-nudge.yaml` copy from the module revision. Prepare a companion central PR for the mirror changes even when an existing module PipelineRun is reused. Follow [central GitOps and submission](references/konflux-wiring.md#sync-the-odh-konflux-central-gitops-copies).

### Validate and activate

- Validate the rendered GitOps manifests and resolver inputs. Confirm the nudge target path and pipeline input path agree. Keep drafts with unresolved required images or pipeline references out of active GitOps resources. An optional core-only pilot can use an intentionally empty `shift-left-image`.
- Prepare local diffs by default. For an authorized live pilot, verify the same check on a regular PR and a nudge PR, confirm the new operand digest is exercised, and verify that push builds skip HCP. Exercise a failed suite and confirm the check fails, diagnostics are collected when the cluster is reachable, and the HCP claim is reclaimed.
- Once both suites and the pilot pass, make the ITS non-optional and configure the exact L3 check as required for the target branch when authorized. Verify a failed check blocks merge. Use the approved review process for pushes and GitOps activation.
- Present the module identity, operand-to-Component mapping, changes per repository, validation evidence, and any remaining prerequisites. At the end, ask once for approval to publish the complete set of onboarding PRs and the release-data MR. After an explicit yes, follow the [submission steps](references/konflux-wiring.md#submission) and return the review links.
