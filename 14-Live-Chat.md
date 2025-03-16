## 1. The concept
* In live chat people will keep commenting
* So what can we do, in the live chat div we can keep appending the new comments div
* There's a problem, if there are thousands of comments, and we add them all to our application, it will bloat and the page will hang.
* It should continuously re-render the component to display the updated data
* two ways we can deal with data
### Web Sockets
* UI <---> service
* No regular interval
* The initial handshake takes time
* Then data flows smoothly

### API Polling
* UI <----> service
* Regular interval
* UI will fetch data from the backend on regular intervals.

## 2. Which One to use
* The question is when to use `websockets` vs `api polling`
* When we send email, it doesn't matter if we receive after 10 seconds
* So apps like Gmail can use API polling, so lets say it will poll every 10 seconds and if there's any new email, displays it
* Go to cricbuzz.com and the network tab, you will observe it's using API polling with certain time interval, e.g 25 seconds
* Because usually there won't be any updates before 25 seconds, so it works well.
* However if we check some trading apps like zerodha, a milli seconds delay in updates matters a lot
* As the share price can impact, so using web sockets makes more sense.
* Similarly for live chat applications such as whatsapp, when two persons are texting each other
* We can't have delays, so websockets needs to be used.


## ChatMessage component
```js
import React from 'react'

function ChatMessage({name, message}) {
  return (
    <div className='flex items-center pt-3 px-3'>
       <img className="h-6 w-6" src="https://as1.ftcdn.net/jpg/02/59/39/46/1000_F_259394679_GGA8JJAEkukYJL9XXFH2JoC3nMguBPNH.jpg" alt="user" />
      <span className='font-bold px-4'>{name}</span>
      <span>{message}</span>
    </div>
  )
}

export default ChatMessage
```

## LiveChat component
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