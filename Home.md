# Hello there!
**WARNING**: This wiki is incomplete.

Thank you for using AngularChat! In this wiki, you'll find information on how to use this source code in your own project. You can clone and build this repository to see a demo of AngularChat, with example conversations.

![AngularChat Demo](https://i.imgur.com/lA0HeJM.png)

## Structure and Terminology
It starts with a **message**: text content with a time stamp and additional info. A chain of messages is called a **conversation**. Conversations which are available to the current **user** are represented as items in the sidebar, which I'll call a **convo**. When the user clicks on a convo, the associated conversation will appear in the conversation view. _Every user, conversation, and message must have an **id**entifier._

## Customization
You will need to edit the **requests.ts** file according to your implementation. There are 8 functions you will need to provide: _onConvoSelect_, _getPlaceholderText_, _getUserId_, _getConvos_, _getConversation_, _getDateString_, _sendMessage_, _shouldUpdate_.