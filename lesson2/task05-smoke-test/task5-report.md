
```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Check health and version
        shell: bash
        env:
          EXPECTED_VERSION: ${{ needs.docker.outputs.app_version }}
        run: |
          tag="sha-${GITHUB_SHA:0:7}"
          if [[ "$GITHUB_REF_TYPE" == "tag" ]]; then
            tag="$EXPECTED_VERSION"
          fi
          image="ghcr.io/a-bagautdinov/pipeline-lab:$tag"

          docker pull "$image"
          docker run --name smoke-app -d -p 8000:8000 "$image"

          curl -fsS --retry 8 --retry-all-errors --retry-delay 2 \
            --max-time 3 http://localhost:8000/health

          response=$(curl -fsS http://localhost:8000/)
          printf '%s\n' "$response"
          jq -e --arg expected "$EXPECTED_VERSION" '.version == $expected' <<< "$response"

```

Для проверки я временно вернул HTTP 500 из `/health` в smoke-контейнере.
Джобы `lint-test` и `docker` прошли, а `smoke` завершилась ошибкой.

![Красный прогон smoke-теста с HTTP 500](image.png)

![Финальный зелёный прогон smoke-теста](image2.png)