- The docs for the publish command: <a href="https://docs.npmjs.com/cli/v7/commands/npm-publish">https://docs.npmjs.com/cli/v7/commands/npm-publish</a>, the command we run is:

```
npm publish --access public
```
- All our npm packages are open source so our organization account is free. We have to pay if we want to publish private packages.
- The publish command needs to be run from the root of the component's directory where its package.json is
- We aren't allowed to unpublish things without contacting npm support so double check the name value in the package.json before publishing a new package
- Before running the publish command you need to run
```
npm login
```
on your command line to establish a session