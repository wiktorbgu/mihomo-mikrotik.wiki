# Mihomo for MikroTik RouterOS

<p align="center">
  <img src="https://raw.githubusercontent.com/MetaCubeX/mihomo/Meta/docs/logo.png" width="120" alt="Mihomo Logo">
</p>

<p align="center">
  <strong>Высокопроизводительный, многопротокольный прокси-клиент Mihomo (Clash Meta) в Docker-контейнере, специально оптимизированный для MikroTik RouterOS v7.</strong>
</p>

<p align="center">
  <a href="https://hub.docker.com/r/wiktorbgu/mihomo-mikrotik"><img src="https://img.shields.io/docker/pulls/wiktorbgu/mihomo-mikrotik?style=flat-square&logo=docker&logoColor=white" alt="Docker Pulls"></a>
  <a href="https://hub.docker.com/r/wiktorbgu/mihomo-mikrotik"><img src="https://img.shields.io/docker/stars/wiktorbgu/mihomo-mikrotik?style=flat-square&logo=docker&logoColor=white" alt="Docker Stars"></a>
  <a href="https://github.com/wiktorbgu/mihomo-mikrotik"><img src="https://img.shields.io/github/stars/wiktorbgu/mihomo-mikrotik?style=flat-square&logo=github" alt="GitHub Stars"></a>
  <a href="https://t.me/it_network_people"><img src="https://img.shields.io/badge/Telegram-Чат%20сообщества-blue?style=flat-square&logo=telegram" alt="Telegram Chat"></a>
  <a href="https://telegra.ph/Youre-making-the-world-a-better-place-11-24"><img src="https://img.shields.io/badge/Donate-Поддержать%20автора-red?style=flat-square&logo=heart" alt="Donate"></a>
</p>

---

## 🚀 Ключевые возможности

