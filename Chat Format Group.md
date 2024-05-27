Chat Format Groups are incredibly useful and powerful even without full modularity as in previous versions.

```yaml
FormatGroupName:
  messages:
    texts:
      - "This will be translated!"

    formats:
      - '{"text": "Here are the JSON message formats that will be sent", "color": "#FF0000"}'
      - "#00FF00 Here are the message formats that will be sent"
      - "&9This will not be translated, {0}"

  toolTips:
    formats:
      - "#00FF7F Here are the tooltips that will be sent"

  sounds:
    <Here goes the sound name>:
      volume: 1
      pitch: 1

    ORB_PICKUP:
      volume: 1
      pitch: 1
```

---

# Local and External Variables.
Important things to note:
- These 2 types of variables can be accessed from message formats and tooltips between sender and recipient.
	- Modern `$variables$` will be for the recipient for both PlaceholderAPI and local ones.
	- Classic `%variables%` will be for the sender for both PlaceholderAPI and local ones.
- Case doesn't matter, they will always be processed (At the request of DracoHero).
- ChT supports %sub {variables}%.

Local variables: Without the need for PlaceholderAPI...
- `%ct_expand%` Expands horizontally to the maximum width of the chat (Can be used multiple times).
- `%player_name%` Will be replaced by the sender's name.
- `$player_name$` Will be replaced by the recipient's name.
- `%ct_messages%` Will normally be replaced by the original untranslated messages.
- `$ct_messages$` Will normally be replaced by the already translated messages.
- `%ct_toolTips%` Will normally be replaced by the original untranslated tooltips.
- `$ct_toolTips$` Will normally be replaced by the already translated tooltips.
- `%ct_lang_source%` Will be replaced by the sender's initial language.
- `$ct_lang_source$` Will be replaced by the recipient's initial language.
- `%ct_lang_target%` Will be replaced by the sender's target language.
- `$ct_lang_target$` Will be replaced by the recipient's target language.

External variables:
- Consult the [[CoreTranslator|CoreTranslator-(cot)]] section for more details on external variables.
- Basically any PlaceholderAPI variable is available in message formats and tooltips.
