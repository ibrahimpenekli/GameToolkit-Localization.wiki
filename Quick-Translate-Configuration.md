### [DEPRECATED] Please refer to new [documentation](https://hibrahimpenekli.gitbook.io/gametoolkit-localization/)

## 1. Google Cloud Translation API
Google Cloud Translation API provides a simple programmatic interface for translating an arbitrary string into any supported language. Quick translate uses the API for translating missing locales. Google Translate API requires an authentication for pricing. More detailed information [here](https://cloud.google.com/translate).

## 2. Configure localization settings for Quick Translate
* First obtain your API key from [Google Cloud Console](https://console.cloud.google.com). See [how-to guide](https://cloud.google.com/translate/docs/auth).
* Create a text file in project assets and paste your API key into here. (Make sure that the copied key is correct one)

<img alt="Create auth file" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/QuickTranslate/AuthFile.png" width="600">

* Open `LocalizationSettings` from your `Resources` folder.
* Attach the created key file to `Google Authentication File` field.

<img alt="Attach auth file" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/QuickTranslate/LocalizationSettings.png" width="600">

Finally, you can translate missing locales automatically. See [here](https://github.com/ibrahimpenekli/GameToolkit-Localization/wiki/Localization-Explorer#3-quick-translate-missing-locales).

_P.S. If you want to use quick translate only in the Editor, exclude the auth file when deploying your game for production. For more information how to exclude an asset [see here](https://support.unity3d.com/hc/en-us/articles/208456906-Excluding-Scripts-and-Assets-from-builds)._