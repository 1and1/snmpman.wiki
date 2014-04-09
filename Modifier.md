There are modifiers defined in the device configuration that modify the resulting
walk values dynamically. Though you can create your own modifier by extendig the `com.oneandone.network.snmpman.modifier.VariableModifier` class, we will list the default available modifiers here.

## Counter32Modifier
Modifies `Counter32` values.

Name | Description
--- | ---
`minimum` | The minimum number that can be returned. Might not be less than zero.
`maximum` | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | The minimal number by which this variable should be incremented. This value might not be less than zero.
`maximumStep` | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might not be less than zero.

## Counter64Modifier
Modifies `Counter64` values.

Name | Description
--- | ---
`minimum` | The minimum number that can be returned. Might not be less than zero.
`maximum` | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | The minimal number by which this variable should be incremented. This value might not be less than zero.
`maximumStep` | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might not be less than zero.

## GaugeModifier
Modifies `Gauge32` values.

Name | Description
--- | ---
`minimum` | The minimum number that can be returned. Might not be less than zero.
`maximum` | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | The minimal number by which this variable should be incremented. This value might be negative.
`maximumStep` | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might be negative.

## TimeTicksModifier
Modifies `TimeTicks` values. The value will be incremented by the of the life-time of this modifier.

## UnsignedInteger32Modifier
Modifies `INTEGER` values.

Name | Description
--- | ---
`minimum` | The minimum number that can be returned. Might not be less than zero.
`maximum` | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | The minimal number by which this variable should be incremented. This value might be negative.
`maximumStep` | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might be negative.