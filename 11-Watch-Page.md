## 1. Setup the routing to watch/home pages?
* When we click on the card on home page, it should navigate to watch page?
```js
// Video Container, add a link to the video element
 return (
    <div className="flex flex-wrap">
      {videos.map((videoItem) => (
        <Link to={"/watch?v=" + videoItem.id}>
          <VideoCard info={videoItem} />
        </Link>
      ))}
    </div>
  );
```
* When we click on the link on side bar, it should navigate to home page
```js
// Sidebar.jsx
       <ul>
        <li><Link to="/">Home</Link></li>
        <li>Shorts</li>
        <li>Videos</li>
        <li>Live</li>
      </ul>
```

## 2. Update the hamburger menu state
* We don't want the hamburger menu to toggle, it should just close when the watch page is opened
* Let's add a new reducer
```js
const appSlice = createSlice({
  //...
  reducers: {
    //...
    closeMenu: (state) =>{
      state.isMenuOpen = false;
    }
  },
});
export const {toggleMenu, closeMenu} = appSlice.actions;
```

## 3. Update the watch page component
* Dispatch the event to close the hamburger menu as soon as the component renders
```js
import React, { useEffect } from 'react'
import { useDispatch } from 'react-redux';
import { closeMenu } from '../../util/appSlice';

function WatchPage() {

  const dispatch = useDispatch();

  useEffect(()=>{
    dispatch(closeMenu());
  },[])

  return (
    <div>
      <p>Watch page</p>
    </div>
  )
}

export default WatchPage
```

## 4. Working with the param
* When we open the watch page, we see `.../watch?v=6565`
* The v=6565 is a query parameter, that's the video id.
* So how can we capture the id from the url
* Search for `react router dom query param`
* You will hit upon https://api.reactrouter.com/v7/functions/react_router.useSearchParams.html
* use `useSearchParams` hook, `.get('v')` because our query param is `v=6565`
```js
//Watch page
 const [searchParams, setSearchParams] = useSearchParams();
 console.log(searchParams.get('v'))
```

## 5. Add youtube style
* Go to youtube watch page
* Right click on the video -> copy embeded code
* Make sure to change the naming conventions of attributes
* E.g frameBorder instead of frameborder, allowFullScreen instead of allowfullscreen
* Then add the styles to the div, iFrame
* Add the id to the src, so it loads the same video that's selected.
```js
return (
    <div className="px-20 py-10">
      <iframe
        className="rounded-lg"
        width="866"
        height="487"
        src= {"https://www.youtube.com/embed/"+searchParams.get("v")}
        title="&#39;Chokhat&#39; की Founder के Positive Mindset ने किया Sharks को Impress |Shark Tank India S4| Full Pitch"
        frameBorder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowFullScreen
      ></iframe>
    </div>
  );
```