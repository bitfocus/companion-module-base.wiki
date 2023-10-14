The process for releasing your module is almost identical whether it is the first release or an update.

1. Update the `package.json` version field to an appropriate increase.  
  There is some guidance on the numbering [here](https://github.com/bitfocus/companion/wiki/Versioning#version-of-modules).  
  By following this versioning scheme, it helps us know what is safe to include in patch releases of Companion, which can be done much more quickly than feature releases. 

2. Optionally, update the `companion/manifest.json` version field to the same number.  
  We do not require this, the build process auto-populates this field and a few others for you.

3. Create a tag/release with the same version number. This can be done either by:
    - On GitHub, in the release tab you can create a new release
    - Locally, you can create and push a git tag

4. Send a message in the `#module-development` slack channel with a link to the release or repository and the tag name, asking for it to be included.
    - Depending on how big the change is and who includes it, you may get some feedback on your code here 