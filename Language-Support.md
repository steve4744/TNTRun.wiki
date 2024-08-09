## Setting the language
The in-game default language is English (en-GB). The language can be changed by manually replacing the _messages.yml_ with your own translated version of the file.

It can also be changed by running the command `/trsetup setlanguage` and selecting one of the translated languages. Alternatively it can be set manually by editing the _config.yml_ file, for example to set the language to French:
```
language: fr-FR
```
In both cases, the current _messages.yml_ file should be manually backed up (if required) and then deleted first. After setting the language the messages file should be reloaded by running the `/trsetup reloadmsg` command. If an unsupported or untranslated language is selected, it will revert to the default language.


## Translations
If you would like to contribute to the project by providing a translation in your native language, click the language you wish to contribute, and it will take you to the relevant page on **crowdin.com**. You will need to create an account and/or login to Crowdin.

The following language options are some of those available on Crowdin. If your language is not listed, contact me and I can add the language you require, or I can manually upload your translated file into Crowdin.


| Language                          | Language Code | Progress                             |
|-----------------------------------|:-------------:|--------------------------------------|
|English | en-GB | ![default](https://img.shields.io/badge/default-100%25-brightgreen) |
|[Arabic](https://crowdin.com/project/tntrunreloaded/ar-SA) | ar-SA | ![ar-SA translation](https://img.shields.io/badge/dynamic/json?color=yellow&label=ar-SA&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27ar-SA%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Chinese, China](https://crowdin.com/project/tntrunreloaded/zh-CN) | zh-CN | ![zh-CN translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=zh-CN&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27zh-CN%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Chinese, Taiwan](https://crowdin.com/project/tntrunreloaded/zh-TW) | zh-TW | ![zh-TW translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=zh-TW&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27zh-TW%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Czech](https://crowdin.com/project/tntrunreloaded/cs) | cs-CZ | ![cs translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=cs-CZ&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27cs%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Danish](https://crowdin.com/project/tntrunreloaded/da) | da-DK | ![da translation](https://img.shields.io/badge/dynamic/json?color=yellow&label=da-DK&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27da%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Dutch](https://crowdin.com/project/tntrunreloaded/nl) | nl-NL | ![nl translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=nl-NL&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27nl%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[English, United States](https://crowdin.com/project/tntrunreloaded/en-US) | en-US | ![en-US translation](https://img.shields.io/badge/dynamic/json?color=yellow&label=en-US&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27en-US%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Finnish](https://crowdin.com/project/tntrunreloaded/fi) | fi-FI | ![fi translation](https://img.shields.io/badge/dynamic/json?color=yellow&label=fi-FI&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27fi%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[French](https://crowdin.com/project/tntrunreloaded/fr) | fr-FR | ![fr translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=fr-FR&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27fr%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[German](https://crowdin.com/project/tntrunreloaded/de) | de-DE | ![de translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=de-DE&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27de%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Hungarian](https://crowdin.com/project/tntrunreloaded/hu) | hu-HU | ![hu translation](https://img.shields.io/badge/dynamic/json?color=blue&label=hu-HU&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27hu%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Italian](https://crowdin.com/project/tntrunreloaded/it) | it-IT | ![it translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=it-IT&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27it%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Japanese](https://crowdin.com/project/tntrunreloaded/ja) | ja-JP | ![ja translation](https://img.shields.io/badge/dynamic/json?color=blue&label=ja-JP&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27ja%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Korean](https://crowdin.com/project/tntrunreloaded/ko) | ko-KR | ![ko translation](https://img.shields.io/badge/dynamic/json?color=blue&label=ko-KR&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27ko%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Norwegian](https://crowdin.com/project/tntrunreloaded/no) | no-NO | ![no translation](https://img.shields.io/badge/dynamic/json?color=blue&label=no-NO&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27no%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Polish](https://crowdin.com/project/tntrunreloaded/pl) | pl-PL | ![pl translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=pl-PL&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27pl%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Portugese](https://crowdin.com/project/tntrunreloaded/pt-PT) | pt-PT | ![pt-PT translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=pt-PT&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27pt-PT%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Russian](https://crowdin.com/project/tntrunreloaded/ru) | ru-RU | ![ru translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=ru-RU&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27ru%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Spanish](https://crowdin.com/project/tntrunreloaded/es-ES) | es-ES | ![es-ES translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=es-ES&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27es-ES%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Swedish](https://crowdin.com/project/tntrunreloaded/sv) | sv-SE | ![sv-SE translation](https://img.shields.io/badge/dynamic/json?color=blue&label=sv-SE&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27sv-SE%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Tamil](https://crowdin.com/project/tntrunreloaded/ta) | in-TA | ![in-TA translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=in-TA&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27ta%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Ukranian](https://crowdin.com/project/tntrunreloaded/uk) | uk-UA | ![uk translation](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=uk-UA&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27uk%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)
|[Welsh](https://crowdin.com/project/tntrunreloaded/cy) | cy-GB | ![cy translation](https://img.shields.io/badge/dynamic/json?color=blue&label=cy-GB&style=flat&logo=crowdin&query=%24.progress[?(@.data.languageId==%27cy%27)].data.translationProgress&url=https%3A%2F%2Fbadges.awesome-crowdin.com%2Fstats-15085313-493087.json)


## Using Crowdin
First, if you don't already have one, create an account on crowdin.com.<br>

In progress........


## Translators
Thanks to the following people for supporting the project with translations in their native languages.

* wumingyo, Melfoxblue, stevesensei &rarr; Chinese Simplified
* wumingyo, Melfoxblue, 阿成 (yichengzheng04) &rarr; Chinese Traditional
* ArminosaurusCZ &rarr; Czech
* ItzRobin &rarr; Dutch
* Divergente, Adrien(Skywok) &rarr; French
* crafter23456, zermarvt &rarr; German
* Róbert Valkai (Robert9157) &rarr; Hungarian
* Manu(sodanomanuel06) &rarr; Italian
* namakemono-san, KazufuyuStudio, Ra-gu, 宮谷奏志 (soushimiyatani0210) &rarr; Japanese
* hoehoetvhss &rarr; Korean
* themarwik &rarr; Norwegian
* mrtajniak, olek_azot, Zarobek Tiktok (zaton231) &rarr; Polish
* Ricardo Sal (ricsal)  &rarr; Portuguese
* TioPiñi &rarr; Spanish
* DanteMinecraft, GabbelitoV2  &rarr; Swedish
* subbulingam_s (Lingam_S) &rarr; Tamil
* Влад Грицишин (xlanyleeet) &rarr; Ukranian
