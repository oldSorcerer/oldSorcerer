![oldSorcerer · Java Platform Engineering · Hammerhall](assets/cover.svg)

[English](README.en.md) · [Hammerhall Workspace](https://github.com/Hammerhall/hammerhall-workspace) · [Сайт платформы](https://hammerhall.io/) · [Telegram](https://t.me/oldSorcerer)

# Алексей Деревянных

Я Java-разработчик и основатель [Hammerhall](https://github.com/Hammerhall). Создаю инструменты, с которыми разработчик может открыть проект в своей IDE, написать решение и проверить его из терминала. Отвечаю за серверную часть платформы и руковожу инженерной лабораторией.

## [Hammerhall Workspace](https://github.com/Hammerhall/hammerhall-workspace) · Одна среда для нескольких проектов

Я собрал среду на Java 25 для IntelliJ IDEA и VS Code. С Docker и поддержкой Dev Containers можно открыть [Stream Forge и Spring Web Forge](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.devcontainer/hub/repos.txt) в одном контейнере и сразу работать с кодом. Устанавливать JDK на компьютер не нужно.

**Что произойдёт, если сеть оборвётся на середине настройки?** Я сделал так, чтобы [скрипт подготовки](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.devcontainer/hub/prepare.sh#L83-L103) сначала клонировал проект во временную папку. При повторном запуске он скачает недостающее, а существующие репозитории с вашими правками оставит без изменений.

[В CI проверяю повторный запуск](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.github/workflows/obraz.yml#L222-L243) и [собираю образ для amd64 и arm64](https://github.com/Hammerhall/hammerhall-workspace/actions/workflows/obraz.yml).

## Три кузницы Hammerhall

Пишу на Java с 2018 года, с конца 2021-го занимаюсь наставничеством. На ревью люблю менять одно условие задачи. Вот три примера из моих открытых проектов.

**[Stream Forge](https://github.com/Hammerhall/project-stream-forge) · Алгоритмы на Java Stream API**<br>
В [задаче о режиссёрах](https://github.com/Hammerhall/project-stream-forge/blob/7f3d1ec7a5df8e202abbe056aa01afec125d88bc/src/main/java/io/hammerhall/streamforge/task/mind/level05/ignition/part02/ingot/mov/MovMind0027.java#L18-L28) их различают по полному имени. Если два режиссёра оказались полными тёзками и сняли фильм вместе, как учесть его ровно один раз?

**[Spring Context Forge](https://github.com/Hammerhall/project-spring-context-forge) · Устройство контейнера Spring**<br>
В зале и по телефону приняли ставки, а общий журнал торгов пуст. В [«Итогах вечера»](https://github.com/Hammerhall/project-spring-context-forge/blob/6456000024906caec32008b95f1e31b5d072c7b2/src/main/java/io/hammerhall/springforge/context/task/mind/level04/collapse/part01/ore/auc/AucMind0002.java#L16-L51) нужно найти причину в конфигурации бинов и исправить её, сохранив `proxyBeanMethods = false`.

**[Spring Web Forge](https://github.com/Hammerhall/project-spring-web-forge) · Проектирование HTTP API**<br>
Клиент повторил запрос на оплату, пока первый ещё выполняется. Как избежать двойного списания? В [учебной модели аукциона](https://github.com/Hammerhall/project-spring-web-forge/blob/a650c08f18478761f896e3cc443d443f45fd0d45/src/main/java/io/hammerhall/springweb/core/auc/InvoiceLedger.java#L91-L108) каждый вызов `pay` регистрирует платёж. За обработку повторов отвечает веб-слой.

## Инструменты, данные и статьи

**[Hammerhall CLI](https://github.com/Hammerhall/hammerhall-cli)** — общий клиент трёх кузниц. Раньше при каждом входе сервер выдавал новый ключ. Я [изменил логику входа](https://github.com/Hammerhall/hammerhall-cli/pull/3), чтобы на одном компьютере хватало одного ключа. [JUnit-тест](https://github.com/Hammerhall/hammerhall-cli/blob/e58e9a03b46c19355b663f10caf94b6b98023ed3/src/test/java/io/hammerhall/cli/command/LoginCommandTest.java#L199-L214) проверяет, что при действующем ключе клиент не запрашивает пароль и не выпускает новый.

**[Hammerhall Data](https://github.com/Hammerhall/hammerhall-data)** — 12 учебных наборов данных. В полных версиях суммарно 413 таблиц и около 2,15 млрд строк. Для локальной работы Stream Forge автоматически загружает уменьшенную выборку.

**[Hammerhall Ledger](https://github.com/Hammerhall/hammerhall-ledger)** — мои технические статьи с примерами кода. Перед публикацией [CI собирает и запускает примеры](https://github.com/Hammerhall/hammerhall-ledger/blob/32e646b767eb77e241f70053f3240829212ea15e/.github/workflows/examples.yml). Начать можно со статьи [«Проверь свой сервис тестом»](https://github.com/Hammerhall/hammerhall-ledger/blob/32e646b767eb77e241f70053f3240829212ea15e/spring/06-test.md).

## Командная разработка

В лаборатории Hammerhall планирую спринты и вместе с тимлидом провожу ревью. Использую ИИ в разработке и проверяю изменения тестами.

В открытом буткемпе [Covenant Code](https://github.com/covenant-code) я ставил задачи команде. Вот как [задача о расписании группы](https://github.com/covenant-code/covenant-code-crm-service/issues/123) превратилась в [принятый pull request с интеграционными тестами](https://github.com/covenant-code/covenant-code-crm-service/pull/148).

[Написать мне в Telegram](https://t.me/oldSorcerer) · Обсудим Java, инструменты разработки или участие в лаборатории Hammerhall.
