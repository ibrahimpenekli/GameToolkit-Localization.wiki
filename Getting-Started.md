### [DEPRECATED] Please refer to new [documentation](https://hibrahimpenekli.gitbook.io/gametoolkit-localization/)

## 1. Adding the Localization package in your project
Open or create your project in Unity.

Then import the Asset Localization package from the Asset Store window in Unity editor. You can find detailed explanation [here](https://docs.unity3d.com/Manual/AssetStore.html).

## 2. Creating localization settings
Localization settings is created automatically when package is imported. Also you can manually create via

`Project Window -> GameToolkit -> Localization -> Localization Settings`. 

Settings file must be kept under any **Resources** folder. You can read detailed explanation about [Resources](https://docs.unity3d.com/ScriptReference/Resources.html).

## 3. Localization settings
* You can add languages that must be available in you game as many as you want via 

  `Add (+) -> Language`

  <img alt="Add language" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/GettingStarted/Add-language.png" width="600">

* Also you can add used languages in your assets via

  `Add (+) -> Add used languages`

  <img alt="Add used languages" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/GettingStarted/Add-used-language.png" width="600">


* If you want to use **Quick Translate** option, you should set **Google Authentication File** claimed from **Google Cloud**. For more information look at [Quick Translate Configuration](Quick-Translate-Configuration) page.