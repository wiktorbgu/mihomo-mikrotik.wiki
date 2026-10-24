# 🏷️ Провайдеры, подписки и HTTP-заголовки

Контейнер умеет автоматически формировать блок `proxy-providers` в конфигурации Mihomo на основе переданных переменных окружения.

---

## 1. Добавление серверов (`SRV`) и подписок (`SUB`)

- **Прямые ссылки (`SRV1`, `SRV2`...)**:  
  Принимают любые протоколы, поддерживаемые Mihomo (`vless://`, `vmess://`, `ss://`, `trojan://`, `hysteria2://`, `tuic://`).
  > 💡 *Примечание*: Если в переменную `SRV` передать HTTP/HTTPS-ссылку, скрипт автоматически определит её как подписку.
- **Подписки (`SUB1`, `SUB2`...)**:  
  Принимают ссылки на конфигурации или списки узлов (Base64 / Clash YAML).

```routeros
/container/envs add list=MIHOMO key=SRV1 value="vless://..."
/container/envs add list=MIHOMO key=SUB1 value="https://my-provider.com/sub/token"
```

---

## 2. Кастомные HTTP-заголовки (`PROVIDER_HEADER`)

Многие панели (Happ, RemnaWave, INCY) требуют передачи определенных заголовков (`User-Agent`, `x-hwid`, `x-device-os`), иначе возвращают ошибку `422` или пустой ответ.

### Переменные:
- **`PROVIDER_HEADER`** — применяется глобально ко **всем** подпискам.
- **`PROVIDER_HEADER_<NAME>`** — применяется точечно к указанному провайдеру (например, `PROVIDER_HEADER_SUB1`).

### Правила синтаксиса:
- Разделитель между заголовками: символ пайп `|` (или решётка `#`).
- Разделитель пары имя/значение: `=` или двоеточие `:`.
- Пробелы вокруг разделителей удаляются автоматически.

### Примеры настройки:

```routeros
# Точечно для подписки SUB1 со всеми параметрами устройства:
/container/envs add list=MIHOMO key=PROVIDER_HEADER_SUB1 value="user-agent: Happ/3.22.1 | x-hwid: ABC-12345 | x-device-os: iOS"

# Сменить User-Agent для всех подписок сразу:
/container/envs add list=MIHOMO key=PROVIDER_HEADER value="User-Agent=clash.meta"
```

### 💡 Умный `x-hwid`
1. По умолчанию контейнер генерирует уникальный аппаратный UUID и всегда отправляет его в заголовке `x-hwid`.
2. Если в `PROVIDER_HEADER` вы **явно передали свой `x-hwid`** (например, скопированный со смартфона), контейнер не будет дублировать дефолтный, а подставит переданный вами.
3. Это позволяет использовать одну подписку с лимитом на 1 устройство одновременно на телефоне и роутере.

---

## 3. Фильтрация узлов и интервал обновления

Все параметры поддерживают как глобальное значение, так и точечное с суффиксом `_<NAME>`:

```routeros
# Оставлять только узлы Нидерландов и Германии
/container/envs add list=MIHOMO key=PROVIDER_FILTER_SUB1 value="NL|DE|Germany|Netherlands"

# Исключить российские узлы (эмодзи флагов вставляются только через WinBox 4)
/container/envs add list=MIHOMO key=PROVIDER_EXCLUDE_FILTER value="(?i)🇷🇺|RU"

# Исключить определенные протоколы из подписки
/container/envs add list=MIHOMO key=PROVIDER_EXCLUDE_TYPE_SUB1 value="hysteria2|vmess|ss"

# Задать интервал обновления подписки в секундах (по умолчанию 3600)
/container/envs add list=MIHOMO key=PROVIDER_INTERVAL_SUB1 value="7200"
```

---

## 4. Индивидуальные переопределения (Override)

Позволяют на лету изменять свойства узлов, полученных из подписки. Задаются **строго с суффиксом провайдера**:

| Переменная | Значение | Описание |
| :--- | :--- | :--- |
| `PROVIDER_UDP_<NAME>` | `true` / `false` | Принудительно включить/отключить UDP для всех узлов провайдера. |
| `PROVIDER_SKIP_CERT_VERIFY_<NAME>` | `true` / `false` | Отключить проверку SSL-сертификатов узлов. |
| `PROVIDER_TFO_<NAME>` | `true` / `false` | Включить TCP Fast Open. |
| `PROVIDER_MPTCP_<NAME>` | `true` / `false` | Включить MultiPath TCP. |
| `PROVIDER_DIALER_PROXY_<NAME>` | `"ProxyName"` | Пустить трафик провайдера через другой прокси или группу. |
| `PROVIDER_ADDITIONAL_PREFIX_<NAME>` | `"[MySub] "` | Добавить префикс ко всем именам узлов в селекторе. |
| `PROVIDER_ADDITIONAL_SUFFIX_<NAME>` | `" [NL]"` | Добавить суффикс ко всем именам узлов в селекторе. |

Пример в RouterOS:
```routeros
/container/envs add list=MIHOMO key=PROVIDER_UDP_SUB1 value="true"
/container/envs add list=MIHOMO key=PROVIDER_SKIP_CERT_VERIFY_SUB1 value="true"
/container/envs add list=MIHOMO key=PROVIDER_ADDITIONAL_PREFIX_SUB1 value="[FAST] "
```

---

## 5. Проверка доступности (Health Check)

Управляет автоматическим тестированием узлов на жизнеспособность. Работает как глобально, так и точечно с суффиксом `_<NAME>`:

| Переменная | По умолчанию | Описание |
| :--- | :--- | :--- |
| `HEALTH_CHECK_ENABLE` | `true` | Включение/выключение тестирования. |
| `HEALTH_CHECK_URL` | `https://www.gstatic.com/generate_204` | Тестовый URL для проверки задержки. |
| `HEALTH_CHECK_INTERVAL`| `300` | Интервал проверки в секундах. |
| `HEALTH_CHECK_TIMEOUT` | `5000` | Таймаут проверки в миллисекундах. |
| `HEALTH_CHECK_LAZY` | `true` | Тестировать только тогда, когда группа используется. |
| `HEALTH_CHECK_EXPECTED_STATUS` | `204` | Ожидаемый код HTTP ответа. |

Пример переопределения для подписки `SUB2`:
```routeros
/container/envs add list=MIHOMO key=HEALTH_CHECK_INTERVAL_SUB2 value="120"
/container/envs add list=MIHOMO key=HEALTH_CHECK_URL_SUB2 value="https://cp.cloudflare.com/generate_204"
```
