# ⚡ Быстрый старт

В этой инструкции описан базовый запуск контейнера **Mihomo** на MikroTik RouterOS v7 от включения контейнеров до первого выхода в интернет.

---

## 1. Включение режима контейнеров (device-mode)

Перед началом убедитесь, что на роутере установлен пакет `container` и включен соответствующий режим:

```routeros
/system/device-mode/print
```

Если `container=no`, включите его:
```routeros
/system/device-mode/update mode=advanced container=yes
```

> ⚠️ **Важно**: RouterOS потребует подтверждения. В течение 5 минут необходимо либо отключить/включить питание роутера, либо кратковременно нажать любую физическую кнопку на корпусе (Mode / Reset).

---

## 2. Настройка сети в RouterOS

Создаем выделенный Bridge, виртуальный интерфейс VETH и правило маскарада для доступа контейнера в сеть:

```routeros
# 1. Создаем bridge для контейнеров
/interface/bridge add name=Bridge-Docker port-cost-mode=short

# 2. Назначаем IP-адрес шлюза (роутера) в подсети контейнеров
/ip/address add address=192.168.254.1/24 interface=Bridge-Docker network=192.168.254.0

# 3. Создаем VETH интерфейс для контейнера
/interface/veth add name=MIHOMO address=192.168.254.3/24 gateway=192.168.254.1

# 4. Добавляем VETH в bridge
/interface/bridge/port add bridge=Bridge-Docker interface=MIHOMO

# 5. Разрешаем NAT для подсети контейнера (выход в интернет)
/ip/firewall/nat add chain=srcnat src-address=192.168.254.0/24 out-interface-list=WAN action=masquerade
```

---

## 3. Переменные окружения (ENV)

Задайте конфигурацию через переменные списка `MIHOMO`. Можно указать один или несколько серверов (`SRV1`, `SRV2`...) и подписок (`SUB1`, `SUB2`...):

```routeros
# Прямая ссылка (VLESS / VMess / Shadowsocks / Trojan / Hysteria2 / TUIC)
/container/envs add list=MIHOMO key=SRV1 value="vless://uuid@server.com:443?security=reality&sni=example.com&fp=chrome&pbk=xxxx&sid=yyyy&type=tcp#MyNode"

# HTTP/HTTPS ссылка на подписку
/container/envs add list=MIHOMO key=SUB1 value="https://my-sub.com/api/v1/client/subscribe?token=xxxx"

# Ссылка на веб-интерфейс Zashboard (легкая версия со шрифтами из CDN, 1.4 МБ)
/container/envs add list=MIHOMO key=EXTERNAL_UI_URL value="https://github.com/Zephyruso/zashboard/releases/latest/download/dist-cdn-fonts.zip"

# Уровень логирования
/container/envs add list=MIHOMO key=LOG_LEVEL value="error"
```

---

## 4. Загрузка и старт контейнера

```routeros
/container add \
    remote-image=registry-1.docker.io/wiktorbgu/mihomo-mikrotik \
    interface=MIHOMO \
    envlists=MIHOMO \
    root-dir=/usb1/docker/mihomo-mikrotik \
    dns=1.1.1.1,8.8.8.8 \
    logging=yes
```

> 💾 **Внимание к накопителю**: Путь `root-dir` обязательно должен указывать на внешний накопитель (например, `/usb1/docker/...` или `/disk1/docker/...`). Не используйте системную флеш-память роутеров на 16 или 128 МБ!

После завершения загрузки (`status=stopped`) запустите контейнер:
```routeros
/container start [find interface=MIHOMO]
```

---

## 5. Проверка работы

1. Откройте в браузере веб-интерфейс:  
   👉 **[http://192.168.254.3:9090/ui/](http://192.168.254.3:9090/ui/#/setup?hostname=192.168.254.3&port=9090&secret=)**
2. Проверьте статус узлов, протестируйте задержку (Ping).
3. Настройте заворот трафика на роутере: см. раздел **[🌐 Маршрутизация в RouterOS](MikroTik-Routing)**.
