# Сторонние компоненты и лицензии

[Все руководства](README.md#docs) · [Игры](README.md#games) · [Релизы](https://github.com/sany86russ/StabiLink-Desktop/releases/latest) · [Поддержка](SUPPORT.md)

<details>
<summary>Содержание</summary>

- [Сводная таблица](#сводная-таблица)
- [Сетевой компонент Оптимизатора](#сетевой-компонент-оптимизатора)
- [WinDivert](#windivert)
- [Cygwin API Library](#cygwin-api-library)
- [AdGuard dnsproxy](#adguard-dnsproxy)
- [sing-box](#sing-box)
- [Wintun](#wintun)
- [Игровой рецепт Marvel Rivals](#игровой-рецепт-marvel-rivals)
- [Соответствующий исходный код](#соответствующий-исходный-код)
- [Сообщить о неточности](#сообщить-о-неточности)

</details>

Этот документ относится к StabiLink Desktop 4.6.1. Для каждого следующего релиза версии компонентов должны проверяться повторно.

StabiLink использует перечисленные ниже проекты как отдельные исполняемые компоненты или библиотеки. StabiLink не заявляет авторство этих проектов, не связан с их разработчиками и не изменяет предоставленные ими лицензионные права.

## Сводная таблица

| Компонент | Версия в 4.6.1 | Назначение | Лицензия | Исходный проект |
|---|---:|---|---|---|
| Сетевой компонент Оптимизатора | 1.0.5.1 и расширенный компонент 1.0.5.1-x28 | Пакетная обработка и адаптация соединений | MIT | [Исходный проект](https://github.com/bol-van/zapret2/tree/a1bca5a85e25ab138e9617a560c262fcf53e969a) |
| WinDivert | 2.2 | Драйвер и API перехвата пакетов | LGPL v3 или альтернативная лицензия проекта | [basil00/Divert](https://github.com/basil00/Divert) |
| Cygwin API Library | 3.4.10 (основной компонент), 3.6.10 (x28) | Среда выполнения сетевого компонента | LGPL v3+ с Cygwin Linking Exception | [cygwin.com](https://cygwin.com/licensing.html) |
| dnsproxy | v0.73.2 | DNS-over-HTTPS и локальный DNS-прокси | Apache License 2.0 | [AdguardTeam/dnsproxy](https://github.com/AdguardTeam/dnsproxy/tree/v0.73.2) |
| sing-box | v1.13.14 | Туннельный движок SecureLink и WARP | GPL v3 или более поздняя, плюс уведомление проекта об имени | [SagerNet/sing-box](https://github.com/SagerNet/sing-box/tree/v1.13.14) |
| Wintun | 0.14.1 | Виртуальный сетевой адаптер | Условия официальных prebuilt binaries | [WireGuard/Wintun](https://git.zx2c4.com/wintun/) |
| Sdcb.SimdPaddleOCR | 3.0.0 | Локальное распознавание текста LingoLink | Apache License 2.0 | [Sdcb.SimdPaddleOCR](https://github.com/sdcb/SimdPaddleOCR/tree/v3.0.0) |

## Распознавание текста LingoLink

В пакет включены модели ChineseV6Small 1.0.0, CyrillicV5 1.0.1 и KoreanV5 1.0.1. Уведомления авторов моделей, библиотек обработки изображений и распознавания приведены в разделе лицензий OCR файла `README.txt` в ZIP выпуска.

## Сетевой компонент Оптимизатора

- Лицензия: MIT; copyright (c) 2016–2026 bol-van. В дистрибутиве также сохранено уведомление copyright (c) 2024–2026 Flowseal.
- Базовая версия: 1.0.5.1, [соответствующая редакция исходного проекта](https://github.com/bol-van/zapret2/tree/a1bca5a85e25ab138e9617a560c262fcf53e969a).
- Расширенный компонент 1.0.5.1-x28 содержит доработки StabiLink. Он поставляется в составе приложения.
- Используется как отдельный процесс. Полный текст MIT и уведомление об авторских правах сохраняются в дистрибутиве.
- Автономный компонент совместимости основан на [редакции v72.9](https://github.com/bol-van/zapret/tree/v72.9) под MIT и не является основным движком версии 4.6.1.

StabiLink не заявляет авторство исходных сторонних проектов. Лицензия MIT разрешает распространение изменённых версий при сохранении уведомления об авторских правах и текста лицензии.

## Маршрутизация приложений SecureLink 2

В компоненте для Windows используются Go, [x/sys](https://pkg.go.dev/golang.org/x/sys) v0.39.0, [x/time](https://pkg.go.dev/golang.org/x/time) v0.11.0, [google/btree](https://github.com/google/btree) v1.1.3 и [gVisor](https://github.com/SagerNet/gvisor) v0.0.0-20250811.0-sing-box-mod.1. Уведомления авторов и тексты лицензий включены в `THIRD_PARTY_NOTICES.txt` в ZIP. Компонент использует WinDivert совместно с Оптимизатором трафика.

## WinDivert

- Правообладатель: авторы WinDivert.
- Версия драйвера в StabiLink 4.6.1: 2.2.
- Лицензия: GNU Lesser General Public License v3 либо другая применимая лицензия, предоставленная проектом.
- Официальная документация: <https://reqrypt.org/windivert.html>.
- Исходный код: <https://github.com/basil00/Divert>.

WinDivert допускает использование в проприетарных программах при строгом соблюдении LGPL v3 либо условий приобретённой альтернативной лицензии.

## Cygwin API Library

- Версия `cygwin1.dll`: 3.4.10 в основном компоненте и 3.6.10 во встроенном расширенном компоненте x28.
- Лицензия: GNU LGPL v3 или более поздняя с Cygwin Linking Exception.
- Условия: <https://cygwin.com/licensing.html>.
- Исходный код и архивы: <https://cygwin.com/git.html>.

Cygwin Linking Exception предоставляет дополнительные права независимым модулям. При распространении самой библиотеки должны соблюдаться её собственные лицензионные требования.

## AdGuard dnsproxy

- Версия: v0.73.2.
- Лицензия: Apache License 2.0.
- Используется TurboDNS как отдельный локальный DNS-процесс.
- Исходный код соответствующей версии: <https://github.com/AdguardTeam/dnsproxy/tree/v0.73.2>.
- Текст лицензии: <https://github.com/AdguardTeam/dnsproxy/blob/v0.73.2/LICENSE>.

## sing-box

- Версия: v1.13.14.
- Лицензия: GNU GPL v3 или более поздняя.
- SecureLink и WARP используют sing-box как отдельный туннельный процесс.
- Исходный код соответствующей версии: <https://github.com/SagerNet/sing-box/tree/v1.13.14>.
- Текст лицензии: <https://github.com/SagerNet/sing-box/blob/v1.13.14/LICENSE>.

Проект sing-box также содержит отдельное уведомление о недопустимости использования его имени для обозначения производных работ или создания впечатления официальной связи без согласия автора.

## Регистрация Cloudflare WARP

Для регистрации устройства в StabiLink адаптирован [компонент проекта zapret-gui](https://github.com/avatarDD/zapret-gui/blob/d37662e14152a49100687ece8e3ccfc4fc947a9f/core/vpngen/warp.py). Copyright (c) 2026 avatarDD. Полное уведомление MIT включено в файл THIRD_PARTY_NOTICES.txt дистрибутива.

## Wintun

- Версия: 0.14.1.
- Правообладатель: WireGuard LLC.
- В StabiLink используется официальная предварительно собранная `wintun.dll`.
- Официальный сайт: <https://www.wintun.net/>.
- Репозиторий: <https://git.zx2c4.com/wintun/>.

Официальные prebuilt binaries поставляются с отдельным лицензионным файлом внутри дистрибутива Wintun. Его условия необходимо сохранять вместе с распространяемой библиотекой.

## Игровой рецепт Marvel Rivals

При адаптации игрового алгоритма использован [публичный рецепт JojiConnors](https://github.com/JojiConnors/zapret-marvel-rivals-warp/tree/27d9293919b0f6d1fd4e85f9dd46baf21fc2bee5) под MIT. Уведомление содержит copyright bol-van (2016–2026), Flowseal (2024–2026) и JojiConnors (2026). Точный [текст лицензии](https://github.com/JojiConnors/zapret-marvel-rivals-warp/blob/27d9293919b0f6d1fd4e85f9dd46baf21fc2bee5/LICENSE.txt) сохранён в пакете как `licenses/marvel-rivals-MIT.txt`. Бинарная сборка этого стороннего проекта в StabiLink не импортируется; наличие профиля не означает официальной связи с разработчиками игры.

## Соответствующий исходный код

StabiLink не публикует собственный исходный код Desktop-приложения. Это не ограничивает права на сторонние компоненты.

Для компонентов под GPL/LGPL пользователь может получить соответствующий исходный код по ссылкам на точные версии выше. Если официальный источник станет недоступен либо StabiLink начнёт распространять изменённую версию компонента, команда StabiLink должна предоставить соответствующий исходный код или корректное предложение исходного кода способом, требуемым лицензией.

## Сообщить о неточности

Если вы заметили ошибку в версии, лицензии или ссылке, создайте Issue категории «Другое» либо напишите в [поддержку StabiLink](https://t.me/stabilink_bot).

Этот перечень носит информационный характер и не заменяет оригинальные тексты лицензий.
