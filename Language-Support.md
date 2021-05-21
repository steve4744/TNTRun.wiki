## Setting the language
The in-game default language is English (en-GB). The language can be changed by manually replacing the _messages.yml_ with your own translated version of the file.

It can also be changed by running the command `/trsetup setlanguage` and selecting one of the translated language codes from the options below. Alternatively it can be set manually by editing the _config.yml_ file, for example to set the language to French:
```
language: fr
```
In both cases, the current _messages.yml_ file should be manually backed up (if required) and then deleted first. After setting the language the messages file should be reloaded by running the `/trsetup reloadmsg` command. If an unsupported or untranslated language is selected, it will revert to the default language.


## Translations
If you would like to contribute to the project by providing a translation in your native language, click the language you wish to contribute, and it will take you to the relevant page on gitlocalize.com. You will need a GitHub account to login to GitLocalize.

The following language options are most of those available from GitLocalize. If your language is not listed, contact me on discord and your translated file can be uploaded manually.


| Language                          | Language Code | Progress                             |
|-----------------------------------|:-------------:|--------------------------------------|
|English | en-GB | default 100% |
|[Arabic](https://gitlocalize.com/repo/5420/ar/src/main/resources/lang/en-GB) | ar | ![gitlocalized ](https://gitlocalize.com/repo/5420/ar/badge.svg)
|[Chinese, China](https://gitlocalize.com/repo/5420/zh-CN/src/main/resources/lang/en-GB) | zh-CN | ![gitlocalized ](https://gitlocalize.com/repo/5420/zh-CN/badge.svg)
|[Chinese, Taiwan](https://gitlocalize.com/repo/5420/zh-TW/src/main/resources/lang/en-GB) | zh-TW | ![gitlocalized ](https://gitlocalize.com/repo/5420/zh-TW/badge.svg)
|[Czech](https://gitlocalize.com/repo/5420/cs/src/main/resources/lang/en-GB) | cs | ![gitlocalized ](https://gitlocalize.com/repo/5420/cs/badge.svg)
|[Danish](https://gitlocalize.com/repo/5420/da/src/main/resources/lang/en-GB) | da | ![gitlocalized ](https://gitlocalize.com/repo/5420/da/badge.svg)
|[Dutch](https://gitlocalize.com/repo/5420/nl/src/main/resources/lang/en-GB) | nl | ![gitlocalized ](https://gitlocalize.com/repo/5420/nl/badge.svg)
|[English, United States](https://gitlocalize.com/repo/5420/en-US/src/main/resources/lang/en-GB) | en-US | ![gitlocalized ](https://gitlocalize.com/repo/5420/en-US/badge.svg)
|[Finnish](https://gitlocalize.com/repo/5420/fi/src/main/resources/lang/en-GB) | fi | ![gitlocalized ](https://gitlocalize.com/repo/5420/fi/badge.svg)
|[French](https://gitlocalize.com/repo/5420/fr/src/main/resources/lang/en-GB) | fr | ![gitlocalized ](https://gitlocalize.com/repo/5420/fr/badge.svg)
|[German](https://gitlocalize.com/repo/5420/de/src/main/resources/lang/en-GB) | de | ![gitlocalized ](https://gitlocalize.com/repo/5420/de/badge.svg)
|[Italian](https://gitlocalize.com/repo/5420/it/src/main/resources/lang/en-GB) | it | ![gitlocalized ](https://gitlocalize.com/repo/5420/it/badge.svg)
|[Japanese](https://gitlocalize.com/repo/5420/ja/src/main/resources/lang/en-GB) | ja | ![gitlocalized ](https://gitlocalize.com/repo/5420/ja/badge.svg)
|[Korean](https://gitlocalize.com/repo/5420/ko/src/main/resources/lang/en-GB) | ko | ![gitlocalized ](https://gitlocalize.com/repo/5420/ko/badge.svg)
|[Norwegian](https://gitlocalize.com/repo/5420/no/src/main/resources/lang/en-GB) | no | ![gitlocalized ](https://gitlocalize.com/repo/5420/no/badge.svg)
|[Polish](https://gitlocalize.com/repo/5420/ar/pl/main/resources/lang/en-GB) | pl | ![gitlocalized ](https://gitlocalize.com/repo/5420/pl/badge.svg)
|[Portugese](https://gitlocalize.com/repo/5420/pt/src/main/resources/lang/en-GB) | pt | ![gitlocalized ](https://gitlocalize.com/repo/5420/pt/badge.svg)
|[Russian](https://gitlocalize.com/repo/5420/ru/src/main/resources/lang/en-GB) | ru | ![gitlocalized ](https://gitlocalize.com/repo/5420/ru/badge.svg)
|[Spanish](https://gitlocalize.com/repo/5420/es/src/main/resources/lang/en-GB) | es | ![gitlocalized ](https://gitlocalize.com/repo/5420/es/badge.svg)
|[Swedish](https://gitlocalize.com/repo/5420/sv/src/main/resources/lang/en-GB) | sv | ![gitlocalized ](https://gitlocalize.com/repo/5420/sv/badge.svg)
|[Welsh](https://gitlocalize.com/repo/5420/cy/src/main/resources/lang/en-GB) | cy | ![gitlocalized ](https://gitlocalize.com/repo/5420/cy/badge.svg)


## Using GitLocalize
First, if you don't already have one, create an account on GitHub.com.<br>
Then go to gitlocalize.com and login using your GitHub account.<br>
Return to this page and click the link to the language you want to contribute to.<br>
You will see a link to "messages.yml", click to open the file in edit mode.<br>
Once into the GitLocalize editing screen, select the field on the right-hand side for each message you wish to translate, make the changes and click "Submit".


![gitlocalize example](https://user-images.githubusercontent.com/6975392/98850982-80633880-244d-11eb-811b-c07737860a61.png)


Once all the updates are done, click the "Create Review Request" button, and your changes will be submitted for review and subsequently included with the plugin.
Thank you.