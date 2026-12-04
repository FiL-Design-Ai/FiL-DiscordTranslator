<div align="center">
  <img src="media/filtranslator-cover.png" alt="FiLTranslator by FiL Design. Manual and automatic message translation for Discord.">
  <p><strong>English</strong> · <a href="README.ru.md">Русский</a></p>
  <p>Translate incoming messages in place or translate your own messages before sending.</p>
  <p><strong><a href="https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js">Download FiLTranslator.plugin.js</a></strong> · <a href="CHANGES.md#112">Version 1.1.2</a></p>
  <p><a href="#installation">Installation</a> · <a href="#how-to-use">How to use</a> · <a href="#settings-and-privacy">Settings and privacy</a> · <a href="#support">Support</a></p>
</div>

## Installation

1. Install [BetterDiscord](https://betterdiscord.app/) for the Discord desktop app.
2. Download [`FiLTranslator.plugin.js`](https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js). In Discord, open **User Settings → BetterDiscord → Plugins → Open Plugins Folder** and put the file there. On Windows, the folder is `%APPDATA%\BetterDiscord\plugins`.
3. Enable **FiLTranslator**. If prompted, install and enable [BDFDB Library](https://mwittrien.github.io/downloader/?library), then reload Discord.

## How to use

| What you want to do | Where to find it |
| --- | --- |
| Translate a single message | Right-click the message and select **Translate Message**, or use the quick translation button on the message toolbar. Use **Untranslate Message** to restore the original. |
| Translate incoming messages automatically | Turn on **Automatically translate incoming messages** in FiLTranslator settings and choose a target language. |
| Translate your own messages before sending | Open the translator next to the message box, choose an outgoing language, and enable outgoing translation for that channel. |

![Illustrated example of an English message and its Russian translation](media/translation-example.png)

## Settings and privacy

- The interface has separate English and Russian settings. Manual incoming, outgoing, and automatic translation each have their own language selection.
- Automatic translation is off by default. When you enable it, direct messages remain excluded unless you turn on **Translate direct messages**.
- You can skip selected languages or limit automatic translation to a list. A separate setting skips text written in the target language’s script.
- FiLTranslator sends the text it translates to the selected translation provider. The default engines are **Google PA** and **Google GTX** as the backup.

## Updates

[Version 1.1.2](CHANGES.md#112) fixes the BetterDiscord settings panel and refreshes the chat after automatic translation, so the translated text appears in place. To update manually, download the [latest plugin file](https://raw.githubusercontent.com/FiL-Design-Ai/FiL-DiscordTranslator/main/FiLTranslator.plugin.js) and replace the old `.plugin.js` in the plugins folder. Your settings are stored in a separate `.config.json` file.

## License and credits

FiLTranslator is a fork of [Translator v2.8.3 by DevilBro (Mirco Wittrien)](https://github.com/mwittrien/BetterDiscordAddons/tree/master/Plugins/Translator/), modified by FiL. It is an independent project distributed under [GPL-2.0-or-later](LICENSE).

## Support

[Report a bug on GitHub](https://github.com/FiL-Design-Ai/FiL-DiscordTranslator/issues). Include your Discord, BetterDiscord, BDFDB, and FiLTranslator versions and the steps to reproduce the issue. Remove private messages and any credentials from screenshots or logs.
