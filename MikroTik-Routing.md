# 🌐 Маршрутизация в MikroTik RouterOS

После запуска контейнера трафик клиентов локальной сети необходимо направить в Mihomo (`192.168.254.3`). Существует два основных способа: **Прозрачный шлюз (Policy Routing)** и **Mixed Proxy**.

---

## Способ 1. Прозрачный шлюз (Policy Routing) — Рекомендуется

Все устройства или выбранные адреса локальной сети прозрачно выходят в интернет через прокси без каких-либо настроек на самих клиентах.

### Шаг 1. Создаем таблицу маршрутизации и шлюз
```routeros
# Создаем отдельную таблицу маршрутизации
/routing/table add name=to_mihomo fib

# Маршрут по умолчанию через IP-адрес контейнера
/ip/route add dst-address=0.0.0.0/0 gateway=192.168.254.3 routing-table=to_mihomo
```

---

### Шаг 2. Заворачиваем клиентов

#### Вариант А: Завернуть ВСЮ подсеть целиком (через Routing Rule)
Это самый производительный способ без нагрузки на CPU от Mangle:
```routeros
/routing/rule add src-address=192.168.88.0/24 table=to_mihomo action=lookup
```

#### Вариант Б: Выборочно по списку адресов (через Mangle)
Если прокси нужен только определенным устройствам или сайтам:
```routeros
# Создаем список IP-адресов устройств, которым нужен прокси
/ip/firewall/address-list add list=PROXY_CLIENTS address=192.168.88.50
/ip/firewall/address-list add list=PROXY_CLIENTS address=192.168.88.100

# Маркируем маршрут в prerouting
/ip/firewall/mangle add \
    chain=prerouting \
    src-address-list=PROXY_CLIENTS \
    dst-address-type=!local \
    action=mark-routing \
    new-routing-mark=to_mihomo \
    passthrough=yes
```

---

### Шаг 3. ⚠️ КРИТИЧЕСКИ ВАЖНО: Обход FastTrack

Если на вашем роутере активно стандартное правило FastTrack, маркированные пакеты пойдут **в обход таблицы маршрутизации** напрямую через WAN!

Чтобы этого не происходило, исключите маркированный трафик из FastTrack:

```routeros
# Находим стандартное правило FastTrack и ограничиваем его только пакетами без метки
/ip/firewall/filter set [find action=fasttrack-connection] connection-mark=no-mark
```

---

## Способ 2. Mixed Proxy (SOCKS5 / HTTP на порту 1080)

Контейнер по умолчанию поднимает смешанный порт **1080** (`MIXED_PORT=1080`), который одновременно принимает как SOCKS5, так и HTTP/HTTPS трафик.

- **IP прокси:** `192.168.254.3`
- **Порт:** `1080`
- **Авторизация:** отсутствует (по умолчанию доступ открыт из локальной сети).

Этот адрес можно указать напрямую:
- В настройках Telegram (Настройки → Продвинутые → Тип подключения → SOCKS5).
- В браузере (расширения Proxy SwitchyOmega / FoxyProxy).
- В настройках системы или консольных утилитах (`export http_proxy=http://192.168.254.3:1080`).

---

## 3. Перехват DNS (Fake-IP)

В контейнере по умолчанию включен DNS-сервер на порту `53` с режимом **Fake-IP** (`198.18.0.0/15`).

Чтобы роутер отдавал адрес Mihomo клиентам по DHCP:
```routeros
# Задаем DNS контейнера в настройках DHCP-сервера
/ip/dhcp-server/network set [find] dns-server=192.168.254.3
```

Либо перенаправляем все исходящие DNS-запросы клиентов на контейнер через NAT:
```routeros
/ip/firewall/nat add \
    chain=dstnat \
    protocol=udp \
    dst-port=53 \
    src-address=!192.168.254.3 \
    action=dst-nat \
    to-addresses=192.168.254.3 \
    to-ports=53
```
