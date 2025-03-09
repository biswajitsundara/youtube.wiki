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

## 3. Update the Video Card
```js
import React from "react";

function VideoCard({info}) {
    console.log(info);

  const {snippet, statistics} = info;
  const {channelTitle, title, thumbnails} = snippet;
  return <div className="p-2 m-2 w-72">
    <img src={thumbnails.medium.url} alt="thumbnail" />
    <ul>
        <li className="font-bold py-2">{title}</li>
        <li>{channelTitle}</li>
        <li>{statistics.viewCount} views</li>
    </ul>
  </div>;
}

export default VideoCard;
```

## 4. Update the video container
* Iterate the videos array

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
    setVideos(data.items);
  };

  if(videos.length <=0){
    return null;
  }
  
  return (
    <div className="flex flex-wrap">
      {
        videos.map((videoItem)=>(
            <VideoCard info={videoItem}/>
        ))
      }
      
    </div>
  );
}


export default VideoContainer;
```