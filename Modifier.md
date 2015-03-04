There are modifiers defined in the device configuration that modify the resulting
walk values dynamically. Though you can create your own modifier by extendig the `com.oneandone.snmpman.configuration.modifier.VariableModifier` class, we will list the default available modifiers here.

## Counter32Modifier
Modifies `Counter32` values.

Name | Default | Description
--- | --- | ---
`minimum` | 0 | The minimum number that can be returned. Might not be less than zero.
`maximum` | 4294967295 | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | 0 | The minimal number by which this variable should be incremented. This value might not be less than zero.
`maximumStep` | 1 | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might not be less than zero.

## Counter64Modifier
Modifies `Counter64` values.

Name | Default | Description
--- | --- | ---
`minimum` | 0 | The minimum number that can be returned. Might not be less than zero.
`maximum` | 9223372036854775807 | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | 0 | The minimal number by which this variable should be incremented. This value might not be less than zero.
`maximumStep` | 1 | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might not be less than zero.

## GaugeModifier
Modifies `Gauge32` values.

Name | Default | Description
--- | --- | ---
`minimum` | 0 | The minimum number that can be returned. Might not be less than zero.
`maximum` | 4294967295 | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | 0 | The minimal number by which this variable should be incremented. This value might be negative.
`maximumStep` | 1 | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might be negative.

## TimeTicksModifier
Modifies `TimeTicks` values. The value will be incremented by the of the life-time of this modifier.

## UnsignedInteger32Modifier
Modifies `INTEGER` values.

Name | Default | Description
--- | --- | ---
`minimum` | –2147483648 | The minimum number that can be returned. Might not be less than zero.
`maximum` | 2147483647 | The maximum number that can be returned. Might not be less than zero.
`minimumStep` | -1 | The minimal number by which this variable should be incremented. This value might be negative.
`maximumStep` | 1 | The maximal number by which this variable should be incremented. The actual value by which this Counter will be incremented will be picked randomly in the range of the minimum and maximum step. This value might be negative.