
# Nearest Roads Error

*This model accepts additional fields of type Object.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `Float` | Required | This is the same as the HTTP status of the response. |
| `message` | `String` | Required | A short description of the error. |
| `status` | `String` | Required | An error such as `INVALID_ARGUMENT`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": 229.44,
  "message": "message6",
  "status": "status2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

