
# Directions Transit Line

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agencies` | [`Array[DirectionsTransitAgency]`](../../doc/models/directions-transit-agency.md) | Required | The transit agency (or agencies) that operates this transit line. |
| `color` | `String` | Optional | The color commonly used in signage for this line. |
| `name` | `String` | Required | The full name of this transit line, e.g. "8 Avenue Local". |
| `short_name` | `String` | Optional | The short name of this transit line. This will normally be a line number, such as "M7" or "355". |
| `text_color` | `String` | Optional | The color commonly used in signage for this line. |
| `url` | `String` | Optional | Contains the URL for this transit line as provided by the transit agency. |
| `icon` | `String` | Optional | Contains the URL for the icon associated with this line. |
| `vehicle` | [`DirectionsTransitVehicle`](../../doc/models/directions-transit-vehicle.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "agencies": [
    {
      "name": "name8",
      "phone": "phone2",
      "url": "url2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "color": "#ce8e00",
  "name": "name0",
  "text_color": "#121212",
  "short_name": "short_name8",
  "url": "url4",
  "icon": "icon2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

