## Attendees

* [jayu](https://github.com/jayu)
* [trancever](https://github.com/trancever)
* [satya164](https://github.com/satya164)

## Overview

What we want to include in future releases of Paper
* Add native dependencies
  * `react-native-safe-area-context`
  * `react-native-reanimated`
*  Refactor JS based animations to `react-native-reanimted` or use PR to `react-native` that allows to animate height natively
* Components
   * `Select` based on `Menu` and `TextInput` 
   * `TextInput` trailing and leading icons
   * Typescript typings for `icon`
   * Ability to extend `Theme` type
   * Imperative `Snackbar` and maybe other like `Dialog`
* Other ideas
  * labels for components
  * issue templates and validation of opened PRs
  * close inactive PRs and add stale bot https://github.com/react-navigation/react-navigation/blob/master/.github/workflows/stale.yml
  * changelog improvements - generate changelog based on the component name from commit message scope
     * fix(Menu): adjust the position of menu
     * validate PR names to follow semantic commit pattern with scope 
     * https://github.com/zeke/semantic-pull-requests
  * Github action for closing stale issues 

