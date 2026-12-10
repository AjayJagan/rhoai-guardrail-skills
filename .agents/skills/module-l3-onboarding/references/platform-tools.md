# Verify the module with Platform Tools

Exercise the module before adding Konflux orchestration. Use an approved Platform Tools runner revision or digest that provides `module lint`, `module deploy`, and a TCK command with JUnit output. Check the selected runner's flags. The PoC image uses forked tools and utilities revisions.

## Seed the operand digests

1. Match each related-image key to its expected pull repository, producing Konflux Component, and source branch using the module and release configuration. For released ODH operands, use the per-operand repository under `quay.io/opendatahub` from that configuration, for example `quay.io/opendatahub/model-registry`. The operand branch may differ from the module operator's PR target branch.
2. Find the successful push build of the newest built commit for that Component on the selected branch. Verify the recorded event, branch, and source commit. Use completion time to choose among reruns of the same commit. Use the Build PipelineRun's top-level `IMAGE_URL` and `IMAGE_DIGEST` results to form `registry/repository@sha256:…`. Use the image index digest when the build publishes a multi-architecture index. Component status and the Global Candidate List can help locate the build. Check its provenance because candidate status can be overridden.
3. For a release repository, verify the digest in its configured destination, such as `quay.io/opendatahub/<operand>`. If a newer build is still in the Konflux staging registry, seed the file with the newest verified digest released to the destination. For dependencies without a Konflux Component, use a verified pin from the module's approved release inputs. If access or provenance is missing, report the unresolved key and request a build or release reference or an approved digest.

Record the key, Component and source branch where applicable, build or release reference, source commit when available, and final pullspec. Write the verified pullspecs into `release-nudge.yaml`. Later Konflux nudges maintain the pins through PRs, and each L3 run uses the file at its candidate revision.

[Konflux build results](https://konflux-ci.dev/docs/building/creating/#finding-the-built-images) · [Nudge and distribution image sources](https://konflux-ci.dev/docs/building/component-nudges/#what-is-nudged)

## Verify the local inputs

- Select the Helm chart or Kustomize overlay using the module's deployment docs or build configuration. Run `odh-platform-tools module generate` against that source and lint the output. The generator detects `Chart.yaml` or a Kustomize marker at the selected root and rejects ambiguous renders. For multiple CRDs or deployments, confirm which API and controller are primary, author the definition from the rendered resources, and lint it. Resolve local install paths relative to `l3/module.yaml`.
- Check the definition name against the release-handshake ConfigMap the controller reads. The PoC runner derives `odh-<definition-name>-config` and Platform Tools writes its `platformVersion`. For Model Registry, the definition uses `modelregistry` for `odh-modelregistry-config`, even though its fixture is `AIHub/default-aihub`. Keep the expected ODH platform version distinct from the OpenShift cluster release.
- Confirm every `spec.relatedImages` key has a pullable digest in `release-nudge.yaml`. Generate the runner's input in scratch as a YAML document with a `relatedImages` list of `name` and `value` entries. Pass it as `--related-images-file` to deploy and test. Verify the controller-image binding separately. Where the definition uses a whole-token image reference such as `{{RELATED_IMAGE_MODULE_OPERATOR_IMAGE}}`, supply the candidate operator digest under that exact variable for both commands.
- For a test-owned instance, copy a suitable example and verify it contains one cluster-scoped resource with the expected GVK and name, and the required fields. If the install creates the instance, verify that identity and select existing-instance mode.

## Rehearse before adding Tekton

Choose a disposable cluster based on the selected install and what the fixture needs to become ready:

- **Kind** is enough for Stage 1 when the module installs and the same fixture passes the core TCK on Kubernetes. Supply its required dependencies. The `rhai-kind-setup` skill can generate selected CRD and test certificate setup for an existing Kind cluster. CRD shims make API resources available, while the OpenShift router, service CA controller, and SCC admission require their actual implementations.
- **OpenShift** is needed when the selected install or readiness checks rely on platform behavior that Kind cannot provide. Use a disposable OpenShift cluster or HCP for that rehearsal.

Record which cluster and install path passed. For example, Model Registry's existing Kind workflow creates a `ModelRegistry` sample and waits for it to be available. Rehearse the selected AIHub install and `AIHub` fixture separately before claiming that path is verified. Stage 2 still verifies the required L3 check on Konflux HCP.

Verify the authorized cluster's context, namespace, pull access, and deployer permissions. Use the intended operator image digest, fixture, and operand pins. This rehearsal can run directly through Platform Tools and does not need an ITS or a nudge.

1. Lint the definition offline. On the test cluster, prepare the namespace and use `module deploy --wait` with the definition and generated image input.
2. Verify the controller uses the candidate digest and the expected handshake ConfigMap has the ODH platform version. Run the TCK via `module test` with `--expected-platform-version`, `--junit-output`, and `--diagnostics-dir`. Pass `--instance` when the TCK owns the fixture, or use existing-instance mode when it observes an installed instance.
3. Verify deployment fidelity and baseline readiness pass. Capture diagnostics, then clean up the test-created resources according to the cluster's cleanup policy, including any secondary CRDs. Reclaim the cluster when it was provisioned for this run and reclamation is authorized. Record the tested source revision, image digests, definition and instance identities, test outcome, and cleanup result.

[Teammate's module TCK onboarding reference](https://gitlab.cee.redhat.com/stobin/tekton_poc/-/blob/824e1b59f6689b717dd84dc331fa4d91e5f24af5/.agents/skills/module-tck-onboarding/SKILL.md) documents the handshake ConfigMap, image token, and secondary CRD behavior. [Synthetic local example](https://gitlab.cee.redhat.com/stobin/tekton_poc/-/blob/824e1b59f6689b717dd84dc331fa4d91e5f24af5/examples/synthetic-e2e-pipelinerun.yaml) shows the standalone inputs. Use the authored L3 definition for the rehearsal so the tested artifacts are the ones that proceed to Stage 2.
