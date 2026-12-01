# Ansible: управление Kubernetes-инфраструктурой

Ansible используется для автоматизации настройки и сопровождения Kubernetes-кластера.

## Предварительные условия

Перед запуском локальных playbook должны быть выполнены следующие условия:

- Kubernetes-кластер развёрнут через Kubespray.
- Доступен kubeconfig кластера.
- Установлены Terraform и Yandex Cloud CLI.
- Yandex Cloud CLI авторизован и имеет доступ к Terraform Foundation и Lockbox.
- Terraform Foundation инициализирован, удалённое состояние доступно.
- Установлены зависимости Ansible.

Установка зависимостей:

```bash
python3 -m pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
