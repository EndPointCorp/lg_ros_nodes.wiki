## Overview

This document defines structure of USCS messages that are the cannonical protocol of state representation in Liquid Galaxy ROS software.

ROS is a pub-sub network that consists of ROS nodes that are talking to each other on ROS topics. While ROS network graph can be huge and complicated, there are some certain topics that should be considered more important by developers that want to develop Liquid Galaxy experiences. The most important topic that is used for publishing messages defining comprehensive state of all experiences loaded on an LG system is `/director/scene`. Type of these messages is [interactivespaces_msgs](https://github.com/EndPointCorp/lg_ros_nodes/tree/master/interactivespaces_msgs)

## API

All messages have following structure and below attributes are static (e.g. they must be present in all interactivespaces messages):

```json
{
  "description": "human readable description of the message",
  "duration": 0,
  "name": "human identifier of the message",
  "resource_uri": "/uri/of/the/message/without/host/part",
  "slug": "short_identifier_of_message",
  "windows": [
    {
      "activity": "browser",
      "activity_config": {
      },
      "assets": [
        "url or path that should be loaded into the activity"
      ],
      "height": 2160,
      "presentation_viewport": "wall",
      "width": 3840,
      "x_coord": 0,
      "y_coord": 0
    },
    {},
    {},
  ]
}
```

### Key concepts:

- each `experience` or `scene` can be comprehensively defined by USCS message and set on the system by emitting it on `/director/scene` topic
- each experience consists of `windows` that have `assets` loaded into them
- each `asset` is a URL or path to content that should be loaded into activity - e.g. URL "loaded" into browser
- each `window` has an `activity` attribute that tells which application pool should show the window (e.g. show the browser on the screen or launch mplayer)
- each `window` has geometry defined by `height`, `width`, `x_coord` which is an `x` offset from point `0x0` relative to `viewport` as well as `y_coord` which is an `y` offset relative to point `0x0` of the viewport
- each `window` has a `presentation_viewport` which is a portion of Xorg virtual desktop - coordinates are always expressed relative to viewport
- `presentation_viewport` or `viewport` is a portion of Xorg desktop defined by `width`x`height`+`x_offset`+`y_offset`

For example, the `osm1 center two browsers` scene (two browsers on the `center` viewport) in [this movie](https://www.youtube.com/watch?v=JXv9C2EuT8o) is defined by following `USCS` message

```
type: json
message: {
  "description": "pweigbwijofbe",
  "duration": 300,
  "name": "osm1 center two browsers",
  "resource_uri": "/director_api/scene/47a98f4a-96c8-4d7c-9f51-cc388ba40ce4__osm1-center-two-browsers/",
  "slug": "47a98f4a-96c8-4d7c-9f51-cc388ba40ce4__osm1-center-two-browsers",
  "windows": [
    {
      "activity": "browser",
      "activity_config": {},
      "assets": [
        "http://osm.me/window_redy_ros_callback/?timeout=2&rosbridge_secure=0&rosbridge_host=localhost&rosbridge_port=9090&color=red"
      ],
      "height": 463,
      "presentation_viewport": "center",
      "width": 872,
      "x_coord": 93,
      "y_coord": 1091
    },
    {
      "activity": "browser",
      "activity_config": {},
      "assets": [
        "http://osm.me/window_redy_ros_callback/?timeout=2&rosbridge_secure=0&rosbridge_host=localhost&rosbridge_port=9090&color=blue"
      ],
      "height": 863,
      "presentation_viewport": "center",
      "width": 888,
      "x_coord": 83,
      "y_coord": 106
    }
  ]
}

```
