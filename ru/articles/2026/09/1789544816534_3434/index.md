---
# -------------------------------------------------------------------------------------------------------------------- #
# GENERAL
# -------------------------------------------------------------------------------------------------------------------- #

title: 'ClickHouse: Установка и настройка'
description: ''
icon: 'far fa-file-lines'
categories:
  - 'linux'
  - 'terminal'
  - 'inDev'
tags:
  - 'debian'
  - 'apt'
  - 'clickhouse'
  - 'database'
authors:
  - 'KaiKimera'
sources:
  - 'https://clickhouse.com/docs/get-started/setup/self-managed/debian-ubuntu'
license: 'CC-BY-SA-4.0'
complexity: '0'
toc: 1
comments: 1

# -------------------------------------------------------------------------------------------------------------------- #
# DATE
# -------------------------------------------------------------------------------------------------------------------- #

date: '2026-09-16T10:46:59+03:00'
publishDate: '2026-09-16T10:46:59+03:00'
lastMod: '2026-09-16T10:46:59+03:00'

# -------------------------------------------------------------------------------------------------------------------- #
# META
# -------------------------------------------------------------------------------------------------------------------- #

type: 'articles'
hash: '8385e0b901e209279a3efa7df4e6eb621f7af3b3'
uuid: '8385e0b9-01e2-5927-ba3e-fa7df4e6eb62'
slug: '8385e0b9-01e2-5927-ba3e-fa7df4e6eb62'

draft: 0
---

Инструкция по установке и настройке {{< tag "ClickHouse" >}}.

<!--more-->

## Репозиторий

- Скачать и установить ключ репозитория:

```bash
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' | gpg --dearmor -o '/etc/apt/keyrings/clickhouse.gpg'
```

- Создать файл репозитория `/etc/apt/sources.list.d/clickhouse.sources`:

```bash
. '/etc/os-release' && echo -e "X-Repolib-Name: ClickHouse\nTypes: deb\nURIs: https://packages.clickhouse.com/deb\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/clickhouse.gpg\n" | tee '/etc/apt/sources.list.d/clickhouse.sources' > '/dev/null'
```

## Установка

```bash
apt update && apt install --yes clickhouse-server clickhouse-client
```

{{< alert "tip" >}}

Для установки конкретной версии, например, `26.9.*`, необходимо выполнить следующие шаги:

- Скачать файл предпочтений в `/etc/apt/preferences.d/`:

```bash
f=('clickhouse'); d='/etc/apt/preferences.d'; s='https://libsys.ru/ru/2026/09/8385e0b9-01e2-5927-ba3e-fa7df4e6eb62'; for i in "${f[@]}"; do curl --retry 10 --retry-all-errors -fsSLo "${d}/${i}.pref" "${s}/${i}.pref"; done
```

- Установить пакеты ClickHouse версии `26.9.*`:

```bash
apt update && apt install --yes clickhouse-server clickhouse-client
```

{{< / alert >}}

- Скачать файлы конфигурации:

```bash
f=('config.d/local.xml' 'config.d/paths.xml' 'users.d/async.xml'); d="/etc/clickhouse-server"; s='https://libsys.ru/ru/2026/09/8385e0b9-01e2-5927-ba3e-fa7df4e6eb62'; for i in "${f[@]}"; do curl --retry 10 --retry-all-errors -fsSLo "${d}/${i}" "${s}/${i##*/}"; done
```
