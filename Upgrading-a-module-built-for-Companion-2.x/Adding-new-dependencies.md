To help with this new flow, any files you previously imported from companion itself (eg '../../../instance_skel') have been rewritten and are now located in a dedicated npm package. And there is a second package which provides some tooling to help with packaging your module for distribution.

You can add these to your module by running `yarn add @companion-module/base -T` and `yarn add @companion-module/tools`

Note: We recommend `@companion-module/base` to be installed as `~1.0` rather than `^1.0.0` as the version of this will dictate the versions of companion your module is compatible with. Read the documentation on module versioning if you want more details.

You should also add the following to your `.gitignore` file:

```
/pkg
/pkg.tgz
```