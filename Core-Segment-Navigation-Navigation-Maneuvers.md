# Navigation Maneuvers

Use [`NavigationManeuver`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/4f54d396849daf65) to identify the current route instruction in `NavigationInfoModel.maneuver`. Map the instruction supplied by your navigation provider to the matching enum case, then pass its raw value in the navigation snapshot.

The icons below illustrate maneuver semantics for application mapping. They do not prescribe the artwork rendered by a connected device.

## Maneuver Reference

> The interactive navigation maneuver reference is available in the [full documentation](https://docs-aibuds.github.io/docs/core/segment-navigation/navigation-maneuvers).

To include a maneuver in a device update, see [Send Navigation Information](Core-Segment-Navigation-Navigation#usage-examples).
