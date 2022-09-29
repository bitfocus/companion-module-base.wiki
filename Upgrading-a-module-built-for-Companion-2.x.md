### Background

In Companion 3.0, we rewrote the module-api from scratch. We chose to do this because the old api had grown very organically over 5 years, and was starting to show various issues. The main issues was modules were running in the main companion thread, and method signatures were assuming various calls to be synchronous, and modules being able to access various internals of companion (and some making concerningly large use of that ability).  
Rather than trying to quickly fix up the api, it was decided to rethink it entirely.

The general shape of the api should be familiar, but many methods names have been changed, and the whole api is written to rely on promises a lot more when before either callbacks were abused or methods would be synchronous.

Technology has also evolved since many of the modules were written, with many of them using js syntax that was superseded in 2015! As part of this overhaul, we have imposed some minimum requirements for tooling and code style. This shouldnt be an issue, but if you run into any issues let us know on slack and we will help you out.

### First steps

You no longer need a developer version of companion to develop your module! It can now be done with the version you usually run, or you can keep to the old way if you prefer, but you shall have to refer to the main application development guides for getting that setup and running again.

Note: This is written assuming your module is an ES6 class (`class YourModule extends InstanceSkel {`). If it is not, then it would be best to convert it to that format first, to simplify this process. That can be done before starting this conversion for Companion 3.0, as it is supported in all older versions of companion

TODO - enable developer features
TODO - is there a log they can view?

You can now clone or move or existing clone into the folder you specified for development modules. Once you have done this, launch companion and it should get stuck trying to start the instance and failing, as your code needs updating.

#### 1) Add new dependencies

To help with this new flow, any files you previously imported from companion itself (eg '../../../instance_skel') have been rewritten and are now located in a dedicated npm package. And there is a second package which provides some tooling to help with packaging your module for distribution.

You can add these to your module by running `yarn add @companion-module/base -T` and `yarn add --dev @companion-module/tools`

Note: We recommend `@companion-module/base` to be installed as `~1.0` rather than `^1.0.0` as the version of this will dictate the versions of companion your module is compatible with. Read the documentation on module versioning if you want more details.

You should also add the following to your `.gitignore` file:

```
/pkg
/pkg.tgz
```

#### 2) Create the companion manifest

Previously, Companion would read some special properties from your package.json file to know about your module. We have decided that we should instead be using our own file, so that we can avoid properties we do not need, and reduce ambiguation in the contents. This will also allow us to handle modules which are not node/npm based.

To start, run the command `yarn companion-generate-manifest`. This will generate the `companion` folder based on your package.json.

As part of the process, you should notice that the `HELP.md` file has moved into the folder too. The `HELP.md` is also expected to be inside of this folder, as well as any images it uses.

Please give the manifest a read, it should be fairly self explanatory. You should verify that the `runtime.entrypoint` property is a relative path to your main javascript file. It should have been generated correctly, but be aware that you will need to change this if you move/rename the file it references.

#### 3) package.json cleanup

Now that you have the new manifest, you can cleanup the old properties from your package.json.

The following properties can be removed:

- api_version
- keywords
- manufacturer
- product
- shortname
- description
- bugs
- homepage
- author

Note: some of these are standard npm properties, but they are no longer necessary and are defined in the manifest.json

If you have a `postinstall` script defined to build your module, that should now be removed.

If you are using typescript, you can move any `@types/*` packages from dependencies to devDependencies, but this is not required. The build script should be changed from `npx rimraf dist && npx typescript@~4.5 -p tsconfig.build.json` to `rimraf dist && yarn build:main`.

As this is quite a large change, we should update the version number too. To make the size of the change here clear, we should increment the first number in the version. For example, `1.5.11` should become `2.0.0` or `3.0.1` should become `4.0.0`. This classes it as a breaking change. Make sure to change the number in package.json, as that is the master location for that. You can read more about module versioning on the wiki.

#### 4) Prepare to update your code

You are now ready to begin updating your code. Many properties and methods have been renamed, so this can take some time in larger modules. But the hope is that it provides a much more consistent and easier to understand api than before.

