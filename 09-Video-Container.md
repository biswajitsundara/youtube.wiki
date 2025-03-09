## Integrate the API service 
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