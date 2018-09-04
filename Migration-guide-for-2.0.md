In React Native Paper 2.0, we redesigned various components to match the updated material design guidelines. We also worked on making existing components more flexible. Some of these changes needed changes in the API because the previous API was too limiting. We have tried to cover the changes in this guide so you can update your code to the new version.

Since there are a lot of changes, we are also working on a [codemod](https://github.com/callstack/react-native-paper-codemod) so these changes can be automated with minimal manual work.

The previous version will still receive bug fixes, so you don't have to upgrade right away. But it won't receive any new features.

So here are the list of breaking changes:

### Various components were renamed and/or grouped under a namespace

- `Toolbar` → `Appbar.Header`
- `ToolbarBackAction` → `Appbar.BackAction`
- `ToolbarContent` → `Appbar.Content`
- `CardActions` → `Card.Actions`
- `CardContent` → `Card.Content`
- `CardCover` → `Card.Cover`
- `DialogActions` → `Dialog.Actions`
- `DialogContent` → `Dialog.Content`
- `DialogScrollArea` → `Dialog.ScrollArea`
- `DialogTitle` → `Dialog.Title`
- `DrawerItem` → `Drawer.Item`
- `DrawerSection` → `Drawer.Section`
- `FABGroup` → `FAB.Group`
- `ListAccordion` → `List.Accordion`
- `ListItem` → `List.Item`
- `ListSection` → `List.Section`
- `RadioButtonGroup` → `RadioButton.Group`
- `Paper` → `Surface`

### `SearchBar` was removed in favour of `Searchbar` ([8c5bc51](https://github.com/callstack/react-native-paper/commit/8c5bc5165bbbb2c6ef2c3295db731f9e491d6a5f))

Update your imports to use `Searchbar` instead of `SearchBar`.

Change this:

```js
import { SearchBar } from 'react-native-paper';
```

To this:

```js
import { Searchbar } from 'react-native-paper';
```

### React elements are no longer supported in the `icon` prop ([65ad2a0](https://github.com/callstack/react-native-paper/commit/8c5bc5165bbbb2c6ef2c3295db731f9e491d6a5f))

If you are passing a React element to the `icon` prop, change it to a function returning an element instead.

Change this:

```js
<Button
  icon={(
    <Image
      source={require('../assets/chameleon.jpg')}
      style={{ width: 16, height: 16 }}
    />
  )}
>
  Press me
</Button>
```

To this:

```js
<Button
  icon={({ size, color }) => (
    <Image
      source={require('../assets/chameleon.jpg')}
      style={{ width: size, height: size, tintColor: color }}
    />
  )}
>
  Press me
</Button>
```

### `Paper` was renamed to `Surface` ([3485402](https://github.com/callstack/react-native-paper/commit/3485402a1f7e9f2954f3bcb02373e0007939407f))

Change this:

```js
import { Paper } from 'react-native-paper';
```

To this:

```js
import { Surface } from 'react-native-paper';
```

### `Button` was redesigned with API changes ([37091c7](https://github.com/callstack/react-native-paper/commit/37091c7616ffa738b700d443f777b50bb9721be4))

The `raised` prop has been removed in favor of a `mode` prop.

If you have `raised={true}` and `primary={true}`, update it to `mode="contained"`.

Change this:

```js
<Button raised primary>Click me</Button>
```

To this:

```js
<Button mode="contained">Click me</Button>
```

If you have `raised={true}` and `primary={false}` (default), update it to `mode="outlined"`.

Change this:

```js
<Button raised>Click me</Button>
```

To this:

```js
<Button mode="outlined">Click me</Button>
```

The `primary` prop has been removed. The text color and the background color is always primary color in `mode="text"` and `mode="outlined"` respectively. To change this behavior, use the `color` prop to customize the color.

### Default margins from various components has been removed ([9ad9532](https://github.com/callstack/react-native-paper/commit/9ad9532051e6277588f6c782ff33da45f1434682))

Earlier, few of the components included a margin by default and you had to pass a `style` prop to override them, while most other components didn't include a margin. Now the default margin is removed for consistency.

Default margin was removed from the following components:

- `Button`
- `Card`
- `Chip`
- `Searchbar`

If you want to keep previous behavior, you can pass a `style` with `margin: 4` to these components.

### The `dark` prop was dropped in various components ([c3bf6b0](https://github.com/callstack/react-native-paper/commit/c3bf6b09aebb32ae4780920a13edf40da7c3c7ab))

In some components, the `dark` prop used to control whether the icon will be light or dark. Now you need to use the `color` prop instead which is more flexible. By default, the color is determined automatically depending on how dark the background color is.

The prop was removed in the following components:

- `FAB`
- `ToolbarAction` (now `Appbar.Action`)
- `ToolbarBackAction` (now `Appbar.BackAction`)
- `ToolbarContent` (now `Appbar.Content`)

### The `color` prop was removed from `DrawerItem` ([734cd98](https://github.com/callstack/react-native-paper/commit/734cd9892a8e65512dc296cf78219677be940502))

Instead of the `color` prop, you can now customize theme's `primary` and `text` colors to customize drawer item's appearance.

### The duration statics in `Snackbar` were changed ([bc5d967](https://github.com/callstack/react-native-paper/commit/bc5d967772dff02e40d5414692cf389bf9624cd9))

`Snackbar.DURATION_SHORT` (2500ms), `Snackbar.DURATION_LONG` (3500ms) and `Snackbar.DURATION_INDEFINITE` were removed in favor of `Snackbar.DURATION_SHORT` (4000ms), `Snackbar.DURATION_MEDIUM` (7000ms) and `Snackbar.DURATION_LONG` (10000ms). Either migrate to the new values in your code or pass milliseconds directly to keep the old behavior.

Change this:

```js
<Snackbar visible={this.state.visible} duration={Snackbar.DURATION_SHORT}>Hey there</Snackbar>
```

To this:

```js
<Snackbar visible={this.state.visible} duration={2500}>Hey there</Snackbar>
```

### `Toolbar` was split into `Appbar` and `Appbar.Header` ([d9a3d77](https://github.com/callstack/react-native-paper/commit/d9a3d77d3407b3ec399116b8523d416a8c79d5bc))

The difference between `Appbar` and `Appbar.Header` is that `Appbar.Header` applies extra space at the top to compensate for translucent statusbar, while `Appbar` doesn't apply any tweaks.

If you're using `Toolbar`, you can replace it with `Appbar.Header` in your code.

### `Chip` was redesigned with API changes ([1d3276a](https://github.com/callstack/react-native-paper/commit/1d3276a2abc219f542677a1c8f9437b64ea5e8a9))

The `onDelete` prop of the `Chip` component was renamed to `onClose`.

Change this:

```js
<Chip icon="info" onPress={this._handlePress} onDelete={this._handleDelete}>
  Example Chip
</Chip>
```

To this:

```js
<Chip icon="info" onPress={this._handlePress} onClose={this._handleDelete}>
  Example Chip
</Chip>
```

In addition, the following props were added:

- `mode`
- `avatar`
- `selected`
- `disabled`

### `TextInput` was redesigned with API changes ([f1cde8a](https://github.com/callstack/react-native-paper/commit/f1cde8a3fc7277a28ea9d74107075545f6fe5b8a))

The `TextInput` component now includes a `mode` prop which controls the appearance according to material design docs. By default, it's `flat`. If you want the `outline` mode, add the `mode` prop to your inputs.

Change this:

```js
<TextInput
  label="Email"
  value={this.state.text}
  onChangeText={text => this.setState({ text })}
/>
```

To this:

```js
<TextInput
  mode="outline"
  label="Email"
  value={this.state.text}
  onChangeText={text => this.setState({ text })}
/>
```

### Modal-like components are no longer rendered on top of everything else ([1c8cf5c](https://github.com/callstack/react-native-paper/commit/1c8cf5c7328f67dde7b9dd8f9b12b3f6cf500aa8))

Some components such as `Dialog` need to be rendered on top of everything else. Previously, we had an internal component called `Portal` which took care of this. However, it doesn't play well with navigation libraries which keep old screens rendered when you navigate away.

The following components used to use `Portal`:

- `Dialog`
- `FAB.Group`
- `Modal`
- `Snackbar`

We no longer use `Portal` by default so that navigators can provide a better way of rendering content on top of the screen. We also export the `Portal` component now, so if you want to keep the previous behavior, you can wrap your component in `Portal`.

Change this:

```js
<Dialog
  visible={this.state.visible}
  onDismiss={this._hideDialog}>
  ...
</Dialog>
```

To this:

```js
<Portal>
  <Dialog
    visible={this.state.visible}
    onDismiss={this._hideDialog}>
    ...
  </Dialog>
</Portal>
```

### The `checked` prop was removed in favor of a `status` prop in `Checkbox` and `RadioButton` ([3b09171](https://github.com/callstack/react-native-paper/commit/3b09171aff76baddcb86f0c46685a913a4b7946d))

Instead of a `checked` prop, which is `boolean`, `Checkbox` and `RadioButton` now accept a `status` prop to be able to support additional states such as `indeterminate`.

Change this:

```js
<Checkbox
  checked={checked}
  onPress={this._handlePress}
/>
```

To this:

```js
<Checkbox
  status={checked ? 'checked' : 'unchecked'}
  onPress={this._handlePress}
/>
```

### The `icon` and `avatar` props of `List.Item` and `List.Accordion` were replaced with `left` and `right` props ([27c196f](https://github.com/callstack/react-native-paper/commit/27c196fad261167608ccc66abff86b5a1db6077a))

The `icon` and `avatar` props of `List.Item` was limited because it didn't let you render custom components such as switches. It was also confusing because the icon could render on left or right depending on whether `avatar` is specified. The `left` and `right` props make it easier to understand and provide more flexibility regarding what you can render.

If your `List.Item` has only the `icon` prop, change this:

```js
<ListSection.Item icon="event" title="Some title" />
```

To this:

```js
<ListSection.Item
  left={props => <ListSection.Icon {...props} icon="event" />}
  title="Some title"
/>
```

If your `List.Item` has only the `avatar` prop, change this:

```js
<ListSection.Item
  avatar={
    <Image
      source={require('../assets/avatar.png')}
      style={styles.avatar}
    />
  }
  title="Some title"
  description="Some description"
/>
```

To this:

```js
<ListSection.Item
  left={() =>
    <Image
      source={require('../assets/email-icon.png')}
      style={styles.avatar}
    />
  }
  title="Some title"
  description="Some description"
/>
```

If your `List.Item` has both the `icon` and `avatar` props, change this:

```js
<ListSection.Item
  icon="event"
  avatar={
    <Image
      source={require('../assets/avatar.png')}
      style={styles.avatar}
    />
  }
  title="Some title"
  description="Some description"
/>
```

To this:

```js
<ListSection.Item
  left={() =>
    <Image
      source={require('../assets/email-icon.png')}
      style={styles.avatar}
    />
  }
  right={props => <ListSection.Icon {...props} icon="event" />}
  title="Some title"
  description="Some description"
/>
```

## The `*tintColor` props were renamed to just `color` in `BottomNavigation` ([2d7f50c](https://github.com/callstack/react-native-paper/commit/2d7f50ce08732f4d44887421347fe05efc53989e))

The `renderIcon` and `renderLabel` props now receive a `color` property in the arguments instead of `tintColor` for consistency with other components

The `activeTintColor` and `inactiveTintColor` props were renamed to `activeColor` and `inactiveColor` respectively.

Change this:

```js
<BottomNavigation
  navigationState={this.state}
  onIndexChange={this._handleIndexChange}
  renderScene={this._renderScene}
  activeTintColor="#FBF7DB"
  inactiveTintColor="#853D4B"
/>
```

To this:

```js
<BottomNavigation
  navigationState={this.state}
  onIndexChange={this._handleIndexChange}
  renderScene={this._renderScene}
  activeColor="#FBF7DB"
  inactiveColor="#853D4B"
/>
```

---

If this guide is missing something or you spot an error, please [open an issue in the repo](https://github.com/callstack/react-native-paper/issues/new).