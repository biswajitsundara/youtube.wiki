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