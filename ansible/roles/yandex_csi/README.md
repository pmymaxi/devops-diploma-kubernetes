# Yandex Cloud CSI Driver

Ansible role for deploying Yandex Cloud CSI Driver into Kubernetes.

## Upstream source

Version: v1.3.0

Commit:
c2b7668ab8c2eeb69af2101b3107ee3f85316c61

The following upstream manifests are preserved in files/manifests:

- rbac.yaml
- driver.yaml
- controller.yaml
- node.yaml

The upstream license is preserved in UPSTREAM-LICENSE.

## Local configuration

- Kubernetes namespace: configurable through role defaults.
- Service Account credentials: obtained from Yandex Cloud Lockbox.
- Folder ID and Lockbox Secret ID: obtained from Terraform outputs.
- Kubernetes Secret: managed by Ansible.
- ConfigMap: managed by Ansible.
- StorageClass: managed by Ansible using a local Jinja2 template.

The upstream StorageClass manifest is intentionally not deployed.
Jenkins uses a dedicated StorageClass with reclaimPolicy Retain.

## Security

Private key material must not be committed to Git or written to
persistent temporary files.

Tasks handling credentials must use no_log: true.
