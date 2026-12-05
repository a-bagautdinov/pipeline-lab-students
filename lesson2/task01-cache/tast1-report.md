Фрагмент кода с кешем
```yaml
jobs:
  lint-test:
    steps:
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: |
            app/requirements-dev.txt
            app/requirements.txt

  docker:
    steps:
      - uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Второй прогон занял 35 с вместо 59 с, потому что BuildKit восстановил из кэша слой установки Python-зависимостей

![Первый прогон без сохранённого кэша](image.png)

![Второй прогон с кэшем](image2.png)
