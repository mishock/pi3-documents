# Aqara Camera E1 (CH-C01E) — синхронизация времени

**Обновлено:** 2026-12-20

## Устройство
- mDNS: `Camera-E1-E147`
- Модель: **CH-C01E**
- MAC: `54:EF:44:5A:E1:47`
- DHCP reservation: **10.0.20.9**
- HAP `:40271`, RTSP `:8554`

## Две проблемы
1. **NTP CN недоступен:** `ntp.aqara.com` → `120.53.71.194:123` UDP не отвечает из гаража.
2. **Пояс OSD:** камера рисует время как **UTC+2**, Москва = **UTC+3** → ровно −1 час на OSD даже при рабочем NTP.

## Фикс
| Компонент | Роль |
|-----------|------|
| chrony `10.0.20.56` | нормальный NTP для LAN |
| `aqara-ntp-skew` `10.0.20.48:123` | NTP **+1 час** только для Aqara |
| dnsmasq на `.56` | `ntp.aqara.com` → `10.0.20.48` |
| TC dnscache | forward DNS `ntp.aqara.com` → dnsmasq `.56` |
| UFW | UDP/TCP 53 и UDP 123 с `10.0.20.0/24` |

Сервис: `systemctl status aqara-ntp-skew`

## Правильный фикс в приложении (предпочтительно)
Aqara Home → **Дом → Настройки дома → Время / часовой пояс** → Москва (не в Profile).
Тогда можно выключить skew (`systemctl disable --now aqara-ntp-skew`) и вернуть DNS на `.56` chrony.

## После изменений
Камере нужен **перезапуск питания** (или сброс Wi‑Fi), чтобы заново взять NTP.


## Важно: listen-address (2026-12-01)
В `/etc/dnsmasq.d/aqara-ntp-override.conf` **обязательно** `listen-address=127.0.0.1` вместе с `10.0.20.56`.
Иначе при `bind-interfaces` локальный резолвер (`/etc/resolv.conf` → `127.0.0.1`) молчит → падают NetBird и rpi-connect.
Также: `server=/netbird.cloud/100.102.186.61` — резолв пиров NetBird через локальный DNS.

## Pi 3 на Ethernet (2026-12-20)
Интернет Pi 3 только через `eth0`. Адреса `10.0.20.56` (dnsmasq) и `10.0.20.48` (skew NTP) перенесены с Wi‑Fi на Ethernet, чтобы Time Capsule и камера продолжали ходить на те же IP. Wi‑Fi `wlan0` отключён.
