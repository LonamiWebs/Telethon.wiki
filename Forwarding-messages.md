The following code will forward several `messages` to `chat`. The messages that will be forwarded are currently in `original_chat`. You can also use a single message, or just their IDs.

```python
client.forward_messages(chat, messages, original_chat)
```