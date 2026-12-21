# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project's packages adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Narrow the network policies to the kube-apiserver and kubelet flows metrics-server needs, and make the CiliumNetworkPolicy rules configurable.

### Fixed

- Replace the deprecated VPA `updateMode: Auto` with `InPlaceOrRecreate`, which resizes the pod in place when it can and recreates it otherwise.

## [2.8.2] - 2026-12-15

### Fixed

- Allow metrics-server to reach the kubelet port of private IP addresses in its CiliumNetworkPolicy. While a node joins or leaves the cluster, Cilium does not count its IP address as part of the cluster, so the scrapes of that node were denied and counted as network policy drops.

## [2.8.1] - 2026-11-26

### Added

- Add a PolicyException for the Kyverno CEL policies.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.

### Changed

- Move the PolicyExceptions to `kube-system`.
- Updated test pipeline components
- Update architect to v10.18.0 (giantswarm/metrics-server-app#374)

### Fixed

- Fix ABS config to not override AppVersion in Chart.yaml
- Trim trailing separators from the `helm.sh/chart` label so long generated chart versions truncated to 63 characters remain valid Kubernetes label values.

## [2.8.0] - 2026-02-12

### Changed

- Upgrade metrics-server to v0.8.1.
- Change team annotation in `Chart.yaml` to OpenContainers format (`io.giantswarm.application.team`).

## [2.7.0] - 2025-09-01

### Changed

- Chart: Update PolicyExceptions to v2.

## [2.6.0] - 2025-02-18

### Changed

- Upgrade metrics-server to v0.7.2.

## [2.5.0] - 2025-02-17

### Added

- Add VPA setting for `metrics-server`.
- Chart: Update PolicyExceptions to v2beta1. ([#226](https://github.com/giantswarm/metrics-server-app/pull/226))

## [2.4.2] - 2023-12-20

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.

## [2.4.1] - 2023-10-12

### Fixed

- Allow ingress from `cluster` in `CiliumNetworkPolicy`.

### Changed

- Replace build pipeline with ABS.
- Replace testing pipeline with ATS basic test.

## [2.4.0] - 2023-10-10

### Added

- Add possibility to configure `hostNetwork`.

### Changed

- Upgrade metrics-server to v0.6.4.

## [2.3.1] - 2023-10-10

### Fixed

- Disable kubernetes network policy if cilium network policy is enabled.
- Fix go version in tests.

## [2.3.0] - 2023-10-09

### Changed

- Replace condition for PSP CR installation.
- Fix PSS violations.

## [2.2.0] - 2023-05-03

### Changed

- Disable PSPs for k8s 1.25 and newer.
- Switch to `apiVersion: policy/v1` for PodDisruptionBudget.

## [2.1.0] - 2023-04-04

### Added

- Add cilium network policies.

## [2.0.0] - 2022-09-07

### Changed

- Switch to HA setup.

## [1.8.0] - 2022-07-12

### Changed

- Updated metrics-server version to 0.6.1.

## [1.7.0] - 2022-05-23

### Changed

- Set `kubelet-preferred-address-types` to `Hostname` on `AWS`.

## [1.6.0] - 2022-01-04

### Changed

- Updated metrics-server version to 0.5.2.

## [1.5.0] - 2021-08-31

### Changed

- Bumped API version for `RoleBinding` to `v1` as it was using a deprecated version (removed in 1.22).

## [1.4.0] - 2021-08-13

## [1.3.0] - 2021-05-10

### Added

- Added new configuration value `extraArgs`.

## [1.2.2] - 2021-03-26

### Changed

- Set docker.io as the default registry

## [1.2.1] - 2020-12-10

- Push app to control plane catalogs

## [1.2.0] - 2020-12-10

### Changed

- Updated metrics-server version to 0.4.1.

## [1.1.1] - 2020-07-23

### Changed

- Updated metrics-server version to 0.3.6.
- Updated architect-orb to 0.10.0.

## [1.1.0] - 2020-06-17

### Changed

- Added 100.64.0.0/10 to the allowed egress subnets in NetworkPolicy.

## [v1.0.0] 2020-01-03

### Changed

- Updated manifests for Kubernetes 1.16.

## [v0.4.1]

### Added

- Template image registry.

## [v0.4.0]

### Changed

- Migrated to be deployed via an app CR not a chartconfig CR.

## [v0.3.4]

### Changed

- Change priority class to `giantswarm-critical`.

## [v0.3.3]

### Changed

- Upgrade metric server to the latest version [0.3.3](https://github.com/kubernetes-incubator/metrics-server/releases/tag/v0.3.3).

## [v0.3.2]

### Changed

- Upgrade metric server to the latest version [0.3.2](https://github.com/kubernetes-incubator/metrics-server/releases/tag/v0.3.2). Notable changes there:

    - Ignore pods not in Running phase

    - Do not skip unready nodes

    - Add kubelet-certificate-authority flag

[Unreleased]: https://github.com/giantswarm/metrics-server-app/compare/v2.8.2...HEAD
[2.8.2]: https://github.com/giantswarm/metrics-server-app/compare/v2.8.1...v2.8.2
[2.8.1]: https://github.com/giantswarm/metrics-server-app/compare/v2.8.0...v2.8.1
[2.8.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.7.0...v2.8.0
[2.7.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.4.2...v2.5.0
[2.4.2]: https://github.com/giantswarm/metrics-server-app/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/giantswarm/metrics-server-app/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/giantswarm/metrics-server-app/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/metrics-server-app/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.8.0...v2.0.0
[1.8.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/giantswarm/metrics-server-app/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/giantswarm/metrics-server-app/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/giantswarm/metrics-server-app/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/metrics-server-app/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/giantswarm/metrics-server-app/pull/11
[v0.3.2]: https://github.com/giantswarm/kubernetes-metrics-server/pull/12