- **Готов к работе «из коробки» на MikroTik**: Полная интеграция с RouterOS v7 (`arm64`, `armv7`, `amd64`, `armv5`).
- **Автоматическая настройка TPROXY / TUN**: Автоматически выбирает TPROXY на `nftables` или переключается на TUN при отсутствии модулей ядра (совместимо со всеми версиями ROS, включая 7.22+).
- **Собственная пропатченная сборка Mihomo**:
  - Устойчивость к сбоям: не падает при наличии битых узлов в публичных подписках (пропускает их с предупреждением в лог).
  - Патч TLS Reality (minClientVer).
  - Поддержка постквантового шифрования TLS (PR #3326 X25519MLKEM768).
  - Сетевой стек GVisor.
- **Поддержка WireGuard и AmneziaWG (AWG 1.5, 2.0, 3.0, 3.1)**: Достаточно положить `.conf` файлы в папку монтирования — контейнер сам распарсит и подключит их к селектору!
- **Конфигурация через переменные окружения (ENV)**: Никакой ручной правки YAML для базового использования — просто передайте ссылки `SRV1` или подписки `SUB1`.
- **Встроенные веб-панели управления**: Поддержка Zashboard (включая облегчённую CDN-версию 1.4 МБ для устройств с малым объемом памяти) и Yacd.
- **Mixed Proxy**: Порт `1080` (одновременно SOCKS5 и HTTP/HTTPS).
- **DNS Fake-IP**: Встроенный быстрый DNS-сервер на порту `53` (`198.18.0.0/15`).
- **Multi-VETH / Multi-WAN**: Поддержка нескольких интерфейсов VETH с автоматической табличной маршрутизацией (policy routing) и возможностью цепочек контейнеров.
- **Гибкая кастомизация**: Поддержка пользовательских шаблонов YAML и hook-скриптов в `/user_sh/`.

---

## 📦 Поддерживаемые архитектуры

| Архитектура | Базовый образ | Примеры устройств MikroTik |
| :--- | :--- | :--- |
| **linux/arm64** | Alpine (ip-nf-tables) | RB5009, CCR2004, hAP ax², hAP ax³, Chateau 5G ax |
| **linux/arm/v7** | Alpine (ip-nf-tables) | hAP ac³, RB4011, Chateau LTE, L009UiGS |
| **linux/amd64** | Alpine (ip-nf-tables) | Cloud Hosted Router (CHR), x86 серверы |
| **linux/arm/v5** | Debian Trixie (iptables-legacy) | Устройства на legacy ARMv5 |

---

## ⚡ Быстрый старт (Настройка MikroTik за 5 минут)

### Шаг 1. Сетевая инфраструктура в RouterOS

Создаем выделенный мост для контейнеров и виртуальный интерфейс (VETH):

```routeros
# 1. Создаем bridge для контейнеров
/interface/bridge add name=Bridge-Docker port-cost-mode=short

# 2. Назначаем IP-адрес шлюза для контейнеров
/ip/address add address=192.168.254.1/24 interface=Bridge-Docker network=192.168.254.0

# 3. Создаем VETH для Mihomo
/interface/veth add name=MIHOMO address=192.168.254.3/24 gateway=192.168.254.1

# 4. Добавляем VETH в bridge
/interface/bridge/port add bridge=Bridge-Docker interface=MIHOMO

# 5. Разрешаем NAT для выхода контейнера в интернет через WAN (если еще не настроен общий маскарад)
/ip/firewall/nat add chain=srcnat src-address=192.168.254.0/24 out-interface-list=WAN action=masquerade
```

---

### Шаг 2. Настройка переменных окружения (ENV)

Задайте ваши ссылки на серверы или подписки. Можно указать любое количество серверов (`SRV1`, `SRV2`...) и подписок (`SUB1`, `SUB2`...):

```routeros
# Добавляем прокси по прямой ссылке (VLESS, VMess, SS, Trojan, Hysteria2, TUIC и др.)
/container/envs add list=MIHOMO key=SRV1 value="vless://uuid@server:443?security=reality&sni=example.com&fp=chrome&pbk=xxx&sid=yyy&type=tcp#MyServer"

# Добавляем подписку (контейнер сам заберет узлы и будет обновлять их)
/container/envs add list=MIHOMO key=SUB1 value="https://my-sub-provider.com/api/v1/client/subscribe?token=xxxx"

# Включаем современный удобный веб-интерфейс Zashboard
/container/envs add list=MIHOMO key=EXTERNAL_UI_URL value="https://github.com/Zephyruso/zashboard/releases/latest/download/dist.zip"

# Уровень логирования (info / warn / error)
/container/envs add list=MIHOMO key=LOG_LEVEL value="error"
```

> 💡 **Совет для роутеров с малым объемом flash-памяти**:  
> Вместо стандартного UI используйте ультралегкую версию Zashboard со шрифтами из CDN (всего 1.4 МБ):  
> `/container/envs add list=MIHOMO key=EXTERNAL_UI_URL value="https://github.com/Zephyruso/zashboard/releases/latest/download/dist-cdn-fonts.zip"`

---

### Шаг 3. Запуск контейнера

```routeros
# Загрузка и создание контейнера
/container add \
    remote-image=registry-1.docker.io/wiktorbgu/mihomo-mikrotik \
    interface=MIHOMO \
    envlists=MIHOMO \
    root-dir=/usb1/docker/mihomo-mikrotik \
    dns=1.1.1.1,8.8.8.8 \
    logging=yes

# Запуск
/container start [find interface=MIHOMO]
```

> 📌 **Примечание**: Путь `root-dir` укажите на ваш внешний накопитель (например, `/usb1/docker/...` или `/disk1/docker/...`). Не сохраняйте контейнеры во встроенную память роутеров объемом 16/128 МБ!

---

### Шаг 4. Доступ к панели управления (Web UI)

После запуска перейдите в браузере по адресу:  
👉 **[http://192.168.254.3:9090/ui/](http://192.168.254.3:9090/ui/#/setup?hostname=192.168.254.3&port=9090&secret=)**

В интерфейсе вы можете:
- Переключать режим выбора серверов в группе **SELECTOR**:
  - `AUTO` — автоматический выбор лучшего узла с минимальной задержкой (url-test).
  - `FALLBACK` — переключение на резервный узел при недоступности основного.
  - `MANUAL` — ручной выбор конкретного сервера из ваших подписок.
  - `LOADBALANCE` — балансировка нагрузки по узлам.
  - `DIRECT` — прямой доступ без прокси.
- Просматривать задержки (Ping), статистику трафика и активные соединения.
- Управлять блокировкой QUIC (порт UDP 443).

---

## 🌐 Маршрутизация трафика на MikroTik

Есть два основных способа пустить трафик клиентов через Mihomo.

### Способ 1. Прозрачный шлюз (Transparent Gateway / Policy Routing) — Рекомендуется

Все устройства из вашей домашней сети (или выбранного списка адресов) автоматически идут через прокси без настроек на самих клиентах.

```routeros
# 1. Создаем отдельную таблицу маршрутизации
/routing/table add name=to_mihomo fib

# 2. Добавляем маршрут по умолчанию через контейнер
/ip/route add dst-address=0.0.0.0/0 gateway=192.168.254.3 routing-table=to_mihomo

# 3. Вариант А: Перенаправляем всю подсеть (через Routing Rule)
/routing/rule add src-address=192.168.88.0/24 table=to_mihomo action=lookup

# ИЛИ Вариант Б: Выборочная маршрутизация по спискам адресов (через Mangle)
/ip/firewall/address-list add list=PROXY_USERS address=192.168.88.100
/ip/firewall/mangle add chain=prerouting src-address-list=PROXY_USERS dst-address-type=!local action=mark-routing new-routing-mark=to_mihomo passthrough=yes

# ⚠️ ВАЖНО: Если у вас включен FastTrack, исключите маркированный трафик, иначе он пойдет в обход таблицы!
/ip/firewall/filter set [find action=fasttrack-connection] connection-mark=no-mark
```

---

### Способ 2. Mixed Proxy (SOCKS5 / HTTP на порту 1080)

Контейнер по умолчанию слушает смешанный порт **1080** (`192.168.254.3:1080`).

Вы можете указать этот прокси в настройках браузера, Telegram, смартфона или настроить системный прокси:
- **Тип**: SOCKS5 или HTTP
- **IP**: `192.168.254.3`
- **Порт**: `1080`

---

## 🛡️ Использование WireGuard / AmneziaWG (AWG 1.5 - 3.1)

Контейнер умеет автоматически парсить конфигурационные файлы AmneziaWG и WireGuard, конвертируя их в нативные прокси-ноды Mihomo.

### Поддерживаемые параметры AmneziaWG:
- **AWG v1.5 / v2.0**: `Jc`, `Jmin`, `Jmax`, `S1-S4`, `H1-H4`, `I1-I5`.
- **AWG v3.0**: `HeaderProtectionKey`, `ContentPaddingAddition`, `RekeyAfterTime`, `RekeyTimeout`, `RejectAfterTime`, `KeepaliveTimeout`, `MaxHandshakeAttempts`.
- **AWG v3.1**: `RandomTrailers`, `DisableCookies`.

### Настройка:

1. Создайте каталог для конфигов на вашем USB-накопителе, например: `/usb1/docker_configs/mihomo_mikrotik/awg`.
2. Создайте монтирование в MikroTik:
```routeros
/container/mounts add dst=/etc/mihomo/awg name=MIHOMO_AWG src=/usb1/docker_configs/mihomo_mikrotik/awg
```
3. Скопируйте ваши файлы конфигураций `*.conf` в этот каталог.
4. Добавьте `mountlists=MIHOMO_AWG` в параметры контейнера при создании.

> ⚠️ **КРИТИЧЕСКИ ВАЖНО ДЛЯ WINDOWS-ПОЛЬЗОВАТЕЛЕЙ**:  
> Файлы `*.conf` **обязаны иметь окончания строк LF (Unix)**.  
> Если файл сохранен с окончаниями строк **CRLF (Windows)**, скрипт внутри контейнера не сможет корректно прочитать значения параметров. В Notepad++ или VS Code переключите режим переноса строк в **LF**.

---

## ⚙️ Тонкая настройка подписок и серверов через ENV

Вы можете индивидуально переопределять свойства любой подписки или сервера, добавляя суффикс `_<NAME>`:

```routeros
# Фильтровать ноды в подписке SUB1 по регулярному выражению (только Нидерланды и Германия)
/container/envs add list=MIHOMO key=PROVIDER_FILTER_SUB1 value="NL|DE|Germany|Netherlands"

# Исключить определенные узлы
/container/envs add list=MIHOMO key=PROVIDER_EXCLUDE_FILTER_SUB1 value="Relay|Traffic"

# Принудительно включить UDP для подписки SUB1
/container/envs add list=MIHOMO key=PROVIDER_UDP_SUB1 value="true"

# Отключить проверку SSL-сертификатов узлов в подписке SUB1
/container/envs add list=MIHOMO key=PROVIDER_SKIP_CERT_VERIFY_SUB1 value="true"

# Задать интервал обновления подписки в секундах (по умолчанию 3600)
/container/envs add list=MIHOMO key=PROVIDER_INTERVAL_SUB1 value="7200"
```

---

## 📋 Таблица переменных окружения (ENV)

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `SRV1`, `SRV2`... | _отсутствует_ | URI-ссылка на прокси-сервер (`vless://`, `ss://`, `trojan://`...) или ссылка на подписку. |
| `SUB1`, `SUB2`... | _отсутствует_ | URL-ссылка на HTTP(S) подписку с узлами. |
| `EXTERNAL_UI_URL` | _отсутствует_ | Ссылка на ZIP-архив с веб-панелью (Zashboard / Yacd). |
| `UI_PORT` | `9090` | Порт внешнего контроллера / веб-интерфейса. |
| `UI_SECRET` | _пусто_ | Секретный токен/пароль для подключения к веб-панели. |
| `MIXED_PORT` | `1080` | Порт смешанного SOCKS5 / HTTP прокси. |
| `LOG_LEVEL` | `error` | Уровень детализации логов: `debug`, `info`, `warn`, `error`, `silent`. |
| `TUN` | `0` | Установите в `1`, чтобы принудительно использовать TUN вместо TPROXY. |
| `IPTABLES` | `0` | Установите в `1`, чтобы принудительно использовать iptables-legacy. |
| `TOLERANCE` | `10` | Допустимая разница задержки (мс) для группы AUTO перед переключением. |
| `LOADBALANCE_STRATEGY`| `consistent-hashing`| Стратегия балансировки (`consistent-hashing`, `round-robin`, `sticky-sessions`). |
| `CONFIG` | `default_config.yaml` | Имя конфигурационного файла / шаблона. |
| `HEALTH_CHECK_URL` | `https://www.gstatic.com/generate_204` | URL для проверки жизнеспособности узлов. |
| `HEALTH_CHECK_INTERVAL`| `300` | Интервал проверки узлов (сек). |
| `PROVIDER_INTERVAL` | `3600` | Базовый интервал автообновления подписок (сек). |
| `DNS_ENABLE` | `true` | Включение встроенного DNS-сервера (порт 53). |
| `DNS_ENHANCED_MODE` | `fake-ip` | Режим работы DNS (`fake-ip` / `redir-host`). |

---

## 📁 Монтирование каталогов и свои шаблоны

Для максимального контроля вы можете смонтировать основной рабочий каталог:

```routeros
/container/mounts add dst=/etc/mihomo name=MIHOMO_ROOT src=/usb1/docker_configs/mihomo_mikrotik
```

Структура каталога `/etc/mihomo`:
```text
/etc/mihomo/
├── awg/            # Сюда кладутся *.conf файлы WireGuard / AmneziaWG
├── template/       # Пользовательские шаблоны конфигурации
│   └── default_config.yaml
├── user_sh/        # Пользовательские *.sh скрипты, исполняемые при старте
└── default_config.yaml  # Итоговый сгенерированный конфиг
```

### 💡 Полезные советы:
1. **Пользовательские скрипты (`user_sh`)**: Все скрипты `*.sh`, помещенные в `/etc/mihomo/user_sh/`, автоматически исполняются через `source` во время запуска контейнера в том же окружении. Это позволяет расширять функционал без пересборки образа.
2. **Шаблоны конфигураций**: Если вам нужны продвинутые правила маршрутизации, разделение по странам, стриминговые сервисы и обход блокировок, воспользуйтесь коллекцией шаблонов:
   - 👉 [Шаблоны конфигураций Mihomo для MikroTik (GitHub)](https://github.com/wiktorbgu/mihomo-templates)
3. **Параметр `cmd`**: В настройках контейнера в MikroTik параметр `cmd` передается напрямую бинарнику `mihomo` (например, `cmd="-h"` для просмотра справки в логах).

---

## 🛠️ Диагностика и устранение неполадок

### 1. Просмотр логов контейнера
```routeros
/log/print follow file=container where topics~"container"
```

### 2. Ошибка парсинга конфигурации: `could not find expected ':'`
- Проверьте, что в переменных `SRV` или `SUB` нет лишних спецсимволов, ломающих синтаксис YAML.
- Проверьте, что файлы `.conf` в папке `awg/` сохранены в формате **LF**, а не CRLF.

### 3. Веб-панель не открывается
- Проверьте, что контейнер успешно запустился (`/container/print`).
- Убедитесь, что порт `9090` не блокируется правилами `/ip firewall filter` на входящем интерфейсе роутера.
- Если задан `UI_SECRET`, обязательно укажите его в поле «Secret» на странице входа.

### 4. Контейнер не может скачать образ или обновить подписки
- Проверьте настройки DNS в MikroTik: `/ip/dns/print`.
- Убедитесь, что настроен NAT/маскарад для подсети `192.168.254.0/24`.

---

## 💬 Сообщество и поддержка

- 💬 **Telegram-чат сообщества**: [@it_network_people](https://t.me/it_network_people) — помощь в настройке, обмен опытом и готовыми конфигурациями.
- 📦 **Docker Hub**: [wiktorbgu/mihomo-mikrotik](https://hub.docker.com/r/wiktorbgu/mihomo-mikrotik)
- 🐙 **GitHub репозиторий**: [wiktorbgu/mihomo-mikrotik](https://github.com/wiktorbgu/mihomo-mikrotik)
- ❤️ **Поддержать автора**: [Ссылка на донат](https://telegra.ph/Youre-making-the-world-a-better-place-11-24)

---
<p align="center">Made with ❤️ for MikroTik enthusiasts</p>
