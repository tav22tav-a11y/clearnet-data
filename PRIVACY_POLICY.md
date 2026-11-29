# ClearNet Preview — редакция 6 / Revision 6

Эта редакция применяется к ClearNet Preview 1.2.15 и 1.2.16 после принятия в приложении. В 1.2.16 добавлены переводы интерфейса; состав данных и версия согласия не изменены. Сохранённая 1.2.14 продолжает отправлять только числовые отчёты и не получает сбор кандидатов через обновление базы.

This revision applies to ClearNet Preview 1.2.15 and 1.2.16 after acceptance in the app. Version 1.2.16 adds UI translations without changing the collected data or consent revision. The saved 1.2.14 remains numeric-only; a rule-list update does not add candidate collection.

Политика конфиденциальности ClearNet Preview
Редакция от 28 ноября 2026 года.
Оператор: Тарасов Антон Владимирович. Поддержка и обращения о данных: Norf22@mail.ru.

1. Согласие и назначение
ClearNet помогает ограничивать рекламу в играх. После нажатия «Согласен» включаются описанные ниже автоматическая проверка доменов, обновления и почасовые отчёты с доменами-кандидатами и идентификаторами соответствующих игр. Отдельные флажки для них не используются. До принятия этой редакции обработка и отправка выключены. VPN включается отдельным действием.

2. Что остаётся на телефоне
Для определения игр локально читаются доступные сведения о приложениях, их категории и признаки игровых движков в APK. Нераспознанную игру можно добавить вручную. Полный список установленных приложений, игровые сохранения и личные файлы разработчику не отправляются. Идентификаторы игр с наблюдаемыми доменами включаются в отчёты по пункту 5. Сохраняются настройки, базы правил и ограниченные технические счётчики; журнал VPN содержит до 96 кодов событий и времени, записи старше семи дней удаляются при обращении к журналу.

3. Работа защиты
Локальный VPN обрабатывает соединения текущего профиля Android, включая общие службы. Выключенные игры, сохранённые исключения, ClearNet и поддерживаемые браузеры Яндекса проходят вне VPN. На телефоне проверяются DNS-запросы и доступные начальные имена серверов. HTTPS не расшифровывается, сертификаты устанавливать не нужно. Пароли, токены и содержимое соединений не записываются и не передаются разработчику.

4. Автоматическая проверка доменов
При работающей защите до восьми доменных имён из соединений выбранных игр и случайный номер запроса отправляются по HTTPS сервису clearnet-domain-check-production.up.railway.app на Railway. Отправка требует подтверждённой принадлежности соединения выбранной игре; общие службы и неизвестные владельцы не включаются. Пакеты и названия игр, IP игровых серверов, полные адреса страниц и содержимое трафика в запрос не входят. Сервис сверяет имена и DNS-алиасы с рекламными правилами; неизвестное имя само по себе не считается рекламой. Подтверждённые правила применяются без перезапуска VPN. Локальная очередь ограничена 128 именами, кэш правил действует до 15 минут и исключён из резервного копирования.

5. Почасовые отчёты и домены-кандидаты
Примерно раз в час автоматически отправляется отчёт для проверки ClearNet: версия, состояние VPN, счётчики, даты баз, коды и время событий, хеш правил и случайные номера установки, процесса и отчёта. После принятия этой редакции к отчёту добавляется до 64 пар «идентификатор игры — домен» и число наблюдений каждой пары. Идентификатор пакета (например, com.pinwan.buildtopia.huawei) позволяет определить игру для последующего тестирования. Эти данные показывают, что соответствующая игра обращалась к указанному серверу в период сбора.
Кандидаты собираются только из разрешённых соединений выбранных игр с подтверждённым владельцем. Общие службы, неизвестные владельцы и выключенные игры не включаются. Полный список установленных приложений, IP игровых серверов, полные адреса страниц, снимки экрана, пароли и содержимое трафика не включаются. Кандидат не считается рекламным доменом автоматически и не создаёт правило блокировки.
Railway принимает отчёты для сохранения через GitHub Actions в закрытый архив разработчика. Расширенные отчёты хранятся в папке diagnostics/domain-candidates отдельно от прежних числовых отчётов. В памяти телефона находится не более 64 пар; несохранённые наблюдения теряются при остановке процесса. До подтверждения архивации на телефоне хранится не более 48 отчётов сроком до 48 часов вне резервного копирования; серверная очередь также ограничена 48 часами. Архив остаётся в закрытой истории GitHub до удаления по обращению оператору. Уже отправленный запрос может завершиться после отзыва согласия.

6. Обновления и внешние сервисы
Базы проверяются каждый час и при запуске приложения или VPN, включая работу при выключенном VPN. Каталоги, правила и сведения о новой версии загружаются с GitHub и jsDelivr. Разрешённые DNS-запросы разрешаются Google DNS или Cloudflare; сервис проверки доменов также использует Google DNS. Внешние провайдеры видят IP подключения и обычные технические данные; DNS-провайдер получает запрошенное имя. Их обработка регулируется собственными условиями и может происходить за пределами России. Android, отсутствие сети и лимиты бесплатного хостинга могут задерживать или останавливать обновления и доставку отчётов. При ошибке обновления сохраняются рабочие базы. APK проверяется по размеру, SHA-256, пакету и подписи; Android может запросить подтверждение установки.

