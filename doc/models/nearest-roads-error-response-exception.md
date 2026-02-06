
# Nearest Roads Error Response Exception

*This model accepts additional fields of type Object.*

## Structure

`NearestRoadsErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`NearestRoadsError`](../../doc/models/nearest-roads-error.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "error": {
    "code": 238.32,
    "message": "message4",
    "status": "status6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

