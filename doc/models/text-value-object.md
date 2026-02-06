
# Text Value Object

An object containing a numeric value and its formatted text representation.

*This model accepts additional fields of type Object.*

## Structure

`TextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | String value. |
| `value` | `Float` | Required | Numeric value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "text": "text6",
  "value": 40.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

