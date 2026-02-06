
# Error Object

*This model accepts additional fields of type Object.*

## Structure

`ErrorObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `Float` | Required | This is the same as the HTTP status of the response. |
| `message` | `String` | Required | A short description of the error. |
| `errors` | [`Array[ErrorDetail]`](../../doc/models/error-detail.md) | Required | A list of errors which occurred. Each error contains an identifier for the type of error and a short description. |
| `status` | `String` | Optional | A status code that indicates the error type. |
| `details` | [`Array[ErrorDetail]`](../../doc/models/error-detail.md) | Optional | Additional details about the error. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": 250.76,
  "message": "message8",
  "errors": [
    {
      "message": "API key not valid. Please pass a valid API key.",
      "domain": "global",
      "reason": "badRequest",
      "@type": "@type2",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "status": "status0",
  "details": [
    {
      "@type": "@type2",
      "message": "message0",
      "reason": "reason6",
      "domain": "domain6",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "@type": "@type2",
      "message": "message0",
      "reason": "reason6",
      "domain": "domain6",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

