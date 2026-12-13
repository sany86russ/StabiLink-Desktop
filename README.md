<div align="center">

# StabiLink Desktop для Windows

**Игровые профили · Discord и YouTube · Перевод с экрана · Подготовка ПК**

[![Последний релиз](https://img.shields.io/github/v/release/sany86russ/StabiLink-Desktop?label=релиз&color=16c7d9)](https://github.com/sany86russ/StabiLink-Desktop/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-1d91d0)](#requirements)
[![Лицензия](https://img.shields.io/badge/StabiLink-проприетарная-8b5cf6)](LICENSE.md)

[**Скачать ZIP v4.6.0**](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip) · [**Что нового**](CHANGELOG.md#v460) · [**Установка и первый запуск**](docs/FIRST_START.md) · [English](#english) · [Сайт](https://stabilink.ru) · [Личный кабинет](https://apps.stabilink.ru)

Windows 10/11 x64 · Распакуйте весь ZIP · Запустите `StabiLink.Desktop.exe`

<img src="assets/stabilink-v3.png" width="650" alt="StabiLink Desktop 4.6.0 — два режима окна, ускоренный движок, автоподбор и перевод в играх">

</div>

**Игра не подключается к серверу, не пускает в лобби или теряет соединение с матчем?** StabiLink.Desktop объединяет бесплатный Оптимизатор трафика с готовыми игровыми профилями, настройками для Discord и YouTube, диагностикой и обновлениями. В v4.6.0 доступны **50 встроенных стратегий — 8 общих и 42 игровые для 11 игр**. Выберите игру, примените профиль и проверьте подключение.

**В PRO** можно читать диалоги и отвечать команде с [LingoLink](#lingolink), направлять выбранные игры через SecureLink VPN и готовить ПК к игре с Performance Hub. **TurboDNS** и **WARP от Cloudflare** доступны и в FREE.

> Официальная публичная витрина StabiLink: готовые Windows-сборки, руководства и обратная связь. Исходный код приложения здесь не публикуется. Скачивайте ZIP из [Releases](https://github.com/sany86russ/StabiLink-Desktop/releases/latest); архивы GitHub «Source code» содержат документацию и не являются установщиком.

<a id="navigation"></a>
## Найти нужное

| Ваша задача | Куда перейти |
|---|---|
| Скачать, установить, войти | [Быстрый старт](#start) · [Установка](docs/INSTALL.md) · [Авторизация](docs/FIRST_START.md) |
| Исправить подключение к игре | [Каталог 11 игр](#games) · [Aion 2 (GLOBAL)](#aion-2-global) · [WARDOGS](#wardogs) · [Mistfall Hunter](#mistfall-hunter) · [Порядок проверки](#game-steps) |
| Подключить Discord или YouTube | [Общие стратегии](#strategies) · [Ответы о сервисах](#faq) |
| Перевести задание, диалог или чат | [LingoLink для PRO](docs/LINGOLINK.md) · [Попробовать в браузере](https://stabilink.ru/#lingolink) |
| Выбрать VPN, DNS и совместный режим | [Модули](#modules) · [Совместимость и диагностика](docs/MODES.md) |
| Подготовить ПК к игре | [Performance Hub](#performance) · [Утилиты](docs/CONTROL_CENTER.md#утилиты) |
| Подключить Android или iPhone | [Karing со скриншотами](docs/KARING.md) · [Sub URL](docs/SUB_URL.md) |
| Найти инструкцию или сообщить о сбое | [Все руководства](#docs) · [FAQ](docs/FAQ.md) · [Поддержка](SUPPORT.md) · [Создать Issue](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) |

<a id="new"></a>
## Что нового в 4.6.0

- **Быстрее в игре.** Обновили движок Оптимизатора и снизили нагрузку на процессор. Список стратегий быстрее реагирует на выбор, история сеансов использует меньше памяти.
- **Два вида окна.** В компактном режиме видны время сеанса и отклик SecureLink. В расширенном нажмите **Ctrl+K**, чтобы найти нужную настройку. У колокольчика видны новые сообщения аккаунта.
- **Подбор для вашей сети.** «Проверить и подобрать» проверяет Discord и YouTube. Если связь в порядке, Оптимизатор продолжает работать без перезапуска. Удачный вариант можно сохранить, предыдущий — вернуть.
- **Игра через VPN.** Найдите игру в библиотеке SecureLink. После обновления игры нажмите «Проверить файлы» и при необходимости переподключитесь.
- **Восстановление.** «Найти причину» подскажет следующий шаг. Можно проверить один браузер или открыть доступ к отдельному сайту.

[Все изменения](CHANGELOG.md#v460) · [Скачать для Windows x64](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip)

<a id="lingolink"></a>
## LingoLink · Перевод поверх игры в PRO

| Задача | Клавиши по умолчанию | Что увидите |
|---|---|---|
| Понять задание | **Alt+Ё** | Обведите текст. Перевод появится поверх игры. |
| Следить за диалогом | **Ctrl+Alt+S** | Один раз выберите область титров. Перевод обновляется вместе с репликами. |
| Ответить команде | **Ctrl+Alt+C** | Читайте сообщения на своём языке и копируйте переведённый ответ в игру. |

[<img src="assets/lingolink-chat.png" width="360" alt="LingoLink в режиме чата с примером переписки">](docs/LINGOLINK.md)

Откройте **«Утилиты → LingoLink»**, чтобы изменить сочетания клавиш, шрифт и фон или посмотреть остаток на месяц. Снимки остаются на ПК. Для онлайн-перевода распознанный текст и черновики ответов передаются в OpenAI. Память переводов можно очистить или отключить.

[Как пользоваться LingoLink](docs/LINGOLINK.md) · [Попробовать три режима на примерах](https://stabilink.ru/#lingolink)

![Каталог игровых стратегий StabiLink Desktop: поиск, категории и выбор игры](assets/strategies.png)

На снимках показан интерфейс с демонстрационными данными. В каталоге 50 стратегий — 8 общих и 42 игровых.

<a id="games"></a>
## Игры в StabiLink Desktop: готовые профили подключения

**Все игровые профили (42) доступны бесплатно.** Подписка PRO для выбора стратегии не нужна. Профиль предназначен для проверки сетевого пути, когда фильтрация трафика мешает входу или соединению. Симптом в таблице помогает выбрать сценарий проверки и сам по себе не устанавливает причину сбоя.

| Игра | Когда попробовать | Профили в v4.6.0 |
|---|---|---|
| [**Aion 2 (GLOBAL)**](#aion-2-global) | Не проходит авторизация, таймаут входа, лаунчер или игра не подключается к серверу | Phantom (Aion 2), Phoenix (Aion 2), Phantom (Aion 2 ALT), Argon (Aion 2) |
| [**WARDOGS / Wardogs**](#wardogs) | Ошибка входа, не подключается к матчу, возврат в меню или потеря соединения | Phantom (WARDOGS), Phantom (WARDOGS ALT), Phoenix (WARDOGS), Phoenix (WARDOGS ALT), Argon (WARDOGS) |
| [**Mistfall Hunter**](#mistfall-hunter) | Сервер недоступен, таймаут входа, разрыв подключения к игре | Phantom (MH), Phoenix (MH), Phantom (MH ALT), Argon (Mistfall Hunter) |
| [**PEAK**](#coop) | Не получается подключиться к друзьям или теряется связь при входе в лобби | Phantom (PEAK), Phoenix (PEAK), Phantom (PEAK ALT), Argon (PEAK) |
| [**R.E.P.O. / REPO**](#coop) | Ошибка создания комнаты, входа к друзьям или соединения голосового чата | Phantom (R.E.P.O.), Phoenix (R.E.P.O.), Phantom (R.E.P.O. ALT), Argon (R.E.P.O.) |
| [**Fallout 76**](#fallout-76) | Потеря связи с сервером при подключении к игровому миру | Phantom (Fallout 76), Phoenix (Fallout 76), Phantom (Fallout 76 ALT), Argon (Fallout 76) |
| [**Rainbow Six Siege / R6 Siege**](#rainbow-six-siege) | Ошибка соединения **2-0x0000C015** при входе в матч | Phantom (Rainbow Six Siege), Phoenix (Rainbow Six Siege), Phantom (Rainbow Six Siege ALT), Argon (Rainbow Six Siege) |
| [**Dead by Daylight / DBD**](#dead-by-daylight) | Ошибка подключения к сервисам игры, не удаётся войти | Phantom (Dead by Daylight), Phoenix (Dead by Daylight), Phantom (Dead by Daylight ALT), Argon (Dead by Daylight) |
| [**Marvel Rivals**](#marvel-rivals) | Загрузка матча зависает на **0%**, не устанавливается соединение | Phantom (Marvel Rivals), Phoenix (Marvel Rivals), Phantom (Marvel Rivals ALT), Argon (Marvel Rivals) |
| [**THE FINALS**](#the-finals) | Ошибка **TFGE0001**, проблема связи с сервисом проверки игры | Phantom (THE FINALS), Phoenix (THE FINALS), Phantom (THE FINALS ALT), Argon (THE FINALS) |
| [**Goose Goose Duck**](#goose-goose-duck) | Не удаётся войти в лобби или подключиться к голосовой связи | Argon (Goose Goose Duck) |

<a id="aion-2-global"></a>
### Aion 2 (GLOBAL): ошибка авторизации, входа или подключения

Откройте **«Стратегии → Для игр → Aion 2»** и примените **Phantom (Aion 2)** до запуска игры. Если ошибка входа или соединения сохраняется, полностью закройте игру и лаунчер, затем по одному сравните **Phoenix (Aion 2)**, **Phantom (Aion 2 ALT)** и **Argon (Aion 2)**.

**Game Filter можно оставить включённым.** Адресная область Aion 2 уже входит в профили: добавлять подсети в `list-general.txt` или `ipset-all.txt` не требуется. Правила Discord и YouTube сохранены; проверяйте голос, видео и реальное игровое подключение отдельно.

Работа Aion 2 подтверждена пользовательской проверкой. Это не означает проверки всех вариантов на каждом провайдере или длительной одновременной игры с голосом и видео. Очередь, обслуживание серверов и ограничения аккаунта требуют отдельной проверки.

<a id="wardogs"></a>
### WARDOGS: не подключается к матчу, ошибка входа или разрыв соединения

Если WARDOGS уже работает с обычным **Phantom** или **Argon**, можно остаться на нём. При проблемах с входом или матчем откройте **«Стратегии → Для игр → WARDOGS»**. Начните с **Phantom (WARDOGS)**, затем по одному сравните **Phantom (WARDOGS ALT)**, **Phoenix (WARDOGS)**, **Phoenix (WARDOGS ALT)** и **Argon (WARDOGS)**. Применяйте вариант до запуска игры и проверяйте вход и реальный матч.

Профили дают разные способы подключения веб-сервисов и авторизации с отдельными игровыми правилами. Если Wardogs возвращает в меню, сопоставьте точное время сбоя с журналом StabiLink. Очередь, обслуживание или недоступность серверов WARDOGS требуют отдельной проверки.

### Как развивались игровые стратегии

Мы разделяем веб-подключения, авторизацию игры, игровой транспорт и голос. Это позволяет исправлять, например, открытие YouTube в Phantom (WARDOGS), сохраняя отдельные правила WARDOGS и Discord. Доработки опираются на диагностику, точное время сбоя, сравнение профилей и обезличенные данные, которые пользователь передаёт в поддержку.

Порядок работы: **воспроизвести симптом → сопоставить журнал и сетевую проверку → изменить конкретное правило → сравнить результат → сохранить исправление**. Не каждый таймаут требует нового игрового рецепта: причиной могут быть DNS, маршрут провайдера или сервер игры.

Каталог профилей означает поддержку сценария подключения. Он не является обещанием успешного матча у любого провайдера. Последние DNS-доработки проверялись на контрольной сети и в браузере; длительные матчи и голос для каждой игры требуют отдельного сравнения. Мы не выдаём TCP-отклик за игровой ping и не обещаем прирост FPS от сетевого профиля.

<a id="mistfall-hunter"></a>
### Mistfall Hunter: сервер недоступен, таймаут или потеря соединения

Откройте **«Стратегии → Для игр → Mistfall Hunter»** и начните с **Phantom (MH)**. По полному названию игры вы также найдёте **Phoenix (MH)**, **Phantom (MH ALT)** и **Argon (Mistfall Hunter)**.

При сообщении «Текущий сервер недоступен», возврате в меню или разрыве связи проверяйте варианты по одному. **UE/Fatal Error, видеодрайвер и ошибки античита** относятся к другим причинам: профиль соединения не исправляет любой вылет Mistfall Hunter.

<a id="coop"></a>
### PEAK и R.E.P.O.: подключение к друзьям, лобби и голосовой чат

Выберите нужную игру и примените её Phantom. Если создание комнаты или вход к друзьям не работает, сравните Phoenix, Phantom ALT и Argon для этой же игры. После смены заново проверьте создание лобби, приглашение друга и голосовую связь. Исправная страница магазина или работающий Discord не подтверждают соединение с кооперативной сессией.

<a id="fallout-76"></a>
### Fallout 76: потеря связи с сервером и вход в мир

В каталоге **Fallout 76** начните с Phantom, затем сравните Phoenix, Phantom ALT и Argon. Проверяйте именно вход в игровой мир и дальнейшую сессию. Успешная авторизация в лаунчере не равна исправному соединению игры.

<a id="rainbow-six-siege"></a>
### Rainbow Six Siege: ошибка соединения 2-0x0000C015

Выберите **Rainbow Six Siege**, примените Phantom и повторите вход в матч. Если ошибка 2-0x0000C015 сохраняется, сравните Phoenix, Phantom ALT и Argon. Код ошибки не доказывает фильтрацию трафика: также проверьте состояние серверов игры и обычное подключение.

<a id="dead-by-daylight"></a>
### Dead by Daylight: ошибка подключения к сервисам игры

В разделе **Dead by Daylight** доступны Phantom, Phoenix, Phantom ALT и Argon. Проверьте вход в DBD и подключение к лобби после применения профиля. При массовом сбое сервисов игры смена локальной стратегии может не помочь.

<a id="marvel-rivals"></a>
### Marvel Rivals: загрузка матча зависает на 0%

Выберите **Marvel Rivals** и проверяйте по одному профилю за запуск. Начните с Phantom. При повторном сбое попробуйте Phoenix, Phantom ALT или Argon. Предусмотрена отдельная обработка начала подключения к матчу; первое соединение может занять больше времени. Проверяйте завершение загрузки и игровой процесс, а не только главное меню.

<a id="the-finals"></a>
### THE FINALS: TFGE0001 и конфликт с Оптимизатором

Начните с **Phantom (THE FINALS)**, затем попробуйте **Phoenix (THE FINALS)**. Если игра подключается без Оптимизатора, но перестаёт при его включении, проверьте **Phantom (THE FINALS ALT)**: сервисы игры подключаются напрямую, а общие настройки Discord и YouTube сохраняются. Профиль не отключает проверку игры и не исправляет повреждённые файлы или сбои античита.

<a id="goose-goose-duck"></a>
### Goose Goose Duck

Выберите **Argon (Goose Goose Duck)** до запуска игры. Сравните вход в одну и ту же комнату с друзьями. Голосовой чат проверьте отдельно.

<a id="game-steps"></a>
### Как проверить игровой профиль

1. Обновитесь до **v4.6.0** и закройте игру.
2. Откройте **«Стратегии → Для игр»**, выберите игру или найдите её по полному названию.
3. Выберите профиль и нажмите **«Применить»**. Убедитесь, что Оптимизатор включён и выбранный вариант отображается как активный.
4. Запустите игру; проверьте вход, лобби, матч и голосовой чат.
5. Если сбой повторяется, закройте игру и сравните следующий профиль. Меняйте один вариант за раз; настройку SecureLink оставляйте одинаковой при сравнении.
6. Для поддержки запишите игру, профиль, включённые модули, время сбоя с часовым поясом и результат проверки без Оптимизатора. [Как сообщить об ошибке →](SUPPORT.md)

**Автоподбор проверяет восемь общих стратегий; игровые выбираются вручную.** Проверка сайта не подтверждает работоспособность матча. Профили не гарантируют результат у каждого провайдера, не устраняют серверные аварии и не обещают снижения пинга или отсутствия всех обрывов. [Порядок диагностики →](docs/MODES.md)

<a id="strategies"></a>
## Discord и YouTube: общие стратегии Оптимизатора

Оптимизатор работает локально, доступен бесплатно и сам по себе не меняет внешний IP-адрес. Стратегия — готовый набор настроек обработки соединений.

| Семейство | Когда попробовать |
|---|---|
| **Phantom** | Начальный выбор для сайтов, видео и голосовой связи |
| **Argon** | Альтернатива для ручной проверки, если после смены сети перестал открываться отдельный сервис |
| **Phoenix**, **Phoenix ALT** | Альтернатива, в том числе при долгой проверке обновлений Discord |
| **Phantom Phoenix**, **Phantom Phoenix ALT** | Гибридные варианты с другим способом веб-подключения Discord |
| **Vector**, **Prism** | Дополнительные способы подключения, если предыдущие варианты не подходят сети |

В **«Стратегиях»** нажмите **«Автоподбор» → «Проверить и подобрать»**. StabiLink учитывает удачные варианты в этой сети и перепроверяет результат. Если уже выбран Argon, игровой или собственный профиль, переход нужно подтвердить. Профили для конкретных игр выбирайте вручную.

В дополнительных настройках Оптимизатора можно включить возврат проверенной стратегии при повторных сбоях. Во время игры или звонка переключение приостанавливается. «Запоминать удачные варианты» сохраняет результаты отдельно для каждой сети и адреса сайта.

<a id="modules"></a>
## VPN, DNS и управление подключением

| Модуль | Что делает | Доступ |
|---|---|---|
| **Оптимизатор трафика** | Общие и игровые стратегии, автоподбор, резервные способы подключения | FREE / PRO |
| **Game Filter** | Обработка игрового и голосового трафика внутри Оптимизатора | FREE / PRO |
| **TurboDNS** | Защищённые DNS-запросы и кэш адресов; выбор DNS-сервиса | FREE / PRO |
| **WARP от Cloudflare** | Системное подключение через Cloudflare | FREE / PRO |
| **SecureLink VPN** | Туннельное подключение и маршруты выбранных игр и приложений | PRO |
| **Performance Hub** | Подготовка Windows к игре и восстановление настроек | PRO |
| **Sub URL** | Персональная подписка для клиентов на Android и iOS | PRO |
| **Диагностика, статистика, журналы** | Проверки сервисов, состояние модулей, данные для поддержки | FREE / PRO |

**SecureLink, TurboDNS и WARP включаются по одному.** Оптимизатор трафика может работать отдельно или с любым из этих режимов. В SecureLink можно выбрать установленную игру, её папку или `.exe`; изменения маршрутов применяются при следующем подключении VPN. Маршрутизация через VPN и игровой профиль Оптимизатора — разные настройки. [Матрица совместимости →](docs/MODES.md)

Установленную игру можно направить через SecureLink, даже если её нет среди [11 игр](#games) в каталоге Оптимизатора. После переноса папки игры нажмите **«Проверить файлы»**. Изменения действуют со следующего подключения SecureLink.

<a id="performance"></a>
## Performance Hub: подготовка Windows к игре

Откройте **«Утилиты → Производительность»**. StabiLink проверяет доступные настройки ПК и применяет подходящие изменения для уменьшения фоновой нагрузки.

- **Умный режим:** игровой сценарий после запуска игры и возврат после завершения.
- **Память:** наблюдение за физической ОЗУ, выделенной памятью и доступным запасом; ручное обслуживание низкоприоритетного кэша при подтверждённой нехватке. Автоматического сброса кэша по таймеру нет.
- **Ресурсы игры:** временное снижение приоритета подходящих фоновых программ при перегрузке.
- **Питание:** выбор или создание подходящей схемы, если компьютер поддерживает её.
- **Возврат настроек:** восстановление параметров, питания и временно остановленных служб при отключении.

![Performance Hub — память и подготовка ПК, демонстрационные данные](assets/utilities.png)

У PRO совместный запуск с Оптимизатором трафика включён по умолчанию с учётом сохранённого выбора. Ручное управление также доступно. **Процент готовности на панели — состояние настроек, а не прирост FPS.** Результат зависит от оборудования, игры и фоновой нагрузки. [Центр управления →](docs/CONTROL_CENTER.md)

<a id="interface"></a>
## Компактное окно и Центр управления

В компактном окне нажмите **«Подробнее»**, чтобы посмотреть результаты проверок. Подпись **«Вместе с VPN»** предупреждает, что кнопка питания выключит сразу два режима. В расширенном окне доступны поиск, статистика, диагностика и настройки. Для быстрого перехода к разделу используйте **Ctrl+K**.

<table>
<tr><th>Компактное окно</th><th>Центр управления</th></tr>
<tr><td width="30%"><img src="assets/compact-window.png" alt="Компактное окно StabiLink Desktop 4.6.0, демонстрационные данные" width="280"></td><td><img src="assets/control-center.png" alt="Обзор подключения StabiLink Desktop 4.6.0, демонстрационные данные" width="760"></td></tr>
</table>

[Диагностика](docs/CONTROL_CENTER.md#диагностика) показывает состояние подключения и собирает отчёт для поддержки. В [статистике](docs/CONTROL_CENTER.md#статистика) отдельно видны проверки сервисов, история Оптимизатора на этом ПК и трафик SecureLink по устройствам подписки. TCP-отклик в этой таблице измеряется до контрольных сервисов.

<a id="plans"></a>
## FREE и PRO

| | FREE | PRO |
|---|---|---|
| Устройства в тарифе | 2 | 5 |
| Оптимизатор, игровые профили, Game Filter, TurboDNS, WARP, проверка связи и обновления | Да | Да |
| LingoLink на Windows, Performance Hub, SecureLink и ссылки для подключения телефона | — | Да |
| Стоимость | Бесплатно | 99 ₽ или 70 Telegram Stars за 30 дней на аккаунт |

У LingoLink отдельный месячный лимит аккаунта, общий для всех его устройств. [Подробнее о переводах](docs/LINGOLINK.md#limits).

Актуальные цены, лимиты устройств и условия продления показаны в [личном кабинете](https://apps.stabilink.ru). Для каждого телефона создавайте отдельный слот Sub URL: он занимает место в лимите и позволяет независимо отключить устройство. [Подключить телефон →](docs/KARING.md)

<a id="start"></a>
## Быстрый старт и обновление

**Первый запуск FREE не требует покупки PRO или банковской карты.** Вход в бесплатный аккаунт нужен; его можно создать прямо в приложении по email.

1. **[Скачайте ZIP v4.6.0 для Windows](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip)**. Это готовое приложение. Если открываете [страницу релиза](https://github.com/sany86russ/StabiLink-Desktop/releases/tag/v4.6.0), раскройте **Assets** и выберите `StabiLink-Desktop-v4.6.0-win-x64.zip`; архивы **Source code** для установки не подходят. До запуска сверьте [SHA-256](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip.sha256) по [инструкции проверки](docs/INSTALL.md#проверка-sha-256).
2. В Проводнике нажмите по ZIP правой кнопкой → **«Извлечь все…»**. Распакуйте всё в постоянную папку, например `C:\StabiLink`, затем откройте именно извлечённую папку.
3. Запустите **`StabiLink.Desktop.exe`**. Если Windows скрывает расширения, файл называется **StabiLink.Desktop**, тип **«Приложение»**. Оставьте рядом папки `bin` и `lists`. Отдельного установщика нет; .NET включён в сборку.
4. Подтвердите запрос прав администратора Windows. Прочитайте условия использования, отметьте согласие и нажмите **«Продолжить»**.
5. Откройте **«Email код»** → введите email → **«Получить код»** → введите шесть цифр из письма → **«Проверить код»**. У нового пользователя аккаунт создастся автоматически. Если PRO уже оплачен, используйте тот же аккаунт/email. Пароль, QR и код устройства также доступны; Telegram не обязателен. [Все способы входа](docs/FIRST_START.md).
6. После входа проверьте выбранные параметры в **«Быстрой настройке»**. Нажмите **«Применить настройки»** или **«Настрою вручную»**.
7. Для игры откройте **«Расширенный режим» → «Стратегии» → «Для игр» → ваша игра → профиль → «Применить»**. Для WARDOGS начните с **Phantom (WARDOGS)**. Если Центр управления уже открыт, начинайте со «Стратегии». Включите Оптимизатор большой кнопкой и только затем запускайте игру. PRO и VPN для игровых профилей не нужны.
8. Для Discord/YouTube начните с обычного **Phantom** или **«Автоподбор»** общих стратегий. Проверяйте само видео, голосовой канал или матч. Для игры сравнивайте её профили вручную по одному; автоподбор тестирует общие стратегии.

Как проверить скачивание в PowerShell из папки загрузок:

```powershell
Get-FileHash .\StabiLink-Desktop-v4.6.0-win-x64.zip -Algorithm SHA256
```

SHA-256 публичного ZIP для Windows x64 — `bd4eb88badde6c94033e04afb6e68627f8a0ec3e1c4041592f0859008ea64ce3`.

Сравните результат с файлом `.sha256` из того же релиза. [Подробная установка и помощь при запуске](docs/INSTALL.md).

**Уже пользуетесь StabiLink?** Предпочтителен встроенный обновлятор: он сохраняет настройки и вход. Крестик окна сворачивает приложение в трей; для ручного обновления нужен **«Выход» в меню значка рядом с часами**. Сохраните старую папку, распакуйте новую отдельно и до первого запуска перенесите свой `local.json` на этом же ПК. Не запускайте две копии и не заменяйте работающий EXE. [Пошаговое обновление с сохранением настроек](docs/INSTALL.md#обновление).

<a id="requirements"></a>
## Системные требования

- Windows 10 или Windows 11, **x64**.
- Права администратора для сетевых и системных функций.
- Интернет для входа, проверки подписки и обновлений.
- Готовая сборка содержит необходимую среду выполнения .NET.

Доступность настроек ПК зависит от оборудования, Windows и политик системы. При сравнении подключения отключайте сторонние VPN и сетевые фильтры по одному. Не заменяйте DLL, драйверы или EXE вручную файлами из чужих сборок.

<a id="faq"></a>
## Быстрые ответы: игры, Discord и YouTube

### Игра не подключается — нужен ли PRO или VPN?

Для профилей каталога PRO не требуется. Начните с бесплатного игрового профиля. SecureLink — отдельный вариант PRO; включайте его отдельно для проверки маршрута. [Подробнее →](docs/MODES.md)

### Discord зависает на Checking for updates, Starting или RTC Connecting?

В v4.6.0 сначала проверьте **Phantom** или уже выбранный игровой профиль Phantom. После применения стратегии перезапустите Discord. Если проблема осталась, сравните Phoenix, Phoenix ALT или Phantom Phoenix, затем используйте автоподбор и диагностику. Проверьте отдельно загрузку клиента, вход и голосовой канал. Работа сайта не доказывает исправность звонка. [FAQ →](docs/FAQ.md#discord-youtube)

### YouTube буферизирует или пишет «Нет подключения к интернету»?

Проверьте другие сайты и диагностику. Используйте автоподбор общих стратегий; Vector и Prism дают дополнительные варианты для сети. Состояние браузера, DNS и общий сбой интернета проверяются отдельно.

### Профиль исправит вылет, античит или снизит пинг?

Профили предназначены для соединений. Они не исправляют любые UE/Fatal Error, ошибки видеодрайверов и античита, не обходят бан аккаунта и не устраняют массовые сбои серверов. Performance Hub работает с ресурсами ПК, но гарантированного роста FPS или снижения пинга нет.

### Почему карточка недавней стратегии не включила её?

Карточка выбирает профиль и открывает его категорию. Для смены нажмите **«Применить»**. История трёх вариантов означает ваш выбор, а не подтверждённую работоспособность соединения.

<a id="docs"></a>
## Все руководства и навигация по GitHub

| Руководство | Что внутри |
|---|---|
| [Установка и обновление](docs/INSTALL.md) | Загрузка, SHA-256, распаковка, обновление, удаление |
| [Первый запуск и вход](docs/FIRST_START.md) | Email-код, пароль, QR, код устройства, первые настройки |
| [Центр управления](docs/CONTROL_CENTER.md) | Каталог, игры, история выбора, VPN-маршруты, утилиты |
| [Режимы и диагностика](docs/MODES.md) | Совместимость VPN/DNS, игровой сценарий, поиск причины сбоя |
| [FAQ](docs/FAQ.md) | Игры, Discord, YouTube, обновления, устройства и аккаунт |
| [Sub URL](docs/SUB_URL.md) | Персональные слоты, импорт, смена и потеря телефона |
| [Karing: Android и iPhone](docs/KARING.md) | Пошаговое подключение со скриншотами |
| [LingoLink](docs/LINGOLINK.md) | Перевод, титры, чат, локальная память и остаток на месяц |
| [Приватность и журналы](docs/PRIVACY_AND_LOGS.md) | Сбор отчёта и безопасная передача в поддержку |
| [История версий](CHANGELOG.md) | v4.6.0 и предыдущие релизы |
| [Публикация релизов](docs/RELEASE_PROCESS.md) | Процесс поставки и проверки готового пакета |

[**Все Releases**](https://github.com/sany86russ/StabiLink-Desktop/releases) · [**Сообщить об ошибке**](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) · [Обсуждения](https://github.com/sany86russ/StabiLink-Desktop/discussions) · [Помочь документации](CONTRIBUTING.md)

Для аккаунта, оплаты и полного диагностического архива используйте [личную поддержку](https://t.me/stabilink_bot). О сбоях Desktop сообщайте через GitHub Issues: укажите игру, профиль, модули и время ошибки. Не публикуйте пароли, QR-коды, Sub URL и необработанные журналы. Уязвимости сообщайте по [SECURITY.md](SECURITY.md).

[Новости](https://t.me/stabilink) · [Поддержка](SUPPORT.md) · [Лицензия](LICENSE.md) · [Сторонние компоненты](THIRD_PARTY_NOTICES.md) · [В начало](#navigation)


---

<a id="english"></a>
## StabiLink Desktop — game connectivity, Discord and YouTube on Windows

**Windows 10/11 x64 · 50 strategies · 11 games · Free Optimizer · LingoLink and SecureLink in PRO**

[**Download Windows ZIP v4.6.0**](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip) · [Release history](CHANGELOG.md#v460) · [Website](https://stabilink.ru) · [Account](https://apps.stabilink.ru) · [Русский](#navigation)

StabiLink.Desktop brings connection profiles, secure DNS, selective VPN routing, diagnostics and PC preparation into one Windows app. Try a game profile when traffic filtering prevents sign-in, a lobby connection or joining a match. For everyday services, start with the general Phantom strategy or automatic selection.

This is the official public distribution and documentation repository. **StabiLink application source code is private.** Download the ready-to-run ZIP from Releases. GitHub's automatic “Source code” archives contain this documentation and are not application installers.

### What's new in 4.6.0

- Lower Optimizer CPU use, a faster catalog, redesigned compact and expanded views, settings search with **Ctrl+K** and a notification bell.
- Check Discord and YouTube on the current network before switching strategies. Restore the previous option if needed.
- Find games in the SecureLink library, check moved files, and reconnect to apply the new rules.
- **[LingoLink for PRO](docs/LINGOLINK.md)** translates selected text (**Alt+Ё**), changing subtitles (**Ctrl+Alt+S**) and chat (**Ctrl+Alt+C**). Copy translated replies into the game yourself. [Try the offline examples](https://stabilink.ru/#lingolink).
- Screenshots stay on the PC. Online translation sends recognized text and reply drafts to OpenAI. Windows encrypts local translation memory, enabled by default for up to 30 days. You can clear or disable it. The monthly translation allowance is shared across devices on the account.

### Supported game profiles

All **42 game profiles are free**. The app currently shows Russian labels: open **«Расширенный режим» (Expanded mode) → «Стратегии» (Strategies) → «Для игр» (For games)**, select a profile and click **«Применить» (Apply) before starting the game**. Automatic selection compares eight general strategies; it does not test game sessions.

| Game | Connection scenario | Available profiles |
|---|---|---|
| **[Aion 2 (GLOBAL)](#aion-2-global-en)** | Authorization/login errors, launcher or game connection timeout | Phantom (Aion 2), Phoenix (Aion 2), Phantom (Aion 2 ALT), Argon (Aion 2) |
| **WARDOGS** | Sign-in errors, failed match connection, return to menu | Phantom, Phantom ALT, Phoenix, Phoenix ALT, Argon (WARDOGS) |
| **Mistfall Hunter** | Login timeout or connection loss | Phantom (MH), Phoenix (MH), Phantom (MH ALT), Argon (Mistfall Hunter) |
| **PEAK** | Joining friends or a co-op lobby | Phantom, Phoenix, Phantom ALT, Argon (PEAK) |
| **R.E.P.O.** | Room creation, joining friends or voice connection | Phantom, Phoenix, Phantom ALT, Argon (R.E.P.O.) |
| **Fallout 76** | Connecting to a world or losing the server connection | Phantom, Phoenix, Phantom ALT, Argon (Fallout 76) |
| **Rainbow Six Siege** | Connection errors, including 2-0x0000C015 | Phantom, Phoenix, Phantom ALT, Argon (Rainbow Six Siege) |
| **Dead by Daylight** | Login or game-service connection errors | Phantom, Phoenix, Phantom ALT, Argon (Dead by Daylight) |
| **Marvel Rivals** | Match loading stuck at 0% | Phantom, Phoenix, Phantom ALT, Argon (Marvel Rivals) |
| **THE FINALS** | Service connection errors, including TFGE0001 | Phantom, Phoenix, Phantom ALT, Argon (THE FINALS) |
| **Goose Goose Duck** | Lobby or voice connection issues | Argon (Goose Goose Duck) |

<a id="aion-2-global-en"></a>
**Aion 2 (GLOBAL):** start with **Phantom (Aion 2)** and apply it before launching the game. If needed, close the game and launcher before comparing **Phoenix (Aion 2)**, **Phantom (Aion 2 ALT)** and **Argon (Aion 2)** one at a time. Keep Game Filter enabled and leave `list-general.txt` / `ipset-all.txt` unchanged: the game's address scope is included. Discord/YouTube rules are retained; test actual voice, video and game connection separately. A user reported Aion 2 working; this does not establish every variant, provider or long session.

If WARDOGS already works with the general **Phantom** or **Argon** strategy, you can keep using it. If sign-in or joining a match fails, start with **Phantom (WARDOGS)** and compare the alternatives one at a time. Keep SecureLink settings the same during the comparison. Check sign-in, lobby, a real match and voice independently. THE FINALS ALT keeps the game's connection direct while retaining Discord/YouTube handling.

Symptoms guide troubleshooting; they do not establish the cause of an error. Profiles do not fix every crash, anti-cheat error, account restriction, maintenance window or server outage. No universal ping reduction or FPS increase is promised.

### How profiles improve

Changes are based on reproducible symptoms, timestamps, diagnostics and privacy-reviewed reports users choose to share. Web services, game authentication, game traffic and voice have separate rules. A DNS or browser fix therefore does not need to rewrite a working game path. A controlled network check is not a completed game-session test on every provider.

### FREE and PRO

| Feature | Plan |
|---|---|
| All general/game profiles, Game Filter, TurboDNS, Cloudflare WARP, diagnostics and updates | FREE / PRO |
| SecureLink VPN and selected application/site routing | PRO |
| Performance Hub and game-session summaries | PRO |
| LingoLink screen translation, subtitles and chat on Windows | PRO |
| Personal Sub URL for Android/iPhone clients | PRO |

FREE includes two devices. PRO includes five devices for 99 ₽ or 70 Telegram Stars per account for 30 days. See the [account dashboard](https://apps.stabilink.ru) for current prices and device limits. Each phone should have its own Sub URL slot. Telegram is optional.

**Optimizer**, **SecureLink VPN** and **Performance Hub** have different purposes. A game strategy adjusts Optimizer traffic rules. SecureLink chooses which traffic uses a VPN. Performance Hub manages supported Windows settings and monitors resource pressure. SecureLink, TurboDNS and WARP run one at a time. Traffic Optimizer can run on its own or alongside any one of them.

SecureLink application rules route IPv4. IPv6 is supported for selected domains and explicit IPv6 subnets when the server supports it; an application rule alone is not a system-wide IPv6 capture or kill switch. Local/corporate names and explicit direct exceptions keep their intended route.

### Install and sign in

FREE needs an account but does not require PRO or a payment card. You can create a free account inside the app using your email. The instructions below include the actual Russian button labels shown by the app.

1. **[Download the ready-to-run Windows ZIP](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip)** and its [SHA-256 file](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.0/StabiLink-Desktop-v4.6.0-win-x64.zip.sha256); compare the checksum before running the app. On the [release page](https://github.com/sany86russ/StabiLink-Desktop/releases/tag/v4.6.0), expand **Assets** and choose **StabiLink-Desktop-v4.6.0-win-x64.zip**. GitHub's **Source code** archives are not installers.
2. In File Explorer, right-click the ZIP and choose **Extract All…**. Extract every file to a permanent writable folder, then open that extracted folder.
3. Run **`StabiLink.Desktop.exe`**. When Windows hides extensions, it appears as **StabiLink.Desktop**, type **Application**. Keep the `bin` and `lists` folders beside it. There is no separate setup program; the .NET runtime is included.
4. Approve the Windows administrator prompt. Read the terms, select the consent checkbox if you agree and click **«Продолжить» (Continue)**.
5. Open **«Email код» (Email code)**, enter your email and click **«Получить код» (Get code)**. Enter the six digits from the email, then click **«Проверить код» (Verify code)**. A new email can create a new account. If you already paid for PRO, use the same linked email/account. Telegram is optional; password, QR and device-code sign-in are also available.
6. After sign-in, review the suggested options in **«Быстрая настройка» (Quick setup)**. Choose **«Применить настройки» (Apply settings)** or **«Настрою вручную» (Set up manually)**.
7. For a game, open **«Расширенный режим» → «Стратегии» → «Для игр»**, choose your game and profile, then click **«Применить»**. For WARDOGS start with **Phantom (WARDOGS)**. If Control Center is already open, start at «Стратегии». Enable the Optimizer using the large power button before launching the game. Game profiles need neither PRO nor VPN.
8. For Discord/YouTube start with the general **Phantom** strategy or **«Автоподбор» (Auto-select)**. Auto-select checks your current connection and asks before switching away from Argon, game profiles or custom strategies. Compare game profiles manually. Check the real video, voice call or game after the connection test.

```powershell
Get-FileHash .\StabiLink-Desktop-v4.6.0-win-x64.zip -Algorithm SHA256
```

Compare the result with the release's `.sha256` file. If Windows blocks launch, keep the exact message and contact [support](SUPPORT.md); do not disable antivirus or replace individual runtime files.

### Updating an existing installation

Prefer the built-in updater to retain settings and sign-in. For a manual update, **fully exit using «Выход» (Exit) in the tray menu beside the Windows clock**; the window's X button only hides it in the tray. Keep a copy of the old folder and logs. Extract the new version to a separate permanent folder, then copy your own `local.json` into it **on the same PC, before the first launch**, replacing the clean template. This file can contain account data: keep it private. Do not copy old EXEs, DLLs or runtime folders, and do not run two copies together. Keep the old folder until the new version is checked; review autostart settings after changing the installation path. [Detailed update guide](docs/INSTALL.md#обновление).

### Diagnostics and support

Check one variable at a time: the game/service, exact strategy, Optimizer state, SecureLink state and timestamp with timezone. Reproduce the actual action — voice call, video playback or joining a match — after a service check. TCP handshake timing is not in-game ping.

Open **«Диагностика» (Diagnostics) → «Проверить подключение» (Check connection)** to create a support ZIP on the Windows desktop. StabiLink masks sensitive categories during collection. Review the file and send the full report through private support. Keep credentials, QR codes, subscription links and raw logs out of public Issues.

[Report a bug](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) · [Private account/support help](https://t.me/stabilink_bot) · [Support policy](SUPPORT.md) · [Security](SECURITY.md)

Detailed illustrated guides are currently in Russian: [Install](docs/INSTALL.md), [Sign in](docs/FIRST_START.md), [Control Center](docs/CONTROL_CENTER.md), [Operating modes](docs/MODES.md), [FAQ](docs/FAQ.md), [Karing](docs/KARING.md), [Sub URL](docs/SUB_URL.md), [Privacy and logs](docs/PRIVACY_AND_LOGS.md). The English guide above covers the complete initial installation and connection path.
