ALT Linux (ALT OS 8 SP10)

Поддержка установки Kubernetes с Kubespray на ALT Linux (ALT OS 8 SP10).

Особенности:
- Используется bootstrap для ALT с установкой python3 и обновлением apt-rpm.
- Устанавливаются базовые пакеты (conntrack-tools, socat, ebtables, ipset, iptables, rsync, curl, tar, unzip).
- kubeadm, kubelet и kubectl ставятся как бинарники (стандартный путь Kubespray), containerd — из tar-архива.

Требования:
- На хостах должен быть доступен `apt-get` (apt-rpm).
- Systemd, включённый и активный.

Использование:
- Подготовьте инвентарь как обычно (см. README Kubespray).
- Никаких дополнительных переменных не требуется; роль `bootstrap-os` определяет ALT по `/etc/os-release` (ID: `altlinux` или `alt`).
- Запускайте плейбуки Kubespray стандартным образом.

Заметки:
- Если используется прокси, переменные `http_proxy`/`https_proxy` будут автоматически добавлены в `/etc/apt/apt.conf`.
- При необходимости можно включить ipvs, пакет `ipvsadm` будет установлен задачами preinstall.

