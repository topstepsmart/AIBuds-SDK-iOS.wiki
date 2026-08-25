# Turn-by-Turn Navigation Overview

Use [`TurnByTurnNavigationAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/8bd11e754ecaca8a) to send the current navigation step to the device as a [`NavigationInfoModel`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/f47626e9e1d4f332).

The host app remains responsible for GPS, route calculation, rerouting, and deciding when to publish updates. The SDK sends a navigation snapshot containing maneuver, instruction, road, distance, time, transport mode, map provider, and optional alert information.

The current public API does not upload route segments or expose start, stop, current-segment, or active-state methods. “Segment Navigation” is the existing documentation category name; the SDK capability is named Turn-by-Turn Navigation.

## Available Guides

> Browse the generated Wiki navigation for the pages in this section.
