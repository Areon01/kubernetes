# Homelab Kubernetes Platform (Proxmox + Terraform + kubeadm + Cilium)

Учебно-практическая платформа: 3 control-plane + 5 worker узлов Kubernetes v1.30
на Proxmox VE, развёрнутые через Terraform и настроенные под production-подходы.

## Стек
- Proxmox VE (nested virtualization)
- Terraform (`bpg/proxmox`) — клонирование VM, cloud-init
- kubeadm + kube-vip (HA control plane, VIP)
- Cilium (CNI, kube-proxy replacement, Hubble)
- Helm, GitOps (Argo CD), Prometheus/Grafana
- Приложения: vLLM, n8n, PostgreSQL, SearXNG, Open WebUI, Nginx Proxy Manager, Redis

## Архитектура
![Architecture](docs/architecture.png)
(или mermaid-блок)

## Что сделано
- 3 control-plane + 5 worker, etcd-кворум 3
- VIP 192.168.1.245 через kube-vip
- Cilium с kubeProxyReplacement=true
- Terraform-модуль для клонирования VM из шаблона
- Helm values для Cilium и приложений

## Проблемы и решения
- Медленный диск → ослабили liveness/readiness пробы
- kube-vip не получал Lease в k8s 1.29+ → super-admin.conf + ClusterRoleBinding
- registry.k8s.io недоступен → зеркало registry.aliyuncs.com + перетегирование

## Как повторить
1. `cp terraform/terraform.tfvars.example terraform/terraform.tfvars`
2. заполнить токен/ключ
3. `terraform init && terraform apply`
4. `kubeadm init ...` / `join ...` (см. `kubernetes/kubeadm/`)
5. `helm install cilium cilium/cilium -f kubernetes/cilium/values.yaml`
