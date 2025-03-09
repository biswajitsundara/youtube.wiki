We need the hamburber menu collapse & expand
* For that we need a global store
* let's use Redux toolkit

## Setup
```console
npm i @reduxjs/toolkit
npm i react-redux
```

## Configure store
* create a folder `utils` under src
* Then create a file `store.js`
* The API is `configureStore`
```js
import { configureStore } from "@reduxjs/toolkit";

const store = configureStore({

})

export default store;
```

## Create slice
* The API name is `createSlice`
```js
import { createSlice } from "@reduxjs/toolkit";

const appSlice = createSlice({
  name: "app",
  initialState: {
    isMenuOpen: true,
  },
  reducers: {
    toggleMenu: (state) => {
      state.isMenuOpen = !state.isMenuOpen;
    },
  },
});
export const {toggleMenu} = appSlice.actions;
export default appSlice.reducer;
```

## Update Store
```js
import { configureStore } from "@reduxjs/toolkit";
import appSlice from "./appSlice";

const store = configureStore({

    reducer: {
        app: appSlice
    }
})

export default store;
```

## Update App
```js
import Head from "./components/Header/Head"
import Body from "./components/Body/Body";
import { Provider } from "react-redux";
import store from "./util/store";

function App() {

  return (
    <Provider store={store}>
      <Head />
      <Body />
    </Provider>
  );
}

export default App;
```

## Update the Header component
* useDispatch is a hook, through which we will dispatch a function
```js
```