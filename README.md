# SamoSkam ❄️
Неофициальный клиент MAX для Android и iOS: цветочная иконка, liquid glass, настройки SamoSkam и Komet наверху, снег, выбор цвета, плагины из чата.

## Сборка
1. Создайте репозиторий на GitHub.
2. Загрузите `SamoSkam.zip` в корень и файлы `android.yml` и `ios.yml` в `.github/workflows/`.
3. Actions → Android SamoSkam или iOS SamoSkam → Run workflow.
4. Скачайте APK и IPA из Artifacts. IPA без подписи: Sideloadly, AltStore или TrollStore.

## Плагины
Отправьте в чат файл `имя.ssplugin` и нажмите на него:

    {"name": "Метель", "description": "Густой снег", "snow": true, "flakes": 180, "blur": 24, "accent": "#4F6BED"}

Плагин меняет только настройки и не выполняет код.

## Важно
- Аккаунт могут заблокировать за сторонний клиент.
- Основа: Komet (https://github.com/KometTeam/Komet), лицензия GPL-3.0. SamoSkam распространяется под той же лицензией.
