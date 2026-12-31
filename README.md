# Media server tuning

Документация настройки медиа-сервера MINI-Ubuntu.

## Документы

- [Telegram MTProto-прокси на MINI-Ubuntu](docs/telegram-mtproxy-mini-ubuntu.md) — версия и digest образа, интеграция с Gluetun/WireGuard, LAN-порт, секрет (без значения), ежедневный systemd-таймер, проверки и известные ограничения.
- [Установка и рабочая конфигурация Recyclarr на MINI-Ubuntu](docs/recyclarr-mini-ubuntu.md) — версия Recyclarr, каталоги, файлы политики, JSON Custom Formats и runtime-конфигурация Radarr/Sonarr.
- [Маршрутизация Seerr в Arr](docs/seerr-arr-routing.md) — обязательные отметки Default для всех четырёх экземпляров Radarr/Sonarr, разделение обычных и 4K-заявок.
- [Kodi-источник на базе torr2strm и Elementum](docs/torr2strm-kodi-source.md) — отдельное дерево STRM для Kodi, локальная HTTP-публикация и внешний HTTPS-доступ через VPS; загрузка торрентов выполняется клиентским Elementum, а не медиа-сервером.
- [Резервное копирование эталонного VPS на MINI-Ubuntu](docs/vps-backup-storage-mini-ubuntu.md) — согласованная архитектура Restic REST Server через WireGuard/Keenetic, Ansible с парольным SSH, локальное восстановление с MINI-Ubuntu и передача файлов на чистый VPS.
