# Тестовое приложение для дипломного проекта DevOps

Приложение на nginx отдаёт статическую HTML-страницу с названием проекта и именем автора.

В `Dockerfile` используется образ `nginx:1.30.9-alpine`. Конфигурация сервера находится в `nginx.conf`, содержимое страницы — в `index.html`. Сервер слушает порт `80`.

Подготовлен [workflow GitHub Actions](.github/workflows/application.yml): при коммите собирается и отправляется в Yandex Container Registry образ с тегом `sha-<commit>`. При создании Git-тега образ получает такой же тег и развёртывается в Kubernetes.

Workflow использует локальный self-hosted runner, ключ сервисной УЗ и локальный kubeconfig.
