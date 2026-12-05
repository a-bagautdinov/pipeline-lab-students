При `severity: CRITICAL,HIGH` Trivy обнаружил в базовом образе 54 находки уровня HIGH и 0 уровня CRITICAL. У большинства находок был статус `affected` и пустое поле `Fixed Version`. Для этих пакетов в используемой версии Debian Trivy не указал доступного исправления, поэтому устранить их обычным обновлением пакетов на момент проверки было невозможно.

![54 находки HIGH и статусы в исходном отчёте Trivy](image.png)

После `ignore-unfixed: true` осталось 7 находок HIGH. Они относятся к четырём системным пакетам
| Пакет | CVE | Версия с исправлением |
| --- | --- | --- |
| `libssl3t64` | `CVE-2026-107494`, `CVE-2026-124709` | `3.5.10-1~deb13u1` |
| `openssl` | `CVE-2026-107494`, `CVE-2026-124709` | `3.5.10-1~deb13u1` |
| `openssl-provider-legacy` | `CVE-2026-107494`, `CVE-2026-124709` | `3.5.10-1~deb13u1` |
| `libzstd1` | `CVE-2026-124851` | `1.5.7+dfsg-1+deb13u1` |

![Семь находок HIGH после включения ignore-unfixed](image2.png)

 выбрал обновление четырёх пакетов в `app/Dockerfile`, потому что для каждой оставшейся находки уже была указана исправленная версия

```dockerfile
RUN apt-get update \
    && apt-get install -y --only-upgrade \
        libssl3t64 \
        libzstd1 \
        openssl \
        openssl-provider-legacy \
    && rm -rf /var/lib/apt/lists/*
```

![Успешный прогон CI после обновления пакетов](image3.png)

