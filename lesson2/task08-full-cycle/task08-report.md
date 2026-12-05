## 1. Состав workflow

![в .github/workflows остался ci.yml](images/task08-workflows.png)

## 2. Обоснование в .trivyignore

![Комментарий в .trivyignore об обновлении OpenSSL и libzstd](images/task08-trivyignore.png)

## 3. Зелёные прогоны ветки и тегов

![Lint-test, docker и smoke прошли на main, v1.0.0 и v1.0.1](images/task08-actions.png)


## 4. Деплой из release-репозитория

![Образ 1.0.0 из docker-release-local и ответы приложения](images/task08-release-compose.png)

## 5. Откат на версию 1.0.0
```text
До отката
{"message":"Deployment demo","service":"demo-app","version":"1.0.1"}

Откат
aleksey@MacBook-Air-Aleksey pipeline-lab % docker compose --ansi never \
  -f deploy/docker-compose.yml up -d --no-build --pull never
 Container demo-app Recreated
 Container demo-app Started

После отката
/health → {"status":"ok"}
/       → {"message":"Deployment demo","service":"demo-app","version":"1.0.0"}

Время отката: 11.453 с
```

Откат занял **11,453 секунды** от переключения Compose до успешных
ответов `/health` и `/`.
