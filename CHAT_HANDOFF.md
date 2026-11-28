# Elysium Launcher — контекст для продолжения в новом чате

Этот файл передаёт историю проекта, а не заменяет проверку текущего кода и CI.
В новом чате попросите: **«Прочитай CHAT_HANDOFF.md в корне репозитория и продолжи работу»**.
Не публикуйте здесь токены, пароли, данные аккаунтов и личные пути.

## Репозиторий и рабочий процесс

- Репозиторий: https://github.com/artemii14/ubiquitous-happiness
- Разработка: `arena/66b41468-ubiquitous-happiness`, PR #1:
  https://github.com/artemii14/ubiquitous-happiness/pull/1
- Проект — нативный C++ / Qt 6 форк ElyPrismLauncher, основанного на Prism Launcher.
  Лицензионные уведомления сохранены. Код Legacy Launcher с ARR не копировался.
- Название приложения — **Elysium Launcher**, исполняемый файл — `elysiumlauncher.exe`.
- Репозиторий не переименован: прежние попытки переименования/изменения About получили 403.
  Имя репозитория не является именем приложения.
- Не считать этот файл разрешением переключать ветку: в Arena работать на ветке,
  указанной в текущем сообщении платформы. Не выполнять force-push.
- После изменений обновлять этот файл. Пользователь попросил отполировать README
  и объединить рабочую ветку с `main` через PR #1. README подготовлен для main
  (badges и clone без привязки к Arena-ветке). Фактический статус слияния проверять через `gh pr view 1`.

## Что уже сделано

### Интерфейс

- Modern: библиотека с поиском, сортировкой и панелью действий справа.
- Legacy: компактный выбор экземпляра Minecraft и кнопки запуска/установки.
- Переключение Modern/Legacy — в настройках. Старые верхняя панель и новостная полоска скрыты.
- Собственная тема Midnight и SVG-значки; стандартные темы Prism сохранены.
- Справа отображаются имя и иконка выбранной сборки; клик по иконке открывает выбор.
- Заголовок окна ровно `Elysium Launcher`, без ветки и версии.
- Внешний вид настраивается в Settings → Appearance: акцент Midnight, выключатель
  анимации и три встроенных процедурных фона (сияние, звёзды, волны).
- «Разрешить перемещение» по умолчанию выключено. Включение + «Применить»
  разблокирует кнопки и заголовки целых блоков. Порядок сохраняется отдельно
  для Modern/Legacy, есть сброс. Значки заголовков: ≡ заблокировано, ↕ разблокировано.
- Исправлен случай, когда фон виден только справа: общая поверхность Modern
  рисует сцену и под пустой библиотекой, viewport и rail используют общие координаты.
  Нативная рамка ОС и поля ввода не превращаются в анимированные элементы.
- Drop блока принимается и поверх дочерних кнопок другого блока.
- Схема порядка кнопок v2: при переходе с v1 старый порядок один раз сбрасывается.

### Установка Minecraft и модов

- Быстрое создание vanilla: выбрать версию → новый экземпляр с автоматическим именем.
- Локальный импорт совместимого LaunchWrapper-профиля OptiFine. OptiFine не раздаётся
  и автоматически не скачивается; Forge и другие неподходящие профили не маскируются под vanilla.
- Sodium-рецепты Fabric и NeoForge для поддерживаемых стабильных версий Minecraft.
  Обязательны Sodium, Iris, LambDynamicLights и zoom (Zoomify в приоритете, иначе Ok Zoomer).
  Fabric API обязателен для Fabric. Sodium Extra и официальный Mod Menu опциональны.
  Не подставлять неофициальный порт Mod Menu для NeoForge без отдельного решения пользователя.
- Перед установкой метаданные обновляются; есть проверка SHA-512, зависимости,
  ограничения размера кэша/ответов и таймауты. Отсутствие обязательного мода исключает рецепт.
- Создаются только НОВЫЕ сборки. **Существующие экземпляры автоматически не обновлять**.
  Альфа/бета-версии модов могут допускаться с маркировкой; Minecraft — stable.
  Совместимость метаданных не является гарантией запуска игры.

### ZeroTier и локализация

- Опциональная панель подключений к отдельно установленному ZeroTier One.
- **Публикация/поиск хостов удалены по просьбе пользователя. Не восстанавливать.**
- При отсутствии ZeroTier показывать объяснение, не обходить разрешения сервиса/токенов.
- Сохранены языковой селектор и каталоги upstream. Добавлен офлайн-слой Elysium:
  английские основные надписи главного экрана, русские новые настройки; часть
  настроек также на немецком, французском, испанском, финском.
- **Локализация неполная**: часть сообщений Sodium, OptiFine, ZeroTier остаётся
  на русском/английском. Динамические панели полностью обновляются после перезапуска.

