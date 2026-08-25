# Device Applications Overview

Use [`DeviceAppsAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/bac8b84658dfd9f7) to manage applications already supported by the connected device.

## What You Can Do

- Read `deviceApps`, an optional array of `NSNumber` values wrapping [`DeviceApp`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/8de91f47456d8b07) raw values.
- Start or stop one device application.
- Stop all running applications and return to the device home screen.
- Query the current foreground application.

The API does not install, uninstall, update, configure permissions, or return app icons and versions. Display metadata such as localized names and icons belongs to the host app.

## Available Guides

> Browse the generated Wiki navigation for the pages in this section.
