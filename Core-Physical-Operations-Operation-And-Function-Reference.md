# Operations and Functions

[`DeviceOperation`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/920eb99b96eb77c4) identifies an input reported by the device. [`DeviceFunction`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/838d7a1c5f851bea) identifies the behavior assigned to that input.

The symbols below describe logical controls. The illustrations are intentionally abstract and do not prescribe device shape, control placement, or a product-specific gesture layout.

> The interactive physical operation reference is available in the [full documentation](https://docs-aibuds.github.io/docs/core/physical-operations/operation-and-function-reference).

## Use the Device Mapping

`physicalOperationsMapping` remains the source of truth for a connected device. Present only operations reported by that mapping, and treat an assignment as supported only after the device accepts it.
