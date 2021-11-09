`npm` is "the world's largest software package repository. We use it to publish our modular code for re-use in projects with the node package manager, usually through a `package.json` file.

- The docs for the publish command: <a href="https://docs.npmjs.com/cli/v7/commands/npm-publish">https://docs.npmjs.com/cli/v7/commands/npm-publish</a>, the command we run is:

```
npm publish --access public
```
- All our npm packages are open source so our organization account is free. We have to pay if we want to publish private packages.
- The publish command needs to be run from the root of the component's directory where its package.json is
- npm doesn't allow anyone to unpublish things without contacting npm support anymore(<a href="https://qz.com/646467/how-one-programmer-broke-the-internet-by-deleting-a-tiny-piece-of-code/">since the left pad incident</a>) so double check the name value in the package.json before publishing a new package
- Before running the publish command you need to run
```
npm login
```
on your command line to establish a session