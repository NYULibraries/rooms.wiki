## Version 1

The Rooms version 1 API provides basic querying of rooms and reservations.

API Base URL: `https://rooms.library.nyu.edu/api/v1/rooms`

### Available Parameters

#### Pretty

- `pretty` - Add this parameter key to pretty-print the JSON
- **Default: false**

#### Rows

- `rows={NUM}` - Limit number of results
- **Default: 10**

#### Search

Find a room based on exact `id` or `title` search

- `id={NUM}` - Use this to find a known room by id
- `title={STRING}` - Use this to find a known room by title

#### Include Reservations

- `include_reservations=true` - Include an array of reservations with start and end times
- **Default: false**

#### Sorting

- `sort={STRING}` - Sort the list of rooms by any of the following fields:
  - `id`
  - `title`
  - `description` - Description of amenities
  - `type_of_room` - Description of room purpose, i.e. 'Grad Collaborative'
  - `size_of_room` - String representation of size of room, i.e. '6 people', '1-2 people'
  - `sort_size_of_room` - Integer representation of maximum room capacity
  - `sort_order` - Forced display order of rooms
  - `opens_at` - 12-hour string representation of opening time
  - `closes_at` - 12-hour string representation of closing time
- **Default: `sort_order`**

- `sort_dir` - Either `ASC` or `DESC`
- **Default: `ASC`**

### Response

*Format:* JSON

#### Room

|Field|Description|
|:---------|----------:|
|id|Internal unique identifier for a room|
|sort_order|Forced display order for rooms|
|title|Name of room|
|description|Description of room and amenities|
|type_of_room|String description of room use|
|size_of_room|String description of room size|
|image_link|Link to a classroom image|
|hours|JSON hash of starting and closing times|
|sort_size_of_room|Numerical representation of maximum capacity|
|opens_at|String representation of opening time|
|closes_at|String representation of closing time|
|room_group|JSON hash containing the title of the group this room belongs to|

#### Hours
|Field|Description|
|:---------|----------:|
|hours_start|Contains 12-hour, minute and am/pm values|
|hours_end|Contains 12-hour, minute and am/pm values|

#### Reservations
|Field|Description|
|:---------|----------:|
|start_dt|Datetime of start of reservation|
|end_dt|Datetime of end of reservation|

### Examples

*GET one room's details:*

```
GET: https://rooms.library.nyu.edu/api/v1/rooms?pretty&rows=1

[
  {
    "id": 2,
    "sort_order": 1,
    "title": "Bobst LL1-09A",
    "description": "Bobst -- Lower Level 1, Northwest\r\n-White boards\r\n-LCD screen\r\n-Audio/video connection \r\n-Large table(s)\r\n-Power and wifi\r\n",
    "type_of_room": "Grad Collaborative",
    "size_of_room": "6 people",
    "image_link": "http://farm3.static.flickr.com/2730/4158767970_5f2e3a1449_m.jpg",
    "hours": {
      "hours_start": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      },
      "hours_end": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      }
    },
    "sort_size_of_room": 6,
    "opens_at": " 1:00",
    "closes_at": " 1:00",
    "room_group": {
      "title": "NY Graduate"
    }
  }
]
```

*GET one room with reservations time slots:*

```
[
  {
    "id": 2,
    "sort_order": 1,
    "title": "Bobst LL1-09A",
    "description": "Bobst -- Lower Level 1, Northwest\r\n-White boards\r\n-LCD screen\r\n-Audio/video connection \r\n-Large table(s)\r\n-Power and wifi\r\n",
    "type_of_room": "Grad Collaborative",
    "size_of_room": "6 people",
    "image_link": "http://farm3.static.flickr.com/2730/4158767970_5f2e3a1449_m.jpg",
    "hours": {
      "hours_start": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      },
      "hours_end": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      }
    },
    "sort_size_of_room": 6,
    "opens_at": " 1:00",
    "closes_at": " 1:00",
    "current_reservations": [
      {
        "start_dt": "2015-04-09 14:00:00 -0400",
        "end_dt": "2015-04-09 15:00:00 -0400"
      },
      {
        "start_dt": "2015-04-09 15:00:00 -0400",
        "end_dt": "2015-04-09 17:00:00 -0400"
      },
      {
        "start_dt": "2015-04-09 17:00:00 -0400",
        "end_dt": "2015-04-09 18:30:00 -0400"
      }
    ]
  }
]
```

### Errors

If any of the parameters are invalid you will get the following response:

```
{
  "error": "Invalid arguments"
}
```
