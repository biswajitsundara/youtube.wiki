When we click on the video card, it should navigate to watch page

## Setup React router
Install the npm package 
```console
npm i react-router-dom
```

## Update the App component
* Create a browser router
* Replace the body with browser router
```js
import Head from "./components/Header/Head"
import Body from "./components/Body/Body";
import { Provider } from "react-redux";
import store from "./util/store";
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import MainContainer from "./components/Body/MainContainer/MainContainer";
import WatchPage from "./components/Watch/WatchPage";

function App() {

  const appRouter = createBrowserRouter([{
    path: "/",
    element: <Body />,
    children: [
     
    ]
  }])

  return (
    <Provider store={store}>
      <Head />
      {/* <Body /> */}
      <RouterProvider router={appRouter} />
    </Provider>
  );
}

export default App;
```

## Update the Body component
* Instead of main container add `Outlet`
* what does Outlet do?
* It adds the children
```js
import React from 'react'
import Sidebar from '../Body/Sidebar/Sidebar'
import MainContainer from '../Body/MainContainer/MainContainer'
import { Outlet } from 'react-router-dom'

function Body() {
  return (
    <div className='flex'>
      <Sidebar />
      <Outlet />
      {/* <MainContainer /> */}
    </div>
  )
}

export default Body

```

## Add the children array
* So it will load the main container when there's no path
* It will load WatchPage component for watch route
```js
const appRouter = createBrowserRouter([{
    path: "/",
    element: <Body />,
    children: [
      {
        path: "/",
        element: <MainContainer />
      },
      {
        path: "watch",
        element: <WatchPage />
      }
    ]
  }])
```
* Create a watch page component
```js
import React from 'react'

function WatchPage() {
  return (
    <div>
      <p>Watch page</p>
    </div>
  )
}

export default WatchPage
```

## Verify the update
* Load the app
* Make sure it loads the MainContainer by default
* In the url add watch route, e.g `http://localhost:5173/watch`
* Make sure it loads the watch component.