## Aeronautics
### Analog transmission
#### getOverrideGearRatio
```lua
function getOverrideGearRatio() -> number
```
Returns:
- gear_ratio(number), range: [0, 1], -1 when gear ratio is not overridden

#### setOverrideGearRatio

```lua
function setOverrideGearRatio(ratio)
```

Arguments:
- ratio(number), negative value will disable override feature, value greater than 1 will make the block oversaturated.