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

### Options 

| option name | required | type | description |
| :------:    | :------: | :---:| :---: |
| `api_hash`    |  true    | string | An api_hash got from [my.telegram.org](https://my.telegram.org) |
| `api_id` | true | number | An api_id got from [my.telegram.org](https://my.telegram.org) |
| `session` | optional | string | String sessions. |
| `bot_token` | optional | string | Bot Token from botFather. If you need to login as bot this required. |
| `logger` | optional | string | Set Logger level for gramjs. Default is "none". |
| `connection_retries` | optional | number | Connection Retries for gramjs. Default is 5. |   

