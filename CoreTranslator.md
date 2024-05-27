# CoreTranslator (CoT)
This is an expansion for PlaceholderAPI integrated into ChatTranslator, explained in detail below how to use it:

Keep in mind:
- CoreTranslator supports %sub {variables}%
- Everything {enclosed} in braces are external variables provided by ConditionalEvents (captured) or PlaceholderAPI.

## Modify a message on the fly.
`cot_var` allows not only reformatting a message on the fly, but also accessing **every function** of the event. This means there is now free rein for your imagination.

Syntax:
`%cot_var; <uuid>; <method>%`

Examples:
`%cot_var; <uuid>; #from.format("from_My_group_format")%`
`%cot_var; <uuid>; #to.format("to_My_group_format")%`
`%cot_var; <uuid>; #to.getMessages().getText(0)%`
`%cot_var; <uuid>; #to.getSenderName()%`

## Send a message to Discord using DST.
sendMessage allows sending a message to Discord (if none are canceled before) in JSON format.

`%cot_sendDiscord; <uuid>%`

It should be mentioned that:
- The sender, despite not being canceled, will never be sent. It will only be used to access its variables.
- The recipient would be the message that reaches config.discord.channels.chat. And **NOT** TO EACH USER.

## Send a message to the sender and recipient.
sendMessage allows sending a new message to both the sender and the recipient at the same time (if none are canceled before).

`%cot_send; <uuid>%`

## Placeholder function for custom broadcast
This function allows broadcasting a custom model to multiple players in a very configurable way.

`%cot_broadcast; <uuid>%`

Remember that the model must be built like this:
- from: A normal format.
- to: The sender and targetLang should be `null`, as they will be replaced by each recipient's.

## Translate a text.
Translate allows only translating a message from one language to another.

`%cot_translate; <sourceLang>; <targetLang>; <mensaje>%`

## Get a player's language.
To get a player's language, you can use: `%cot_lang; <player_name>%`.

---

These approaches provide a flexible way to convey messages with different formats and recipients while leveraging the translation and customization capabilities provided by ChT. For more details on the available methods, you can consult the [Wiki API](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-API#clase-message) section `Message Class`.
```
