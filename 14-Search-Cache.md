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
