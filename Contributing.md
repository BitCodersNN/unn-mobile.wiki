# Участие в разработке Студенческого Хаба для ННГУ

Мы рады новым участникам, предложениям и Pull Request! Перед началом работы ознакомьтесь с инструкцией по сборке в репозитории и правилами архитектуры ниже:

- 🛠️ **[Инструкция по сборке, настройке Firebase и flavors (`docs/BUILDING.md`)](https://github.com/BitCodersNN/unn-mobile/blob/develop/docs/BUILDING.md)**

---

## Как предложить задачу или сообщить о баге

Используйте шаблоны в [GitHub Issues](https://github.com/BitCodersNN/unn-mobile/issues/new/choose):
- **Bug Report** — опишите шаги воспроизведения, версию приложения, платформу (Android/iOS) и приложите скриншот, если возможно.
- **UI Feature / Backend Feature** — опишите сценарий использования и ожидаемый результат.

---

## Процесс разработки и ветки

1. Создайте issue или выберите существующую задачу.
2. Отведите ветку от `develop`:
   - `feature/<номер-issue>` — новая функциональность
   - `bugfix/<номер-issue>` — исправление ошибки
3. Внесите изменения, следуя архитектуре проекта.
4. Проверьте форматирование и статический анализ кода перед отправкой (как в CI):
   ```bash
   dart format --set-exit-if-changed ./lib/
   flutter analyze lib
   ```
   > Перед запуском `flutter analyze lib` должен быть сгенерирован `lib/firebase_options.dart` (см. [`docs/BUILDING.md`](https://github.com/BitCodersNN/unn-mobile/blob/develop/docs/BUILDING.md)). Каталог автоматических тестов `test/` в репозитории пока отсутствует; CI также проверяет наличие лицензионных заголовков через `file_header_script.py`.
5. Откройте Pull Request в ветку `develop` с понятным описанием изменений (для UI-правок желательно приложить скриншоты в светлой и тёмной темах).

---

## Правила кода и архитектура

Приложение написано на **Flutter / Dart** (`Flutter 3.47.9`) с использованием архитектуры **MVVM**, навигации **GoRouter**, DI через **Injector** и аналитики/отчётов о сбоях **Firebase**.

- **Лицензионный заголовок**: каждый Dart-файл в `lib/` начинается с SPDX-заголовка Apache 2.0 (для недостающих заголовков в PR запускается `file_header_script.py`):
  ```dart
  // SPDX-License-Identifier: Apache-2.0
  // Copyright 2026 BitCodersNN
  ```
- **Разделение слоёв (MVVM)**: бизнес-логика и состояние — в `lib/core/viewmodels/`, отображение — в `lib/ui/views/`.
- **Интерфейсы и DI**: в подкаталогах `lib/core/{services,providers,repositories,aggregators,api_helpers}/` разделяйте абстракции и реализации по папкам `interfaces/` и `implementations/` и регистрируйте зависимости в `lib/load_services.dart`.
- **Чистота анализатора**: не добавляйте `// ignore:` без согласования с мейнтейнерами.
- **Общие константы**: регулярные выражения выносите в `lib/core/constants/regular_expressions.dart`, паттерны дат — в `lib/core/constants/date_pattern.dart`.
- **Обработка ошибок**: старайтесь держать блоки `try` максимально короткими (в идеале — один вызов внутри `try`) и логировать ошибки через `LoggerService`.

---

## Связь с командой

Вопросы по архитектуре и задачам можно задать в [Telegram-канале @unn_mobile](https://t.me/unn_mobile) или в комментариях к соответствующей issue на GitHub.
