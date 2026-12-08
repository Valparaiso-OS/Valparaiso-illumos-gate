# Valparaiso engineering instructions

## Upstream selection

For new platform or kernel functionality, investigate in this order: (1) native illumos and its ecosystem (SmartOS, OmniOS, OpenIndiana); (2) BSD (FreeBSD, OpenBSD, NetBSD, DragonFly BSD); (3) publicly available Darwin/XNU components; (4) Linux. Prefer native integration and permissively licensed implementations. This is a preference, not an absolute prohibition: document technical, security, maintenance and licensing reasons for exceptions. Do not depend on inaccessible source or assume proprietary Apple or NVIDIA components are open.

## Provenance and integration

Record upstream URL, exact revision, file-level licenses, attribution, local changes, dependencies and update strategy. Review CDDL compatibility before importing any code, including Linux-derived code in BSD trees and APSL components. Do not copy incompatible code; seek review or independently implement documented interfaces. Preserve notices. Keep reference forks pristine; contribute generally useful fixes upstream.

## Shared Core and Desktop

Develop headless Core and Desktop in parallel. Maintain one common illumos kernel and shared packages, security policies and management APIs. Promote tested features through pinned integration builds; feed desktop findings back into Core. Document lessons, failures, integration contracts and regression evidence. Avoid mandatory Linux guests for fundamental host functions; distinguish native drivers, kernel compatibility, LX userspace and virtualized workloads.

## Security and qualification

Hardened-by-default is the production goal, with explicit policy enforcement modes and authorized, audited configuration changes. Preserve boot verification, recovery, isolation and native RBAC. Use disposable isolated test environments first; no automatic firmware flashing or unreviewed host changes. Record exact revisions, test environment, negative tests and recovery results. Keep qualification disabled until evidence supports promotion; never claim hardware or production readiness from a scaffold or VM-only test. Review changes via pull requests.
