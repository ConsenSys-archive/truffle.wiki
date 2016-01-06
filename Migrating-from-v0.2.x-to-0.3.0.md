Truffle v0.3.0 reorganizes the structure of your dapp, allowing you to better manage built versions of your dapp per environment. It also changes the detail location of the configuration file to help comprehension, which will also allow for helpful features in the future. 

### Migrating your dapp

None of your configuration needs to change. However, you will have to move files and folders around in order to get your dapp up to speed. What you'll need to do:

1. Move `./config/app.json` to `./truffle.json`, where `./` the root of your project folder.
1. Rename the `./config` directory to `./environments`.
1. For each environment (every folder in the new `./environments`), do the following:
  1. Create a new folder at `./environments/<name>/contracts`.
  1. Move all `.sol.js` files from `./environments/<name>/` to `./environments/<name>/contracts`
1. If you have a `./build` directory, move it to `./environments/development/build`.
1. If you have a `./dist` directory, move it to `./environments/production/dist`.

And that's it! Bring up your questions in [the gitter](https://gitter.im/consensys/truffle?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) if you run into trouble!