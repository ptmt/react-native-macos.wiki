These instructions detail how to update from an existing version `0.16.1` project to `0.18.0-alpha.3`.

# Updating

First, install the latest `react-native-macos`, then add the new dependency `babel-plugin-module-resolver`, a:

```sh
yarn add react-native-macos@latest
yarn add -D babel-plugin-module-resolver
```

If you don't have one already, make a new file called `rn-cli.config.js`, and ensure the following text is present, as per [`ptmt`'s recommendation](https://github.com/ptmt/react-native-macos/pull/185#issuecomment-379050417):

```js
'use strict';

module.exports = {
  getProvidesModuleNodeModules: () => ['react-native-macos'],
  getPlatforms: () => 'macos',
};
```

I cleaned my Xcode project at this point for good luck. Final step:

```sh
npm start -- --reset-cache
```

Now just run the Xcode project.

# Troubleshooting

## `react-devtools` error:

If you experience the dreaded [`__nw_connection_get_connected_socket_block_invoke Connection has no connected handler`](https://github.com/facebook/react-native/issues/10027) log-spamming error, then it sounds like you should keep a copy of `react-devtools` open:

### Global install of `react-devtools`

```sh
yarn global add react-devtools
react-devtools
```

### Local install of `react-devtools`

Haven't tried this, but it should work like this:

```sh
yarn add react-devtools
node_modules/.bin/react-devtools
```