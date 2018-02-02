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


* If you want to use **Quick Translate** option, you should set **Google Authentication File** claimed from **Google Cloud**. For more information look at [Quick Translate Configuration](https://github.com/ibrahimpenekli/GameToolkit-Localization/wiki/Quick-Translate-Configuration) page.

## 4. Scripting reference
### Localization Settings
```csharp
// To get localization settings:
LocalizationSettings localizationSettings = LocalizationSettings.Instance;

// You can get available languages as:
List<SystemLanguage> availableLanguages = localizationSettings.AvailableLanguages;

// To access Google auth file:
TextAsset authFile = localizationSettings.GoogleAuthenticationFile;
```

### Localization Manager
```csharp
// You can get current language:
SystemLanguage currentLanguage = Localization.Instance.CurrentLanguage;

// or you can set current language:
Localization.Instance.CurrentLanguage = SystemLanguage.English;

// or set by system language:
Localization.Instance.SetSystemLanguage();

// or set by default language defined in LocalizationSettings (first item is the default language):
Localization.Instance.SetDefaultLanguage();

// Register application locale changed event:
Localization.Instance.LocaleChanged += (object sender, LocaleChangedEventArgs e) => 
{
    Debug.Log("Application locale has changed from " + e.PreviousLanguage + " to " + e.CurrentLanguage);
};
```