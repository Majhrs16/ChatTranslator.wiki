## No chat, ideal for login lobbies ;D
```yaml
from:
  sourceLang: es
  messages:
    texts:
      - "No esta permitido hablar"

    formats:
      - "&c{0}&f."
```

## Classic style chat!

```yaml
from:
  messages:
    formats:
      - "&f<&b%player_name%&f> &a%ct_messages%"

to:
  messages:
    formats:
      - "&f<&b%player_name%&f> &a$ct_messages$"

  toolTips:
    formats:
      - "&f[&6%ct_lang_source%&f] &a%ct_messages%"
```

## Partial support for other chat plugins.
PlaceholderAPI is required for this example.

```yaml
# FORMATS.yml
to:
  messages:
    formats:
    - '&e[&6%cot_translate; en; %ct_lang_target%; Translated%&e]'
    - ''

  toolTips:
    formats:
    - '&f[&6%ct_lang_source% &f-> &6$ct_lang_target$&f] &a%ct_messages%'

  sounds:
    ENTITY_EXPERIENCE_ORB_PICKUP:
      volume: 1
      pitch: 1

    ORB_PICKUP:
      volume: 1
      pitch: 1

# CONFIG.yml
show-native-chat:
  cancel-event: false
  clear-recipients: false
```

## Maximum customization with JSON!!

```yaml
to:
  messages:
    formats:
      - '{"text": "", "extra": [{"text": "&a%player_name%", "hoverEvent": {"action": "SHOW_TEXT", "value": "&f[&6%ct_lang_source% &f-> &6$ct_lang_target$&f]"}}, {"text": " &f> "}, {"text": "%ct_messages%", "hoverEvent": {"action": "SHOW_TEXT", "value": "&a%ct_messages%"}}]}'

  toolTips:
    texts: []
    formats: []

  sounds:
    ENTITY_EXPERIENCE_ORB_PICKUP:
      volume: 1
      pitch: 1

    ORB_PICKUP:
      volume: 1
      pitch: 1
```

## Conditional chat with ConditionalEvents (Advanced)
For this particular example, a few dependencies are needed:
- ConditionalEvents
- ChatTranslator
- PlaceholderAPI
	- Luckperms
- Luckperms

To use this configuration as is, you must have 2 groups in Luckperms beforehand:
- default
- owner

And two group formats in `formats.yml` of ChatTranslator, named: `from_owner` and `to_owner`.

```yaml
  ChT_Enhancer:
    type: custom
    custom_event_data:
      event: me.majhrs16.cht.events.custom.Message
      player_variable: getSender()
      variables_to_capture:
        - '%uuid%;getUUID()'
        - '%last_path%;getLastFormatPath()'

    conditions:
      - "%last_path% !contains mention"
      - "%luckperms_in_group_default% equals no"
      - "%luckperms_in_group_owner% equals yes execute owner"
    
    actions:
      owner:
        - 'console_message: %cot_var; {uuid}; #from.format("from_owner")%'
        - 'console_message: %cot_var; {uuid}; #to.format("to_owner")%'
```