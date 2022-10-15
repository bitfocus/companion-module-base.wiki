## Background

For modules in Companion 3.0, we require them to be packaged with some special tooling. This is done to both reduce the number of files that your module spans on disk, and also the size. Loading code spread across hundreds of files is surprisingly slow on some oses, any by combining it all into a few files, we can often reduce the size from multiple mb, to a few hundred kb.  
In previous versions this was handled by them being bundled inside of a giant zip file, but this has technical limitations and complexity that we do not wish to continue with.

Sometimes once built there are issues that prevent them from running, so it is a good idea to test it before distributing it. In our experience, issues often occur when working with files from disk, or introducing a new dependency that doesn't play nice. Once you have done this once, if you are just changing some internal logic you probably don't need to repeat this unless you want to be sure.

## Packaging locally & Testing it

You can build your module into this format with `yarn companion-module-build`. If this was successful, there should now be a `pkg` folder and a `pkg.tgz` file. These both contain the biult version of your module!  
If you create an empty file `DEBUG-PACKAGED` in your module folder, then companion will read the code from `pkg` instead. This will let you test it.  
You probably don't need to do a very thorough test, as long as it starts and connects to your device and a couple of actions work it should be fine.

If you encountered any issues in this process that you need help with, then have a look at the [Module packaging](Module-packaging) wiki page for additional tips.

## Distributing

When you run `yarn companion-module-build`, it produces a `pkg.tgz`. This file contains everything a user needs to be able to run your module. A `tgz` file is like a `zip` file, but different encoding. You can extract it into an appropriate folder and companion will be able to load it in.

In a future release of companion, we expect to add a way to import those files into companion so that users can get individual module updates. We don't want to rush this, so have decided to leave it out of the initial 3.0 release.

## Customising the packaging

It is possible to adjust some settings in the packaging process, intended to help with some more complex modules.  
Be careful when using these, as changing these are advanced features that can cause the build process to fail.

To start off, create a file `webpack-ext.cjs` in your module folder, with the contents `module.exports = {}`. Each of these customisation sections will add some data to this file.

### Using native dependencies

Native dependencies are not possible to bundle in the same way as js ones. So to support these requires a bit of extra work on your part.

It is not yet possible to use all native dependencies. We only support ones who publish prebuilt binaries as part of their npm package.  
This means that `sharp` and `node-hid` are not yet possible to use. Reach out if you are affected by this, we would appreciate some input.

To support these modules, the simplest method is to do the following in your `webpack-ext.cjs`, substiting in the name of your dependency:

```
module.exports = {
	externals: [
		{
			'sharp': 'commonjs sharp',
		},
	],
}
```

This isn't the most efficient solution, as it still results in a lot of files on disk. We are looking into whether we can package them more efficiently, but are currently blocked on how most of these dependencies locate the native portion of themselves to load.

### Using worker threads

Worker threads need their own entrypoints, and so need their own built file to execute.

We need to investigate how to handle this correctly. Reach out if you have ideas.

## Common issues

This process can often introduce some unexpected issues, here are some of the more common ones and solutions:

### TODO

---
