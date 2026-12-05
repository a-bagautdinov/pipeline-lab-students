
1. GitHub не запустил workflow из-за ошибки YAML → выровнял отступ шага `ruff check app` по соседним шагам.
2. Docker отклонил имя образа с заглавными буквами → заменил `DEMO-APP` на `demo-app`.
3. GHCR отклонил публикацию без аутентификации → добавил `Login to GHCR` перед `Push image`.

![Итоговый зелёный прогон ci-broken](image.png)