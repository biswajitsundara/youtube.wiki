Go to you tube and search something
* You will observe it's making API calls
* now delete the characters using backspace
* You will observe there are no API calls
* However in our app, it will make calls 
* when we press backspace to delete the characters

## Concept
* Let's build a search cache in redux store
* When we type something, it will store the results in cache
* So when we press backspace, for the same strings which are already available it won't make API calls.

## Create a redux store
* Create a redux store `searchSlice`
```js
import { createSlice } from "@reduxjs/toolkit";

const searchSlice = createSlice({
  name: "search",
  initialState: {}, 
  reducers: {
    cacheResults: (state, action) => {
      Object.assign(state, action.payload);
    },
  },
});

export const { cacheResults } = searchSlice.actions;

export default searchSlice.reducer;
```

## Use the store cache
* When we search something lets say "ip"
* Our search query will be ip
* And the results we will get
```console
//search cache
{
  "ip" : ["iPhone 14", "iphone 13"]
}
```
```js
import {cacheResults} from "../../util/searchSlice";
import { useDispatch, useSelector } from "react-redux";

const searchCache = useSelector(store => store.search);
const dispatch = useDispatch();

useEffect(() => {

    const timer = setTimeout(() => {
      if(searchCache[searchQuery]){
        setSuggestions(searchCache[searchQuery])
      }
      else {
        getSearchSuggestions();
      }
        
    }, 200);

    return () => {
      clearTimeout(timer);
    };
  }, [searchQuery]);




const getSearchSuggestions = async () => {
    const response = await fetch(YOUTUBE_SEARCH_API + searchQuery);
    const data = await response.json();
    setSuggestions(data[1]);

    //update the cache
    dispatch(cacheResults({
      [searchQuery]: data[1]
    }));

  };
```
* Go to the app
* Search something, check in the redux extension
* It should show the cache.
* Now press back space to delete characters, and check network tab
* It won't make any network calls because the results are already cached.

## Enhance
* The cache will work fine, in one session the user might not search lakhs of results
* However there's a scope of improvement, use LRU cache
* Restrict the cache to store only 100 results (100 keys)
* If the results grow more then start removing from the top.