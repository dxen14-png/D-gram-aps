# D-gram Android (WebView-обёртка)
Приложение открывает ваш сервер D-gram (папка D-gram-main, `node server.js`) — сервер должен быть доступен из интернета.
## Сборка через GitHub (проще всего)
1. Создайте репозиторий, загрузите содержимое этой папки.
2. Actions → Build APK → Run workflow → укажите адрес сервера.
3. Скачайте app-debug.apk из Artifacts.
## Локально (нужны JDK 17 + Android SDK)
gradle assembleDebug -PSERVER_URL=https://ваш-сервер