Because of the amount of changes, we recommend following our steps for what to do, then to test and debug it at the very end. If you attempt to run it part way through it will most likely produce weird errors or constantly crash.

Before we begin, it is recommended that you ensure you have some understanding of async & Promises in nodejs. Previously the api was very synchronous, due to everything sharing a single thread, but some methods are now asynchronous as each instance of your module is run in its own thread. It is important to understand how to use promises, as you will need that to get any values from companion, and any promises left 'floating' will crash your module.

TODO - write more about async or find some good tutorials/docs/examples

If you are ever unsure on how something should look, we recommend looking at the following modules. This is a curated list of up-to-date and well maintained modules. If you are still unsure, then reach out in #module-development in slack.

- TODO

Advanced users: You are now able to make your module be ESM if you wish. It is completely optional and should require no special configuration for companion.

Finally, look through your code and make sure that any dependencies you use are defined in your `package.json`. Many modules have been accidentally using the dependencies that companion defined, but in this new structure that is not possible. You may need to spend some time updating your code to work with the latest version of a library, but this is a good idea to do every now and then anyway.

#### 5) Update your actions

If you are using typescript, `CompanionAction` and `CompanionActions` have been renamed to `CompanionActionDefinition` and `CompanionActionDefinitions` and should be imported from `'@companion-module/base'`.

For the action definitions, the following changes have been made:

- `label` has been renamed to `name`
- `options` is required, but can be an empty array (`[]`)
- `callback` is now required. This is the only way an action can be executed (more help is below)

Tip: While you are making these changes, does the value of `name` still make sense? Perhaps you could set a `description` for the action too?

Some changes to `options` may be required, but we shall cover those in a later step, as the same changes will need to be done for feedbacks and config_fields.

