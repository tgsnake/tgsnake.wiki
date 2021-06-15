### sendMessage
```javascript
Snake.telegram.sendMessage(chat_id,text,{...more})
```
`chat_id` : `number | string`  
`text` : `string`  
`more` : `JSON Object` of [gramjs parameters](https://gram.js.org/tl/messages/SendMessage#parameters)  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#sendmessage)

### deleteMessages
```javascript
Snake.telegram.deleteMessages(chat_id,message_id)
```
`chat_id` : `number`  
`message_id` : `number[]`  
[shortcut](https://github.com/butthx/tgsnake/wiki/Shortcut#deletemessages)  