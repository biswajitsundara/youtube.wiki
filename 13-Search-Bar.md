Let's update the search bar

## 1. The suggestions API
* Go to youtube, search for ind -> you will see a list of suggestions
* This is coming from an API
* Go to google, search for `youtube suggestions api`
* https://stackoverflow.com/questions/11275365/youtube-api-search-auto-complete
* http://suggestqueries.google.com/complete/search?client=firefox&ds=yt&q=hello
* A good hack to test if it works in the network
* Go to browser console and try the below
* `fetch("http://suggestqueries.google.com/complete/search?client=firefox&ds=yt&q=hello")`
* You will get the response
* Go to network tab -> see there's a network call is made
* Sometimes you need the CORs extension to bypass that error

## 2. Setup the service
* Go to constants file, add the endpoint
```js
export const YOUTUBE_SEARCH_API = "http://suggestqueries.google.com/complete/search?client=firefox&ds=yt&q="
```
* Update the Head component
```js
function Head() {
  const [searchQuery, setSearchQuery] = useState("");

  console.log(searchQuery);

  const getSearchSuggestions = async() => {
   const response = await fetch(YOUTUBE_SEARCH_API + searchQuery);
    const data = await response.json();
  }

       <input
          type="text"
          className="p-2 w-1/2 px-10 rounded-l-full border border-gray-400"
          placeholder="Search"
          value={searchQuery}
          onChange={(e)=>setSearchQuery(e.target.value)}
        />

```

## 3. The search is not optimized
* Now type something in the search bar
* E.g type iphone
* We will observe for every key stroke it's making an API call
* This will impact the performance of the application
* Few folks may argue what difference does it make if it makes 8-10 API requests when we type
* In small scale apps it won't be visible, think of a large enterprise applications like facebook, Amazon
* If 1Million users make 10 service calls, then it will be 10 Million which is huge.
```js
const [searchQuery, setSearchQuery] = useState("");
  

  useEffect(()=>{
    
    getSearchSuggestions();

  },[searchQuery]);

  const getSearchSuggestions = async() => {
   const response = await fetch(YOUTUBE_SEARCH_API + searchQuery);
    const data = await response.json();
    console.log("API is called for "+searchQuery);
    console.log(data[1]);
  }

  <input
          type="text"
          className="p-2 w-1/2 px-10 rounded-l-full border border-gray-400"
          placeholder="Search"
          value={searchQuery}
          onChange={(e)=>setSearchQuery(e.target.value)}
        />

```

## 4. Introduce Debouncing
* Debouncing is a technique used to prevent a function from being called too frequently by introducing a delay between consecutive function calls. 
* When multiple events trigger the same function in quick succession, debouncing ensures that the function only executes once, after a specified amount of time has passed since the last event.
* It improves the performance
```js
/* How does it work?
  1. Each time an event triggers the function, a timer is set.
  2. If another event occurs before the timer expires, the previous timer is cleared and reset.
  3. The function will only execute once the timer completes without any further events occurring during that time.
*/
```
## 5. Debouncing Example
* After everytime the searchQuery changes, the useEffect will be called
* And the setTimeout will be invoked 
* And the getSearchSugestions is scheduled to execute after 200 milli seconds
```js
  useEffect(()=>{

    setTimeout(()=>getSearchSuggestions(),200);

  },[searchQuery]);
```
* Let's see the execution flow.
```js
/*
    Press i
      - render the component
      - searchQuery is changed to i
      - useEffect will be called
      - start the timer => make API call after 200ms

     Press ip
      - destroy the component
      - render the component
      - searchQuery is changed to ip
      - useEffect will be called
      - start the timer => make API call after 200ms
      - This is a new timer, not the one started previously because every time it re-renders it resets the variables    
*/
```
* Clear the timer before starting a new one
```js
 useEffect(()=>{
    
    const timer = setTimeout(()=>getSearchSuggestions(),200);

    return () =>{
       clearTimeout(timer);
    }

  },[searchQuery]);
```
```js
/*
    Press i
      - render the component
      - searchQuery is changed to i
      - useEffect will be called
      - start the timer => make API call after 200ms

     Press ip (before 200ms I pressed p)
      - destroy the component (execute useEffect return method to clear the timer)
      - render the component
      - searchQuery is changed to ip
      - useEffect will be called
      - start a new timer => make API call after 200ms

    if there's no key press before 200ms, it will make the API call
    So everytime if the duration between two key strokes is < 200ms, the previous request will be cancelled.  
*/
```
* Test this out, lets increase the timeout to 2s, so we can see the changes
* Now go to UI and type something fast on the search bar, lets say = hello
* You will see it makes only one call hello, because that's the text after 2seconds
* If we keep typing, we will observe it's not making frequent API calls (only after 2 seconds)
```js

  useEffect(()=>{

    const timer = setTimeout(()=>getSearchSuggestions(),2000);

    return () =>{
      clearTimeout(timer);
    }

  },[searchQuery]);
```
## 6. Suggestions Panel
* Create suggestions state
* Set the suggestions
* Add the suggestions panel below the search bar (input & the button)
* Add styles
```js
const [suggestions, setSuggestions] = useState([]);

const getSearchSuggestions = async () => {
    console.log("API search = " + searchQuery);
    const response = await fetch(YOUTUBE_SEARCH_API + searchQuery);
    const data = await response.json();
    setSuggestions(data[1]);
  };


{/* 2. Middle part */}
      <div className="col-span-10 px-10" name="header-middle">
        <div>
          <input
            type="text"
            className="px-5 p-2 w-1/2 rounded-l-full border border-gray-400"
            placeholder="Search"
            value={searchQuery}
            onChange={(e) => setSearchQuery(e.target.value)}
          />
          <button className="p-2 px-4 border border-gray-400 text-white rounded-md rounded-r-full bg-gray-100">
            🔍
          </button>
        </div>

        <div className="fixed py-2 px-5 bg-white w-[36.5rem] shadow-lg rounded-lg">
          <ul>
            {suggestions.map((suggestion) => (
              <li
                key={suggestion}
                className="py-2 cursor-pointer hover:bg-gray-100"
              >
                🔍 {suggestion}
              </li>
            ))}
          </ul>
        </div>
      </div>
```

NOTE: when we search for iphone, and select any suggestions -> it should search