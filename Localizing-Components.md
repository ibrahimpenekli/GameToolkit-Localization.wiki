### [DEPRECATED] Please refer to new [documentation](https://hibrahimpenekli.gitbook.io/gametoolkit-localization/)

Localized assets must be attached to the actual game objects in the scene in order to set localized value to the appropriate component's attribute. The package offers various ready-to-use components.

## Localizing a [Text](https://docs.unity3d.com/Manual/script-Text.html)
* When the Text game object selected, click `Add Component` button in the inspector.
* Search for `LocalizedTextBehaviour` and add it.

  <img alt="Add component" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/LocalizingComponents/AddComponent.png" width="500">

* `LocalizedTextBehaviour` needs a component and it's property to set localized value to the property.
* Drag the `Text` component from the game object to the `LocalizedTextBehaviour`'s `Component` field.

  <img alt="Attach component" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/LocalizingComponents/AttachComponent.png" width="500">

* The localization system search for the text (`string`) based properties. `Property` dropdown lists available properties. Simply select `text` property.

  <img alt="Select property" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/LocalizingComponents/SelectProperty.png" width="500">

* Finally, select localized asset from the `Localized Asset` field.

  <img alt="Select asset" src="https://github.com/ibrahimpenekli/GameToolkit-Localization/blob/master/ReadMeImages/LocalizingComponents/SelectLocalizedAsset.png" width="500">

When the game starts, the localization sets the `text` property of the selected component with selected localized asset's value. Updates the value whenever game language has changed. 

This generic component & property selection provides us to use at any component that has text based property. For example; we can use same behaviour with same steps for the [Text Mesh Pro](https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126) component. You should follow the similar steps for all localized asset types. For instance; attach `LocalizedSpriteBehaviour` for the [Image](https://docs.unity3d.com/Manual/script-Image.html) component and select [sprite](https://docs.unity3d.com/ScriptReference/UI.Image-sprite.html) property and done!

If you want to go further and create your custom localization behaviour, see [here](Scripting-Reference#extending-custom-localized-asset-behaviour).