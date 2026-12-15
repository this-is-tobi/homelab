# homelab

The instance of [ohmlab](https://github.com/this-is-tobi/ohmlab) that runs my own cluster: what is deployed, with which values, on which machines.

ohmlab provides the charts, the bootstrap chart, the controller and the provisioning roles, and documents them in its [docs](https://github.com/this-is-tobi/ohmlab/tree/main/docs). This repository only holds what is specific to this cluster.

## Layout

| Path                          | Purpose                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| `argo-cd/instances/homelab/`  | The instance: `instance.yaml`, the `core.yaml` and `tenant.yaml` catalogs, and `values/{core,tenant}/<app>.yaml` |
| `ansible/inventory/`          | The hosts and the variables of the provisioning roles (`vault.yml` is encrypted with ansible-vault) |
| [docs/hardware.md](docs/hardware.md) | The machines and the choices made for them                                            |
| `ohmlab.yaml`                 | The ohmlab CLI's workspace file: the ohmlab checkout it provisions from, the cluster's context, and the in-cluster ports `ohmlab audit tls` allows to stay plaintext, each with its reason |
| `mise.toml`, `mise.lock`      | The ohmlab CLI version this repository uses, and the checksums of its release archives |

## How the cluster reads it

The root manager of the cluster's Argo CD takes its charts from the ohmlab repository and its values from this one (`rootManager.repoURL.sources` and `rootManager.repoURL.values` in `values/core/ohmlab.yaml`). A change merged here is applied by Argo CD; nothing else needs to run.

## Provisioning

`mise install` puts the `ohmlab` CLI this repository pins on the PATH. `ohmlab.yaml` points it at the ohmlab checkout the playbook comes from (`product: ../ohmlab`, a sibling directory) and the inventory is this repository's. The vault password is read from `ansible/.vault_password`.

```sh
ohmlab provision --tags haproxy -- --check --diff   # dry run
ohmlab provision --tags haproxy
```

`--tags` picks the plays (`gateway`, `haproxy`, `pihole`, `crowdsec`, `k3s`, ...), and `ohmlab kubeconfig` fetches the kubeconfig, whose context is named `homelab`. From an ohmlab checkout, `./run.sh -p ./ansible/install.yml` does the same with `ANSIBLE_INVENTORY` and `ANSIBLE_VAULT_PASSWORD_FILE` pointing at this inventory and the vault password.

## Bootstrap

From an ohmlab checkout, with the cluster's context selected:

```sh
ARGOCD_ADMIN_PASSWORD=<choose-a-password> ./run.sh -b homelab -i <path to this repository>/argo-cd/instances
```

## Checks

Pull requests run the product's instance checks (`validate-instance.yml`: Vault access, VaultSeeds, VSO isolation), gitleaks on the new commits and the commit message lint. `ci-status` is the check to require.

Before and after a change that touches in-cluster TLS, `ohmlab audit tls --context homelab` from the root of this repository checks the cluster against `ohmlab.yaml`: it fails on a plaintext port no entry allows and lists the entries that allow nothing any more.
