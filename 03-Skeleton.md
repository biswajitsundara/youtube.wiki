Under `src/` create a `components` folder
* Then create component file for each component
* Use `rfce` to create the boiler plate code
* For now just type the name in the component.
* In the `Head` component start making the updates.

## The Skeleton
```js
App.jsx
    |
    |
    |_____  Head
              |______ Head.jsx
    |
    |_____  Body
              |
              |______ MainContainer
              |            |
              |            |______ ButtonList.jsx
              |            |______ VideoContainer.jsx
              |            |______ MainContainer.jsx
              |
              |______ SideBar
              |          |_______ Sidebar.jsx
              |______ Body.jsx
                  
```

## 1. App.jsx
```js
import Head from "./components/Header/Head"
import Body from "./components/Body/Body";

function App() {

  return (
    <>
      <Head />
      <Body />
    </>
  );
}

export default App;
```

## 2. Head.jsx
```js
import React from "react";

function Head() {
  return (
    <div className="grid grid-flow-col p-3 m-2 shadow-lg">
      <p>Heading</p>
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
      <p>Sidebar</p>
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
      <p>Video container</p>
    </div>
  )
}

export default VideoContainer
```

## 5. Button List

```js
import React from 'react'

function ButtonList() {
  return (
    <div>
      <p>Button list</p>
    </div>
  )
}

export default ButtonList
```

## 6. Main Container
```js
import React from 'react'
import ButtonList from './ButtonList'
import VideoContainer from './VideoContainer'

function MainContainer() {
  return (
    <div>
      <ButtonList />
      <VideoContainer />
    </div>
  )
}

export default MainContainer
```

## 7. Body
```js
import React from 'react'
import Sidebar from '../Body/Sidebar/Sidebar'
import MainContainer from '../Body/MainContainer/MainContainer'

function Body() {
  return (
    <div className='flex'>
      <Sidebar />
      <MainContainer />
    </div>
  )
}

export default Body
```