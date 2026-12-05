### Фрагмент workflow

```yaml
- name: Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/a-bagautdinov/pipeline-lab
    flavor: latest=auto
    tags: |
      type=sha
      type=semver,pattern={{version}}
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

### Теги образа в GHCR
![Теги образа pipeline-lab в GHCR](image.png)

### Проверка версии после деплоя через Artifactory

![Проверка версии](image2.png)