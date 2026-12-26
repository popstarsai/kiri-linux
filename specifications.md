# Security Engineering Specifications

**Version:** 0.1.0 — proposed architecture  
**Date:** 2026-12-26  
**Status:** Research and development; not a security certification or production-readiness claim  
**License:** Apache-2.0

## 1. Origin and licensing

This repository builds on the Apache License, Version 2.0 licensed work of the original developer, libracoder, and upstream contributors. The security extensions proposed here are independently maintained. The original LICENSE, copyright and attribution notices must be retained, and any applicable NOTICE reproduced. Modified upstream files must carry prominent modification notices in accordance with section 4 of the license. New contributions to this specification are offered under Apache-2.0. No upstream endorsement, trademark grant or affiliation is implied. Distribution must separately satisfy the licenses of the Linux kernel, bundled tools, firmware, dependencies and guest images. See [LICENSE](LICENSE).

## 2. Purpose and scope

Develop a hardened, API-managed immutable Linux workload host for standalone containers, Kubernetes and KVM virtual machines. Establish independently enforceable boundaries for identity, authorization, isolation, network access, persistent state, software updates and recovery. Preserve the minimal operating-system design and interoperability with standard workload interfaces. Security must not depend solely on the correctness or cooperation of a workload or management client.

This specification describes requirements, not implemented guarantees. The inherited public-alpha baseline is v0.3.0-alpha.1. Lab use only until the applicable acceptance gates pass. MUST, SHOULD and MAY identify proposed normative requirements.

## 3. Baseline and evidence

The repository documents a static Rust PID 1, RAM-backed root filesystem, declarative versioned configuration, mTLS node API, certificate roles, atomic A/B upgrades, rollback watchdog, optional signed releases, optional encrypted state and runtime monitoring. It provides fleet enrollment, management, encrypted mesh networking, container execution, Kubernetes and QEMU/KVM supervision.

Source inspection confirms a deny-by-default role-to-operation table, framed request protocol, boot-integrity helper and runtime-security configuration. It does not establish that all paths enforce policy or that isolation is complete. Full verified block-image builds and unified signed kernel images remain documented roadmap items. Design documents may describe aspirational behavior; implementation and end-to-end testing take precedence.

References: [README](README.md), [DESIGN](DESIGN.md), [workspace manifest](Cargo.toml). Record the baseline commit and dependency versions in each test report.

## 4. Threat model and trust boundaries

Assets: host and boot integrity, signing keys, node credentials, management identities, policy state, workload data, network paths, backups and audit evidence.

Threats: malicious or compromised workloads, stolen client credentials, compromised management service, untrusted images or updates, cross-tenant access, denial of service, replay or stale requests, unsafe configuration, persistence in writable state and accidental operator actions.

Trust boundaries: firmware/boot chain, kernel and privileged node services, management network, fleet controller and database, workload domains, image/build pipeline, credential issuer and recovery authority. Workload processes, images, guest input and remote client assertions are untrusted. A compromised kernel or hypervisor is outside the assurance of in-host enforcement; isolate affected nodes and recover through an independent trust path. Physical attacks, firmware compromise and hardware side channels require separate assessment.

## 5. Mandatory security invariants

| ID | Requirement |
| --- | --- |
| INV-01 | Deny unrecognized operations and deny access unless explicitly authorized at the target. |
| INV-02 | Workloads MUST NOT acquire host administrator credentials, control sockets, policy-signing keys or boot partition write access. |
| INV-03 | Ordinary workload and management identities MUST NOT change their own effective privileges or trust roots. |
| INV-04 | Every privileged state change MUST be attributable to an authenticated principal and an approved policy revision. |
| INV-05 | Invalid, unsigned, revoked or below-minimum-security-version artifacts MUST NOT be activated in hardened mode. |
| INV-06 | Recovery MUST NOT restore revoked credentials or reduce the minimum accepted security policy. |
| INV-07 | Loss of authorization, verification or enforcement dependencies MUST NOT silently grant broader permissions. |
| INV-08 | Resource exhaustion in one workload MUST NOT prevent bounded critical host control and recovery operations, within validated capacity. |

## 6. Proposed security profiles

- **Development:** isolated lab; explicit opt-in for diagnostic features; no production secrets.
- **Hardened:** signed releases, mandatory authorization, default-deny workload ingress/egress, restricted diagnostics, isolated management, encrypted sensitive state and durable audit.
- **High isolation:** hardened controls plus dedicated KVM guests or dedicated nodes for untrusted workloads, hardware-backed keys and verified attestation when supported.

Unsupported mandatory controls MUST block admission to the selected profile, not silently downgrade it. Profile state MUST be observable. High isolation does not imply protection from all kernel, hypervisor or hardware vulnerabilities.

