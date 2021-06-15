### deleteMessages
```javascript
Snake.telegram.deleteMessages(chat_id,message_id)
```
`chat_id` : `number`  
`message_id` : `number[]`  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#deletemessages)  

### editMessage
```javascript
Snake.telegram.editMessage(chat_id,message_id,text,{...more})
```
`chat_id` : `number`  
`message_id` : `number`  
`text` : `string`  
`more` : `JSON Object` of [gramjs parameters](https://painor.gitbook.io/gramjs/working-with-messages/messages.editmessage#parameters)  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#editMessage)  

### forwardMessages
```javascript
Snake.telegram.forwardMessages(chat_id,from_chat_id,message_id,{...more})
```
`chat_id` : `number`  
`from_chat_id` : `number`  
`message_id` : `number[]`  
`more` : `JSON Object` of [gramjs parameters](https://painor.gitbook.io/gramjs/working-with-messages/messages.forwardmessages#parameters)  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#forwardMessages)  

### getMessages
```javascript
Snake.telegram.getMessages(chat_id,message_id)
```
`chat_id` : `number`  
`message_id` : `number[]`  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#getMessages)  

### getMessagesViews
```javascript
Snake.telegram.getMessagesViews(chat_id,message_id,{...more})
```
`chat_id` : `number`  
`message_id` : `number[]`  
`more` : `JSON Object` of [gramjs parameters](https://painor.gitbook.io/gramjs/working-with-messages/messages.getmessagesviews#parameters)  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#getMessagesViews)   

### sendMessage
```javascript
Snake.telegram.sendMessage(chat_id,text,{...more})
```
`chat_id` : `number | string`  
`text` : `string`  
`more` : `JSON Object` of [gramjs parameters](https://gram.js.org/tl/messages/SendMessage#parameters)  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#sendmessage)
