# TMC Launcher

TMC (The mechanic corpartion) is an independent Windows launcher for Minecraft Java Edition. This public repository contains documentation, announcements and server pack indexes. [Download TMC and see screenshots](https://tmc-launcher.loftywalrus65.chatgpt.site/).

## Установка сборки

В TMC 2.1 откройте «Сборки» → «Серверы». Нажмите «Установить» у нужной сборки и подтвердите источник. При первом запуске лаунчер установит Minecraft, Java и загрузчик. Войти в игру можно с лицензией Minecraft Java Edition. Для установки из файла используйте «Импорт .mrpack».

| Сборка | Версия игры | Загрузчик | Модов |
| --- | --- | --- | --- |
| [B.O.P](packs/BOP-1.0.0.mrpack) | 1.20.1 | Forge 47.4.20 | 38 |
| [The Harpy Express: Extended](packs/The-Harpy-Express-Extended-1.0.0.mrpack) | 1.21.1 | Fabric 0.20.1 | 49 |

Публичные пакеты устанавливают моды и доступные ресурсы. Настройки игроков и сохранения исключены. Для B.O.P выбран официальный [LR Tactical 0.4.3](https://modrinth.com/mod/lr-tactical/version/eygQmqIl) для Forge. Его контрольная сумма отличается от локального файла той же версии. [anyskin 0.1.0](https://www.curseforge.com/minecraft/mc-mods/anyskin) от GustaGamerMTW находится в архиве B.O.P с лицензией MIT в overrides/licenses. Остальные моды загружаются напрямую с CDN Modrinth. Проверяйте источники перед установкой. Моды выполняют сторонний код.

## Управление каталогом

Владелец репозитория может [изменить community.json](https://github.com/minecraft1242/TMC-Launcher/edit/main/community.json). Сначала сохраните копию исходного текста. Для новой новости добавьте запись с полями date, title, body в начало news. Для новой сборки загрузите проверенный файл .mrpack в GitHub Releases. В начало packs добавьте name, description, url, sha256 и при наличии server. Используйте прямую ссылку HTTPS, которая заканчивается на .mrpack. Чтобы вычислить SHA-256 в Windows, выполните в PowerShell `Get-FileHash -LiteralPath 'C:\Downloads\example.mrpack'`. Оставьте поле server пустым, если адрес не задан.

Нажмите Commit changes и сохраните изменения в main. TMC проверяет новости при открытии и раз в 15 минут. Для ручной проверки откройте «Новости» → «Проверить» или «Сборки» → «Серверы» → «Обновить». Кеш GitHub может сохранять прошлую версию несколько минут. Обновления программы используют отдельную подписанную ленту. Новости не могут запустить программу.

## Access and privacy

TMC starts Minecraft directly after checking authentication and Java Edition ownership. Microsoft handles game sign-in. An optional Ely.by launcher profile and local nickname do not grant game access. TMC protects Microsoft refresh tokens with Windows DPAPI. Do not post passwords, login codes, keys or tokens in public issues.

TMC offers Modrinth integration and local JAR import. The existing CurseForge connector requires a developer API key. We are seeking approval to provide a project-managed CurseForge integration without exposing a shared key in the desktop app. The integration respects third-party distribution restrictions and directs users to the author page when external downloads are unavailable.

TMC is free to use and has no ads, subscription fees or donations. It is an independent project with no affiliation with Mojang, Microsoft or Overwolf.

### Optional Ely.by editions

The two separate packs marked **Ely.by** include [CustomSkinLoader 14.28](https://modrinth.com/mod/customskinloader/versions) configured to look up in-game names on Ely.by before using the default profile. That service sees requested player names and the requesting client's IP address. Texture URLs returned by third parties may use HTTP. Use these variants only if you accept those requests. Every viewer needs compatible skin settings. These packs do not change game authentication. Both original packs remain available.
