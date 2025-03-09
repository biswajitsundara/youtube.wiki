Lets create a separate folder for ButtonList
* Create a new component `Button`
* In the ButtonList add Button components

## 1. Start with
```js
//Button.jsx
import React from 'react'

function Button(name) {
  return (
    <div>
      <button className='px-7 py-1 m-2 rounded-lg bg-gray-300'>All</button>
    </div>
  )
}

export default Button


//ButtonList.jsx
import React from 'react'
import Button from './Button'

function ButtonList() {
  return (
    <div className='flex'>
      <Button />
      <Button />
      <Button />
      <Button />
      <Button />
    </div>
  )
}

export default ButtonList
```

## 2. Add props to Button component
* Add the name prop to the component
```js
import React from 'react'

function Button({name}) {
  return (
    <div>
      <button className='px-5 py-1 m-2 rounded-lg bg-gray-300'>{name}</button>
    </div>
  )
}

export default Button
```
* Pass name from the button list
```js
import React from 'react'
import Button from './Button'

function ButtonList() {
  return (
    <div className='flex'>
      <Button name="All"/>
      <Button name="Games"/>
      <Button name="Songs"/>
      <Button name="Cricket"/>
      <Button name="News"/>
    </div>
  )
}

export default ButtonList

## 3. Refactoring ButtonList
* Created an array of buttonNames
* Then iterated the same.
```js
import React from "react";
import Button from "./Button";

function ButtonList() {
  const buttonNames = ["All", "Games", "Songs", "Cricket", "News"];
  return (
    <div className="flex">
      {buttonNames.map((buttonName)=>(
         <Button name={buttonName}/>
      ))}
    </div>
  );
}

export default ButtonList;
```
```