## 7. Control plane and identity (P0)

- Use mTLS with unique node/client identities and certificate expiry, rotation, revocation and CA pinning. Protect keys with least privilege; prefer hardware-backed storage when available.
- Separate authentication from authorization. Enforce subject, action, resource, tenant, policy revision and context at both fleet and node boundaries. Existing roles are a starting point, not sufficient tenant isolation.
- Inventory and test every mutation path, including direct API, Unix sockets, fleet queues, Kubernetes, container APIs, console/installer, backup/restore and local reconciliation. No alternate interface may bypass equivalent policy.
- Separate read, workload administration, network administration, release signing, emergency recovery and trust administration. Require independently authenticated approval for trust-root changes, privileged diagnostics and destructive recovery. Do not rely on a UI-only restriction.
- Require bounded request sizes, concurrency and rate limits; authenticate before expensive work where practical. Validate schemas and reject ambiguous or unknown security-sensitive fields.
- Bind mutating operations to a unique request identifier, target, authorized scope and expected configuration revision. Reject replay, stale revisions and duplicate side effects; make retries idempotent and journal state transitions.
- Disable demo credentials, insecure bootstrap paths and publicly reachable administration endpoints in hardened deployments. Restrict enrollment to approved nodes with short-lived single-purpose tokens, explicit approval, rate limiting and authenticated bootstrap.

## 8. Workload isolation (P0/P1)

### 8.1 Containers

Non-root execution, user/PID/mount/network namespaces, cgroup v2 limits, reduced capabilities, no-new-privileges, seccomp and a supported mandatory access-control mechanism where available. Read-only image root by default; writable mounts explicitly scoped. Deny privileged containers, host namespaces, host runtime sockets, unrestricted host paths and arbitrary device access under hardened profiles. Resolve images by verified digest and constrain registry trust. Validate enforcement across both native and alternate runtimes.

### 8.2 Kubernetes

Use restricted Pod Security admission, scoped RBAC and service accounts, default-deny network policies with a verified enforcing CNI, authenticated control-plane endpoints and encrypted secret storage. Disable automatic token mounts where unnecessary. Prevent admission bypass through alternate controllers, direct node APIs or host runtime sockets. Separate management and workload identities; protect etcd membership and backup access.

### 8.3 KVM

Use dedicated guest identities, restricted hypervisor process privileges, isolated storage/bridges, explicit resource limits, restricted device models, authenticated console access and short-lived single-use tickets. Require IOMMU validation and explicit approval for device passthrough. Avoid cross-tenant shared writable storage and unsafe host filesystem sharing. Verify snapshot, clone and backup authorization and secret-handling. KVM offers a distinct kernel boundary but is not an absolute sandbox.

## 9. Network and data protection (P0/P1)

- Default-deny host management and workload network access; explicitly allow required flows. Separate management, tenant, provisioning and storage networks.
- Encrypted mesh transport MUST NOT imply unrestricted peer authorization. Limit lateral movement by identity, network segment and workload policy.
- Route permitted external access through controlled egress where practical. Block unauthorized access to host management endpoints, cloud metadata and sensitive internal services; validate IPv4, IPv6, DNS and alternate interface coverage.
- Apply firewall changes transactionally with independent health checks and a known-good recovery policy.
- Encrypt sensitive persistent state, volumes and backups with documented recovery and rotation procedures. Validate TPM sealing, secure key recovery and hardware capability; do not treat disk encryption alone as runtime access protection.
- Keep secrets out of images, command lines, logs, configuration diffs and general-purpose workload mounts. Prefer short-lived scoped credentials. Apply retention, access controls and deletion policies to telemetry and backups.

## 10. Boot, release and recovery (P0/P1)

- Require signatures against separately managed trusted keys for hardened releases; hashes alone do not authenticate origin.
- Verify the complete boot chain including kernel, initramfs, command line and root-integrity metadata. Validate Secure Boot and signed unified kernel images; complete and test full verified root-image support before claiming it.
- Treat writable state as a separate security boundary. Protect policy, credentials, boot metadata and persistent configuration against unauthorized mutation and replay.
- Add a signed security-version floor and revocation metadata independent of the active A/B slot. A/B rollback MUST select a still-trusted compatible image. If no eligible image exists, enter restricted recovery.
- Preserve the existing rollback watchdog concept; validate the documented 90-second default and its behavior under power loss, unreachable controller and malicious or incorrect health confirmations. Connectivity alone is insufficient: require boot integrity, policy readiness and authenticated confirmation.
- Support signed manifests, SBOMs (SPDX or CycloneDX), build provenance, pinned dependencies, vulnerability scanning, reproducible-build evaluation and offline recovery media. Keep release-signing credentials outside workloads and routine CI. Review third-party license obligations before distribution.

