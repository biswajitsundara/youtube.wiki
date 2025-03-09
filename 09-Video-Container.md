## 1. Integrate the API service 
```js
import React, { useEffect } from "react";
import { YOUTUBE_VIDEOS_API } from "../../../util/constants";

function VideoContainer() {
  useEffect(() => {
    getVideos();
  }, []);

  const getVideos = async () => {
    const response = await fetch(YOUTUBE_VIDEOS_API);
    const data = await response.json();
    console.log(data);
  };
  return (
    <div>
      <p>Video container</p>
    </div>
  );
}

export default VideoContainer;
```

## 2. Add the state & create video card
```js
// create VideoCard
import React from "react";

function VideoCard(info) {
  console.log(info);
  return <div></div>;
}

export default VideoCard;
```
* Add state to the VideoContainer & add VideoCard
```js
import React, { useEffect, useState } from "react";
import { YOUTUBE_VIDEOS_API } from "../../../../util/constants";
import VideoCard from "./VideoCard";

function VideoContainer() {
  const [videos, setVideos] = useState([]);
  useEffect(() => {
    getVideos();
  }, []);

  const getVideos = async () => {
    const response = await fetch(YOUTUBE_VIDEOS_API);
    const data = await response.json();
    setVideos(data.items)
  };
  return (
    <div>
      <VideoCard info={videos[0]}/>
    </div>
  );
}


export default VideoContainer;
```