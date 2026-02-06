
# Place

Attributes describing a place. Not all attributes will be available for all place types.

*This model accepts additional fields of type Object.*

## Structure

`Place`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_components` | [`Array[AddressComponent]`](../../doc/models/address-component.md) | Optional | An array containing the separate components applicable to this address. |
| `adr_address` | `String` | Optional | A representation of the place's address in the [adr microformat](http://microformats.org/wiki/adr). |
| `business_status` | [`BusinessStatus`](../../doc/models/business-status.md) | Optional | Indicates the operational status of the place, if it is a business. If no data exists, `business_status` is not returned. |
| `curbside_pickup` | `TrueClass \| FalseClass` | Optional | Specifies if the business supports curbside pickup. |
| `current_opening_hours` | [`PlaceOpeningHours`](../../doc/models/place-opening-hours.md) | Optional | An object describing the opening hours of a place. |
| `delivery` | `TrueClass \| FalseClass` | Optional | Specifies if the business supports delivery. |
| `dine_in` | `TrueClass \| FalseClass` | Optional | Specifies if the business supports indoor or outdoor seating options. |
| `editorial_summary` | [`PlaceEditorialSummary`](../../doc/models/place-editorial-summary.md) | Optional | Contains a summary of the place. A summary is comprised of a textual overview, and also includes the language code for these if applicable. Summary text must be presented as-is and can not be modified or altered. |
| `formatted_address` | `String` | Optional | A string containing the human-readable address of this place.<br><br>Often this address is equivalent to the postal address. Note that some countries, such as the United Kingdom, do not allow distribution of true postal addresses due to licensing restrictions.<br><br>The formatted address is logically composed of one or more address components. For example, the address "111 8th Avenue, New York, NY" consists of the following components: "111" (the street number), "8th Avenue" (the route), "New York" (the city) and "NY" (the US state).<br><br>Do not parse the formatted address programmatically. Instead you should use the individual address components, which the API response includes in addition to the formatted address field. |
| `formatted_phone_number` | `String` | Optional | Contains the place's phone number in its [local format](http://en.wikipedia.org/wiki/Local_conventions_for_writing_telephone_numbers). |
| `geometry` | [`Geometry`](../../doc/models/geometry.md) | Optional | An object describing the location. |
| `icon` | `String` | Optional | Contains the URL of a suggested icon which may be displayed to the user when indicating this result on a map. |
| `icon_background_color` | `String` | Optional | Contains the default HEX color code for the place's category. |
| `icon_mask_base_uri` | `String` | Optional | Contains the URL of a recommended icon, minus the `.svg` or `.png` file type extension. |
| `international_phone_number` | `String` | Optional | Contains the place's phone number in international format. International format includes the country code, and is prefixed with the plus, +, sign. For example, the international_phone_number for Google's Sydney, Australia office is `+61 2 9374 4000`. |
| `name` | `String` | Optional | Contains the human-readable name for the returned result. For `establishment` results, this is usually the canonicalized business name. |
| `opening_hours` | [`PlaceOpeningHours`](../../doc/models/place-opening-hours.md) | Optional | An object describing the opening hours of a place. |
| `permanently_closed` | `TrueClass \| FalseClass` | Optional | Use `business_status` to get the operational status of businesses. |
| `photos` | [`Array[PlacePhoto]`](../../doc/models/place-photo.md) | Optional | An array of photo objects, each containing a reference to an image. A request may return up to ten photos. More information about place photos and how you can use the images in your application can be found in the [Place Photos](https://developers.google.com/maps/documentation/places/web-service/photos) documentation. |
| `place_id` | `String` | Optional | A textual identifier that uniquely identifies a place. To retrieve information about the place, pass this identifier in the `place_id` field of a Places API request. For more information about place IDs, see the [place ID overview](https://developers.google.com/maps/documentation/places/web-service/place-id). |
| `plus_code` | [`PlusCode`](../../doc/models/plus-code.md) | Optional | An encoded location reference, derived from latitude and longitude coordinates, that represents an area, 1/8000th of a degree by 1/8000th of a degree (about 14m x 14m at the equator) or smaller. Plus codes can be used as a replacement for street addresses in places where they do not exist (where buildings are not numbered or streets are not named).<br><br>Site describing Plus Codes.: [https://plus.codes/](https://plus.codes/)<br><br>Site describing Plus Codes.: [https://plus.codes/](https://plus.codes/) |
| `price_level` | `Float` | Optional | The price level of the place, on a scale of 0 to 4. The exact amount indicated by a specific value will vary from region to region. Price levels are interpreted as follows:<br><br>- 0 Free<br>- 1 Inexpensive<br>- 2 Moderate<br>- 3 Expensive<br>- 4 Very Expensive |
| `rating` | `Float` | Optional | Contains the place's rating, from 1.0 to 5.0, based on aggregated user reviews. |
| `reference` | `String` | Optional | - |
| `reservable` | `TrueClass \| FalseClass` | Optional | Specifies if the place supports reservations. |
| `reviews` | [`Array[PlaceReview]`](../../doc/models/place-review.md) | Optional | A JSON array of up to five reviews. By default, the reviews are sorted in order of relevance. Use the `reviews_sort` request parameter to control sorting.<br><br>- For `most_relevant` (default), reviews are sorted by relevance; the service will bias the results to return reviews originally written in the preferred language.<br>- For `newest`, reviews are sorted in chronological order; the preferred language does not affect the sort order.<br>  Google recommends indicating to users whether results are ordered by `most_relevant` or `newest`. |
| `serves_beer` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves beer. |
| `serves_breakfast` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves breakfast. |
| `serves_brunch` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves brunch. |
| `serves_dinner` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves dinner. |
| `serves_lunch` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves lunch. |
| `serves_vegetarian_food` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves vegetarian food. |
| `serves_wine` | `TrueClass \| FalseClass` | Optional | Specifies if the place serves wine. |
| `scope` | `String` | Optional | - |
| `secondary_opening_hours` | [`Array[PlaceOpeningHours]`](../../doc/models/place-opening-hours.md) | Optional | Contains an array of entries for the next seven days including information about secondary hours of a business. Secondary hours are different from a business's main hours. For example, a restaurant can specify drive through hours or delivery hours as its secondary hours. This field populates the `type` subfield, which draws from a predefined list of opening hours types (such as `DRIVE_THROUGH`, `PICKUP`, or `TAKEOUT`) based on the types of the place. This field includes the `special_days` subfield of all hours, set for dates that have exceptional hours. |
| `takeout` | `TrueClass \| FalseClass` | Optional | Specifies if the business supports takeout. |
| `types` | `Array[String]` | Optional | Contains an array of feature types describing the given result. See the list of [supported types](https://developers.google.com/maps/documentation/places/web-service/supported_types#table2). |
| `url` | `String` | Optional | Contains the URL of the official Google page for this place. This will be the Google-owned page that contains the best available information about the place. Applications must link to or embed this page on any screen that shows detailed results about the place to the user. |
| `user_ratings_total` | `Float` | Optional | The total number of reviews, with or without text, for this place. |
| `utc_offset` | `Float` | Optional | Contains the number of minutes this place’s current timezone is offset from UTC. For example, for places in Sydney, Australia during daylight saving time this would be 660 (+11 hours from UTC), and for places in California outside of daylight saving time this would be -480 (-8 hours from UTC). |
| `vicinity` | `String` | Optional | For establishment (`types:["establishment", ...])` results only, the `vicinity` field contains a simplified address for the place, including the street name, street number, and locality, but not the province/state, postal code, or country.<br><br>For all other results, the `vicinity` field contains the name of the narrowest political (`types:["political", ...]`) feature that is present in the address of the result.<br><br>This content is meant to be read as-is. Do not programmatically parse the formatted address. |
| `website` | `String` | Optional | The authoritative website for this place, such as a business' homepage. |
| `wheelchair_accessible_entrance` | `TrueClass \| FalseClass` | Optional | Specifies if the place has an entrance that is wheelchair-accessible. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "adr_address": "<span class=\"street-address\">48 Pirrama Rd</span>, <span class=\"locality\">Pyrmont</span> <span class=\"region\">NSW</span> <span class=\"postal-code\">2009</span>, <span class=\"country-name\">Australia</span>",
  "formatted_address": "48 Pirrama Rd, Pyrmont NSW 2009, Australia",
  "formatted_phone_number": "(02) 9374 4000",
  "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/generic_business-71.png",
  "international_phone_number": "+61 2 9374 4000",
  "name": "Google Workplace 6",
  "place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
  "rating": 4.1,
  "types": [
    "point_of_interest",
    "establishment"
  ],
  "url": "https://maps.google.com/?cid=10281119596374313554",
  "user_ratings_total": 931,
  "utc_offset": 600,
  "vicinity": "48 Pirrama Road, Pyrmont",
  "website": "http://google.com",
  "address_components": [
    {
      "long_name": "long_name4",
      "short_name": "short_name0",
      "types": [
        "types7",
        "types8"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "long_name": "long_name4",
      "short_name": "short_name0",
      "types": [
        "types7",
        "types8"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "business_status": "OPERATIONAL",
  "curbside_pickup": false,
  "current_opening_hours": {
    "open_now": false,
    "periods": [
      {
        "open": {
          "date": "date8",
          "day": 0.52,
          "time": "time4",
          "truncated": false,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "close": {
          "date": "date4",
          "day": 26.5,
          "time": "time8",
          "truncated": false,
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
    ],
    "special_days": [
      {
        "date": "date4",
        "exceptional_hours": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "date": "date4",
        "exceptional_hours": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "type": "type0",
    "weekday_text": [
      "weekday_text5",
      "weekday_text6",
      "weekday_text7"
    ],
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

