---
name: zenith-model-packaging
description: Package trained Zenith model artifacts for reproducible handoff to a configured inference target, documenting contracts, provenance, checksums, versions, and licensing.
---

# Zenith Model Packaging

## Purpose

Prepare an already-trained model artifact for a reproducible handoff from Zenith to an inference target. Establish what the artifact is, how it was produced or converted, what inputs and outputs it expects, and whether the target can consume it. Produce traceable packaging documentation and validation evidence without training a model or assuming undocumented platform capabilities.

Training takes place in the Zenith local environment. Project Brainwave is an FPGA inference target for an already-trained model, not a GPU training environment. This skill guides packaging and handoff only; it does not start training, conversion, deployment, or other work that could incur costs unless the user explicitly requests that work and the necessary configuration is available.

## When to use

Use this skill when asked to package, export, convert, document, validate, or hand off an existing trained model from Zenith to an inference target, including Project Brainwave.

Do not use it to initiate model training, choose an unconfigured target format, provision infrastructure, or deploy an artifact. If training is needed, hand off to the Zenith training agent. If target integration or execution is needed, hand off to the inference-target or Brainwave integration agent after packaging requirements are established.

## Procedure

1. **Confirm the requested handoff and its boundaries.** Identify the trained artifact, intended recipient/target, and whether the user requested documentation only, conversion, or target-side validation. Treat conversion and target execution as separate actions that need explicit authorization and configured tooling. Do not begin training.

2. **Collect artifact and provenance facts.** Use only supplied information and available, authorized inspection mechanisms. Record the artifact's identity and location as provided; model/framework and framework version; relevant dependency, runtime, exporter, and converter versions when known; training/run identifier or source revision when available; and the original artifact's integrity checksum when it can be reliably computed. Mark unknown or unverified fields as such—do not infer them from filenames or guess versions.

3. **Establish the inference contract.** Document the exact input and output structure that is known, including names, tensor shapes, data types, layout, preprocessing/postprocessing expectations, and any dynamic dimensions or constraints. Capture required runtime behavior such as batching, statefulness, or supported operations only when provided or verified. If any contract detail is missing or ambiguous, ask the user or the responsible model/inference agent; do not invent defaults.

4. **Confirm target requirements before conversion.** For Project Brainwave, treat the target as FPGA inference of an already-trained model. Obtain the target's configured accepted artifact format, supported operators/features, runtime/compiler/converter details, and any applicable constraints from the user or integration configuration. Never presume a Brainwave runner, service, endpoint, file format, hardware details, credentials, or conversion API exists. If target requirements or conversion tooling are unavailable, stop before conversion and request configuration; document the unresolved prerequisites.

5. **Convert only when authorized and configured.** If conversion is explicitly requested and the required converter and target settings are available, preserve the original trained artifact and make the converted output separately identifiable. Record the source artifact checksum, conversion tool and version, exact user/configuration-provided settings, conversion date, and any warnings or unsupported features. Do not silently alter weights, preprocessing, quantization, or other model behavior. If conversion fails or changes the contract, stop and report the issue rather than presenting the result as ready.

6. **Create the handoff record.** Provide a manifest or equivalent human-readable record alongside the artifact, using the receiving project's specified format if one exists. Include at least:
   - model/artifact identity and artifact role (original or converted);
   - framework and version, plus relevant runtime/export/conversion versions when known;
   - input/output contract and preprocessing/postprocessing requirements;
   - source and conversion provenance, including tool versions and settings when applicable;
   - cryptographic checksum and algorithm for each handoff artifact, computed over the exact delivered bytes when a trusted checksum mechanism is available;
   - license and usage restrictions for the model and any bundled dependencies, with source/attribution where known;
   - validation performed, results, warnings, and remaining target-side checks;
   - explicit unknowns and prerequisites for the recipient.

   Do not claim a checksum was verified unless it was computed against the exact artifact being handed off. Do not claim a license is permissive or cleared if its terms are unknown.

7. **Validate and report status honestly.** Compare the packaged files with the manifest and verify that the documented contract and provenance correspond to the artifact. Run only checks supported by the available, authorized environment and explicitly requested scope. Distinguish artifact-level checks from target execution: a package inspection or conversion success does not prove that Brainwave can execute the model. Report each check and its result, and identify any unperformed checks.

8. **Hand off with a clear status.** Deliver the artifact and its record through the configured project workflow, if one is provided. Summarize what is included, checksums, framework/version, contract, license status, provenance, validation evidence, and unresolved blockers. Request recipient confirmation of target-side compatibility where needed. Never transmit secrets or expose private data in the manifest.

## Expected outputs and validation criteria

A complete handoff contains the original artifact or explicitly identified converted artifact, a corresponding manifest or equivalent record, and a concise validation/status summary. The handoff is ready for recipient review only when artifact identity, framework/version, input/output contract, checksum status, license status, and provenance are either documented or explicitly marked unknown. Target compatibility must be labeled unverified until validated with the actual configured inference environment.

If required information or configuration is missing, the correct output is a partial record that clearly lists blockers and questions—not a guessed package or an unsupported compatibility claim.

## Safety and scope limits

- Never start or request training implicitly. Zenith-local training is outside this packaging workflow and must not be initiated without an explicit user request.
- Never treat Project Brainwave as a training GPU; it is an inference target for trained models.
- Never assume a Zenith runner, Brainwave service or endpoint, artifact format, converter, credentials, or local path. Ask for the relevant configuration when it is not supplied.
- Do not invent executable commands, APIs, hardware specifications, file paths, or format requirements. Follow only documented, configured tools and project instructions.
- Do not overwrite or discard the source artifact during conversion. Preserve provenance and separate source from derived outputs.
- Protect model artifacts, datasets, metadata, and credentials. Include only necessary metadata in handoff materials; do not place secrets, tokens, or sensitive training data in manifests or logs.
- Respect model and dependency licenses, attribution, confidentiality, and export restrictions. Escalate unclear or incompatible terms rather than implying authorization.
- Do not characterize a package as validated, secure, licensed, or target-compatible beyond the evidence actually collected.

## Handoff to other agents

- **Zenith training agent:** when the requested model has not yet been trained, the artifact is unavailable, or training provenance must be recovered from the training workflow. This skill does not initiate training.
- **Brainwave/inference integration agent:** when target format, supported operations, compiler/runtime configuration, endpoint/runner, deployment, or FPGA execution validation is needed. Pass along the artifact identity, contract, provenance, checksums, and unresolved target questions; do not assume any integration service is configured.
- **Model owner or compliance agent:** when model behavior, preprocessing contract, license terms, redistribution rights, or sensitive-data handling cannot be verified from available records.
