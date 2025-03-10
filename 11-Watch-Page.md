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

## 2. When we click on the card on home page, it should navigate to watch page?