### Roadmap
* Helm integration
* replace metrics api with prometheus
* kubeconfig auth (ui)
* namespace context
* loading screen

### 2.0.0 - 5/14/2022
* search through tables ([#37](https://github.com/tgs266/fleet/pull/37))
* proper cluster homepage - move fleet view ([#44](https://github.com/tgs266/fleet/pull/44))
* kubeconfig auth (no ui)
* prometheus integration ([#40](https://github.com/tgs266/fleet/pull/40))
* sidebar refactor ([#41](https://github.com/tgs266/fleet/pull/41))
* electron integration ([#50](https://github.com/tgs266/fleet/pull/50))

### 1.1.0 - 5/3/2022
* Allow for service account viewing modification by admins in fleet ([#12](https://github.com/tgs266/fleet/pull/12))
* Allow for role viewing and modification by admins ([#13](https://github.com/tgs266/fleet/pull/13), [#14](https://github.com/tgs266/fleet/pull/14))
* Secrets ([#20](https://github.com/tgs266/fleet/pull/20))
* Exec in container ([#22](https://github.com/tgs266/fleet/pull/22))
* Can I selfsubjectaccessreview ([#12](https://github.com/tgs266/fleet/pull/12))
* common editable component ([#16](https://github.com/tgs266/fleet/issues/16))

### 1.0.1 - 4/26/2022
* Fixes certificate issue with oidc - adds `ca-certificates` to the dockerfile

### 1.0.0 - 4/26/2022
* Initial release
* UI and Backend Testing
* Support for pods, services, nodes, deployments, etc
* OIDC and Kubernetes token authentication