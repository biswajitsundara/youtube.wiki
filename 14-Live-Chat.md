## 1. The concept
* In live chat people will keep commenting
* So what can we do, in the live chat div we can keep appending the new comments div
* There's a problem, if there are thousands of comments, and we add them all to our application, it will bloat and the page will hang.
* It should continuously re-render the component to display the updated data
* two ways we can deal with data
#### Web Sockets
* UI <---> service
* No regular interval
* The initial handshake takes time
* Then data flows smoothly

#### API Polling
* UI <----> service
* Regular interval
* UI will fetch data from the backend on regular intervals.

#### Which One to use
* The question is when to use `websockets` vs `api polling`
* When we send email, it doesn't matter if we receive after 10 seconds
* So apps like Gmail can use API polling, so lets say it will poll every 10 seconds and if there's any new email, displays it
* Go to cricbuzz.com and the network tab, you will observe it's using API polling with certain time interval, e.g 25 seconds
* Because usually there won't be any updates before 25 seconds, so it works well.
* However if we check some trading apps like zerodha, a milli seconds delay in updates matters a lot
* As the share price can impact, so using web sockets makes more sense.
* Similarly for live chat applications such as whatsapp, when two persons are texting each other
* We can't have delays, so websockets needs to be used.

#### Youtube chat
* Search `live` in youtube
* Go to networks section -> you will see it's polling in certain inverval
* Scroll and go towards waterfall tab, you will the time interval
* Filter for `get_live_chat`
* In the response check for `continuationContents -> actions`
* We can see author name, message, author photo also
```js
"actions": [
                {
                    "addChatItemAction": {
                        "item": {
                            "liveChatTextMessageRenderer": {
                                "message": {
                                    "runs": [
                                        {
                                            "text": "hiii"
                                        }
                                    ]
                                },
                                "authorName": {
                                    "simpleText": "army lover Dubey"
                                },
                                "authorPhoto": {
                                    "thumbnails": [
                                        {
                                            "url": "https://yt4.ggpht.com/ytc/AIdro_m59FBC3c5oZdmsVf6W1HUR_
                                               s6SDJanaIzjojS0L6E=s32-c-k-c0x00ffffff-no-rj",
                                            "width": 32,
                                            "height": 32
                                        },
                                        {
                                            "url": "https://yt4.ggpht.com/ytc/AIdro_m59FBC3c5oZdmsVf6W1HUR_
                                              s6SDJanaIzjojS0L6E=s64-c-k-c0x00ffffff-no-rj",
                                            "width": 64,
                                            "height": 64
                                        }
                                    ]
```

## 2. Chat Message component
```js
import React from 'react'

function ChatMessage({name, message}) {
  return (
    <div className='flex items-center pt-3 px-3'>
       <img className="h-6 w-6" src="https://as1.ftcdn.net/jpg/02/59/39/46/
        1000_F_259394679_GGA8JJAEkukYJL9XXFH2JoC3nMguBPNH.jpg" alt="user" />
      <span className='font-bold px-4'>{name}</span>
      <span>{message}</span>
    </div>
  )
}

export default ChatMessage
```

## 3. LiveChat component
```js
import React from 'react'
import ChatMessage from './ChatMessage'

function LiveChat() {
  return (
    <div className='w-full h-[487px] border border-gray-300 rounded-lg bg-slate-100'>
      <ChatMessage name="Biswajit" message="Hello world" />
      <ChatMessage name="Biswajit" message="Hello world" />
      <ChatMessage name="Biswajit" message="Hello world" />
      <ChatMessage name="Biswajit" message="Hello world" />
    </div>
  )
}

export default LiveChat;
```

## 4. Add the API Polling
* In the console you will see its adding `API Polling`
```js
//LiveChat.js
useEffect(() => {
    const i = setInterval(() => {
      console.log("API polling");
    }, 2000);

    return () => clearInterval(i);
  }, []);
```

## 5. Create global state to store messages
* Creating a chat slice.
* All the messages we will store in the chat slice redux store.
```js
import { createSlice } from "@reduxjs/toolkit";

const chatSlice = createSlice({
    name: 'chat',
    initialState: {
        messages: []
    },
    reducers: {
       addMessage: (state, action) => {
          state.messages.push(action.payload);
       }
    }
})

export const {addMessage} = chatSlice.actions;
export default chatSlice.reducer;
```
* Add the chat slice to the store
```js
//store.js
import chatSlice from "./chatSlice";

const store = configureStore({
    reducer: {
        chat: chatSlice,
    }
})

export default store;
```
* Now go to the app, open redux extension
* You will notice chat state under the state tab.

