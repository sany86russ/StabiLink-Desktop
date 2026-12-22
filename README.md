<a id="top"></a>
<div align="center">

<a id="stabilink-desktop-для-windows"></a>

# StabiLink Desktop

**Выберите подключение для игры, переведите задание на экране и узнайте, что нагружало ПК во время матча.**

[![Последний релиз](https://img.shields.io/github/v/release/sany86russ/StabiLink-Desktop?label=релиз&color=16c7d9)](https://github.com/sany86russ/StabiLink-Desktop/releases/latest) [![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-1d91d0)](#requirements)

### [↓ Скачать StabiLink 4.6.1](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip)

**Windows x64 · ZIP · 143 МиБ** &nbsp; · &nbsp; [English](#english)

[Что нового в 4.6.1](#new) · [Первый запуск](#start) · [Обновление](#update) · [Игры](#games) · [Перевод](#lingolink) · [Тарифы](#plans) · [Все разделы](#navigation)

</div>

Если игра не пускает в лобби, Discord зависает при запуске или YouTube долго загружает видео, начните с **бесплатного Оптимизатора**. Выберите готовый профиль игры или дайте приложению подобрать настройки для Discord и YouTube.

<a id="interface"></a><a id="компактное-окно-и-центр-управления"></a>
<table>
<tr><th>Быстро включить</th><th>Посмотреть, что работает</th></tr>
<tr>
<td width="29%" align="center" valign="middle"><a href="assets/compact-window.png"><img src="assets/compact-window.png" width="270" alt="Компактное окно с кнопкой запуска, выбранной стратегией и откликом SecureLink"></a></td>
<td width="71%" align="center" valign="middle"><a href="assets/control-center.png"><img src="assets/control-center.png" width="720" alt="Расширенный режим с результатами проверки сервисов и управлением подключением"></a></td>
</tr>
<tr><td valign="top"><b>Компактный режим</b><br>Кнопка запуска, время сеанса и выбранный профиль.</td><td valign="top"><b>Центр управления</b><br>Проверка сервисов, выбор игр, диагностика и настройки. Нажмите <kbd>Ctrl</kbd> + <kbd>K</kbd> для поиска.</td></tr>
</table>

<sub>На снимках показан пример интерфейса с демонстрационными данными. В версии 4.6.1 изменились настройки приложений, перевода и автозапуска.</sub>

**В PRO** можно [переводить реплики и чат поверх игры](#lingolink), [направлять выбранные приложения через VPN](#modules) и [готовить ПК к игре](#performance). Для игровых профилей и автоподбора достаточно FREE.

<a id="start"></a>
## Быстрый старт и обновление

1. **[Скачайте архив для Windows](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip)** и выберите в Проводнике **«Извлечь все…»**. Подойдёт постоянная папка, например `C:\StabiLink`. Оставьте рядом с приложением папки `bin` и `lists`.
2. **Запустите `StabiLink.Desktop.exe`** из распакованной папки. Подтвердите запрос Windows, ознакомьтесь с условиями и нажмите **«Продолжить»**. В архив уже входит .NET.
3. **Войдите по почте.** Нажмите **«Email код»**, укажите адрес и выберите **«Получить код»**. Введите шесть цифр из письма и нажмите **«Проверить код»**. Первый вход создаст бесплатный аккаунт. Если у вас есть PRO, войдите в тот же аккаунт.

> [!TIP]
> Чтобы начать бесплатно, достаточно доступа к почте. Для входа по коду не понадобятся пароль, Telegram и банковская карта. [Другие способы входа и снимки экранов →](docs/FIRST_START.md)

В **«Быстрой настройке»** выберите **«Применить настройки»** или **«Настрою вручную»**. Из компактного окна перейдите в **«Расширенный режим»** и откройте **«Стратегии»**.

| Задача | Первые действия |
|---|---|
| 🎮 Войти в игру | **Для игр** → [ваша игра](#games) → профиль → **Применить**. Включите Оптимизатор, запустите игру и попробуйте войти в матч. |
| 🎧 Discord | **Автоподбор** → **Проверить и подобрать**. Перезапустите Discord и войдите в голосовой канал. |
| ▶ YouTube | Оставьте **Phantom** или запустите [автоподбор](#strategies). Откройте видео и перемотайте его вперёд. |

<details>
<summary><b>Какой файл выбрать на GitHub и как проверить загрузку</b></summary>

Откройте [Releases](https://github.com/sany86russ/StabiLink-Desktop/releases/latest) → **Assets** и выберите [StabiLink-Desktop-v4.6.1-win-x64.zip](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip). На этой странице размещены готовые выпуски, руководства и обсуждения. Исходный код приложения закрыт. В автоматических архивах GitHub **Source code** лежат материалы этой страницы.

Если Проводник скрывает расширения, ищите **StabiLink.Desktop** с типом **«Приложение»**. Отдельного установщика нет. Для проверки архива откройте PowerShell в папке загрузок и выполните команду.

```powershell
Get-FileHash .\StabiLink-Desktop-v4.6.1-win-x64.zip -Algorithm SHA256
```

SHA-256 публичного ZIP для Windows x64 — `234cd4bfddb0986f62576494b4cadce790718b8545329596730ea8d344ca244f`.

До первого запуска сравните результат с [контрольной суммой](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip.sha256) на [странице выпуска](https://github.com/sany86russ/StabiLink-Desktop/releases/tag/v4.6.1). [Как проверить SHA-256](docs/INSTALL.md#проверка-sha-256). [Подробная установка и помощь при запуске](docs/INSTALL.md).

Архив содержит файлы приложения без внешней папки. При распаковке укажите отдельный каталог. В инструкции внутри архива сокращённое имя `StabiLink.zip` означает скачанный ZIP с номером версии.

</details>

<a id="update"></a>
<details>
<summary><b>Как обновиться и сохранить настройки</b></summary>

Для продолжения работы со старых версий требуется обновление до 4.6.1 или новее. Используйте встроенное обновление, чтобы сохранить настройки и вход. Для ручной установки откройте меню значка StabiLink рядом с часами и нажмите **«Выход»**. Крестик окна сворачивает приложение в трей.

Сохраните старую папку. Распакуйте новую версию отдельно и до первого запуска перенесите свой `local.json` на том же ПК. Не запускайте две копии одновременно и не заменяйте работающий EXE. [Пошаговое обновление](docs/INSTALL.md#обновление).

</details>

<a id="requirements"></a>
## Системные требования

Windows 10 или 11 **x64**, права администратора для сетевых функций и доступ в интернет для входа, проверки подписки и обновлений. Доступность настроек ПК зависит от оборудования и политик Windows. При поиске причины сбоя отключайте сторонние VPN и сетевые фильтры по одному. Используйте файлы, драйверы и библиотеки из официального выпуска.

<a id="navigation"></a>
## Найти нужное

| Ваша задача | Куда перейти |
|---|---|
| Скачать, установить, войти | [Быстрый старт](#start) · [Установка](docs/INSTALL.md) · [Авторизация](docs/FIRST_START.md) |
| Исправить подключение к игре | [Каталог 11 игр](#games) · [Aion 2 (GLOBAL)](#aion-2-global) · [WARDOGS](#wardogs) · [Mistfall Hunter](#mistfall-hunter) · [Порядок проверки](#game-steps) |
| Подключить Discord или YouTube | [Общие стратегии](#strategies) · [Ответы о сервисах](#faq) |
| Перевести задание, диалог или чат | [Горячие клавиши](#lingolink) · [Настройка LingoLink](docs/LINGOLINK.md) · [Живой пример](https://stabilink.ru/#lingolink) |
| Выбрать VPN, DNS и совместный режим | [Модули](#modules) · [Совместимость и диагностика](docs/MODES.md) |
| Подготовить ПК к игре | [Performance Hub](#performance) · [Утилиты](docs/CONTROL_CENTER.md#утилиты) |
| Подключить Android или iPhone | [Karing со скриншотами](docs/KARING.md) · [Sub URL](docs/SUB_URL.md) |
| Найти инструкцию или сообщить о сбое | [Все руководства](#docs) · [FAQ](docs/FAQ.md) · [Поддержка](SUPPORT.md) · [Создать Issue](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) |
| Посмотреть изменения | [Возможности 4.6.1](#new) · [Все версии](CHANGELOG.md) |
| Управлять устройствами и подпиской | [FREE и PRO](#plans) · [Личный кабинет](https://apps.stabilink.ru/subscription) · [Сайт StabiLink](https://stabilink.ru) |

<a id="plans"></a>
## FREE и PRO

**FREE действует бессрочно.** Для всех устройств действует один тариф аккаунта.

| Возможность | FREE | PRO |
|:---|:---:|:---:|
| Устройства в базовом тарифе | **2** | **5** |
| 8 общих стратегий и 42 игровых профиля | ✓ | ✓ |
| Автоподбор для Discord и YouTube, Game Filter | ✓ | ✓ |
| TurboDNS и WARP от Cloudflare | ✓ | ✓ |
| Диагностика, восстановление и обновления | ✓ | ✓ |
| [LingoLink 2.0](#lingolink) · перевод на месте надписей, титры, чат и словарь | — | ✓ |
| [Performance Hub 2.0](#performance) · режим для каждой игры и отчёт после матча | — | ✓ |
| [SecureLink 2](#modules) · VPN по правилам игр, приложений и сайтов | — | ✓ |
| [Karing и Happ](docs/KARING.md) · VPN на Android и iPhone | — | ✓ |
| **Стоимость** | **Бесплатно** | **149 ₽ или 105 ⭐ за 30 дней** |

- **Сетевой трафик.** Оба тарифа без ограничения скорости и объёма со стороны StabiLink. Реальная скорость зависит от сети и выбранного маршрута.
- **Переводы.** В LingoLink свой [месячный лимит](docs/LINGOLINK.md#limits) на все устройства аккаунта. Повторный показ перевода из памяти компьютера лимит не расходует.
- **Устройства.** Компьютер и каждая персональная ссылка для телефона занимают по одному месту. Например, два ПК и два телефона займут четыре из пяти мест PRO. Ссылки можно отключать по отдельности.

| Срок PRO | Скидка на PRO | За весь срок | Telegram Stars | За 5 доп. мест | Бонус каждому за первую покупку по приглашению |
|---|---:|---:|---:|---:|---:|
| 30 дней | — | 149 ₽ | 105 ⭐ | 70 ₽ | 10 дней |
| 60 дней | 5% | 283,10 ₽ | 200 ⭐ | 140 ₽ | 14 дней |
| 180 дней | 7% | 831,42 ₽ | 586 ⭐ | 420 ₽ | 21 день |
| 364 дня | 10% | 1 609,20 ₽ | 1 134 ⭐ | 840 ₽ | 30 дней |

**Продление и места.** Срок добавится к действующему PRO. В 364 дня входят 4 дня в подарок. Пакет из пяти мест стоит 70 ₽ за 30 дней. При докупке оплачивается остаток срока. При продлении стоимость всех платных мест входит в общий счёт в рублях. Например, 60 дней с одним пакетом стоят 423,10 ₽. Бонусные места бесплатны. Stars доступны в Telegram для PRO без платных расширений.

**Бонус за приглашение.** В [разделе «Пригласить друга»](https://apps.stabilink.ru/referrals) скопируйте ссылку или код. Друг принимает приглашение в первые 7 дней после регистрации, до первой покупки. Через 14 дней после оплаты PRO без возврата бонус получит каждый из вас. Покупка мест и продления повторного бонуса не дают.

[Проверить стоимость продления в кабинете →](https://apps.stabilink.ru/subscription) &nbsp; · &nbsp; [Подключить телефон →](docs/KARING.md)

<a id="new"></a>
## Что нового в 4.6.1

<a href="CHANGELOG.md#v461"><img align="right" src="assets/stabilink-v3.png" width="216" alt="StabiLink 4.6.1. Меньше нагрузки на ПК, выбор игр для VPN, перевод и отчёт после матча"></a>

**Больше ресурсов для игры.** Desktop занимает меньше оперативной памяти даже в трее. Оптимизатор трафика пропускает лишние проверки во время матча, звонка или просмотра видео. Эти изменения работают и на FREE.

В PRO обновили сразу три инструмента.

- [**SecureLink 2**](#modules) различает две программы на одном сервере. Выберите, какую из них подключать через VPN.
- [**LingoLink 2.0**](#lingolink) показывает перевод на месте текста. Можно запомнить область экрана, исправить имя героя в словаре и ответить команде на её языке.
- [**Performance Hub 2.0**](#performance) запоминает режим для каждой игры. После матча сравните нагрузку с предыдущим сеансом и проверьте, хватало ли памяти.

<br clear="all">

**Повторить подключение при входе в Windows** можно в «Настройки» → «Автоматизация». Включите «Запускать с Windows» и нажмите «Как сейчас». Чтобы быстро найти и закрепить действие, используйте **Ctrl+K** и **Ctrl+D**.

[Все изменения](CHANGELOG.md#v461) · [Скачать ZIP для Windows x64](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip)

<a id="lingolink"></a>
## LingoLink 2.0 · Перевод поверх игры в PRO

[**Попробовать перевод в браузере →**](https://stabilink.ru/#lingolink) &nbsp; · &nbsp; [Открыть руководство со снимками](docs/LINGOLINK.md)

На Windows откройте **«Утилиты» → «LingoLink»** и выберите язык перевода. Для первого раза попробуйте перевести одну строку задания.

| Режим и клавиши | Что увидите |
|---|---|
| Перевести на месте<br>**Ctrl+Alt+T** | Обведите задание. На 45 секунд поверх него появится перевод. Удерживайте левый Shift для просмотра оригинала. |
| Понять задание<br><kbd>Alt+Ё</kbd> | Обведите текст. Перевод появится поверх игры. |
| Следить за диалогом<br><kbd>Ctrl+Alt+S</kbd> | Один раз выберите область титров. Перевод обновляется вместе с репликами. |
| Ответить команде<br><kbd>Ctrl+Alt+C</kbd> | Читайте сообщения на своём языке и копируйте переведённый ответ в игру. |

<div align="center">

[<img src="assets/lingolink-chat.png" width="330" alt="Чат LingoLink с примером перевода и полем ответа">](assets/lingolink-chat.png)

</div>

Нажмите **«Запомнить»**, чтобы вернуть область и расположение перевода при следующем запуске. Для титров и чата нажмите **«Стоп»**, когда закончите. Проверьте текст кнопкой **«Проверить распознавание»** без расхода лимита.

<details>
<summary><b>Что остаётся на компьютере и как расходуется лимит</b></summary>

Снимки остаются на вашем ПК. Для онлайн-перевода в OpenAI передаются распознанный текст и черновики ответов. По желанию можно добавить контекст диалога. Дополнительный текст расходует до 160 символов на запрос. Не выделяйте личные данные и пароли.

По умолчанию Windows шифрует локальную память переводов. Подходящие фразы можно повторно использовать в том же приложении до 30 дней. Память можно очистить или отключить. Вверху [настроек LingoLink](assets/lingolink.png) видны остаток запросов и символов на месяц и дата обновления. Новые онлайн-переводы зависят и от общего запаса сервиса.

</details>

<a id="games"></a>
## Игры в StabiLink Desktop: готовые профили подключения

Все **42 профиля для 11 игр** входят в FREE. В таблице найдите игру и первый вариант для проверки. Нажмите на название, чтобы перейти к подробностям и другим вариантам. Симптом подсказывает, что проверить, но у одной и той же ошибки могут быть разные причины.

| Игра | С чего начать |
|---|---|
| [**Aion 2 (GLOBAL)**](#aion-2-global) | **Phantom (Aion 2)**<br>Не проходит авторизация, таймаут входа, лаунчер или игра не подключается к серверу |
| [**WARDOGS / Wardogs**](#wardogs) | **Phantom (WARDOGS)**<br>Ошибка входа, не подключается к матчу, возврат в меню или потеря соединения |
| [**Mistfall Hunter**](#mistfall-hunter) | **Phantom (MH)**<br>Сервер недоступен, таймаут входа, разрыв подключения к игре |
| [**PEAK**](#coop) | **Phantom (PEAK)**<br>Не получается подключиться к друзьям или теряется связь при входе в лобби |
| [**R.E.P.O. / REPO**](#coop) | **Phantom (R.E.P.O.)**<br>Ошибка создания комнаты, входа к друзьям или соединения голосового чата |
| [**Fallout 76**](#fallout-76) | **Phantom (Fallout 76)**<br>Потеря связи с сервером при подключении к игровому миру |
| [**Rainbow Six Siege / R6 Siege**](#rainbow-six-siege) | **Phantom (Rainbow Six Siege)**<br>Ошибка соединения **2-0x0000C015** при входе в матч |
| [**Dead by Daylight / DBD**](#dead-by-daylight) | **Phantom (Dead by Daylight)**<br>Ошибка подключения к сервисам игры, не удаётся войти |
| [**Marvel Rivals**](#marvel-rivals) | **Phantom (Marvel Rivals)**<br>Загрузка матча зависает на **0%**, не устанавливается соединение |
| [**THE FINALS**](#the-finals) | **Phantom (THE FINALS)**<br>Ошибка **TFGE0001**, проблема связи с сервисом проверки игры |
| [**Goose Goose Duck**](#goose-goose-duck) | **Argon (Goose Goose Duck)**<br>Не удаётся войти в лобби или подключиться к голосовой связи |

<a id="game-steps"></a>
### Как проверить игровой профиль

1. Обновитесь до **4.6.1**, закройте игру и откройте **«Стратегии» → «Для игр»**.
2. Найдите игру по названию. Выберите профиль и нажмите **«Применить»**. Убедитесь, что Оптимизатор включён и нужный профиль активен.
3. Запустите игру. Проверьте вход, лобби, матч и голосовой чат по отдельности.
4. Если проблема осталась, закройте игру и попробуйте следующий вариант. Меняйте только один параметр за раз, сохраняя настройки SecureLink.

> [!NOTE]
> **Игровой профиль выбирают вручную.** Автоподбор проверяет восемь общих стратегий для Discord и YouTube. Даже если сайт открывается, подключение к матчу стоит проверить в самой игре.

<details>
<summary><b>Где найти игры в каталоге стратегий</b></summary>

![Каталог игровых стратегий StabiLink Desktop: поиск, категории и выбор игры](assets/strategies.png)

В каталоге 50 стратегий. Восемь общих вариантов подходят для проверки сервисов, остальные 42 собраны по играм.

</details>

<a id="aion-2-global"></a>
<a id="aion-2-global-ошибка-авторизации-входа-или-подключения"></a>
<details>
<summary><b>Aion 2 (GLOBAL) · ошибка авторизации, входа или подключения</b></summary>

Откройте **«Стратегии → Для игр → Aion 2»** и примените **Phantom (Aion 2)** до запуска игры. Если ошибка входа или соединения сохраняется, полностью закройте игру и лаунчер, затем по одному сравните **Phoenix (Aion 2)**, **Phantom (Aion 2 ALT)** и **Argon (Aion 2)**.

**Game Filter можно оставить включённым.** Адресная область Aion 2 уже входит в профили. Добавлять подсети в `list-general.txt` или `ipset-all.txt` не требуется. Правила Discord и YouTube сохранены. Проверяйте голос, видео и реальное игровое подключение отдельно.

Работа Aion 2 подтверждена пользовательской проверкой. Это не означает проверки всех вариантов на каждом провайдере или длительной одновременной игры с голосом и видео. Очередь, обслуживание серверов и ограничения аккаунта требуют отдельной проверки.

`Phantom (Aion 2)` · `Phoenix (Aion 2)` · `Phantom (Aion 2 ALT)` · `Argon (Aion 2)`

</details>

<a id="wardogs"></a>
<a id="wardogs-не-подключается-к-матчу-ошибка-входа-или-разрыв-соединения"></a>
<details>
<summary><b>WARDOGS · не подключается к матчу, ошибка входа или разрыв соединения</b></summary>

Если WARDOGS уже работает с обычным **Phantom** или **Argon**, можно остаться на нём. При проблемах с входом или матчем откройте **«Стратегии → Для игр → WARDOGS»**. Начните с **Phantom (WARDOGS)**, затем по одному сравните **Phantom (WARDOGS ALT)**, **Phoenix (WARDOGS)**, **Phoenix (WARDOGS ALT)** и **Argon (WARDOGS)**. Применяйте вариант до запуска игры и проверяйте вход и реальный матч.

Профили дают разные способы подключения веб-сервисов и авторизации с отдельными игровыми правилами. Если Wardogs возвращает в меню, сопоставьте точное время сбоя с журналом StabiLink. Очередь, обслуживание или недоступность серверов WARDOGS требуют отдельной проверки.

`Phantom (WARDOGS)` · `Phantom (WARDOGS ALT)` · `Phoenix (WARDOGS)` · `Phoenix (WARDOGS ALT)` · `Argon (WARDOGS)`

</details>

<a id="mistfall-hunter"></a>
<a id="mistfall-hunter-сервер-недоступен-таймаут-или-потеря-соединения"></a>
<details>
<summary><b>Mistfall Hunter · сервер недоступен, таймаут или потеря соединения</b></summary>

Откройте **«Стратегии → Для игр → Mistfall Hunter»** и начните с **Phantom (MH)**. По полному названию игры вы также найдёте **Phoenix (MH)**, **Phantom (MH ALT)** и **Argon (Mistfall Hunter)**.

При сообщении «Текущий сервер недоступен», возврате в меню или разрыве связи проверяйте варианты по одному. **UE/Fatal Error, видеодрайвер и ошибки античита** относятся к другим причинам. Профиль соединения не исправляет любой вылет Mistfall Hunter.

`Phantom (MH)` · `Phoenix (MH)` · `Phantom (MH ALT)` · `Argon (Mistfall Hunter)`

</details>

<a id="coop"></a>
<a id="peak-и-repo-подключение-к-друзьям-лобби-и-голосовой-чат"></a>
<details>
<summary><b>PEAK и R.E.P.O. · подключение к друзьям, лобби и голосовой чат</b></summary>

Выберите нужную игру и примените её Phantom. Если создание комнаты или вход к друзьям не работает, сравните Phoenix, Phantom ALT и Argon для этой же игры. После смены заново проверьте создание лобби, приглашение друга и голосовую связь. Исправная страница магазина или работающий Discord не подтверждают соединение с кооперативной сессией.

`Phantom (PEAK)` · `Phoenix (PEAK)` · `Phantom (PEAK ALT)` · `Argon (PEAK)`

`Phantom (R.E.P.O.)` · `Phoenix (R.E.P.O.)` · `Phantom (R.E.P.O. ALT)` · `Argon (R.E.P.O.)`

</details>

<a id="fallout-76"></a>
<a id="fallout-76-потеря-связи-с-сервером-и-вход-в-мир"></a>
<details>
<summary><b>Fallout 76 · потеря связи с сервером и вход в мир</b></summary>

В каталоге **Fallout 76** начните с Phantom, затем сравните Phoenix, Phantom ALT и Argon. Проверяйте именно вход в игровой мир и дальнейшую сессию. Успешная авторизация в лаунчере не равна исправному соединению игры.

`Phantom (Fallout 76)` · `Phoenix (Fallout 76)` · `Phantom (Fallout 76 ALT)` · `Argon (Fallout 76)`

</details>

<a id="rainbow-six-siege"></a>
<a id="rainbow-six-siege-ошибка-соединения-2-0x0000c015"></a>
<details>
<summary><b>Rainbow Six Siege · ошибка соединения 2-0x0000C015</b></summary>

Выберите **Rainbow Six Siege**, примените Phantom и повторите вход в матч. Если ошибка 2-0x0000C015 сохраняется, сравните Phoenix, Phantom ALT и Argon. Код ошибки не доказывает фильтрацию трафика. Также проверьте состояние серверов игры и обычное подключение.

`Phantom (Rainbow Six Siege)` · `Phoenix (Rainbow Six Siege)` · `Phantom (Rainbow Six Siege ALT)` · `Argon (Rainbow Six Siege)`

</details>

<a id="dead-by-daylight"></a>
<a id="dead-by-daylight-ошибка-подключения-к-сервисам-игры"></a>
<details>
<summary><b>Dead by Daylight · ошибка подключения к сервисам игры</b></summary>

В разделе **Dead by Daylight** доступны Phantom, Phoenix, Phantom ALT и Argon. Проверьте вход в DBD и подключение к лобби после применения профиля. При массовом сбое сервисов игры смена локальной стратегии может не помочь.

`Phantom (Dead by Daylight)` · `Phoenix (Dead by Daylight)` · `Phantom (Dead by Daylight ALT)` · `Argon (Dead by Daylight)`

</details>

<a id="marvel-rivals"></a>
<a id="marvel-rivals-загрузка-матча-зависает-на-0"></a>
<details>
<summary><b>Marvel Rivals · загрузка матча зависает на 0%</b></summary>

Выберите **Marvel Rivals** и проверяйте по одному профилю за запуск. Начните с Phantom. При повторном сбое попробуйте Phoenix, Phantom ALT или Argon. Предусмотрена отдельная обработка начала подключения к матчу. Первое соединение может занять больше времени. Дождитесь загрузки и проверьте сам матч.

`Phantom (Marvel Rivals)` · `Phoenix (Marvel Rivals)` · `Phantom (Marvel Rivals ALT)` · `Argon (Marvel Rivals)`

</details>

<a id="the-finals"></a>
<a id="the-finals-tfge0001-и-конфликт-с-оптимизатором"></a>
<details>
<summary><b>THE FINALS · TFGE0001 и конфликт с Оптимизатором</b></summary>

Начните с **Phantom (THE FINALS)**, затем попробуйте **Phoenix (THE FINALS)**. Если игра подключается без Оптимизатора, но перестаёт при его включении, проверьте **Phantom (THE FINALS ALT)**. Сервисы игры подключаются напрямую, а общие настройки Discord и YouTube сохраняются. Профиль не отключает проверку игры и не исправляет повреждённые файлы или сбои античита.

`Phantom (THE FINALS)` · `Phoenix (THE FINALS)` · `Phantom (THE FINALS ALT)` · `Argon (THE FINALS)`

</details>

<a id="goose-goose-duck"></a>
<details>
<summary><b>Goose Goose Duck</b></summary>

Выберите **Argon (Goose Goose Duck)** до запуска игры. Сравните вход в одну и ту же комнату с друзьями. Голосовой чат проверьте отдельно.

`Argon (Goose Goose Duck)`

</details>

<a id="как-развивались-игровые-стратегии"></a>
<details>
<summary><b>Почему для одной игры есть несколько профилей</b></summary>

Авторизация в игре, сам матч, голос и сайты могут использовать разные соединения. Например, можно исправить открытие YouTube в Phantom (WARDOGS) и сохранить рабочие настройки WARDOGS и Discord.

Мы воспроизводим сбой, сверяем время с журналом и результатами проверки сети, затем меняем конкретное правило и сравниваем результат. Для этого используем в том числе обезличенные данные, которые игроки передают в поддержку. Причиной задержки может оказаться DNS, маршрут провайдера или игровой сервер.

Доработки DNS проверялись в контрольной сети и браузере. Для проверки голоса и стабильности долгого матча важны условия конкретной игры и провайдера. Время ответа на сетевую проверку может отличаться от пинга в игре.

</details>

**Если проблема остаётся**, запишите игру, профиль, включённые модули, точное время с часовым поясом и результат без Оптимизатора. [Порядок диагностики](docs/MODES.md) · [Как сообщить об ошибке](SUPPORT.md)

<a id="strategies"></a>
## Discord и YouTube: общие стратегии Оптимизатора

Оптимизатор работает локально, доступен бесплатно и сам по себе не меняет внешний IP-адрес. Стратегия — готовый набор настроек обработки соединений.

**Сначала попробуйте автоподбор.** Откройте **«Стратегии» → «Автоподбор» → «Проверить и подобрать»**. StabiLink учитывает удачные варианты в вашей сети и перепроверяет результат. Если уже выбран Argon, игровой или собственный профиль, переход нужно подтвердить.

<details>
<summary><b>Как выбрать одну из восьми общих стратегий вручную</b></summary>

| Семейство | Когда попробовать |
|---|---|
| **Phantom** | Начальный выбор для сайтов, видео и голосовой связи |
| **Argon** | Альтернатива для ручной проверки, если после смены сети перестал открываться отдельный сервис |
| **Phoenix**, **Phoenix ALT** | Альтернатива, в том числе при долгой проверке обновлений Discord |
| **Phantom Phoenix**, **Phantom Phoenix ALT** | Гибридные варианты с другим способом веб-подключения Discord |
| **Vector**, **Prism** | Дополнительные способы подключения, если предыдущие варианты не подходят сети |

В дополнительных настройках Оптимизатора можно включить возврат проверенной стратегии при повторных сбоях. Во время игры или звонка переключение приостанавливается. «Запоминать удачные варианты» сохраняет результаты отдельно для каждой сети и адреса сайта.

</details>

<a id="modules"></a>
## VPN, DNS и управление подключением

| Модуль | Возможности |
|---|---|
| **Оптимизатор трафика**<br><sub>FREE / PRO</sub> | Общие и игровые стратегии, автоподбор, резервные способы подключения |
| **Game Filter**<br><sub>FREE / PRO</sub> | Обработка игрового и голосового трафика внутри Оптимизатора |
| **TurboDNS**<br><sub>FREE / PRO</sub> | Защищённые DNS-запросы, выбор сервиса и кэш адресов |
| **WARP от Cloudflare**<br><sub>FREE / PRO</sub> | Системное подключение через Cloudflare |
| **SecureLink 2**<br><sub>PRO</sub> | VPN для выбранных приложений, сайтов и сетевых адресов |
| **LingoLink 2.0**<br><sub>PRO</sub> | Перевод на экране, титры, чат, игровые профили и словарь |
| **Performance Hub 2.0**<br><sub>PRO</sub> | Подготовка Windows, режим на игру и сравнение матчей |
| **Sub URL**<br><sub>PRO</sub> | Персональная подписка для клиентов на Android и iOS |
| **Диагностика, статистика, журналы**<br><sub>FREE / PRO</sub> | Проверки сервисов, состояние модулей, данные для поддержки |

**Можно ли включить всё сразу?** Выберите один режим подключения — SecureLink, TurboDNS или WARP. Оптимизатор работает отдельно или вместе с любым из них. [Таблица совместимости →](docs/MODES.md)

### SecureLink 2 · PRO

1. Включите Оптимизатор трафика. Откройте **«Подключение» → SecureLink → «Игры и приложения»**. Найдите игру в библиотеке или укажите её сетевой EXE. Можно добавить игру, которой нет в [каталоге стратегий](#games).
2. Подключите SecureLink. С работающим Оптимизатором второй движок выбирается автоматически. Если включили Оптимизатор позднее, переподключите SecureLink между матчами. Автономное подключение без Оптимизатора тоже доступно.
3. Запустите игру после подключения. Если меняли правила, сначала переподключите SecureLink и перезапустите игру. После переноса папки нажмите **«Проверить файлы»**.

Две программы могут обращаться к одному серверу. SecureLink 2 различает их соединения по приложению. Правила сайтов, сетевых адресов и прямые исключения учитываются отдельно. Остальной трафик идёт напрямую с учётом настроек Оптимизатора. [Подробнее о маршрутах и отчёте](docs/MODES.md#securelink2).

<a id="performance"></a>
## Performance Hub 2.0 · Подготовка и разбор матча

Откройте **«Утилиты» → «Производительность»** в PRO. Перед запуском проверьте запас памяти и питания. В «Умном» режиме задайте сценарий для игры. **«Авто»** даёт игре приоритет при нагрузке, **«С записью»** сохраняет фоновую запись Xbox, **«Наблюдать»** собирает статистику без изменения настроек.

После выхода из игры выберите **«К отчёту»**. В «Аналитике» можно сопоставить два матча по нагрузке на процессор, видеокарту и память. На компьютере хранится до 20 отчётов за 30 дней.

| Что можно сделать | Как это работает |
|---|---|
| Включить умный режим | Игровые настройки включаются при запуске игры и отключаются после выхода. |
| Проверить память | Видны занятая память, выделенный объём и запас. При нехватке можно вручную освободить низкоприоритетный кэш. Автоматической очистки по таймеру нет. |
| Освободить ресурсы | При перегрузке приложение временно снижает приоритет подходящих фоновых программ. |
| Настроить питание | Можно выбрать или создать схему питания, если ПК это поддерживает. |
| Вернуть настройки | При отключении восстанавливаются параметры, питание и временно остановленные службы. |

В PRO совместный запуск с Оптимизатором включён по умолчанию. Если вы меняли эту настройку, приложение учитывает ваш выбор. Можно управлять режимами вручную.

<details>
<summary><b>Посмотреть панель Performance Hub и узнать, что означает готовность</b></summary>

![Performance Hub — память и подготовка ПК, демонстрационные данные](assets/utilities.png)

Процент готовности показывает, какая часть настроек применена. Фактическая частота кадров зависит от игры, компьютера и фоновых задач. [Центр управления →](docs/CONTROL_CENTER.md)

</details>

<a id="faq"></a>
## Быстрые ответы: игры, Discord и YouTube

[Диагностика](docs/CONTROL_CENTER.md#диагностика) показывает состояние подключения и собирает отчёт для поддержки. В [статистике](docs/CONTROL_CENTER.md#статистика) отдельно видны проверки сервисов, история Оптимизатора на этом ПК и трафик SecureLink по устройствам подписки. TCP-отклик в этой таблице измеряется до контрольных сервисов.

### Игра не подключается — нужен ли PRO или VPN?

Для профилей каталога PRO не требуется. Начните с бесплатного игрового профиля. SecureLink — отдельный вариант PRO. Включайте его отдельно для проверки маршрута. [Подробнее →](docs/MODES.md)

### Discord зависает на Checking for updates, Starting или RTC Connecting?

В v4.6.1 сначала проверьте **Phantom** или уже выбранный игровой профиль Phantom. После применения стратегии перезапустите Discord. Если проблема осталась, сравните Phoenix, Phoenix ALT или Phantom Phoenix, затем используйте автоподбор и диагностику. Проверьте отдельно загрузку клиента, вход и голосовой канал. Работа сайта не доказывает исправность звонка. [FAQ →](docs/FAQ.md#discord-youtube)

### YouTube буферизирует или пишет «Нет подключения к интернету»?

Проверьте другие сайты и диагностику. Используйте автоподбор общих стратегий. Vector и Prism дают дополнительные варианты для сети. Состояние браузера, DNS и общий сбой интернета проверяются отдельно.

### Профиль исправит вылет, античит или снизит пинг?

Профили предназначены для соединений. Они не исправляют любые UE/Fatal Error, ошибки видеодрайверов и античита, не обходят бан аккаунта и не устраняют массовые сбои серверов. Performance Hub работает с ресурсами ПК, но гарантированного роста FPS или снижения пинга нет.

### Почему карточка недавней стратегии не включила её?

Карточка выбирает профиль и открывает его категорию. Для смены нажмите **«Применить»**. История трёх вариантов помогает вернуться к недавнему выбору. Проверьте, как он работает в вашей сети.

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
| [История версий](CHANGELOG.md) | v4.6.1 и предыдущие релизы |
| [Публикация релизов](docs/RELEASE_PROCESS.md) | Процесс поставки и проверки готового пакета |

[**Все Releases**](https://github.com/sany86russ/StabiLink-Desktop/releases) · [**Сообщить об ошибке**](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) · [Обсуждения](https://github.com/sany86russ/StabiLink-Desktop/discussions) · [Помочь документации](CONTRIBUTING.md)

Для аккаунта, оплаты и полного диагностического архива используйте [личную поддержку](https://t.me/stabilink_bot). О сбоях Desktop сообщайте через GitHub Issues. Укажите игру, профиль, модули и время ошибки. Не публикуйте пароли, QR-коды, Sub URL и необработанные журналы. Уязвимости сообщайте по [SECURITY.md](SECURITY.md).

[![Лицензия](https://img.shields.io/badge/StabiLink-проприетарная-8b5cf6)](LICENSE.md)

[Новости](https://t.me/stabilink) · [Поддержка](SUPPORT.md) · [Лицензия](LICENSE.md) · [Сторонние компоненты](THIRD_PARTY_NOTICES.md) · [В начало ↑](#top)

---

<a id="english"></a>
## StabiLink Desktop — game connectivity, Discord and YouTube on Windows

**Windows 10/11 x64 · 50 strategies · 11 games · Free Optimizer · LingoLink and SecureLink in PRO**

[**Download Windows ZIP v4.6.1**](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip) · [Release history](CHANGELOG.md#v461) · [Website](https://stabilink.ru) · [Account](https://apps.stabilink.ru) · [Русский](#top)

[Start here](#install-and-sign-in) · [Game profiles](#supported-game-profiles) · [Compare plans](#free-and-pro) · [Try LingoLink](https://stabilink.ru/#lingolink) · [Get help](#diagnostics-and-support)

StabiLink.Desktop brings connection profiles, secure DNS, selective VPN routing, diagnostics and PC preparation into one Windows app. All 42 game profiles and eight general strategies are free. Try a game profile when traffic filtering prevents sign-in, a lobby connection or joining a match. For everyday services, start with the general Phantom strategy or automatic selection.

This is the official public distribution and documentation repository. **StabiLink application source code is private.** Download the ready-to-run ZIP from Releases. GitHub's automatic “Source code” archives contain this documentation and are not application installers.

### What's new in 4.6.1

- **Less overhead for everyone.** Desktop uses less memory in the tray. Traffic Optimizer skips redundant checks during games, calls and video playback.
- **[SecureLink 2](#modules) · PRO.** Select an executable for VPN routing, even when two apps use the same server. Start Traffic Optimizer first, connect SecureLink, then launch the game.
- **[LingoLink 2.0](#lingolink) · PRO.** Select an area with **Ctrl+Alt+T** to translate in place. Hold left Shift to see the original. Save a per-game area, reuse familiar commands locally and add names to a glossary. Screenshots stay on the PC. Online translation sends recognized text, reply drafts and optional conversation context to OpenAI. Usage is shared across the account.
- **[Performance Hub 2.0](#performance) · PRO.** Save a per-game mode, preserve Xbox background recording or observe without changing settings. Compare CPU, GPU and memory use after a match.
- **Startup preferences.** Save the current set of modes in Settings → Automation. Use **Ctrl+K** to find an action and **Ctrl+D** to pin it.

### Supported game profiles

All **42 game profiles are free**. The app currently shows Russian labels: open **«Расширенный режим» (Expanded mode) → «Стратегии» (Strategies) → «Для игр» (For games)**, select a profile and click **«Применить» (Apply) before starting the game**. Automatic selection compares eight general strategies; it does not test game sessions.

| Game | Connection scenario and available profiles |
|---|---|
| **[Aion 2 (GLOBAL)](#aion-2-global-en)** | Authorization/login errors, launcher or game connection timeout<br>**Phantom (Aion 2), Phoenix (Aion 2), Phantom (Aion 2 ALT), Argon (Aion 2)** |
| **WARDOGS** | Sign-in errors, failed match connection, return to menu<br>**Phantom, Phantom ALT, Phoenix, Phoenix ALT, Argon (WARDOGS)** |
| **Mistfall Hunter** | Login timeout or connection loss<br>**Phantom (MH), Phoenix (MH), Phantom (MH ALT), Argon (Mistfall Hunter)** |
| **PEAK** | Joining friends or a co-op lobby<br>**Phantom, Phoenix, Phantom ALT, Argon (PEAK)** |
| **R.E.P.O.** | Room creation, joining friends or voice connection<br>**Phantom, Phoenix, Phantom ALT, Argon (R.E.P.O.)** |
| **Fallout 76** | Connecting to a world or losing the server connection<br>**Phantom, Phoenix, Phantom ALT, Argon (Fallout 76)** |
| **Rainbow Six Siege** | Connection errors, including 2-0x0000C015<br>**Phantom, Phoenix, Phantom ALT, Argon (Rainbow Six Siege)** |
| **Dead by Daylight** | Login or game-service connection errors<br>**Phantom, Phoenix, Phantom ALT, Argon (Dead by Daylight)** |
| **Marvel Rivals** | Match loading stuck at 0%<br>**Phantom, Phoenix, Phantom ALT, Argon (Marvel Rivals)** |
| **THE FINALS** | Service connection errors, including TFGE0001<br>**Phantom, Phoenix, Phantom ALT, Argon (THE FINALS)** |
| **Goose Goose Duck** | Lobby or voice connection issues<br>**Argon (Goose Goose Duck)** |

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
| SecureLink 2 for selected applications and sites | PRO |
| Performance Hub 2.0 and match reports | PRO |
| LingoLink 2.0 screen translation, subtitles and chat on Windows | PRO |
| Personal Sub URL for Android/iPhone clients | PRO |

FREE includes two devices. PRO includes five devices for 149 ₽ or 105 Telegram Stars per account for 30 days. Longer terms cost 283.10 ₽ / 200 Stars for 60 days, 831.42 ₽ / 586 Stars for 180 days or 1,609.20 ₽ / 1,134 Stars for 364 days. See the [account dashboard](https://apps.stabilink.ru) for current prices and device limits. Each phone should have its own Sub URL slot. Each PC or personal link uses one device slot. An extra five slots cost 70 ₽ per 30 days, prorated for the remaining term. Term discounts apply to base PRO only. Renewals with paid extensions are billed in rubles. Telegram is optional.

**Optimizer**, **SecureLink VPN** and **Performance Hub** have different purposes. A game strategy adjusts Optimizer traffic rules. SecureLink chooses which traffic uses a VPN. Performance Hub manages supported Windows settings and monitors resource pressure. SecureLink, TurboDNS and WARP run one at a time. Traffic Optimizer can run on its own or alongside any one of them.

SecureLink 2 routes supported public TCP and UDP flows by application, alongside site and IP rules. Direct exceptions take priority. A selected executable does not guarantee that every connection or every IPv6 destination will use the tunnel. Reconnect after changing rules, then restart the game. Standalone SecureLink is still available without Traffic Optimizer.

### Install and sign in

FREE needs an account but does not require PRO or a payment card. You can create a free account inside the app using your email. The instructions below include the actual Russian button labels shown by the app.

1. **[Download the ready-to-run Windows ZIP](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip)** and its [SHA-256 file](https://github.com/sany86russ/StabiLink-Desktop/releases/download/v4.6.1/StabiLink-Desktop-v4.6.1-win-x64.zip.sha256); compare the checksum before running the app. On the [release page](https://github.com/sany86russ/StabiLink-Desktop/releases/tag/v4.6.1), expand **Assets** and choose **StabiLink-Desktop-v4.6.1-win-x64.zip**. GitHub's **Source code** archives are not installers.
2. In File Explorer, right-click the ZIP and choose **Extract All…**. Extract every file to a permanent writable folder, then open that extracted folder.
3. Run **`StabiLink.Desktop.exe`**. When Windows hides extensions, it appears as **StabiLink.Desktop**, type **Application**. Keep the `bin` and `lists` folders beside it. There is no separate setup program; the .NET runtime is included.
4. Approve the Windows administrator prompt. Read the terms, select the consent checkbox if you agree and click **«Продолжить» (Continue)**.
5. Open **«Email код» (Email code)**, enter your email and click **«Получить код» (Get code)**. Enter the six digits from the email, then click **«Проверить код» (Verify code)**. A new email can create a new account. If you already paid for PRO, use the same linked email/account. Telegram is optional; password, QR and device-code sign-in are also available.
6. After sign-in, review the suggested options in **«Быстрая настройка» (Quick setup)**. Choose **«Применить настройки» (Apply settings)** or **«Настрою вручную» (Set up manually)**.
7. For a game, open **«Расширенный режим» → «Стратегии» → «Для игр»**, choose your game and profile, then click **«Применить»**. For WARDOGS start with **Phantom (WARDOGS)**. If Control Center is already open, start at «Стратегии». Enable the Optimizer using the large power button before launching the game. Game profiles need neither PRO nor VPN.
8. For Discord/YouTube start with the general **Phantom** strategy or **«Автоподбор» (Auto-select)**. Auto-select checks your current connection and asks before switching away from Argon, game profiles or custom strategies. Compare game profiles manually. Check the real video, voice call or game after the connection test.

```powershell
Get-FileHash .\StabiLink-Desktop-v4.6.1-win-x64.zip -Algorithm SHA256
```

Compare the result with the release's `.sha256` file. If Windows blocks launch, keep the exact message and contact [support](SUPPORT.md); do not disable antivirus or replace individual runtime files.

### Updating an existing installation

Version 4.6.1 is the minimum supported release. Use the built-in updater to keep settings and sign-in. For a manual update, **fully exit using «Выход» (Exit) in the tray menu beside the Windows clock**; the window's X button only hides it in the tray. Keep a copy of the old folder and logs. Extract the new version to a separate permanent folder, then copy your own `local.json` into it **on the same PC, before the first launch**, replacing the clean template. This file can contain account data: keep it private. Do not copy old EXEs, DLLs or runtime folders, and do not run two copies together. Keep the old folder until the new version is checked; review autostart settings after changing the installation path. [Detailed update guide](docs/INSTALL.md#обновление).

### Diagnostics and support

Check one variable at a time: the game/service, exact strategy, Optimizer state, SecureLink state and timestamp with timezone. Reproduce the actual action — voice call, video playback or joining a match — after a service check. TCP handshake timing is not in-game ping.

Open **«Диагностика» (Diagnostics) → «Проверить подключение» (Check connection)** to create a support ZIP on the Windows desktop. StabiLink masks sensitive categories during collection. Review the file and send the full report through private support. Keep credentials, QR codes, subscription links and raw logs out of public Issues.

[Report a bug](https://github.com/sany86russ/StabiLink-Desktop/issues/new/choose) · [Private account/support help](https://t.me/stabilink_bot) · [Support policy](SUPPORT.md) · [Security](SECURITY.md)

Detailed illustrated guides are currently in Russian. [Install](docs/INSTALL.md), [Sign in](docs/FIRST_START.md), [Control Center](docs/CONTROL_CENTER.md), [Operating modes](docs/MODES.md), [FAQ](docs/FAQ.md), [Karing](docs/KARING.md), [Sub URL](docs/SUB_URL.md), [Privacy and logs](docs/PRIVACY_AND_LOGS.md). The English guide above covers the complete initial installation and connection path.

[↑ Back to the top](#top) · [Русская версия](#top)