## Где искать код

- `launcher/ui/MainWindowModes.cpp`: Modern/Legacy, панели действий, vanilla, OptiFine.
- `launcher/ui/MainWindow.cpp`: поиск, пустая библиотека, применение настроек.
- `launcher/ui/widgets/HomeCustomization.{h,cpp}`: фон, таймеры, порядок кнопок/блоков.
- `launcher/ui/widgets/AppearanceWidget.{h,cpp,ui}`: настройки внешнего вида.
- `launcher/ui/instanceview/InstanceView.cpp`: фон непосредственно под списком экземпляров.
- `launcher/ui/themes/ElysiumTheme.h`: палитра Midnight и QSS.
- `launcher/Application.cpp`: регистрация настроек и короткий заголовок окна.
- `launcher/translations/ElysiumTranslator.h`: дополнительный офлайн-перевод.
- `launcher/translations/TranslationsModel.cpp`: upstream-каталоги; они приоритетнее дополнения.
- `launcher/ui/dialogs/SodiumPresetDialog.*`, `launcher/modplatform/modrinth/SodiumPreset.h`:
  каталог и проверка Sodium-рецептов.
- `tests/HomeCustomization_test.cpp`: Qt-регрессии фона, drop, блокировки, сохранения/сброса.
- `scripts/check_elysium.py`: структурные smoke-проверки, НЕ замена компиляции.
- `.github/workflows/windows.yml`, `elysium.yml`: нативные сборки, тесты, упаковка.
- Одноразовый `.github/workflows/publish-preview.yml` выполнил публикацию и удалён,
  чтобы не перезаписывать вручную добавляемые автором файлы релиза.
- `docs/INTERFACE-MODES.md`, `SODIUM-PRESETS.md`, `ZEROTIER.md`, `WINDOWS-GITHUB.md`:
  детали функций и ограничений.

## Проверенный код, сборки и релиз

Последний коммит кода перед подготовкой этого документа:
`c71aa13f5ef5c8f51b2472374b396ae36f3e9620`.
Обе нативные сборки этого коммита успешны:

- Windows: https://github.com/artemii14/ubiquitous-happiness/actions/runs/43659460706
- Linux: https://github.com/artemii14/ubiquitous-happiness/actions/runs/43659460736

В Linux прошли компиляция, Qt-тесты и проверка запуска AppImage; Windows —
компиляция, тесты и проверка упакованного запуска. **Ручная проверка реального
Windows drag-and-drop и игрового запуска всех рецептов не выполнена**.
Структурных smoke-проверок на тот момент — 18.

Релиз переименован по просьбе пользователя в **Elysium Launcher 1.0**, тег **v1.0**;
пометка pre-release снята. Бинарники не пересобирались и остаются неподписанными.
Автор уже добавил `ElysiumLauncher-Windows.exe` (33 655 159 байт); он доступен вместе с ZIP и AppImage.
Установщик не запускался и не проверялся в CI. README и описание релиза содержат прямую ссылку,
SHA256SUMS.txt обновлён для трёх файлов по digest из GitHub API:
https://github.com/artemii14/ubiquitous-happiness/releases/tag/v1.0
Загружены и проверены через GitHub API: Windows portable ZIP (45 045 665 байт),
Linux AppImage (54 172 152 байт), SHA256SUMS.txt. `isDraft=false`, `isPrerelease=false`.
Публикация: https://github.com/artemii14/ubiquitous-happiness/actions/runs/43662003346
Релизный тег указывает на `3add66a9b99fbc914669f62162b563f6c840c30a`
(проверенный код c71aa13 + документация и workflow).
Перед сообщением пользователю о готовности проверять реальное состояние релиза и assets
через `gh release view v1.0` (релиз публичен).
Исходники релизного тега могут включать дополнительные документационные/CI-изменения;
бинарники относятся к указанному выше проверенному коммиту кода.

## Следующие проверки / известные ограничения

1. Проверить релиз и наличие обоих бинарных assets, а не только автоматических архивов исходников.
2. В Windows вручную проверить перемещение за ↕ после разблокировки и применения,
   drop на кнопку, восстановление после перезапуска и запрет при блокировке.
3. Проверить все фоны с пустой библиотекой, с экземплярами и при поиске без результатов;
   проверить восстановление анимации после сворачивания и выключение таймера.
4. Продолжить полную локализацию оставшихся диалогов; не называть её завершённой заранее.
5. Проверять реальные установки Sodium в новых экземплярах; старые не трогать.
6. Пользователь спрашивал про Inno Setup: объяснена упаковка всей чистой portable-папки,
   исключение `portable.txt`, per-user установка, ярлыки с
   `--dir "%APPDATA%\\ElysiumLauncher"`. В релиз автор отдельно загрузил `ElysiumLauncher-Windows.exe`; его установка здесь не проверялась.
   Не удалять пользовательские миры/аккаунты при деинсталляции.

