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
