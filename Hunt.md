The hunt, or search, function is the main feature of _JJARQK_ Hunt, allowing users to search the database of restaurants.
## Usage
The hunt function is accessed at `/search` and accepts three parameters.
```
/search?addr=[address or coordinates]&dist=[radius to search, in miles]&tags=[tags]
```
* addr: The location to search. This is passed directly to the Google Maps Geocoding API, so many different formats are accepted.
* dist: The radius to search around addr, in miles.
* tags: The tags to search. This should be formatted as a comma separated list.
This returns a HTML file to be viewed by users. <br>
For API use, a JSON file can be returned containing hunt results using `/data/search`.
```
/data/search?addr=[address or coordinates]&dist=[radius to search, in miles]&tags=[tags]
```
The parameters are the same as in the regular search function. <br>
Here is an example of a JSON result.
```json
{
  "resultsFound": 1,
  "lat": 53.3511781,
  "long": -6.260969,
  "addr": "O'Connell Street Upper, North City, Dublin, Ireland",
  "maxDist": 5000,
  "tags": ["american", "burgers"]
  "results": [
    {
      "_id": {
        "$oid": "662c46a4ef384f2b3877d446"
      },
      "name": "The Spire",
      "address": "Dublin",
      "location": {
        "type": "Point",
        "coordinates": [
          -6.260251824915252,
          53.34981854814901
        ]
      },
      "tags": [
        "american",
        "burgers"
      ],
      "desc": "A modern New American burger joint. Has a cool metal pole",
      "website": "https://jjarqk.com"
    }
  ]
}
```