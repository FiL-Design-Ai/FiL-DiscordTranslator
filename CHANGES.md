# FiLTranslator changes

## 1.1.2

- Fixed a chat refresh bug that could leave automatic translations hidden after the translation service responded.
- Fixed the settings page in BetterDiscord 1.14.6 with BDFDB 4.5.9. Language and engine selections now save correctly, and the automatic-translation controls appear as soon as the switch is enabled.
- Batched incoming messages, canceled obsolete requests when switching channels, and retried individual messages when a batch returned incomplete results.
- Fixed single-message Google GTX requests, source-language filtering, and switching to the backup engine after a timeout.
- Kept automatic translation off by default. When enabled with direct messages excluded, only server-channel messages are eligible.

## Changes relative to the original plugin

Base: **Translator v2.8.3** by DevilBro (Mirco Wittrien),
<https://github.com/mwittrien/BetterDiscordAddons/tree/master/Plugins/Translator/>

Modified by **FiL**, July 2026.

### Added

- **Automatic translation of incoming messages** (`general.autoTranslateIncoming`).
  New method `autoTranslateMessage(message, channel)`, hooked into the message rendering
  patch; already-processed message ids are tracked in `autoTranslatedIds` with a 2000-entry cap.
- **Auto-translation settings** (`autoTranslate.*`):
  - `targetLang` — target language, supports `_discord` (follow the Discord client language);
  - `translateDMs` — whether to translate direct messages;
  - `skipLangs` — comma-separated list of languages to skip;
  - `invertSkip` — treat the list as a whitelist instead ("translate only these");
  - `skipSameScript` — skip messages written in the same script as the target language.
- Settings-panel UI for all of the above (settings tab + popout).
- Per-channel translation states (`translationEnabledStates`).
- RU / EN interface selector in the plugin settings and the chat popup (v1.1.0). Russian is the default. The saved preference applies to both menus, context menu actions, and tooltips.

### Renamed

- Plugin id/name `Translator` → `FiLTranslator`, so it can be installed side by side with
  the original plugin and keeps its own settings file.

The translation engines, language lists, prefixes, exceptions, and BDFDB integration are based on the original plugin.