## 6. Add/fetch messages from the store
* Open the app, you will observe the message is keep on getting added
* we will observe one issue, the message will overflow from the container
* So add `overflow-y-scroll`
* Check the redux store in the extension, we can see all the messages
```js
import { useDispatch, useSelector } from "react-redux";
import { addMessage } from "../../../util/chatSlice";

const dispatch = useDispatch();
const chatMessages = useSelector((store) => store.chat.messages);

useEffect(() => {
    const i = setInterval(() => {

      dispatch(
        addMessage({
          name: "Biswajit Sundara"
          message: "Hello world",
        })
      );
    }, 2000);

    return () => clearInterval(i);
  }, []);

 return (
      <div className="w-full h-[487px] border border-gray-300 rounded-lg bg-slate-100 overflow-y-scroll">
        {chatMessages.map((c, i) => (
          <ChatMessage key={i} name={c.name} message={c.message} />
        ))}
      </div>
 )

export default LiveChat;
```

## 7. Create random name/messages
* Search in google, "random name js"
* or Go to this page - https://stackoverflow.com/questions/54708626/random-name-generator-works
* use this code to generate random names.
* Create a file src/helper/helper.js
```js
export function generateRandomName() {
  var nameList = ["Time","Past","Future"];
  return nameList[Math.floor(Math.random() * nameList.length)];
}

export function getRandomMessage() {
  const messages = ["Hello, how are you today? 😊","Good things come to those who wait. ⏳"];
  const randomIndex = Math.floor(Math.random() * messages.length);
  return messages[randomIndex];
}
```
* add the random name/messages to the live chat component
```js
import { generateRandomName, getRandomMessage } from "../../../helper/helper";

  useEffect(() => {
    const i = setInterval(() => {
      dispatch(
        addMessage({
          name: generateRandomName(),
          message: getRandomMessage(),
        })
      );
    }, 2000);

    return () => clearInterval(i);
  }, []);
```

## 8. Message Rolling
* We will observe the messages are displaying top to bottom
* But in the youtube chat, the new messages should be added at the bottom
* We need to fix two things
* First in the UI, the messages should display from the bottom to up (flex-reverse)
* Then in the messages array we need to add at the top (unshift)

```js
//LiveChat.jsx
//Add the tailwind class `overflow-y-scroll flex flex-col-reverse`
return (
    <div className="w-full h-[487px] border border-gray-300 rounded-lg bg-slate-100 overflow-y-scroll flex flex-col-reverse">
      {chatMessages.map((c, i) => (
        <ChatMessage key={i} name={c.name} message={c.message} />
      ))}
    </div>
  );
```

```js
//chatSlice.jsx
//instead of push, use unshift
const chatSlice = createSlice({
    name: 'chat',
    initialState: {
        messages: []
    },
    reducers: {
       addMessage: (state, action) => {
        state.messages.unshift(action.payload);
          //state.messages.push(action.payload);
       }
    }
})
```

## 9. Performance improvement
* If we keep our page open for sometime
* The comments will be added in certain time interval & crash our page
* What can we do is, once the message reaches to a particular count, start removing from the top
```js
//Declare a constant in the constants file (constants.js)
//We can create constants as per different devices also (e.g desktop, mobile etc)
export const LIVE_CHAT_OFFSET = 10;


//Update the chatSlice.js
//So as soon as it reaches the offset count, it will remove one element
const chatSlice = createSlice({
    name: 'chat',
    initialState: {
        messages: []
    },
    reducers: {
       addMessage: (state, action) => {
        state.messages.splice(LIVE_CHAT_OFFSET, 1);
        state.messages.unshift(action.payload);
       }
    }
})
```
## 10. Typing a message
* Create a form - add an input box & a button
* Once we type and press enter the form will be submitted
* Add `e.preventDefault()` else it will try to navigate and won't execute the methods
* clear the input box after pressing enter by adding `setLiveMessage('')`
```js
//LiveChat.js

const [liveMessage, setLiveMessage] = useState("");

return (
    <>
      <div className="w-full h-[487px] border border-gray-300 rounded-lg bg-slate-100 overflow-y-scroll flex flex-col-reverse">
        {chatMessages.map((c, i) => (
          <ChatMessage key={i} name={c.name} message={c.message} />
        ))}
      </div>

      <form className="w-full border border-gray-300 rounded-lg" onSubmit={(e)=>{
        e.preventDefault();
        dispatch(addMessage({
          name: 'you',
          message: liveMessage
        }))
        setLiveMessage('');
      }}>
        <input
          className="p-2 w-3/4"
          type="text"
          value={liveMessage}
          onChange={(e) => {
            setLiveMessage(e.target.value);
          }}
        />
        <button className="w-1/4">Send</button>
      </form>
    </>
  );
```