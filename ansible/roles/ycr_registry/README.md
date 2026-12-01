# Роль ycr_registry

## Назначение

Роль обеспечивает авторизацию Kubernetes при загрузке приватных Docker-образов из Yandex Container Registry.

Создаваемый ресурс:

- Namespace: `devops-demo`
- Secret: `ycr-pull-secret`
- Тип: `kubernetes.io/dockerconfigjson`
- Registry: `cr.yandex`
- Пользователь Registry: `json_key`

## Источники данных

Роль использует выходные параметры Terraform Foundation:

- `k8s_ycr_puller_lockbox_secret_id`
- `k8s_ycr_puller_key_metadata`

Закрытая часть авторизованного ключа извлекается из Yandex Lockbox:

- Запись: `private_key`

Полный JSON авторизованного ключа формируется во время выполнения Ansible.

## Параметры

| Переменная | Назначение |
|---|---|
| `ycr_registry_server` | Адрес Container Registry |
| `ycr_namespace` | Namespace приложения |
| `ycr_pull_secret_name` | Имя Kubernetes Secret |
| `ycr_docker_username` | Имя пользователя Registry |
| `ycr_terraform_dir` | Каталог Terraform Foundation |
| `ycr_kubeconfig` | Путь к kubeconfig |
| `ycr_yc_profile` | Необязательный профиль Yandex Cloud CLI |

Каталог Terraform Foundation можно передать через `TF_FOUNDATION_DIR`, путь к kubeconfig — через `KUBECONFIG`.

## Запуск

Из каталога `ansible`:

```bash
export KUBECONFIG="$HOME/.kube/devops-diploma-selfhosted.yaml"
export TF_FOUNDATION_DIR="/путь/к/devops-diploma-infrastructure/bootstrap/foundation"

ansible-playbook -i 'localhost,' \
  playbooks/configure-ycr-pull-secret.yml
