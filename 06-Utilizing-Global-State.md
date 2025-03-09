Let's utilize the global state
* On the hamburger menu when we will click, it will toggle the global state `isMenuOpen`
* Then in the side bar component, we will subscribe to the state, so if isMenuOpen is true then sidebar will show else it won't

## 1. Update Header component
* useDispatch is the hook from react-redux
* Using this hook we will dispatch an action

```js
import { useDispatch } from "react-redux";
import { toggleMenu } from "../../util/appSlice";


function Head() {
const dispatch = useDispatch();

  const toggleMenuHandler =() =>{
    dispatch(toggleMenu());
  }

  return (
      {/* 1. Left part */}
      <div className="flex col-span-1" name="header-left" onClick={toggleMenuHandler}>
        <img
          className="h-10 cursor-pointer"
          src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hamburger_icon.svg/800px-Hamburger_icon.svg.png"
          alt="hamburger"
        />
      </div>
 );
}
```

## 2. Update Sidebar component
```js
import { useSelector } from "react-redux";
function Sidebar() {
  const isMenuOpen = useSelector(store => store.app.isMenuOpen);

  //Early return pattern
  if(!isMenuOpen) return null;

  return (
    <div className="p-5 shadow-lg w-48">
    </div>
  )
} 

## 3. Validate
Now go to the UI and click the hamburger menu multiple times
* We will observe the sidebar toggles as we click on the hamburger menu.