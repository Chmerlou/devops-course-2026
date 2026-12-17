# Настройка учебного сервера

## 10. Ansible

Управляющий узел — Ubuntu 24.04 в WSL на Windows 10.
Ansible Core 2.20 установлен в окружении `~/.venvs/devops-pr11`.

Управляемый узел — `devops-vm-pr11` в VirtualBox, Ubuntu Server 26.04.1 LTS
на `x86_64`. Адрес Host-only — `192.168.56.102`. Адаптер NAT используется
для доступа к репозиториям пакетов и GHCR.

### Проект и подключение

- `ansible/site.yml` применяет роли к узлам группы `vm`.
- `ansible/inventory/bootstrap.ini` используется для первого входа по SSH
  на порт 22 под `student` с паролем.
- `ansible/inventory/prod.ini` используется для следующих запусков под
  `devops` с ключом `~/.ssh/devops_vm`.
- `ansible/group_vars/all.yml` задаёт образ, тег и порты.
- `ansible/verify.yml` проверяет SSH, состояние контейнера и `/health`.

| Роль | Ответственность |
| --- | --- |
| `base` | Проверяет платформу, устанавливает зависимости и Docker Engine из официального репозитория. |
| `ssh` | Создаёт `devops`, добавляет открытый ключ, настраивает SSH, sudo и UFW. |
| `nginx` | Настраивает reverse proxy на порту 80 и проверяет конфигурацию перед её перечитыванием. |
| `app` | Загружает образ по SHA, запускает контейнер и проверяет `/health`. |

### Образ и сетевой доступ

- Образ — `ghcr.io/chmerlou/devops-ci-app`.
- Тег — `9da09d0be2accced625b6ad07c69e54d4a1163b3`.
- Контейнер — `devops-ci-app`.
- Порт контейнера — `5000`, публикация на VM — `127.0.0.1:5000`.
- Внешний endpoint через Nginx — `http://192.168.56.102/health`.

### Запуск из WSL

Подготовка терминала:

```bash
cd ~/devops-course-2026/ansible
source "$HOME/.venvs/devops-pr11/bin/activate"
ansible-galaxy collection install -r requirements.yml
```

Первый запуск на чистой VM:

```bash
ansible-playbook -i inventory/bootstrap.ini site.yml \
  --ask-pass --ask-become-pass \
  -e 'ansible_become_exe=/usr/bin/sudo.ws'
```

На Ubuntu 26.04 для первичного запуска с паролем используется `sudo.ws`,
чтобы Ansible мог обработать приглашение `sudo`. Путь можно проверить
в консоли VM командой `command -v sudo.ws`.

Повторный запуск и аудит:

```bash
ansible-playbook site.yml
ansible-playbook verify.yml
curl -fsS -i http://192.168.56.102/health
```

На настроенной VM повторный `site.yml` и аудит дают `changed=0` и `failed=0`.
Endpoint `/health` отвечает HTTP 200 и возвращает `{"status":"ok"}`.
