Using python and the request library we can communicate with a bot.

This simple function will send a message to a telegram bot:
```python
def telegram_bot_sendtext(bot_message, bot_token, bot_chat_id):
	return requests.get("https://api.telegram.org/bot" + bot_token + "/sendMessage?chat_id=" + bot_chat_id + "&parse_mode=Markdown&text=" + bot_message).json()
```

You'll have to get the bot token and chat id.

## Get the Bot Token

1. Open Telegram, search for @BotFather bot and start a conversation
2. Create a bot with the command /newbot
3. Set a name for the bot like MyAwesomeBot
4. Set an id for the bot like (it must end with the prefix _bot) my_awesome_bot
5. BotFather will give you the bot token, keep it preciously in order to get the [ChatID](#Get-the-chat-ID)
6. You now can open a new chat and start it with the command /start

## Get the chat ID

To get the chat ID you need the bot token given previously by the BotFather, follow these simple steps:
1. Start the chat with the bot with the command /start
2. Send a random message
3. Open your web browser and enter this url `https://api.telegram.org/bot<YourBOTToken>/getUpdates` (where `YourBOTToken` is the bot token):
```json
{
  "ok": true,
  "result": [
    {
      "update_id": "1234567890",
      "message": {
        "message_id": 3,
        "from": {
          "id": "1234567890",
          "is_bot": false,
          "first_name": "Valentin",
          "last_name": "Rudloff",
          "username": "valentinrudloff",
          "language_code": "en"
        },
        "chat": {
          "id": "0987654321",
          "first_name": "Valentin",
          "last_name": "Rudloff",
          "username": "valentinrudloff",
          "type": "private"
        },
        "date": "1234567890",
        "text": "test"
      }
    }
  ]
}}
```
4. In this case the chat id is `0987654321`