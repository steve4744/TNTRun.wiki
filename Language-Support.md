## Setting the language
The default language is English (en-GB). This can  be changed by running the command `/trsetup setlanguage` and selecting the language from the options provided. Alternatively it can be set manually by editing the _config.yml_ file, for example to set the language to French:
```
language: fr
```
Setting it manually will require the config and messages files to be reloaded with the reload commands. If an unsupported language is selected, it will revert to the default language.