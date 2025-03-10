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
