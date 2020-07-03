## Changes introduced in `react-native-paper 4.0` version

# Library level changes

The library takes advantage of the React Native 62 improvements, automatically detecting dark/light theme preference, as well as `reduce motion` accessibility settings and adjusts components appearance accordingly. We also extend theme customization ability, allowing you to add your own custom properties to it. 

Version `4.0` comes also with `InputAdornments` for `TextInput`.

All of our Examples have been migrated to React Hooks, as we wanted to reflect the way React Native is currently used.

There's also a ton of improvements in types, accessibility and a lot of bug fixes.

## TextInput adornments

This version comes with support for `TextInput` adornments - `Affix` and `Icon`. Both adornment variants can be placed in two available slots: `right` and `left`, which come as properties for `TextInput`.

```js
import { TextInput } from 'react-native-paper';
// ...
        <TextInput
      // ...
          left={
            <TextInput.Icon
              name="heart"
              color={'#ff0000'}
              onPress={() => {}}
            />
          }
          right={<TextInput.Affix text="/100" />}
        />


```

## Extending the theme

Keeping your own properties in the the theme is now fully supported by our library:

```tsx
import * as React from 'react';
import { DefaultTheme, Provider as PaperProvider } from 'react-native-paper';
import App from './src/App';

const theme = {
  ...DefaultTheme,
  // Specify custom property
  myOwnProperty: true,
  // Specify custom property in nested object
  colors: {
    myOwnColor: '#BADA55',
  }
};

export default function Main() {
  return (
    <PaperProvider theme={theme}>
      <App />
    </PaperProvider>
  );
}
```

### Typescript

By default it won't work well with typescript, but we can take advantage of `global augmentations` and specify the new properties that we added to the theme:

```tsx
import * as React from 'react';
import { DefaultTheme, Provider as PaperProvider } from 'react-native-paper';
import App from './src/App';

declare global {
  namespace ReactNativePaper {
    interface ThemeColors {
      myOwnColor: string;
    }

    interface Theme {
      myOwnProperty: boolean;
    }
  }
}

const theme = {
  ...DefaultTheme,
  // Specify custom property
  myOwnProperty: true,
    // Specify custom property in nested object
  colors: {
    myOwnColor: '#BADA55',
  }
};

export default function Main() {
  return (
    <PaperProvider theme={theme}>
      <App />
    </PaperProvider>
  );
}
```

As you can see, custom properties e.q. `myOwnColor` defined in nested object e.g. `colors` needs to be declared in its own interface. You'll find more information in our [example app](https://github.com/callstack/react-native-paper/blob/master/example/src/index.tsx) where we have it implemented.



## New Components

- `TextInput.Affix`
- `TextInput.Icon`

## Component level changes

### `Snackbar`

Bug fixes:

