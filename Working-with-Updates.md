There are two ways in which you may want to use the library. Some people will simply want to show information about updates as they come, or invoke other requests as certain events happen, while other people don't care about processing updates at all. A mix between all of these is also possible.

If you're going to have the main thread idle (e.g. `while True: sleep(1)`), you should instead put it to good use as described on [Reacting to updates](#reacting-to-updates) instead just "listening" for updates.

## Listening for updates

By default, the library won't process updates at all (while it will still send periodic pings to ensure that the connection stays alive). If you want to listen for updates, simply add a new handler:

```python
def my_handler(update_object):
    print('I received an update:', update_object)

client.add_update_handler(my_handler)

# You can also remove the handler at a later point:
client.remove_update_handler(my_handler)

# Or see which handlers are currently added:
# handlers = client.list_update_handlers()
```

An update handler is nothing else than a method accepting a single parameter, the update object to be processed. Please **note** that you should only run **short-running operations** here! Any request you try to invoke from within these will `return None` so the operation ends immediately instead having to wait for it.

Updates will be processed as long as there is at least one handler added, and adding the first handler will trigger a forced synchronization of the update state (manually called through `client.sync_updates()`).

**You cannot invoke requests from within these handlers**. They will all `return None`. The handlers are called from a **read-only thread**, and attempting to invoke a request (hence sending it) will have no effect.

## Reacting to updates

In order to invoke some request upon receiving an update, you need your own thread. If all you need is to react to updates, you may just use the main thread instead creating a new one.

The first step is to tell the `TelegramClient` that we will be actively polling new updates:

```python
client = TelegramClient('myself', api_id, api_hash, process_updates=True)

# Or, if you already have a client
client.updates.polling = True
```

Setting this flag to `True` will also cause the library to process updates, even if no `update_handler` was added. You should generally prefer this if you're going to only have a handler, and the main thread has no other job to do.

Now, you **must** poll updates, or your memory will eventually fill. On your thread (or simply on the main thread) do:

```python
while True:
    # A call to .poll() will block until there's an update available
    update = client.updates.poll()

    # Here you can invoke requests with the client and use the update
    # For instance, we can send a message to ourselves
    client.send_message(myself, 'New update {}'.format(update))
```