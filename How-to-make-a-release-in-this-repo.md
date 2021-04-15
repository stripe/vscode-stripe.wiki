1. Update 3P notices in the README if dependencies have changed since last release. `node scripts/generateThirdPartyList.js`
1. Update `version` in package.json
1. Run `npm install`
1. Commit changes to `package.json` and `package-lock.json`
1. Run `git tag v<version>` like v0.4.0
1. Run `git push --tags` to push the recently created tag
1. Run `vsce package` to generate `vsix` file 
    1. Install `vsce` if you don't already have it: `npm install -g vsce`
1. Go to https://github.com/stripe/vscode-stripe/releases/new to make new release from tag
1. Attach generated `vsix` file.
1. Add a title and changelog
