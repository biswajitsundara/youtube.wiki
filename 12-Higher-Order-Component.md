## 1. What is a higher order component? 
The component that takes a component and returns a new component is a higher order component.
```js
const fn = (videocard) => {
 return <videocard />
}
```
## 2. Why do we need higher order component? 
* if we want to make little modifications on the component
* lets say we can create a border around the video card
```js
const RedVideoCard = (videocard) => {
 return <div className="p-1 m-1 border border-red-900"><videocard /></div>
}
```

## 3. Good Example
* A good example is the AD card on youtube

```js
// Video card
import React from "react";

function VideoCard({info}) {

  const {snippet, statistics} = info;
  const {channelTitle, title, thumbnails} = snippet;
  return <div className="p-2 m-2 w-72">
    <img className="rounded-lg" src={thumbnails.medium.url} alt="thumbnail" />
    <ul>
        <li className="font-bold py-2">{title}</li>
        <li>{channelTitle}</li>
        <li>{statistics.viewCount} views</li>
    </ul>
  </div>;
}

export const AdvideoCard = ({info}) =>{
  return (
    <div className="p-1 m-1 border border-red-900"><VideoCard info={info}/></div>
  )
}

export default VideoCard;
```


```js
// Video container
import React, { useEffect, useState } from "react";
import { YOUTUBE_VIDEOS_API } from "../../../../util/constants";
import VideoCard, {AdvideoCard} from "./VideoCard";
import { Link } from "react-router-dom";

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

  if (videos.length <= 0) {
    return null;
  }

  return (
    <div className="flex flex-wrap">
      <AdvideoCard info={videos[0]}/>
      {videos.map((videoItem) => (
        <Link key={videoItem.id} to={"/watch?v=" + videoItem.id}>
          <VideoCard info={videoItem} />
        </Link>
      ))}
    </div>
  );
}
export default VideoContainer;
```