## 11. Runtime monitoring, audit and incident response (P1)

Use existing eBPF flow collection and runtime-security hooks as observation inputs. Distinguish observation, detection and preventive enforcement; sampled process observations are not proof that all forbidden operations are prevented. Use kernel-backed preventive controls where required. Validate availability, coverage, bypass resistance, overhead and behavior on unsupported kernels.

Audit authenticated identity, target, operation, decision, policy revision, request ID, result and timestamps. Redact secrets and minimize collected workload data. Forward security-relevant events to an independently protected append-only destination with integrity checks, sequence numbers and retention limits. Detect gaps and bound buffering; define which sensitive changes are blocked when durable audit is unavailable.

Provide isolate-node, revoke-identity, suspend-workload and preserve-evidence procedures. Recovery must verify boot trust, policy freshness and clean credentials before rejoining a fleet. Break-glass access is disabled by default in hardened mode; require a reason, narrowly scoped approval and hard expiry, terminate descendants and clean temporary state, and audit the session without exposing secrets.

## 12. Implementation sequence

| Milestone | Work | Exit gate |
| --- | --- | --- |
| M0 | Inventory control paths and trust dependencies; pin baseline; threat model; license and SBOM review | Architecture and test matrix reviewed |
| M1 | Mandatory node-side authorization, hardened enrollment, identity separation, configuration validation | Negative authorization and replay tests pass |
| M2 | Secure workload profiles, quotas, network segmentation and secrets handling | Container, Kubernetes and VM isolation tests pass |
| M3 | Signed release enforcement, boot chain, state encryption and downgrade-resistant recovery | Tamper, downgrade and interrupted-update tests pass |
| M4 | Runtime enforcement validation, remote audit and incident controls | Detection/enforcement distinction and recovery drills verified |
| M5 | Independent review, multi-node and multi-architecture testing | No unresolved critical/high findings without documented acceptance; release criteria approved |

Start with shared protocol/config validation and node enforcement before adding fleet UI controls. Use the existing Rust workspace, typed configuration, runtime adapters and test harnesses; introduce new dependencies only after license and security review. Do not introduce a second privileged orchestrator solely to duplicate an existing control path.

## 13. Acceptance and verification

Run on disposable QEMU/KVM nodes first, then representative bare metal and cloud environments. Use automated unit, integration, property/fuzz, adversarial and fault-injection tests. Test both supported architectures. Docker-hosted fleet smoke tests are useful for API behavior but cannot demonstrate Secure Boot, TPM, KVM or physical host isolation.

| Test | Expected outcome |
| --- | --- |
| SEC-01 | Expired, revoked or wrong-scope identity is denied on each control path. |
| SEC-02 | Unknown operation, stale revision, replay and concurrent duplicate mutation produce no unauthorized effects. |
| SEC-03 | Untrusted workload cannot access management credentials, control sockets, boot partitions or another tenant's data. |
| SEC-04 | Forbidden IPv4/IPv6 flows are blocked; allowed flows remain functional after reload and reboot. |
| SEC-05 | Unsigned, tampered, revoked and downgraded releases fail activation; approved releases succeed. |
| SEC-06 | Interrupted upgrade, network change or power loss recovers only to a trusted policy/image or restricted recovery. |
| SEC-07 | Debug expiry revokes access and terminates descendants; audit evidence survives reboot. |
| SEC-08 | CPU, memory, process and disk stress remain within quotas; management/recovery remain responsive under validated load. |
| SEC-09 | Unauthorized snapshots, restores, console tickets, enrollment and key rotations are rejected. |
| SEC-10 | Loss of required enforcement, audit or trust dependencies produces documented restrictive behavior. |
| SEC-11 | Runtime prevention claims are verified against actual forbidden effects, not only generated alerts. |

Record commit, image digest, policy revision, kernel, architecture, test environment, commands, results, limitations and reviewer. Establish performance baselines before setting numerical latency/throughput budgets. No production security claims until implementation evidence and independent review exist.

## 14. Non-goals and maintenance

This is not a new kernel, a claim of formal verification, a replacement for patch management, or an assurance of perfect containment. No automatic trust escalation, unrestricted emergency shell or self-approved security exceptions. Maintain a supported-version policy, coordinated vulnerability reporting process, dependency review and security release procedure. Document unresolved gaps as such rather than presenting proposed controls as shipped capabilities.

## 15. Initial decision

Adopt the hardened profile as the initial engineering target. Preserve interoperability and a small trusted computing base while making security decisions enforceable at the node, independently of optional management interfaces. Implementation requires explicit review and measured evidence at every milestone.
