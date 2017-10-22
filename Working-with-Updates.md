The library can run in four distinguishable modes:
* With no extra threads at all.
* With an extra thread that receives everything as soon as possible (default).
* With several worker threads that run your update handlers.
* A mix of the above.

Since this section is about updates, we'll describe the simplest way to work with them.

## Using multiple workers

When you create your client, simply pass a number to the `update_workers` parameter:
```python
client = TelegramClient('session', api_id, api_hash, update_workers=4)
```

4 workers should suffice for most cases (this is also the default on [Python Telegram Bot](https://python-telegram-bot.org)). You can set this value to more, or even less if you need.

The next thing you want to do is to add a method that will be called when an [`Update`](https://lonamiwebs.github.io/Telethon/types/update.html) arrives:
```python
def callback(update):
    print('I received', update)

client.add_update_handler(callback)
# do more work here, or simply sleep!
```

That's it! Now let's do something more interesting. Every time an user talks to use, let's reply to them with the same text reversed:
```python
from telethon.tl.types import UpdateShortMessage, PeerUser

def replier(update):
    if isinstance(update, UpdateShortMessage) and not update.out:
        client.send_message(PeerUser(update.user_id), update.message[::-1])


client.add_update_handler(callback)
input('Press enter to stop this!')
```

We only ask you one thing: don't keep this running for too long, or your contacts will go mad.

## Spawning no worker at all

**WIP**

## Using the main thread instead the `ReadThread`

If you have no work to do on the `MainThread` and you were planning to have a `while True: sleep(1)`, don't do that. Instead, don't spawn the secondary `ReadThread` at all like so:
```python
client = TelegramClient(
    ...
    spawn_read_thread=False
)
```

And then `.idle()` from the `MainThread`:
```python
client.idle()
```

You can stop it with <kbd>Ctrl+C</kbd>, and you can configure the signals to be used in a similar fashion to [Python Telegram Bot](https://github.com/python-telegram-bot/python-telegram-bot/blob/4b3315db6feebafb94edcaa803df52bb49999ced/telegram/ext/updater.py#L460).

As a complete example:
```python
def callback(update):
    print('I received', update)

client = TelegramClient('anon', api_id, api_hash,
                        update_workers=1, spawn_read_thread=False)

client.connect()
client.add_update_handler(callback)
client.idle()
```