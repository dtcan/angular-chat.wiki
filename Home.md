# Hello there!
**WARNING**: This wiki is incomplete.

Thank you for using AngularChat! In this wiki, you'll find information on how to use this source code in your own project. You can clone and build this repository to see a demo of AngularChat, with example conversations.

![AngularChat Demo](https://i.imgur.com/lA0HeJM.png)

## Structure and Terminology
It starts with a **message**: text content with a time stamp and additional info. An array of messages is called a **conversation**. Conversations which are available to the current **user** are represented as items in the sidebar, which I'll call a **convo**. When the user clicks on a convo, the associated conversation will appear in the conversation view. _Every user, conversation, and message must have an **id**entifier._

## Objects

Convos and messages are represented by objects with properties that I will outline here.

### Convos

Properties:
* `id : any` The unique identifier for the conversation that this convo represents
* `title : string` The header for the convo, usually the contact or group name
* `subtitle : string` A small string displayed below the header, usually the last message in the conversation
* `img : string` The _src_ attribute for the `<img>` tag in the convo, **WARNING**: This string bypasses the DomSanitizer, so make sure this string is safe in order to prevent cross-site scripting (XSS)!
* `emphasis : string` Text content to display in a badge above the header, no badge will display if this is **null**

Example:
```typescript
let convo : object = {
    id: 0,
    title: "Group Chat",
    subtitle "You: Looks like group chats are working fine in this UI! 👍",
    img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTAgMjUwIj4KICAgIDxwYXRoIGZpbGw9IiNERDAwMzEiIGQ9Ik0xMjUgMzBMMzEuOSA2My4ybDE0LjIgMTIzLjFMMTI1IDIzMGw3OC45LTQzLjcgMTQuMi0xMjMuMXoiIC8+CiAgICA8cGF0aCBmaWxsPSIjQzMwMDJGIiBkPSJNMTI1IDMwdjIyLjItLjFWMjMwbDc4LjktNDMuNyAxNC4yLTEyMy4xTDEyNSAzMHoiIC8+CiAgICA8cGF0aCAgZmlsbD0iI0ZGRkZGRiIgZD0iTTEyNSA1Mi4xTDY2LjggMTgyLjZoMjEuN2wxMS43LTI5LjJoNDkuNGwxMS43IDI5LjJIMTgzTDEyNSA1Mi4xem0xNyA4My4zaC0zNGwxNy00MC45IDE3IDQwLjl6IiAvPgogIDwvc3ZnPg==",
    emphasis: "New!"
};
```
This convo object will display as:

![Convo Example](https://i.imgur.com/7ODlitg.png)

### Messages

Properties:
* `id : any` The unique identifier for this message
* `author : string` A name for the author of this message, displayed above the message box if this is non-empty
* `content : string` A main text content of this message
* `subcontent : string` A small string displayed below the message box, usually indicating who has seen the message
* `time : any` An object, which is passed to _getDateString_, representing the time when this message was sent
* `align : string` Either "left" or "right", indicating the side on which the message will be displayed

Example:
```typescript
let message : object = {
   id: 4,
   author: "Friend 3",
   content: "Yes I am here!!!",
   subcontent: "Seen by everyone except Friend 1",
   time: "1/21/2019, 8:22:53 PM",
   align: "left"
};
```
This message object will be displayed as:

![Message Example](https://i.imgur.com/xb3eNR6.png)

## Customization
You will need to edit the **requests.ts** file according to your implementation. There are 8 functions you will need to provide: _onConvoSelect_, _getPlaceholderText_, _getUserId_, _getConvos_, _getConversation_, _getDateString_, _sendMessage_, _shouldUpdate_.

### onConvoSelect
Parameters:
* `convo : object` An object representing the convo that was clicked

This event handler is called when a convo in the sidebar is clicked. Any changes you make to the _convo_ parameter will be updated in the sidebar. This main reason I added this was so you can set the _emphasis_ property to **null** when a conversation is read.