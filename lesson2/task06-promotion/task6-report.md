### 1. Вывод promotion и список файлов в release

```text
(venv) aleksey@MacBook-Air-Aleksey pipeline-lab % jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=0.1.0 --copy=true --server-id=pipeline-lab --format=json
18:50:56 [🔵Info] Promoted image pipeline-lab to: docker-release-local repository.
{
  "status_code": 200,
  "message": "OK"
}
(venv) aleksey@MacBook-Air-Aleksey pipeline-lab % jf rt s 'docker-release-local/pipeline-lab/0.1.0/*' \
  --server-id=pipeline-lab
18:51:24 [🔵Info] Searching artifacts...
18:51:24 [🔵Info] Found 10 artifacts.
[
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__556ed80cfb956bc9807b5efd20b279e1d6778f549c342200532693f4ae3a2a29",
    "type": "file",
    "size": 7256,
    "created": "2026-12-05T12:18:12.607Z",
    "modified": "2026-12-05T12:15:45.000Z",
    "sha1": "73b29c03f0b364c8806d3ac8bfea2ef0ee19b9a6",
    "sha256": "556ed80cfb956bc9807b5efd20b279e1d6778f549c342200532693f4ae3a2a29",
    "md5": "b12cd31317c4899a46fa2ae77acf6b4d",
    "props": {
      "sha256": [
        "556ed80cfb956bc9807b5efd20b279e1d6778f549c342200532693f4ae3a2a29"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__4353df09d9e5480d4b92e90a56cb721592e603634fc044f41c138d37d1157e37",
    "type": "file",
    "size": 4992799,
    "created": "2026-12-05T12:18:14.024Z",
    "modified": "2026-12-05T11:52:30.000Z",
    "sha1": "e214242c6dbb1cc499472233f632dda2ad61c1da",
    "sha256": "4353df09d9e5480d4b92e90a56cb721592e603634fc044f41c138d37d1157e37",
    "md5": "f6e10db144409f1367fa3565c233596d",
    "props": {
      "sha256": [
        "4353df09d9e5480d4b92e90a56cb721592e603634fc044f41c138d37d1157e37"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861",
    "type": "file",
    "size": 29842182,
    "created": "2026-12-05T09:59:13.361Z",
    "modified": "2026-11-24T05:26:38.000Z",
    "sha1": "e2ab717f984a75ff037a401d5e4026e53e5f098a",
    "sha256": "40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861",
    "md5": "9eb841d7c62f9c1b6cb16238464b7627",
    "props": {
      "sha256": [
        "40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__d94cdc9d28b08ba6cc33fd31607dfcff4a29b0650c9bb1751e0b91987857fcf6",
    "type": "file",
    "size": 158,
    "created": "2026-12-05T12:18:14.010Z",
    "modified": "2026-12-05T11:52:30.000Z",
    "sha1": "18ec99091bb3237da826c4b7a952fd1583e07d58",
    "sha256": "d94cdc9d28b08ba6cc33fd31607dfcff4a29b0650c9bb1751e0b91987857fcf6",
    "md5": "b89fbd408dc9834b42cb0d3459050909",
    "props": {
      "sha256": [
        "d94cdc9d28b08ba6cc33fd31607dfcff4a29b0650c9bb1751e0b91987857fcf6"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__3d0702f9f958411231fa0227abde40a899884e6cce55c516f76022ab62e49a9e",
    "type": "file",
    "size": 93,
    "created": "2026-12-05T12:18:14.685Z",
    "modified": "2026-12-05T11:52:30.000Z",
    "sha1": "108b7edac9c0ff915fc078dfb9bce3b025434f5c",
    "sha256": "3d0702f9f958411231fa0227abde40a899884e6cce55c516f76022ab62e49a9e",
    "md5": "a1f4b9aa6fa022be5d31f6aaef91d58c",
    "props": {
      "sha256": [
        "3d0702f9f958411231fa0227abde40a899884e6cce55c516f76022ab62e49a9e"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__286d8c291daa64125703b22c3d009462bcae0b630eaa16ad5b934502c4917233",
    "type": "file",
    "size": 248,
    "created": "2026-12-05T09:59:13.648Z",
    "modified": "2026-11-24T08:08:04.000Z",
    "sha1": "62c71e58dec1acddf0b2869b594cfa00386cbfd6",
    "sha256": "286d8c291daa64125703b22c3d009462bcae0b630eaa16ad5b934502c4917233",
    "md5": "10df7bfc28e9cc6bc07007accce31634",
    "props": {
      "sha256": [
        "286d8c291daa64125703b22c3d009462bcae0b630eaa16ad5b934502c4917233"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__baf735565da822d72297b83519c6ea4bb2f0152dde02e7df39553abc92c5df41",
    "type": "file",
    "size": 1005,
    "created": "2026-12-05T12:18:13.743Z",
    "modified": "2026-12-05T11:52:30.000Z",
    "sha1": "90a1351a4286f29f244471126a869436d4c094c9",
    "sha256": "baf735565da822d72297b83519c6ea4bb2f0152dde02e7df39553abc92c5df41",
    "md5": "7e08daf340749ddf5accb0e7ada0ea69",
    "props": {
      "sha256": [
        "baf735565da822d72297b83519c6ea4bb2f0152dde02e7df39553abc92c5df41"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/manifest.json",
    "type": "file",
    "size": 1811,
    "created": "2026-12-05T15:50:08.182Z",
    "modified": "2026-12-05T15:50:08.182Z",
    "sha1": "1afe1f40f41f0fc6ff9b4abf444721d5aed6d0d7",
    "sha256": "982907b2936facd1f80aacc0b3e8cb2abd9bd50808682afb80c4b53939e9169d",
    "md5": "9d6fdaa74393f28eeb1f9c8e246d6adc",
    "props": {
      "artifactory.content-type": [
        "application/vnd.oci.image.manifest.v1+json"
      ],
      "docker.architecture": [
        "amd64"
      ],
      "docker.config.media.type": [
        "application/vnd.oci.image.config.v1+json"
      ],
      "docker.manifest": [
        "0.1.0"
      ],
      "docker.manifest.digest": [
        "sha256:982907b2936facd1f80aacc0b3e8cb2abd9bd50808682afb80c4b53939e9169d"
      ],
      "docker.manifest.type": [
        "application/vnd.oci.image.manifest.v1+json"
      ],
      "docker.os": [
        "linux"
      ],
      "docker.repoName": [
        "pipeline-lab"
      ],
      "oci.artifact.type": [
        "application/vnd.oci.image.config.v1+json"
      ],
      "sha256": [
        "982907b2936facd1f80aacc0b3e8cb2abd9bd50808682afb80c4b53939e9169d"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__e3e428093f5e80791498526d73a46eabf0e69575dc10897cf47aa99120e41712",
    "type": "file",
    "size": 12122319,
    "created": "2026-12-05T09:59:16.966Z",
    "modified": "2026-11-24T08:08:03.000Z",
    "sha1": "e059c3ea40b45e1afd043ae67fe07da89b656159",
    "sha256": "e3e428093f5e80791498526d73a46eabf0e69575dc10897cf47aa99120e41712",
    "md5": "b3fc8645467f0a718736225cd800cf2e",
    "props": {
      "sha256": [
        "e3e428093f5e80791498526d73a46eabf0e69575dc10897cf47aa99120e41712"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__30cf67d7101c07c55eef20970bc403fbde5f8600c2c4c38b4881a2da4fffb0b6",
    "type": "file",
    "size": 1290225,
    "created": "2026-12-05T09:59:13.699Z",
    "modified": "2026-11-24T08:08:03.000Z",
    "sha1": "73d9c406974c23ede84e01a0428a93da84cd7e4b",
    "sha256": "30cf67d7101c07c55eef20970bc403fbde5f8600c2c4c38b4881a2da4fffb0b6",
    "md5": "63d0522244df869811c532590c21d09e",
    "props": {
      "sha256": [
        "30cf67d7101c07c55eef20970bc403fbde5f8600c2c4c38b4881a2da4fffb0b6"
      ]
    }
  }
]
```

![promotion](image2.png)
### 2. Обновлённый файл Compose

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.0
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

### 3. Чем promotion отличается от прямого push в release

Promotion добавляет этап проверки в staging. После проверки в release
копируется тот же образ без повторной сборки