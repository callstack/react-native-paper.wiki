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
### Other minor changes

* export `useTheme` hook
* new dark theme colors

## New Components

### `ToggleButton.Row`

## Component level changes

### `Appbar`
**Bug Fixes:**
* do not pass any additional props to custom children components

### `AppHeader`
**Bug Fixes:**
* add elevation to wrapper style on Android

### `AvatarText`
**Features:**
* add `labelStyle` prop

### `Banner`
** BREAKING CHANGE**
* change prop `image` to `icon`

**Features:**
* add `contentStyle` prop


### `BottomNavigation`
**Bug Fixes:**
* use `active` instead of `text` for ripple color 

### `Button`
**Bug Fixes:**
* use own `ActivityIndicator`
* do not apply elevation on outlined button

**Features:**
* add labelStyle prop

### `Card`
**Bug Fixes:**
* fix Card flow type

### `Card.Title`
**Features:**
* `leftStyle` and `rightStyle`

### `Chip`
**Bug Fixes:**
* update `close` icon to `material community icons` 
* types correction

**Features:**
* `onLongPress` handler
* `textStyle` prop

### `CrossFadeIcon`
**Features:**
* aad scale property to control cross fade icon animation time

### `DrawerSection`
**Bug Fixes:**
* fix bug with applying backgroundColor

### `FAB`
**Bug Fixes:**
* always display activity indicator if loading property is set to true

**Features:**
* support loading indicator for FAB

### `FAB.Group`
**Bug Fixes:**
* remove StatusBar from FAB Group
* icon type in `actions`

### `HelperText`
**Features:**
* add `testID`prop

### `IconButton`
**Bug Fixes:**
* Scaling button by 1.5

### `List.Accordion`
**Features:**
* (title|description)numberOfLines prop
* add titleStyle and descriptionStyle props

### `List.Item`
**Bug Fixes:**
* properly render `description` prop
* icon spacing

**Features:**
* add (title|description)numberOfLines prop
* add `titleStyle` and `descriptionStyle` props

### `Menu`
**Bug Fixes:**
* add animation scale from `theme` to animations in Menu.
* disable menu interaction while hiding
* reduce menu open delay
* dismiss menu on window layout change
* properly handle back button press in menu
* fix the alignment issue

**Features:**
* add `contentStyle` prop
* make the menu keyboard-accessible on web

### `Modal`
**Bug Fixes:**
* wrap modal children in `SafeAreaView`
* disable interaction when fading out modal

**Features:**
* contentContainerStyle prop

### `ProgressBar`
**Bug Fixes:**
* only start/stop progressBar animation if visible prop changes

### `RadioGroup`
**Bug Fixes:**
* fix animation

### `Searchbar`
**Features:**
* inputStyle prop
* custom icon for clear button

### `Surface`
**Bug Fixes:**
* consistent elevation behavior across platforms

### `TextInput`
**Bug Fixes:**
* adjustsFontSizeToFit does not exist on TextInput
* disappearing placeholder on web
* typescript error when setting ref
* pass flattened styles to adjustPadding
* use theme font in TextInputFlat
* fix `editable` and `disable` props behavior

**Features:**
* fontWeight prop
* add ability to change `fontSize` and `height`
* add `padding` prop
* allow to make inputs uncontrolled with defaultValue

### `Typography`
**Bug Fixes:**
* add letter-spacing that follows guidelines






