7. Управление и удаление
В этой политике можно отозвать согласие: VPN, новое чтение списка приложений, фоновые обновления и отправка прекращаются; очередь отчётов и кэш автопроверки на телефоне удаляются. Очистка данных ClearNet или удаление приложения удаляет локальные данные. Для доступа, исправления или удаления отправленных данных обращайтесь к Norf22@mail.ru. Политика доступна без согласия и без интернета.

8. Ограничения тестовой версии
Усиленная фильтрация работает для выбранных игровых соединений. Она может влиять на вход, награды и сетевые функции игры; для такой игры можно выключить защиту. Часть рекламы, в том числе ранее загруженной, может оставаться. В этой Preview нет платёжных SDK, действующих подписок и автоматических списаний.


---

ClearNet Preview Privacy Policy
Version dated 28 November 2026.
Operator: Anton Vladimirovich Tarasov. Support and data requests: Norf22@mail.ru.

1. Consent and purpose
ClearNet helps limit advertising in games. Selecting Agree authorizes the automatic domain checks, updates and hourly reports with domain candidates and the corresponding game package IDs described below. There are no separate checkboxes for them. Processing and uploads stay off until this version is accepted. Enabling the VPN requires a separate action.

2. Data kept on your phone
Game detection reads available app information, categories and game-engine markers in APKs locally. You may manually add a missed game. The complete installed-app inventory, game saves and personal files are not sent to the developer. Package IDs of games with observed domains are included in the reports described in section 5. Settings, rule files and bounded technical counters are kept locally. The VPN event log contains at most 96 numeric codes and timestamps; entries older than seven days are removed when the log is accessed.

3. Protection
The local VPN handles connections in this Android profile, including shared services. Disabled games, saved exclusions, ClearNet and supported Yandex browsers bypass it. DNS queries and visible initial server names are checked on the phone. HTTPS is not decrypted and no certificate installation is required. Passwords, tokens and traffic contents are not recorded or sent to the developer.

4. Automatic domain checks
While protection runs, up to eight domain names from selected-game connections and a random request ID are sent over HTTPS to clearnet-domain-check-production.up.railway.app on Railway. Ownership must be verified as a selected game; shared services and unknown owners are not included. Game packages or names, game-server IPs, full page addresses and traffic contents are not included. The service checks names and DNS aliases against advertising rules; an unknown name alone is not evidence of advertising. Confirmed rules apply without restarting the VPN. The local queue holds at most 128 names; the rule cache expires within 15 minutes and is excluded from backups.

5. Hourly reports and domain candidates
About once an hour, a report is sent to check ClearNet: build version, VPN state, counters, rule dates, event codes and times, a rule-file hash and random installation, process and report IDs. After this revision is accepted, each report also includes up to 64 game-package/domain pairs and the observation count for each pair. A package ID (such as com.pinwan.buildtopia.huawei) identifies the game for later testing. These records indicate that the game contacted the named server during the collection period.
Candidates come only from allowed connections whose owner is verified as a selected game. Shared services, unknown owners and disabled games are excluded. The complete installed-app inventory, game-server IPs, full page addresses, screenshots, passwords and traffic contents are excluded. A candidate is not automatically classified as advertising and does not create a blocking rule.
Railway receives reports for GitHub Actions to save in the developer's private archive. Extended reports use diagnostics/domain-candidates, separately from older numeric reports. Phone memory holds at most 64 pairs; observations not yet saved are lost when the process stops. Up to 48 pending reports remain on the phone for at most 48 hours until archive confirmation, outside backups; the server queue also expires within 48 hours. Archived records stay in private GitHub history until removal is requested from the operator. A request already sent may finish after consent is withdrawn.

6. Updates and external services
Rules are checked hourly and when the app or VPN starts, including with the VPN off. Catalogs, rules and version information come from GitHub and jsDelivr. Allowed DNS queries use Google DNS or Cloudflare; the domain-check service also uses Google DNS. External providers see the connection IP and ordinary technical metadata; DNS providers receive the requested name. Their own terms apply, and processing may occur outside Russia. Android, network outages and free-hosting limits may delay or stop updates and report delivery. Failed updates retain working rule files. APK size, SHA-256, package and signer are checked; Android may ask for installation confirmation.

7. Control and deletion
Withdraw consent in this policy to stop the VPN, new app-inventory access, background updates and uploads; the local report queue and domain-check cache are cleared. Clearing ClearNet data or uninstalling removes local data. For access, correction or deletion of uploaded data, contact Norf22@mail.ru. This policy is available without consent and offline.

8. Preview limitations
Enhanced filtering applies to selected-game connections. It may affect sign-in, rewards or network features; protection can be disabled for an affected game. Some advertising, including previously cached media, may remain. This Preview has no payment SDK, active subscription or automatic charges.
