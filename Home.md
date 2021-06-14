## Welcome to the **TGSNAKE**  
![tgsnake](https://github.com/butthx/tgsnake/blob/master/tgsnake.jpg)

## Example 
JavaScript : 
```javascript
const {snake} = require("tgsnake")
const Snake = new snake({...options})
Snake.run() // running snake
Snake.onNewMessage((bot,message)=>{
  bot.reply("**🐍 Hi, I am Snake from TgSnake.**")
  bot.deleteMessages([message.id])
})
```

Typescript : 
```javascript
const {snake} = require("tgsnake")
const Snake = new snake({...options})
Snake.run() // running snake
Snake.onNewMessage((bot:any,message:any)=>{
  bot.reply("**🐍 Hi, I am Snake from TgSnake.**")
  bot.deleteMessages([message.id])
})
```