## Ограничения окружения предыдущего чата

Локального Qt SDK не было: нативная проверка шла в GitHub Actions.
Прямое скачивание Actions-артефактов в Arena обрывалось на Azure Blob (EOF),
поэтому для публикации используется runner GitHub, который скачивает artifacts
и загружает их в Release. Прямые rerun/dispatch Actions ранее получали 403;
push в рабочую ветку запускал workflows. Права могут изменяться — проверять,
но не запрашивать пароли/токены в чате. При проблемах аутентификации просить
переподключить GitHub в Arena, не придумывать успешный результат.


## Продолжение: конфликты модов 26.2 / 26.3

Активная задача в новой ветке `arena/1bdea8a4-ubiquitous-happiness`: пользователь
прислал скрин Fabric Loader 0.20.1: Sodium 0.9.3-beta.5+mc26.3 запрещает Iris <=1.12.0,
но установлен Iris 1.11.7+mc26.3. Проверка только зависимостей Modrinth пропускала
это правило из JAR. Добавлен SodiumRuntime.{h,cpp}: ограниченное чтение JAR без
распаковки, проверка runtime depends/breaks и NeoForge TOML-диапазонов. Resolver
принимает callback совместимости, откатывает конфликтующие пары, Iris выбирается
первым. Подготовка скачивает и проверяет SHA-512 кандидатов; итог показывает номера
модов. Каталог показывает причины недоступности NeoForge вместо молчаливого скрытия.
Не подменять отсутствующие обязательные моды неофициальными альтернативами.
Ограничения и трафик описаны в docs/SODIUM-PRESETS.md. Новые регрессии воспроизводят
конфликт для 26.2/26.3 и проверяют Fabric/NeoForge правила. Игровой запуск отдельно
не подтверждён. Через `gh repo view` обнаружено актуальное имя репозитория:
`artemii14/ElysiumLauncher` (старые ссылки пока полагаются на GitHub redirect).

Проверка исправления runtime-ограничений: коммит `1125c582cc83706e584966a32f3b31e75aec7c3d`,
Linux CI https://github.com/artemii14/ElysiumLauncher/actions/runs/43714903952 — success:
компиляция, CTest (включая SodiumPreset с новыми регрессиями), упаковка и проверка
запуска AppImage. Ранее CI выявил проблему moc с фикстурами теста; исправлено
выносом ZIP-хелпера и исключением сырых метаданных из входа moc. Windows run
https://github.com/artemii14/ElysiumLauncher/actions/runs/43714903925 — при записи
этого обновления ещё не подтверждён, проверить фактический статус. PR #2 открыт:
https://github.com/artemii14/ElysiumLauncher/pull/2. Релиз 1.0 не обновлялся.
Для проверки исправления нужно новое приложение и новый Sodium-экземпляр;
старую конфликтующую сборку лаунчер намеренно не переписывает.


### Последняя правка: убрать LambDynamicLights, «ничего не скачивается»

Пользователь отменил прежнее требование LambDynamicLights: он удалён из каталога,
обязательных корней, аудита и описания. Теперь coreProjects(loader) — Iris/Sodium
и Fabric API для Fabric; zoom обязателен, Extra/Mod Menu по возможности.
Обнаружена ошибка нового парсера: Fabric использует `>=26.2- <26.3-`, а конечный
дефис раньше отклонялся. Добавлена prerelease-sentinel семантика и регрессии для
26.2/26.3. Это могла быть причина блокировки всех рецептов; реальная ошибка
пользователя пока не получена. Сеть теперь сообщает конкретный URL host/path,
HTTP и errorString. Не выдавать это за проверенный игровой запуск; CI проверять.


### Последняя задача: Hyprland-inspired тема + UI-исправления

Добавлена отдельная `HyprlandTheme.h` (id hyprland) и пакет 71 собственных SVG
`resources/hyprland`, генератор scripts/generate_hyprland_icons.py. Регистрация
через ThemeManager, CMake и Q_INIT_RESOURCE; старые defaults не меняются.
Выбрать оба пункта независимо в Appearance. Нет системного blur/Wayland-зависимости,
это не официальный Hyprland. Палитра фиксированная teal/cyan, picker Midnight не
перекрашивает новую тему. Исправлены canPrepare null-check и обновление состояния
Sodium install при сбросе/частичном заполнении таблицы; динамические строки
AppearanceWidget теперь retranslate. Новые тесты HyprlandTheme_test.cpp + smoke.
CI этой правки нужно проверить перед утверждением о готовой сборке.


### Публикация 1.1

