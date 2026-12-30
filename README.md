# Lumo Core 11 — OTA Updates

Официальный репозиторий обновлений по воздуху (OTA) для сборок **Lumo Core 11** от **Lumo Lab**.

- Текущая версия: **v1.0** (30.12.2026)
- Манифест: `https://raw.githubusercontent.com/Koshalabeck/lumo-core-updates/main/manifest.json`

## Как выпустить обновление (например, v1.1)
1. Загрузите архив обновления `LumoCore11_Update_v1.1.zip` (с обновлённой `LumoCorePanel.ps1`, новыми обоями или скриптом `apply.ps1`) в GitHub Releases.
2. Обновите `latest_version`, `changelog`, `package_url`, `package_sha256` и `apply_script` в `manifest.json`.
3. На любом установленном ПК откройте **Lumo Core Panel** → **«Проверить обновления Lumo Core»** — панель сама скачает пакет, проверит SHA256 и применит обновление без переустановки Windows.
