<div align="center">
  <img src="media/filtranslator-cover.png" alt="FiLTranslator от FiL Design. Ручной и автоматический перевод сообщений в Discord.">
  <p><a href="README.md">English</a> · <strong>Русский</strong></p>
  <p>Переводите входящие сообщения прямо в чате, а свои — перед отправкой.</p>
  <p><strong><a href="https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js">Скачать FiLTranslator.plugin.js</a></strong> · <a href="CHANGES.md#112">Версия 1.1.2</a></p>
  <p><a href="#установка">Установка</a> · <a href="#как-пользоваться">Как пользоваться</a> · <a href="#настройки-и-данные">Настройки и данные</a> · <a href="#поддержка">Поддержка</a></p>
</div>

## Установка

1. Установите [BetterDiscord](https://betterdiscord.app/) для настольного Discord.
2. Скачайте [`FiLTranslator.plugin.js`](https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js). В Discord откройте **Настройки пользователя → BetterDiscord → Плагины → Открыть папку плагинов** и положите туда файл. В Windows эта папка находится по адресу `%APPDATA%\BetterDiscord\plugins`.
3. Включите **FiLTranslator**. Если Discord предложит установить [библиотеку BDFDB](https://mwittrien.github.io/downloader/?library), установите и включите её, затем перезагрузите Discord.

## Как пользоваться

| Что сделать | Где найти |
| --- | --- |
| Перевести отдельное сообщение | Нажмите правой кнопкой на сообщение и выберите **«Перевести сообщение»** или воспользуйтесь кнопкой быстрого перевода рядом с сообщением. Команда **«Показать оригинал»** вернёт исходный текст. |
| Автоматически переводить входящие | В настройках FiLTranslator включите **«Автоматически переводить входящие сообщения»** и выберите целевой язык. |
| Перевести своё сообщение перед отправкой | Откройте настройки переводчика кнопкой рядом с полем ввода. Выберите язык исходящих и включите перевод перед отправкой для этого канала. |

![Иллюстрация перевода английского сообщения на русский](media/translation-example.png)

## Настройки и данные

- В интерфейсе можно выбрать русский или английский. Языки для ручного перевода входящих, исходящих и автоперевода выбираются отдельно.
- Автоперевод по умолчанию выключен. Если его включить, личные сообщения будут исключены, пока отдельно не включён пункт **«Переводить личные сообщения»**.
- Можно исключить выбранные языки или переводить только их. Отдельная настройка пропускает текст, написанный алфавитом целевого языка.
- При переводе плагин отправляет текст выбранному сервису. По умолчанию используется **Google PA**, резервный движок — **Google GTX**.

## Обновления

В [версии 1.1.2](CHANGES.md#112) исправлено открытие настроек BetterDiscord и обновление текста в чате после автоперевода. Для ручного обновления скачайте [актуальный файл](https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js) и замените старый `.plugin.js` в папке плагинов. Настройки хранятся отдельно в файле `.config.json`.

## Лицензия и авторство

FiLTranslator — самостоятельная модификация [Translator v2.8.3 от DevilBro (Mirco Wittrien)](https://github.com/mwittrien/BetterDiscordAddons/tree/master/Plugins/Translator/), подготовленная FiL. Лицензия [GPL-2.0-or-later](LICENSE).

## Поддержка

[Сообщить об ошибке на GitHub](https://github.com/FiL-Design-Ai/FiL-DiscordTranslator/issues). Укажите версии Discord, BetterDiscord, BDFDB и FiLTranslator, а также шаги, на которых возникает проблема. Уберите из скриншотов и журналов личные сообщения и данные для входа.
