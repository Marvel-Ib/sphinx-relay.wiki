## tribes

group type = 2

### joining

Scanning QR code will give you sphinx.chat://?action=tribe&uuid=xxxxx&host=tribes.sphinx.chat

Then you can call https://{host}/tribes/{uuid} to get the full details to display:
```
{
  name,
  description,
  img,
  groupKey,
  host,
  uuid,
  priceToJoin,
  pricePerMessage,
}
```
To actually join, you can POST to /tribe with the **name**,**uuid**,**group_key**,**host**,**img**,**amount** (amount is the priceToJoin), which will add that chat to your relay DB, and subscribe you to the group chat.

### creating tribe

same POST to /group, with new params:
```js
{
  is_tribe: true,   // lets just keep this true to start
  is_listed: true,  // lets just keep this true to start
  price_per_message: 100,
  price_to_join: 100,
  img: "https://asdf", // image URL
  description: "hi",
  tags: ["Bitcoin","Sphinx","Lightning"]
}
```


### sending message

Rather than encrypting with the recipient's contact_key, you need to encrypt using the group_key of the group. And send a dictionary with {chat_id: encrypted_message} as the remote_text_map same as always. 

### displaying messages:

The "contact" for a message might NOT be in relay contacts table, or in device DB. Because of this, simply show the alias attached to the message 


### create tribe
![](http://evan.cool/imgz/create_tribe.png)

### join tribe
![](http://evan.cool/imgz/join_tribe.png)

### tags
![](http://evan.cool/imgz/tags.png)