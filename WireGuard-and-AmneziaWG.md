# 🛡️ WireGuard и AmneziaWG (AWG 1.5 - 3.1)

Контейнер оснащен встроенным парсером конфигурационных файлов WireGuard и AmneziaWG. Все файлы `*.conf`, помещенные в примонтированный каталог, автоматически конвертируются в нативные прокси-узлы Mihomo и объединяются в отдельного провайдера **`AWG`**.

---

## 1. Настройка монтирования в MikroTik

1. Создайте каталог для файлов на внешнем носителе (например, `/usb1/docker_configs/mihomo_mikrotik/awg`).
2. Добавьте монтирование в RouterOS:
```routeros
/container/mounts add dst=/etc/mihomo/awg name=MIHOMO_AWG src=/usb1/docker_configs/mihomo_mikrotik/awg
```
3. При создании контейнера укажите список монтирования:
```routeros
/container add ... mountlists=MIHOMO_AWG
```
*(Если контейнер уже создан, пересоздайте его с параметром `mountlists`)*.

---

## 2. Поддерживаемые параметры AmneziaWG

Парсер поддерживает как классические параметры WireGuard, так и все версии расширений AmneziaWG:

### Базовые параметры WireGuard:
`PrivateKey`, `Address`, `DNS`, `MTU`, `PersistentKeepalive`, `PublicKey`, `PresharedKey`, `Endpoint`, `AllowedIPs`, `Reserved`.

### AmneziaWG v1.5 / v2.0:
- `Jc`, `Jmin`, `Jmax` — мусорные пакеты (Junk).
- `S1`, `S2`, `S3`, `S4` — размеры заголовков.
- `H1`, `H2`, `H3`, `H4` — сигнатуры заголовков.
- `I1`, `I2`, `I3`, `I4`, `I5` — пользовательские payload (в формате `<hex>`).

### AmneziaWG v3.0:
- `HeaderProtectionKey` — ключ защиты заголовков (требует `S1-S4 >= 12`).
- `ContentPaddingAddition` — дополнительный паддинг контента.
- `RekeyAfterTime`, `RekeyTimeout`, `RejectAfterTime`.
- `KeepaliveTimeout`, `MaxHandshakeAttempts`.

### AmneziaWG v3.1:
- `RandomTrailers` (`true` / `false`).
- `DisableCookies` (`true` / `false`).

---

## 3. ⚠️ Критически важное требование: окончания строк LF

> 🔴 **ВНИМАНИЕ!**  
> Файлы конфигурации `*.conf` **обязаны иметь окончания строк LF (Unix)**!  
> Если файл был сохранен в Windows (Notepad) с окончаниями **CRLF (`\r\n`)**, скрипт парсера не сможет корректно обработать переменные, и прокси не поднимутся.

### Как проверить и исправить:
- **В Notepad++**: в правом нижнем углу дважды кликните на `Windows (CRLF)` и выберите `Unix (LF)`, затем сохраните файл.
- **В VS Code**: в статус-баре справа внизу переключите `CRLF` на `LF`.
- **В Linux / macOS терминале**:
  ```bash
  dos2unix my_tunnel.conf
  ```

---

## 4. Как узлы отображаются в Mihomo

- Имя узла формируется из имени файла (например, файл `finland.conf` создаст узел `"finland"`).
- Все узлы попадают в провайдер `AWG` и автоматически добавляются во все основные группы: `SELECTOR`, `AUTO`, `FALLBACK`, `MANUAL`, `LOADBALANCE`.
