
# Snap to Roads Response

*This model accepts additional fields of type Object.*

## Structure

`SnapToRoadsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `snapped_points` | [`Array[SnappedPoint]`](../../doc/models/snapped-point.md) | Optional | An array of snapped points. |
| `warning_message` | `String` | Optional | A string containing a user-visible warning. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "snappedPoints": [
    {
      "location": {
        "latitude": 194.62,
        "longitude": 59.18,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "originalIndex": 33.24,
      "placeId": "placeId0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "warningMessage": "warningMessage8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

