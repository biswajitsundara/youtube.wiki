
## Google API
* Go to google, search for `youtube API`
* You will get to the docs page
* Navigate to get videos API - https://developers.google.com/youtube/v3/docs/videos/list
* May be select most popular videos [list (most popular videos)](https://developers-dot-devsite-v2-prod.appspot.com/youtube/v3/docs/videos/list_672904e2448b4bf7d5bb2c4a083949963af03eb84911a229a3f3d81167ac8e9b.frame#)
* On the API Explorer, enter the details
```console
Part = snippet
maxResults = 50
regionCode = IN
```
* Click on execute.
* You might have to login to your account
* See the request is working

## Obtain the API key
* We need API key to make calls to youtube APIs
* Search for `youtube api key auth`
* Go to https://developers.google.com/youtube/registering_an_application
* Click on Credentials
* It will take you to https://developers.google.com/youtube/registering_an_application
* Click create credentials -> API Key
* Note down the API key e.g e83543sdfshdfytesxxyyu
* Wait the API won't work yet
* Click on `Enable APIs and Services` side nav
* Click on `Enable APIs and Services` button
* On the Welcome to your API Library page, search for `youtube v3`
* Once you find the item -> click Enable
* Now the API key will work


## Test the service
* Go to Postman
* https://youtube.googleapis.com/youtube/v3/videos?part=snippet&chart=mostPopular&maxResults=50&regionCode=IN&key=e83543sdfshdfytesxxyyu
* See that you receive results


## Create constants file
* under utils create a constant file `constants.js`
```js
export const REACT_APP_GOOGLE_API_KEY = e83543sdfshdfytesxxyyu
export const YOUTUBE_VIDEOS_API = "https://youtube.googleapis.com/youtube/v3/videos?part=snippet%2CcontentDetails%2Cstatistics&chart=mostPopular&maxResults=50&regionCode=IN&key="+REACT_APP_GOOGLE_API_KEY
```
