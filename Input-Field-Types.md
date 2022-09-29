Companion has a standardised set of input fields usable across actions, feedbacks and module config.  
There are some small differences in what is available where, documented here.

One quick definition, we shall be using 'input group' to mean the group of input fields for the current action/feedback/module-config.

All the types are well defined in the api documentation, which shall be linked to below. Unfortonately it is only possible to view the documentation for the latest version of `@companion-module/base`, but we shall do our best to clarify when things were added inside the documentation.

There are some [common properties](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldBase.html) across every type of input

- [Static Text](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldStaticText.html)
- [Text](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldTextInput.html)
- [Color](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldColor.html)
- [Dropdown](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldDropdown.html)
- [Multi Dropdown](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldMultiDropdown.html)
- [Checkbox](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldCheckbox.html)
- [Number](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldNumber.html)
- [Custom Variable](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldCustomVariable.html)

It is possible that there are some new field types not linked to in the list above. You can discover these in the 'Heirarchy' section of [this page](https://bitfocus.github.io/companion-module-base/interfaces/CompanionInputFieldBase.html).
