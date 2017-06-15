You can query an inline bot, such as [@vote](https://t.me/vote), by making use of the [`GetInlineBotResultsRequest`](https://lonamiwebs.github.io/Telethon/methods/messages/get_inline_bot_results.html) request:

```python
from telethon.tl.functions.messages import GetInlineBotResultsRequest

bot_results = client.invoke(GetInlineBotResultsRequest(
    bot, user_or_chat, 'query', ''
))
```

And you can reply to their results by using [`SendInlineBotResultRequest`](https://lonamiwebs.github.io/Telethon/methods/messages/send_inline_bot_result.html):

```python
from telethon.tl.functions.messages import SendInlineBotResultRequest

client.invoke(SendInlineBotResultRequest(
    get_input_peer(user_or_chat),
    obtained_query_id,
    obtained_str_id
))
```