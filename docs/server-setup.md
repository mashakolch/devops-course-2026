## 10. Ansible

### Расположение проекта
Проект находится в Ubuntu WSL:
`/home/student/devops-course-2026/ansible`

### Управляющий и управляемый узлы
- Управляющий узел (Control Node): Ubuntu WSL.
- Управляемый узел (Managed Node): Ubuntu Server 26.04.1 LTS в VirtualBox.
- IP-адрес VM: `192.168.56.101`.

### Inventory
Файл inventory для первоначальной настройки:
`ansible/inventory/bootstrap.ini`

### Учётные записи
- Bootstrap: `student`.
- Production: `devops`.
- Для SSH используются ключи.
- Пароли и содержимое приватных ключей в репозитории не хранятся.

### Роли Ansible
- `base` — базовая настройка системы и установка Docker.
- `ssh` — настройка SSH и UFW.
- `nginx` — настройка Nginx как обратного прокси.
- `app` — загрузка и запуск приложения в Docker.

### Образ приложения
GHCR image:
`ghcr.io/mashakolch/devops-ci-app`

Полный SHA тега образа:
`f7984b3ecc2aba38a16c0a9f6d1abd4c3464cf6c`

Имя контейнера: `devops-ci-app`.
Порт приложения: `5000`.
Health endpoint: `/health`.

### Первоначальный запуск
Из каталога `ansible`:

`ansible-playbook -i inventory/bootstrap.ini site.yml --ask-become-pass`

### Повторный запуск
Из каталога `ansible`:

`ansible-playbook site.yml`

### Read-only аудит
Из каталога `ansible`:

`ansible-playbook verify.yml`

Команда запускает проверку конфигурации сервера без намеренного изменения его состояния.
