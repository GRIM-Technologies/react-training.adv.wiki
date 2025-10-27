## Task #1

After an API call to fetch `photos` is completed, we try to render the entire response. Each item in the response contains a URL to an image. If we try to render all of those at the same time, the browser will either freeze or stall for some time, whether the image exists or not.

In this situation, we may benefit from the !<img>! attributes own HTML API to ensure that only image sources that are in the vicinity of the viewport are actually fetched.

- https://www.w3schools.com/tags/tag_img.asp

## Task #2

