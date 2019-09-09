<h1 align="center">**WIP**</h1> 

# Changes introduced in `react-native-paper` in `3.0` version

## Library level changes

### The library was migrated from `Flow` to `TypeScript`
From a user perspective, not much has changed. In general, typings are improved, they are more specific.
### Migration from `MaterialIcons` to `MaterialCommunityIcons`
Due to that change, there are a lot more icons to use, but the names of the icons can be different between packages.
I.e `more-vert` icon will be `dots-vertical`
### Possibility to use custom `Icon` component
The library is using `MaterialCommunityIcons` by default, but it is possible to specify a custom `Icon` component.
To use custom icon component setup properly the `PaperProvider`

```js
import AwesomeIcon from 'react-native-vector-icons/FontAwesome';
// ...

      <PaperProvider
        settings={{
          icon: props => <AwesomeIcon {...props} />,
        }}
      >
        // ...
      </PaperProvider>
``` 
### Other minior changes

* export `useTheme` hook
* new dark theme colors

## New Components

### `ToggleButton.Row`

## Component level changes

### `Menu`
Bug Fixes
* add animation scale from `theme` to animations in Menu.
* disable menu interaction while hiding
* reduce menu open delay
* dismiss menu on window layout change
Features
* add `contentStyle` prop

### `Typography`
Bug Fixes
* add letter-spacing that follows guidelines

### `AvatarText`
Features
* add `labelStyle` prop

### `AppHeader`
Bug Fixes
* add elevation to wrapper style on Android

### `Appbar`
Bug Fixes
* do not pass any additional props to custom children components

### `Button`
Features
* add labelStyle prop

### `FAB`
Bug Fixes
* always display activity indicator if loading property is set to true

### `HelperText`
Features
* add `testID`prop

### `TextInput`
Bug Fixes
* adjustsFontSizeToFit does not exist on TextInput
* fix dissapearing placeholder on web
* fix typescript error when setting ref
Features
* fontWeight prop

### `Surface`
Bug Fixes
* consistent elevation bahaviour across platforms

### `IconButton`
Bug Fixes
* Scaling button by 1.5

### `List.Item`
Features
* add (title|description)numberOfLines prop
Bug Fixes
* properly render `description` prop

### `List.Accordion`
Features
* (title|description)numberOfLines prop

### `Modal`
Bug Fixes
* wrap modal children in `SafeAreaView`
* disable interaction when fading out modal
Features
* contentContainerStyle prop

### `Banner`
Features
* add `contentStyle` prop

### `Chip`
Bug Fixes
* update `close` icon to `material community icons` 
* types correction
Features
* `onLongPress` handler

### `ProgressBar`
Bug Fixes
* only start/stop progressBar animation if visible prop changes

### `Searchbar`
Features
* inputStyle prop

### `Card`
Bug Fixes
* fix Card flow type

### Other