По просьбе пользователя подготовлена публикация v1.1 из последнего проверенного
кода eaa465a7406ef51429d20b6026e546a6cf144083. Обе сборки success:
Windows 43885411853, Linux 43885411902. Артефакты не истекли на момент подготовки.
Одноразовый workflow .github/workflows/publish-1.1.yml скачивает именно эти runs,
проверяет commit/conclusion и отсутствие изменений приложения, упаковывает ZIP,
проверяет исходный checksum AppImage и публикует оба файла + SHA256SUMS.txt.
Не перезаписывает уже опубликованный v1.1. Релизный тег указывает на проверенный
код eaa465a, не на документационный коммит. Статус публикации проверять через
`gh release view v1.1`; название Elysium Launcher 1.1. Установщика 1.1 пока нет,
EXE от 1.0 не копировать как новый. Полный список изменений docs/RELEASE-v1.1.md.
README обновлён на 1.1 и актуальное имя репозитория artemii14/ElysiumLauncher;
PR #2 пока не слит, main README обновится после слияния. Переименование Release
не меняет встроенную версию в уже собранном приложении.


Публикация v1.1 завершилась успешно: workflow run 43891782891.
Проверены GitHub API: isDraft=false, isPrerelease=false, тег на eaa465a;
assets ElysiumLauncher-1.1-Windows-x64-portable.zip,
ElysiumLauncher-1.1-Linux-x86_64.AppImage, SHA256SUMS.txt.
Релиз: https://github.com/artemii14/ElysiumLauncher/releases/tag/v1.1
Установщик 1.0 не переносился, source archive автогенерируется из проверенного кода.


### После 1.1: вернуть LambDynamicLights + Complementary

Пользователь снова попросил LambDynamicLights и автоустановку Complementary Unbound /
Reimagined. Реализованы два checked по умолчанию checkbox в SodiumPresetDialog.
Lamb — optional resolver.addOptional, не обязательный корень: отсутствие совместимости
не блокирует NeoForge/основной рецепт, пропуск виден в подтверждении. Шейдеры берутся
из точных Modrinth slug complementary-unbound / complementary-reimagined, проверяются
project_type/id, MC и Iris, зависимости, ZIP-имя/CDN/SHA512/размер; packFile пишет
shaderpacks/ в generated mrpack. Штатный importer скачивает с SHA512. Автовключения
шейдера в игре нет, одновременно два пакета не активируются. Опции можно отключить.
Существующие экземпляры и опубликованный 1.1 не менялись. Новые тесты безопасных ZIP,
путей, фильтра Iris/MC и checkbox. CI текущей правки нужно проверить.


### Самое последнее: ещё фоны, LDL без кнопки, причина пропуска LDL

Убран checkbox LDL, автоматический addOptional выполняется первым (перед Extra/Menu).
Добавлены rain/orbit/grid в Appearance/переводы/рендерер; всего шесть пресетов,
регрессия отрисовки каждого. В Modrinth-полученных метаданных LDL 4.13.0+26.3
(rylKnJ4M/yBW8D80W) подтверждён общий required Fabric API при тегах Fabric+NeoForge.
Исходники LDL26.3 генерируют native NeoForge TOML без этой зависимости. Введено
узкое исключение platformVersion для unpinned API-зависимости LDL на NeoForge;
Fabric, другие проекты, pinneddeps не затронуты, JAR/TOML по-прежнему проверяются.
Добавлены регрессии resolver, сохранения зависимостей Fabric/pinned, отсутствие UI
переключателя. Реальная причина на Fabric без лога не установлена. Подробные
источники и условия docs/SODIUM-PRESETS.md. 1.1 не обновлялся, код только в PR #2.

## Minecraft 26.3 user options regression

User supplied /tmp/arena-coding-uploads/options.txt; sanitized compatibility
fixture tracked as tests/data/options-26.3.txt (version5023, no personal data).
Version-aware serializer now emits quoted string codecs/mainHand/clouds and
CUSTOM graphicsPreset + cutoutLeaves/improvedTransparency for1.21.11+.
New-file26.3 marker5023 avoids legacy DataFixer conversion; existing marker kept.
Writes are read back and checked. tests/SharedGameOptions_test.cpp compares
managed JSON types against fixture and preserves all unmanaged keys + backup.
Native CI pending for this change; no in-game verification claimed.


## Release v1.2 published

https://github.com/artemii14/ElysiumLauncher/releases/tag/v1.2 is public latest
stable, source33763c14586b7579a339d59dd25d6e1eb66d7c8f. Publication run46147182677
succeeded using verified Linux44182904976 / Windows44182904979 artifacts.
Assets: Windows portableZIP45869060bytes, LinuxAppImage54954488bytes, SHA256SUMS219bytes.
No installer1.2; no automatic update of old copies. Notes docs/RELEASE-v1.2.md.
