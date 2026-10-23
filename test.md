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