from telethon import TelegramClient
from telethon.tl.functions.account import SetPrivacyRequest
from telethon.tl.types import InputPrivacyKeyStatusTimestamp, InputPrivacyValueAllowUsers,\
    InputPrivacyValueDisallowAll

client = TelegramClient(session, api_id, api_hash).start()
bff = client.get_input_entity('@best_friend')

key = InputPrivacyKeyStatusTimestamp()  # working with last seen privacy

rule = InputPrivacyValueDisallowAll()  # main rule is to disallow everyone
exceptions = InputPrivacyValueAllowUsers([bff])  # more people can be allowed
values = [rule, exceptions]

client(SetPrivacyRequest(key, values))