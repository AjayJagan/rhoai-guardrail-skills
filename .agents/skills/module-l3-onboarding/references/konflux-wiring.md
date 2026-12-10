# Konflux wiring

Work in the selected ODH tenant path in `konflux-release-data`. For the ODH production tenant, look under `tenants-config/cluster/stone-prd-rh01/tenants/open-data-hub-tenant/`. Follow the checkout's Kustomization and use the version of the files it actually includes.

## Repository access

- **`konflux-release-data`** lives on internal Red Hat GitLab. Use the Red Hat VPN or an approved internal network and a direct clone of `git@gitlab.cee.redhat.com:releng/konflux-release-data.git`. Reuse a local checkout if present. Its README requires topic branches on the original project because fork CI lacks the project credentials. Check GitLab read access before editing and confirm topic-branch access when the user asks to publish.
- **`odh-konflux-central`** needs a checkout for the module PipelineRun and GitOps mirror changes. Use the user's fork for a topic branch if they lack upstream write access. Check the central GitOps layout even when reusing an existing module PipelineRun.

If internal GitLab is unreachable, ask the user to connect to the VPN or confirm their GitLab access. Continue any independent Stage 1 work or module PipelineRun review and report the GitOps changes as pending.

## Verify the PR build branch

Use the repository's branch list and default-branch metadata. Prefer `main` when it exists and use the default branch when `main` is absent. Inspect `.tekton/` at the target ref and check the configured PaC Repository and central build pipelines for externally supplied definitions. Find the effective module-operator PR build and confirm its event and target branch. When `on-cel-expression` is present, evaluate that expression first. A file present on `main` with `target_branch == "stable"` only matches PRs to `stable`. Check operand push filters separately. [PaC CEL matching](https://pipelinesascode.com/docs/guides/event-matching/cel-expressions/)

Match the effective PR build to the receiving Konflux Component and reuse that wiring. A centrally configured build is sufficient when it already handles PRs to the selected branch. If no effective PR build matches, report the missing or mismatched configuration and ask the user to set up PR builds on `main`, or on the repository default if `main` is absent. Wait for matching build wiring before creating the ITS. Fill its `target-branch` and verify that the nudge PR targets the same branch.

## Nudge routes and file matching

Add one entry under the existing tenant `NudgeConfig.spec.nudges` for each verified operand producer:

```yaml
- from:
    component: <operand-component>
  to:
    component: <module-operator-component>
```

Both Components must exist in the same namespace. Check their build and distribution image repositories against the full pullspecs in the module's `release-nudge.yaml`. Check the target branch on the receiving Component and its build/nudge configuration. Duplicate routes are invalid.

Give the target Component its own Renovate ConfigMap, or update its existing dedicated one. Add the annotation to the receiving Component:

```yaml
metadata:
  annotations:
    build.appstudio.openshift.io/nudge_renovate_config_map: <module-operator>-l3-nudging
```

Example data for the ConfigMap:

```yaml
data:
  fileMatch: '^release-nudge\.yaml$'
```

Use `release-nudge.yaml` at the module repository root for both Renovate and the ITS. If the module has an existing nested file, move it to the root and update its consumers in the same onboarding change. Keep the relevant inherited settings when adding a dedicated ConfigMap. If other nudges to this target rely on additional paths, preserve those behaviors and resolve conflicts before applying a narrower pattern. The reviewed diff should preserve existing Notebook, ODH operator, and bundle build routing and shared defaults. Keep automatic merging off for the pilot.

## Integration test scenario

Use [the ITS starter](../templates/its.yaml.tmpl) with a verified PipelineRun. Replace every `__PLACEHOLDER_…__` value with the actual namespace, application, Component, and resolver values. Pin the module PipelineRun's commit and set `pathInRepo` to its file under `integration-tests/<module>/`. Match the ITS inputs to that PipelineRun. Scope the ITS to `component_<module-operator-component>` and enforce the PR event and target branch in the pipeline before provisioning. Component context alone can also match pushes. Build and test resources remain under GitOps ownership.

The core TCK runs on every eligible fresh-install run. The ITS optional label applies to the entire scenario during the pilot. Keep the ITS out of active resources while required inputs remain unresolved. Set `shift-left-image` to the verified test image digest. With an empty value, run an optional core-only pilot and report the missing shift-left coverage. After both suites pass the pilot, set `test.appstudio.openshift.io/optional: "false"` and require the resulting GitHub check on the target branch. Confirm on GitHub that failure in either suite blocks merge.

## Sync the odh-konflux-central GitOps copies

Compare the reviewed tenant changes with the matching resources under `odh-konflux-central/gitops/`.

- Copy the module's routing changes to `gitops/nudge-config.yaml` on the branch that carries the tenant NudgeConfig mirror.
- Update the affected Component in `gitops/opendatahub-ci-components.yaml` or `gitops/opendatahub-release-components.yaml`, according to which Component owns the target branch. Include the matching Renovate ConfigMap and annotation where central mirrors that wiring. Mirror the ITS in `gitops/opendatahub-integration-test-scenarios.yaml` where the scenario is tracked there.
- If central has an existing mirror of the module's `release-nudge.yaml`, refresh it at its current path from the exact module revision being onboarded. The module repo owns the operand pins, and L3 reads them from the candidate module revision. Keep the digest-file copy and the tenant `NudgeConfig` route mirror distinct.
- Follow any documented generation workflow for these copies. Compare the affected routes, Component fields, Renovate file match, and ITS parameters across the two repos before submitting.

## Submission

Follow each checkout's `README.md`. Finish the available validation and show the user the proposed repo, base branch, changes, and dependencies for each review. Ask once whether to publish the whole set. Keep the diffs local until the user explicitly approves publication.

After approval, push the topic branches and open the module-operator PR, the `odh-konflux-central` companion PR, and the `konflux-release-data` MR for repositories with changes. Include the module PipelineRun in the central PR when it is added or updated. Cross-link the reviews so the matching configuration and pinned PipelineRun revision can be verified together. Return the URLs and clearly identify any review that could not be opened. If release-data push access is missing, preserve the local diff and direct the user to `#wg-boring-builds` to tag Ajay Jaganathan or `@openshift-ai-devtestops-ic`. GitOps reviews and applies the tenant configuration.

- [Konflux component nudges](https://konflux-ci.dev/docs/building/component-nudges/)
- [Konflux custom integration tests](https://konflux-ci.dev/docs/testing/integration/creating/)