If you aren't already aware, there are some other properties you can implement if you need then.
You can find the typescript definitions as well as desciptions of each property you can set [here](https://github.com/bitfocus/companion-module-base/blob/main/src/module-api/action.ts). Do let us know if anything needs more explanation/clarification.

The `callback` property is the only way for an action to be executed. In previous versions it was possible to do this by implementing the `action()` function in the main class too. We found that using this callback made modules more maintainable as everything for an action was better grouped together, especially when the other methods are implemented.
If you need help figuring out how to convert your code from the old `action` method to these callbacks then reach out on slack.

The parameters supplied to the `callback` or `action` function have been restructured too:

- There is now one parameter instead of two
- `action` has been renamed to `actionId` to be more consistent with elsewhere. This is the `id` you gave your actionDefinition.
- `deviceId` is no longer provided as we don't see a use case for why this is useful. Let us know if you have one and we shall consider re-adding it
- `bank` and `page` are no longer provided. These have been replaced by `controlId`. Actions can reside in a trigger rather than on a bank, and controlId lets us express that better. `controlId` is a unique identifier that will be the same for all actions & feedbacks on the same button or inside the same trigger, but its value should not be treated as meaningful. In a later version of companion the value of the `controlId` will change.

Note: there are some properties on the object with names starting with an underscore that are not mentioned here. You must not use these, as these are temporary properties. They will be removed without notice in a future version.

If you are using `subscribe`, `unsubscribe` or `learn`, the object parameter has changed a little, and is a subset of the properties supplied to `callback`.

Finally, to pass the action definitions to companion has changed. It is now `this.setActionDefinitions(actions)` instead of `this.setActions(actions)` or `self.system.emit('instance_actions', self.id, actions)`

#### 6) Updating your feedbacks

If you are using typescript, `CompanionFeedback` and `CompanionFeedbacks` have been renamed to `CompanionFeedbackDefinition` and `CompanionFeedbackDefinitions` and should be imported from `'@companion-module/base'`.

For the feedback definitions, the following changes have been made:

- `type` is now required. If you don't have it set already, then it should be set to `'advanced'`
- `label` has been renamed to `name`
- `options` is required, but can be an empty array (`[]`)
- `callback` is now required. This is the only way an action can be executed (more help is below)
- If your feedback is of `type: 'boolean'` then `style` has been renamed to `defaultStyle`

Additionally, the `rgb` and `rgbRev` methods no longer exist on your instance class. They have been renamed to `combineRgb` and `splitRgb` and should be imported from `'@companion-module/base'`.

Tip: While you are making these changes, does the value of `name` still make sense? Perhaps you could set a `description` for the action too?

Some changes to `options` may be required, but we shall cover those in a later step, as the same changes will need to be done for feedbacks and config_fields.

If you aren't already aware, there are some other properties you can implement if you need then.
You can find the typescript definitions as well as desciptions of each property you can set [here](https://github.com/bitfocus/companion-module-base/blob/main/src/module-api/feedback.ts). Do let us know if anything needs more explanation/clarification.

The `callback` property is the only way for an feedback to be checked. In previous versions it was possible to do this by implementing the `feedback()` function in the main class too. We found that using this callback made modules more maintainable as everything for a feedback was better grouped together, especially when the other methods are implemented.
If you need help figuring out how to convert your code from the old `feedback` method to these callbacks then reach out on slack.

The parameters supplied to the `callback` or `feedback` function have been restructured too:

- There is now one parameter instead of three
- `type` has been renamed to `feedbackId` to be more consistent with elsewhere. This is the `id` you gave your feedbackDefinition.
- `bank` and `page` are no longer provided. These have been replaced by `controlId`. Feedbacks can reside in a trigger rather than on a bank, and controlId lets us express that better. `controlId` is a unique identifier that will be the same for all actions & feedbacks on the same button or inside the same trigger, but its value should not be treated as meaningful. In a later version of companion the value of the `controlId` will change.
- It is no longer possible to get the complete 'bank' object that was provided before. Do let us know if you have a use case for it, we couldn't think of one.
- For 'advanced' feedbacks, the `width` and `height` properties are now represented by a single `image` property. This helps clarify when they will be defined. Also note that these may not be present for all feedbacks in a future version.

Note: there are some properties on the object with names starting with an underscore that are not mentioned here. You must not use these, as these are temporary properties. They will be removed without notice in a future version.

If you are using `subscribe`, `unsubscribe` or `learn`, the object parameter has changed a little, and is a subset of the properties supplied to `callback`.

#### 7) Updating your presets

If you are using typescript, `CompanionPreset` has been split into two types, `CompanionPressButtonPresetDefinition` and `CompanionSteppedButtonPresetDefinition`. One for the default `press` behaviour, and one which should be used where presets were previously setup for `latching`. There is also a `CompanionPresetDefinitions` defining a collection of these objects.

Tip: The `CompanionSteppedButtonPresetDefinition` is a new button mode which replacing the `latch` property, and can do a lot more. You can read more at TODO.

The first change to be aware of, is that the `setPresetDefinitions()` function is now expecting an object of presets, rather than array. This is for better consistency with actions and feedbacks, and also provides a unique id for each preset.

For the preset definitions, the following changes have been made for both types:

- `type` is a new property that must be either `press` or `step`, depending on which type of button your preset is
- `label` has been renamed to `name`
- `options` is a new property of some behavioural properties for the button. Its contents is explained below.
- `bank` has been renamed to `style`. Additionally some properties have been moved out of this object, listed below.
- `bank.style` has been removed
- `bank.relative_delay` has been moved to `options.relativeDelay`
- `bank.latch` has been removed. If you had set this to true, then you need to convert the preset to `type: 'step'`
- `feedbacks` The objects inside this have changed slightly. The `type` property has been renamed to `feedbackId`, for better consistency.
- `actions` and `release_actions` have been combined into `actions`, the exact structure depends on the type.

Note: Rememeber that the `rgb` and `rgbRev` methods no longer exist on your instance class. They have been renamed to `combineRgb` and `splitRgb` and should be imported from `'@companion-module/base'`.

If your preset is a 'press' type (or non-latching), then the following also applies:

- The `actions` object is formed as `{ down: [], up: [] }`, describing the actions to perform on the down and up of the button.
- The objects inside of `actions` have had the `action` property renamed to `actionId`, for better consistency.

If your preset is a 'step' type (or latching), then the following also applies:

- The `actions` object is formed as `{ '0': [], '1': [] }`, describing the actions for each step. If you wish to have more steps, you can add a `'2'` and `'3'` and so on to that. The numbers must be sequential integers.
- The objects inside of `actions` have had the `action` property renamed to `actionId`, for better consistency.

#### 8) Updating options and config fields

The options/input fields available to use as options for actions and feedbacks, as well as for your config fields has changed a little.

There may be additional new properties not listed here. You can check [the docs](Input-Field-Types) for full details on the available input fields.

##### common changes

The optional `isVisible` function has changed, its parameter is now the options object for the action/feedback, not the whole action/feedback object

##### text

The `text` type has been renamed to `static-text`

##### textinput & textwithvariables

These have been combined into one `textinput`. With a new `useVariables` property to select the mode.

TODO - this isnt true.. what should this be?

##### dropdown

This has been split into `dropdown` and `multidropdown`.

`minSelection` and `maximumSelectionLength` are only valid for `multidropdown`

`regex` and `allowCustom` are only valid for `dropdown`

##### multiselect

`multidropdown` should be used instead

##### checkbox & colorpicker & number

These are unchanged

##### Anything else

That should be all of them, if you have something else then it has likely been forgotten/removed.

Either use a supported input type or let us know what we missed.

#### 9) Updating variables

If you are using typescript, `CompanionVariable` has been renamed to `CompanionVariableDefinition` and should be imported from `'@companion-module/base'`.

For the variable definitions, the following changes have been made:

- `name` has been renamed to `variableId`
- `label` has been renamed to `name`

We acknowledge that this change is rather confusing, but it felt necessary for consistency with elsewhere

To set the value of variables, the `setVariables` method has been renamed to `setVariableValues`, and the `setVariable` method has been removed.
This is to encourage multiple values to be set in the one call which will make companion more responsive by being able to process multiple changes at a time. Please try to combine calls to `setVariableValues` where possible.

For example, before:

```js
this.setVariable('one', 'word')
this.setVariable('two', 34)
this.setVariable('three, undefined)
```

After:

```js
this.setVariableValues({
	one: 'word',
	two: 34,
	three: undefined,
})
```

#### 10) Updating upgrade-scripts

If you are using typescript, `CompanionStaticUpgradeScript` should be imported from `'@companion-module/base'`.

If you are using the `CreateConvertToBooleanFeedbackUpgradeScript` helper method on the InstanceSkel, this has moved and should be imported from `'@companion-module/base'`.

The upgrade script parameters and return value have been completely reworked, as the old functions did not fit into the new flow well.

The first parameter (`context`) to the functions remains, but currently has no methods. We expect to add some methods in the future.
The remaining parameters have been combined into a single `props` object.

This object is composed as

```js
{
    config: Object | null,
    actions: [],
    feedbacks: [],
}
```

Tip: These upgrade scripts can be called at any time. They can be called to upgrade existing configuration, or when data is imported into companion.

At times the config property will be null, if the config does not need updating. There may be no actions or no feedbacks, depending on what needs upgrading.

Previously, the return type was simply `boolean`, to state whether anything had changed. The return type is now expected to be an object of the format:

```js
{
    updatedConfig: Object | null,
    updatedActions: [],
    updatedFeedbacks: [],
}
```

If an action or feedback is not included in the output type, then it is assumed to not have been changed and any changes you have made to the object passed in will be lost.
If `updatedConfig` is not set, then it is assumed that the config has not changed, and any changes will be lost.

This allows companion to better understand what has changed in an optimal way, and also allows you more flexibility in your code as you are no longer forced to update in place.

Tip: Make sure you don't change the id fields, or it won't track the changes!

The config object is the same as you receive in the module, and is the same as before.

You can check the structure of the action and feedback objects [here](https://github.com/bitfocus/companion-module-base/blob/main/src/module-api/upgrade.ts). This is harder to document the changes, and upgrade scripts are not that widely used.

Finally, these are no longer provided via the static method. They will be passed into a function call later described later on. We suggest making them an array outside of the class that can be used later on.

#### 11) Updating any uses of the TCP/UDP/Telnet helpers

If you are importing the old socket helpers, you will need to make some changes to handle some changes that have been made to them.

##### UDP

This should be imported as `UDPHelper` from `@companion-module/base` instead of the old path.

Most usage of the class is the same, only the differences are documented:

- The `addMembership` method has been removed. It was previously broken and appeared unused by any module. If you have need for it, it can be reimplemented
- The `send` method no longer accepts a callback. Instead it returns a promise that must be handled.
- The `status_change` event emits different statuses, to match how they have changed elsewhere. It now emits `'ok' | 'unknown_error'`
- There are some new readonly properties added: `isDestroyed`
- Any previously visible class members have been hidden. If you rely on any, let us know and we shall look at extending the wrapper or making things public again

##### TCP

This should be imported as `TCPHelper` from `@companion-module/base` instead of the old path.

Most usage of the class is the same, only the differences are documented:

- The `send` method no longer accepts a callback. Instead it returns a promise that must be handled.
- The `status_change` event emits different statuses, to match how they have changed elsewhere. It now emits `'ok' | 'connecting' | 'disconnected' | 'unknown_error'`
- There are some new readonly properties added: `isConnected`, `isConnecting` and `isDestroyed`
- The `write` and `send` methods have been combined into a single `send` method. Behaviour is the same, just the name has changed
- Any previously visible class members have been hidden. If you rely on any, let us know and we shall look at extending the wrapper or making things public again

##### Telnet

This should be imported as `TelnetHelper` from `@companion-module/base` instead of the old path.

Most usage of the class is the same, only the differences are documented:

- The `send` method no longer accepts a callback. Instead it returns a promise that must be handled.
- The `status_change` event emits different statuses, to match how they have changed elsewhere. It now emits `'ok' | 'connecting' | 'disconnected' | 'unknown_error'`
- There are some new readonly properties added: `isConnected`, `isConnecting` and `isDestroyed`
- The `write` and `send` methods have been combined into a single `send` method. Behaviour is the same, just the name has changed
- Any previously visible class members have been hidden. If you rely on any, let us know and we shall look at extending the wrapper or making things public again

#### 12) Updating your main class

Finally, we are ready to look at your main class.

To start, you should change your class to extend `InstanceBase`, which can be imported from `@companion-module/base`.

There are a few fundamental changes to `InstanceBase` compared to the old `InstanceSkel`.

- You should be doing very little in the contructor. You do not have the config for the instance at this point, or the ability to call any companion methods here. The intention is to make sure various class properties are defined here, with the module truely starting to work in the `init()` method.
- `this.config` is no longer provided for you by the base class. You are provided a new config object in `init()` and `updateConfig()`, it is up to you to to an `this.config = config` when receiving that, or to do something else with the config object.
- `this.system` is no longer available. That was previously an internal api that too many modules were hooking into. This caused many of them to break at unexpected times, and is no longer possible in this new api. If we haven't exposed something you are using on system as a proper method on `InstanceBase`, then do let us know on slack or github, and we will either implement it or help you with an alternative.

The constructor has changed to have a single parameter called `internal`. This is of typescript type `unknown`. You must not use this object for anything yourself, the value of this is an internal detail, and will change in unexpected ways without notice.
You should start your constructor with the following

```js
constructor(internal) {
	super(internal)
```

Remember that you do not have access to the config here, you may need to move some stuff into `init()`

Hopefully you have an understanding of async code, because we now need to start using it.
It is expected that `init()` will return a Promise. The simplest way to do this is to mark it as async.

```js
  async init(config) {
```

`init()` also has a parameter, of your config object.

Inside of init, you are free to do things as you wish. But make sure that any method returning a promise isnt left floating, so that errors proprogate correctly.

Tip: if you do a `this.checkFeedbacks()` inside of `init()`, you can remove that line

The method `config_fields` should be renamed to `getConfigFields`.
The method `updatedConfig` should be renamed to `configUpdated`, it too is expected to return a Promise and should also be marked as async.
The method `destroy` is expected to return a Promise and should also be marked as async.

If you have a method called `action` or `feedback` still, make sure it has been migrated fully in the earlier steps, then remove it as it will no longer be called.

Some other methods provided by companion have been changed.  
Any where the name starts with an underscore must not be used as they are internal methods that will change without notice.

- The static method `CreateConvertToBooleanFeedbackUpgradeScript` has been removed and can be imported from `@companion-module/base` instead
- The method `saveConfig` now expects a parameter of the config object to be saved
- The method `setActions` has been renamed to `setActionDefinitions`, as explained earlier
- The method `setPresetDefinitions` now expects an object of presets, as explained earlier
- The method `setVariables` has been renamed to `setVariableValues`, as explained earlier
- The method `setVariable` has been removed, as explained earlier
- The method `getVariable` has been renamed to `getVariableValue`.
- The method `checkFeedbacks` now accepts multiple feedbacks to check. eg `this.checkFeedbacks('one', 'two, 'three')`
- The method `parseVariables` has been renamed to `parseVariablesInString`. Note that this method returns a promise instead of accepting a callback.
- The method `getAllFeedbacks` has been removed, with no replacement
- The method `subscribeFeedbacks` has been removed, with no replacement
- The method `unsubscribeFeedbacks` has been removed, with no replacement
- The method `getAllActions` has been removed, with no replacement
- The method `subscribeActions` has been removed, with no replacement
- The method `unsubscribeActions` has been removed, with no replacement
- The method `oscSend` is unchanged
- The method `status` has been renamed to `updateStatus`. Additionally, the first parameter has been changed and should be provided a string with one of the values from below. The second parameter remains as an optional string for more details. Note: calls to this also now add a log line when the status changes.
- The method `log` is unchanged.
- The method `debug` has been removed, use `log` instead
- The methods `rgb` and `rgbRev` have been removed. They can be imported as `combineRgb` and `splitRgb` from `@companion-module/base` instead
- The `STATUS_*` properties have been removed, they are no longer useful
- The `REGEX_*` properties have been removed. Instead you can import `Regex` from `@companion-module/base` and use them from there.
- Anything else? It has likely been removed or forgotten. Ask us on slack

Possible values for status: 'ok', 'connecting', 'disconnected', 'connection_failure', 'bad_config', 'unknown_error', 'unknown_warning'
Note: More will be added in the future, let us know if you have any ideas for common statuses.

Once you have made sure that any method calls to methods exposed on InstanceBase have been updated, there is only a little bit more.

At the bottom of your file you should fine a line looking something like `export = MyInstance`.
You should replace this line with `runEntrypoint(MyInstance, UpgradeScripts)`, making sure to pass your class as the first parameter, and your array of upgrade scripts to the second. If you have no upgrade scripts then make the second parameter be `[]`.

Congratulations. You have now converted all of your code!

It is time to take a break, as next we shall be running and testing it.

#### 13) Run it and debug!

Startup companion, and make sure you have it setup so that it will find your custom module.

If all went well, then your module will run and connect to your device.

If it does not, hopefully you can figure out what has broken. There are too many possibilities for us to document here, but we can try to document some common issues.

Once it is running, make sure to test every action, feedback, variable and preset. It is very easy to make a mistake during the upgrading process. Whatever bugs you find now means less to be found by other users.

When you are happy with it being stable enough for others to test, let us know and we shall include it in the beta builds.

#### 14) Feedback

Have any thoughts/feedback on this process? Anything in the docs that should be improved? Do [let us know](https://github.com/bitfocus/companion-module-base/issues), we are interested in your feedback!  
We won't be able to cater to everything you dislike about the changes, as other modules are already using these new apis, but perhaps we can make the transition smoother?

Have an idea of a new connection helper that would be beneficical to you? Or have some utility code that you are copying into multiple modules? We are interested to hear this. We are happy to add more to `@companion-module/base` if it will be useful to many modules and is unlikely to result in breaking changes.

We appreciate that this update is throwing a lot of changes at you, but changes of this scale are a rare occurance and shouldn't be necessary to repeat for at least another 5 years.

#### xx) Distribution of your module

If your module makes use of any native libraries (they have a component written in c++), such as `sharp` or `node-hid`, then unfortonately you must pause here for now. We have not yet looked into how we can best handle modules like this.

For everyone else, you can run `yarn companion-module-build` to produce a `pkg.tgz`. This file contains everything a user needs to be able to run your module. A `tgz` file is like a `zip` file, but different encoding. You can extract it into an appropriate folder and companion will be able to load it in.  
In a future release of companion, we expect to add a way to import those files into companion so that users can get individual module updates. We don't want to rush this, so have decided to leave it out of the initial 3.0 release.

#### xx) Follow up: Setting up code formatting

We recommend setting up code formatting for your module. This helps with the readability of code. It is completely optional.

We use prettier to format the Companion code, and you can do the same. `@companion-module/tools` provides a config preset that you can use, but you are also welcome to use your own or a different tool. Be aware that by using a different tool, it will be harder for contributors to format any contributions.

To configure your module for prettier, add the line `"prettier": "@companion-module/tools/.prettierrc.json",` to your package.json.
You should also add `"format": "prettier -w ."` to the `scripts` block, so that you can run `yarn format` to format all the code

We recommend adding a `.prettierignore` file too, containing:

```
package.json
pkg
```

You can list other files/folders here that should be ignores. We want to ignore package.json as prettier and yarn disagree on how it should be formatted.

Tip: If you use vscode, you can install the prettier plugin, and enable 'format on save'. This means you never have to worry about triggering a format as it will be done for you! Many other code editors will have similar plugins available.

#### xx) Follow up: Typescript config

We provide some typescript config presets that you can use. These are configured for what we believe to be best practise, but they can be configured to be too strict for some.
Your full tsconfig.json could be setup as:

```json
{
	"extends": "@companion-module/tools/tsconfig/node14/recommended",
	"include": ["src/**/*.ts"],
	"exclude": ["node_modules/**", "src/**/*spec.ts", "src/**/__tests__/*", "src/**/__mocks__/*"],
	"compilerOptions": {
		"outDir": "./dist",
		"baseUrl": "./",
		"paths": {
			"*": ["./node_modules/*"]
		}
	}
}
```

You are free to override properties as you wish, this is only our recommendation after all.

If you have any suggestions on changes to make to this base tsconfig, do [open an issue](https://github.com/bitfocus/companion-module-tools/issues) to let us know. We hope to collect some alteranate presets along with recommended.

#### xx) Follow up: Setting up code linting

We recommend using eslint to lint your code. This can find some easily overlooked but common bugs in your code, among other things.

To configure it, create a file called `.eslintrc.cjs` with the contents:

```js
module.exports = {
	extends: './node_modules/@companion-module/tools/eslint/main.cjs',
}
```

and to the `scripts` block in your `package.json` add:

```js
"lint:raw": "eslint --ext .ts --ext .js --ignore-pattern dist --ignore-pattern pkg",
"lint": "yarn lint:raw ."
```

You can now run `yarn lint` and see any linter errors. If you need any help understanding the errors or warnings you are given, the eslint docs are really helpful.
You are free to override any rules you wish in your `.eslintrc.cjs`, these steps will give you our recommended (and rather strict) configuration preset.

Tip: You can set it up so that git runs the linter when you make a commit, so you can be sure that only good code is committed. Take a look at xxxxx for an example of how to setup husky & lint-staged to achieve this.

If you have any suggestions on changes to make to this eslint config, do [open an issue](https://github.com/bitfocus/companion-module-tools/issues) to let us know. We hope that this set of rules will evolve over time based on what is and isnt useful to module developers.

#### xx) Follow up: Could any feedbacks be converted to booleans?

#### xx) Follow up: Would you benefit from the subscribe/unsubscribe callbacks?

#### xx) Follow up: Would any actions/feedbacks benefit from the learn callback?
