We will build nested comments section
```console
Hello world, how are you?
      |
      |__ Hello India How are you?
              |
              |__ Hello India How are you?
```
Lets build two components
* Comment - which will carry individual comment
* Comments - which will carry all the comments.

## 1. Comment
```js
import React from 'react'

function Comment({data}) {
  const {name, text, replies} = data;
  return (
    <div className='flex shadow-sm p-2 bg-gray-100 rounded-lg'>
      <img className="h-8 w-8" src="https://as1.ftcdn.net/jpg/02/59/39/46/1000_F_259394679_GGA8JJAEkukYJL9XXFH2JoC3nMguBPNH.jpg" alt="user" />
      <div>
        <p className='px-3 font-bold'>{name}</p>
        <p className='px-3'>{text}</p>
      </div>
    </div>
  )
}

export default Comment;
```

## 2. Comments
```js
import React from "react";
import Comment from "./comments/Comment";

const commentsData = [
  {
    name: "Biswajit",
    text: "Lorem ipsum lum",
    replies: [
      {
        name: "Biswajit",
        text: "Lorem ipsum lum",
        replies: [
          {
            name: "Biswajit",
            text: "Lorem ipsum lum",
            replies: [],
          },
        ],
      },
      {
        name: "Biswajit",
        text: "Lorem ipsum lum",
        replies: [],
      },
    ],
  },
  {
    name: "Biswajit",
    text: "Lorem ipsum lum",
    replies: [],
  },
  {
    name: "Biswajit",
    text: "Lorem ipsum lum",
    replies: [],
  },
];
function CommentsContainer() {
  return (
    <div className="px-20">
      <h1 className="text-2xl font-bold mb-4">Comments:</h1>
      <Comment data={commentsData[0]}/>
    </div>
  );
}

export default CommentsContainer;
```

## 3. Comments List
* Now lets add one more component `CommentsList`
* So comments list will hold all the comments
* And the comments component will hold, comments list

```js
import React from "react";
import Comment from "./Comment";

function CommentList({ comments }) {
  return comments.map((comment, index) => (
    <Comment key={index} data={comment} />
  ));
}

export default CommentList;
```
* Update the comments component
```js
function CommentsContainer() {
  return (
    <div className="px-20">
      <h1 className="text-2xl font-bold mb-4">Comments:</h1>
      <CommentList comments={commentsData}/>
    </div>
  );
}
```

## 4. Adding Replies
* Every comment has list of comments as replies
* Let's try to play around with comments list
```js
function CommentList({ comments }) {
  return comments.map((comment, index) => (
    <div>
      <Comment key={index} data={comment} />

      <div className="pl-5 ml-5 border border-l-black">
        <Comment key={index} data={comment} />
        <Comment key={index} data={comment} />
        <Comment key={index} data={comment} />
        <Comment key={index} data={comment} />
      </div>
    </div>
  ));
}
```
* Replies also nothing but a list of comments
* So it's simple create a recursion and add CommentsList component
* The data for this comments list will be replies
```js
import React from "react";
import Comment from "./Comment";

function CommentList({ comments }) {
  return comments.map((comment, index) => (
    <div>
      <Comment key={index} data={comment} />

      <div className="pl-5 ml-5 border border-l-black">
        <CommentList comments={comment.replies} />
      </div>
    </div>
  ));
}

export default CommentList;
```

