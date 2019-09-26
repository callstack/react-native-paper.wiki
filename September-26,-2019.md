## Attendees

* [ferrannp](https://github.com/ferrannp)
* [trancever](https://github.com/trancever)
* [pan-pawel](https://github.com/pan-pawel)

## Overview

* For DarkTheme, we should not use DarkTheme.colors.surface but pass surface prop
* In Theme we can have `useSurfaceOverlay: true`
* Right now `Button` is using `primary` color instead of `accent` like in v2. We need to check if this is ok or not (specially Dark Theme)