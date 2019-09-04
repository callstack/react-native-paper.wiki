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

## Component level changes

### `Menu`
Bug Fixes
* add animation scale from `theme` to animations in Menu.
* disable menu interaction while hiding
Features
* add `contentStyle` prop
### `Typography`
Bug Fixes
* add letter-spacing that follows guidelines
### `AvatarText`
Features
* add `labelStyle` prop
### `HelperText`
Features
* add `testID`prop
### `TextInput`
Bug Fixes
* adjustsFontSizeToFit does not exist on TextInput
Features
* 
Surface
Bug Fixes
* consistent elevation bahaviour across platforms
### Other