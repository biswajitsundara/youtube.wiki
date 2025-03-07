Under `src/` create a `components` folder
* Then create component file for each component
* Use `rfce` to create the boiler plate code
* For now just type the name in the component.
* In the `Head` component start making the updates.


## 1. Body.jsx
```js
//src/components/body.jsx
import React from 'react'

function Body() {
  return (
    <div>
      <h1>Body</h1>
    </div>
  )
}

export default Body
```

## 2. Head.jsx
```js
import React from "react";
import ytlogo from "../assets/svgs/ytlogo.svg";

function Head() {
  return (
    <div className="grid grid-flow-col p-3 m-2 shadow-lg">
      <div className="flex col-span-1">
        <img
          className="h-10"
          src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hamburger_icon.svg/800px-Hamburger_icon.svg.png"
          alt="hamburger"
        />
        <img
          className="h-10 mx-5"
          src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Logo_of_YouTube_%282015-2017%29.svg/2560px-Logo_of_YouTube_%282015-2017%29.svg.png"
          alt="logo"
        />
      </div>

      <div className="col-span-10 flex justify-center">
        <input
          type="text"
          className="p-2 w-1/2 px-10 rounded-l-full border border-gray-400"
          placeholder="Search"
        />
        <button className="p-2 px-4 border border-gray-400 text-white rounded-md rounded-r-full bg-gray-100">
          🔍
        </button>
      </div>

      <div>
        <img
          className="h-10"
          src="https://as1.ftcdn.net/jpg/02/59/39/46/1000_F_259394679_GGA8JJAEkukYJL9XXFH2JoC3nMguBPNH.jpg"
          alt="user"
        />
      </div>
    </div>
  );
}

export default Head;
```

## 3. Sidebar
```js
import React from "react";

function Sidebar() {
  return (
    <div className="p-5 shadow-lg w-48">
      <ul>
        <li>Home</li>
        <li>Shorts</li>
        <li>Videos</li>
        <li>Live</li>
      </ul>
      <h1 className="font-bold">Subscriptions</h1>
      <ul>
        <li>Music</li>
        <li>Sports</li>
        <li>Gaming</li>
        <li>Movies</li>
      </ul>
      <h1 className="font-bold pt-5">Watch Later</h1>
      <ul>
        <li>Music</li>
        <li>Sports</li>
        <li>Gaming</li>
        <li>Movies</li>
      </ul>
    </div>
  );
}

export default Sidebar;
```

## 4. Video container
```js
import React from 'react'

function VideoContainer() {
  return (
    <div>
      
    </div>
  )
}

export default VideoContainer
```

## 5. App

```js
import Head from "./components/Head";
import Sidebar from "./components/Sidebar";

function App() {

  return (
    <>
      <Head />
      <Sidebar />
    </>
  );
}

export default App;