- add wrapperStyle to Snackbar ([#1865](https://github.com/callstack/react-native-paper/issues/1865)) ([3a00234](https://github.com/callstack/react-native-paper/commit/3a00234))
  
Features:

- create Checkbox.Item component ([2900b04](https://github.com/callstack/react-native-paper/commit/2900b04))

### `Checkbox`

Bug fixes:

- always display checkbox icon in LTR direction ([#1864](https://github.com/callstack/react-native-paper/issues/1864)) ([ac3d8ac](https://github.com/callstack/react-native-paper/commit/ac3d8ac))

### `CardTitle`

Bug fixes:

- card title with 1 line only ([#1809](https://github.com/callstack/react-native-paper/issues/1809)) ([a0b1a3e](https://github.com/callstack/react-native-paper/commit/a0b1a3e))

### `MenuItem`

Bug fixes:

- fix menu item height ([#1847](https://github.com/callstack/react-native-paper/issues/1847)) ([cc14479](https://github.com/callstack/react-native-paper/commit/cc14479))

### `Button`

Bug fixes:

- fix warning thrown on button animation ([#1769](https://github.com/callstack/react-native-paper/issues/1769)) ([4b400d6](https://github.com/callstack/react-native-paper/commit/4b400d6))

### `FABGroup`

Bug fixes:

- prevent FABGroup click when its hidden ([#1845](https://github.com/callstack/react-native-paper/issues/1845)) ([df28d87](https://github.com/callstack/react-native-paper/commit/df28d87))

### `TextInput`

Features:

- add support for affix and icon in textinput ([#1651](https://github.com/callstack/react-native-paper/issues/1651)) ([bc95ae1](https://github.com/callstack/react-native-paper/commit/bc95ae1))
- focus TextInput on icon/affix press ([#1850](https://github.com/callstack/react-native-paper/issues/1850)) ([9e2e7f6](https://github.com/callstack/react-native-paper/commit/9e2e7f6))
- add proper TS type for TextInput style prop ([#1933](https://github.com/callstack/react-native-paper/issues/1933)) ([b367993](https://github.com/callstack/react-native-paper/commit/b367993c25b1f332f613b02ba937fef02aeb54c6))

### `TouchableRipple`

Bug fixes:

- catch empty touches in TouchableRipple on web ([#2029](https://github.com/callstack/react-native-paper/issues/2029)) ([b8d5760](https://github.com/callstack/react-native-paper/commit/b8d5760147a400e797e073c2a501122a4f0d10e0))

### `Appbar.Header`

Bug fixes:

- don't set statusbar style in Appbar.Header ([#1873](https://github.com/callstack/react-native-paper/issues/1873)) ([cebf3da](https://github.com/callstack/react-native-paper/commit/cebf3da))

### `ActivityIndicator`

Bug fixes:

- fix activityindictor crash on android ([#1935](https://github.com/callstack/react-native-paper/issues/1935)) ([e76e589](https://github.com/callstack/react-native-paper/commit/e76e589))

### `Icon`

Bug fixes:

- fix CrossFadeIcon animation when icon passed as a function  ([#1896](https://github.com/callstack/react-native-paper/issues/1896)) ([710d364](https://github.com/callstack/react-native-paper/commit/710d364))

### `Menu`

Bug fixes:

- fix memory leak in Menu hide animation ([#1965](https://github.com/callstack/react-native-paper/issues/1965)) ([49324a0](https://github.com/callstack/react-native-paper/commit/49324a0))

### `MenuExample`

Bug fixes:

- fix menu example ([05504b2](https://github.com/callstack/react-native-paper/commit/05504b2))

### `BottomNavigation`

Bug fixes:

- pass route prop to the touchable ([#1904](https://github.com/callstack/react-native-paper/issues/1904)) ([bf2d7f3](https://github.com/callstack/react-native-paper/commit/bf2d7f3))
- disable tab switching animation by default in bottom navigation ([#2017](https://github.com/callstack/react-native-paper/issues/2017)) ([5636e41](https://github.com/callstack/react-native-paper/commit/5636e41cf378f76122d87ce455c66dc1b3d50ba5))

Features:

- add renderTouchable prop to BottomNavigation ([#1901](https://github.com/callstack/react-native-paper/issues/1901)) ([e11a51a](https://github.com/callstack/react-native-paper/commit/e11a51a))

### `Provider`

Features:

- automatically handle reduce motion device settings ([#1937](https://github.com/callstack/react-native-paper/issues/1937)) ([faf6a53](https://github.com/callstack/react-native-paper/commit/faf6a53))
- handle theme change based on device preferences ([#2016](https://github.com/callstack/react-native-paper/issues/2016)) ([7d4e006](https://github.com/callstack/react-native-paper/commit/7d4e006f71908420a66335802d8218242a15e6d4))

### `RadioButtonItem`

Bug fixes:

- use colors.text for RadioButton.Item label ([#1871](https://github.com/callstack/react-native-paper/issues/1871)) ([132570c](https://github.com/callstack/react-native-paper/commit/132570c))

Features:

- add `disable` prop to RadioButton.Item ([#1900](https://github.com/callstack/react-native-paper/issues/1900)) ([e5b2325](https://github.com/callstack/react-native-paper/commit/e5b2325))
- add color and uncheckedColor prop to RadioButton.Item ([#1892](https://github.com/callstack/react-native-paper/issues/1892)) ([ce7ad22](https://github.com/callstack/react-native-paper/commit/ce7ad22))
- add prop accessibilityLabel to RadioButtonItem ([#1955](https://github.com/callstack/react-native-paper/issues/1955)) ([6ea81db](https://github.com/callstack/react-native-paper/commit/6ea81dbdd0c4be1553e9ebc31d00f76b122bf3bb))

### `ButtonExample`

Bug fixes:

- use same color for button text and icon ([#1894](https://github.com/callstack/react-native-paper/issues/1894)) ([3c8a339](https://github.com/callstack/react-native-paper/commit/3c8a339))

### `Other`

Features:

- add ability to extend theme TS type with custom properties ([#2002](https://github.com/callstack/react-native-paper/issues/2002)) ([0f8644a](https://github.com/callstack/react-native-paper/commit/0f8644aae55c3a9c3487e2ae2ad44d218fb92238))
- add action to check versions of library ([#1947](https://github.com/callstack/react-native-paper/issues/1947)) ([691376b](https://github.com/callstack/react-native-paper/commit/691376b))
- breaking use src as an entry point for react-native ([0830644](https://github.com/callstack/react-native-paper/commit/08306447544f049c563cf998c138ea997ca5aecb))
- enforce import type for the type imports ([#2026](https://github.com/callstack/react-native-paper/issues/2026)) ([f6f79d4](https://github.com/callstack/react-native-paper/commit/f6f79d42974abfff0ec261b80aadab0e22b9a4a4))

Bug fixes:

- fix example app on web ([#2030](https://github.com/callstack/react-native-paper/issues/2030)) ([22f801a](https://github.com/callstack/react-native-paper/commit/22f801aec4c5824b2dee2cf09eeaf94f2fbbbd28))

### `Docs`

Features:

- add info about figma and sketch to the readme ([#1988](https://github.com/callstack/react-native-paper/issues/1988)) ([03572ac](https://github.com/callstack/react-native-paper/commit/03572ac))

### `Accessibility`

Features:

- change acccessibilityStates to accessibilityState ([#1938](https://github.com/callstack/react-native-paper/issues/1938)) ([87fcb50](https://github.com/callstack/react-native-paper/commit/87fcb50))
