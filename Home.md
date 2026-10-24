# База знаний Mihomo for MikroTik

Добро пожаловать в официальную документацию проекта **`wiktorbgu/mihomo-mikrotik`** — оптимизированного прокси-контейнера для MikroTik RouterOS v7.

Документация разбита на тематические разделы, чтобы вы могли легко найти ответ на конкретный вопрос.

---

## 📑 Разделы документации

### 1. [⚡ Быстрый старт](Quick-Start)
Подготовка роутера (device-mode container), создание Bridge и VETH интерфейсов, базовый запуск контейнера за 5 минут.

### 2. [🏷️ Провайдеры, подписки и HTTP-заголовки](Providers-and-Headers)
- Подключение серверов (`SRV1`, `SRV2`) и подписок (`SUB1`, `SUB2`).
- Кастомные HTTP-хедеры (`PROVIDER_HEADER`, `PROVIDER_HEADER_<NAME>`).
- Умный `x-hwid` для Happ, RemnaWave, INCY.
- Фильтры узлов (`PROVIDER_FILTER`, `PROVIDER_EXCLUDE_FILTER`, `PROVIDER_EXCLUDE_TYPE`).
- Индивидуальные настройки узлов (UDP, TFO, пропуск SSL, префиксы/суффиксы).
- Настройка параметров Health Check.

### 3. [🛡️ WireGuard и AmneziaWG (AWG 1.5 - 3.1)](WireGuard-and-AmneziaWG)
- Монтирование каталога с конфигами `*.conf`.
- Поддержка параметров AmneziaWG 3.0 и 3.1 (`HeaderProtectionKey`, `ContentPaddingAddition`, `RandomTrailers`, `DisableCookies`).
- Важнейшее требование к окончаниям строк (LF vs CRLF).

### 4. [🌐 Маршрутизация трафика в MikroTik](MikroTik-Routing)
- Прозрачный шлюз (Policy Routing: Routing Table + Mangle / Routing Rule).
- Обязательный обход FastTrack для маркированных пакетов.
- Использование смешанного порта Mixed Proxy (`1080`).
- DNS и перехват Fake-IP.

### 5. [🖥️ Веб-панель управления (Dashboard)](Web-UI)
- Настройка и автозагрузка Zashboard (включая облегченную версию `dist-cdn-fonts.zip` 1.4 МБ).
- Альтернативная панель Yacd.
- Защита контроллера паролем (`UI_SECRET`).
- Описание групп `SELECTOR`, `AUTO`, `FALLBACK`, `LOADBALANCE` и блокировки `QUIC UDP 443`.

### 6. [🧩 Шаблоны конфигураций и скрипты](Templates-and-Scripts)
- Монтирование каталога `/etc/mihomo`.
- Использование пользовательских шаблонов YAML (`CONFIG="custom.yaml"`).
- Автозапуск bash-скриптов в `/user_sh/`.
- Multi-VETH и цепочки контейнеров.

### 7. [📋 Полный справочник переменных окружения (ENV)](ENV-Reference)
Сводная таблица всех поддерживаемых переменных окружения с их значениями по умолчанию и описанием.

### 8. [🛠️ Диагностика и решение проблем](Troubleshooting)
- Просмотр логов контейнера в MikroTik.
- Ошибки парсинга конфигурации (`could not find expected ':'`).
- Проверка DNS, сетевой доступности и нехватки оперативной памяти.

---

### 💬 Сообщество
Если у вас возникли вопросы или предложения — присоединяйтесь к нашему Telegram-сообществу:  
👉 **[@it_network_people](https://t.me/it_network_people)**
