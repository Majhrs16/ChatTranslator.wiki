## Grupo de formato de chat.
Los "Grupos de formatos de chats" son increiblemente utiles y flexibles gracias a su modularidad. No dependen de su estructura tipica, como por ejemplo:
```yaml
formats:
  NombreDelGrupo:
    messages:
    - '{"text": "Aqui van los formatos de mensajes JSON que se enviaran", "color": "#00FF00"}'
    - "#00FF00 Aqui van los formatos de mensajes que se enviaran"

    toolTips:
    - "#00FF7F Aqui van los tooltips que se enviaran"

    sounds:
    - "Aqui van los sonidos que se enviaran"; volumen; pitch(frecuencia)
```

Incluso puedes eliminarlos.

### Nombre del grupo de formato.
Este nombre representa al grupo en si, y para usarlo personalizadamente, debe ser con CoreTranslator y utilizar exactamente el mismo nombre definido.

### ToolTips
Este se traducira siempre y cuando sea diferente el idioma entre el remitente y destinario. Pero al mismo tiempo tendras igualmente acceso a las variables.

--- 

## Variables locales y externas.
Hay que tener en cuenta unas cosas importantes:
- Estos 2 tipos de variable se pueden acceder desde los formatos de mensajes y tooltips entre remitente y destinario.
  - Las modernas `$variables$` seran del destinario tanto para PlaceholderAPI como para las locales.
  - Las `%variables%` clasicas seran del remitente tanto para PlaceholderAPI como para las locales.
- No importa las mAyUsCuLaS, siempre se procesaran(A peticion de DracoHero).
- ChT admite %sub {variables}%.


Variables locales: Sin necesidad de PlaceholderAPI...
- `%ct_expand%` Expande horizontalmente hasta el maximo del ancho del chat(Se puede usar varias veces).
- `%player_name%` Se remplazara por el nombre del remitente.
- `$player_name$` Se remplazara por el nombre del destinario.
- `%ct_messages%` Se remplazara normalmente el mensaje original sin traducir.
- `$ct_messages$` Se remplazara normalmente por el mensaje ya traducido.
- `%ct_lang_source%` Se remplazara por el idioma del remitente.
- `$ct_lang_target$` Se remplazara por el idioma del destinario.

Variables externas:
- Consulta la sección de [CoreTranslator](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-Wiki#coretranslator) para más detalles sobre las variables externas.
- Basicamente cualquier variable de PlaceholderAPI esta disponible en los formatos de mensajes y toolTips.

---

## Ejemplos de uso:
### Sin chat, ideal para lobbys de login ;D
```yaml
formats:
  from:
    messages:
    - "%cot_translate; es; %ct_lang_source%; &cNo esta permitido hablar&f.%"
```

### Chat al estilo clasico!
```yaml
formats:
  from:
    messages:
    - "&f<&b%player_name%&f> &a%ct_messages%"

  to:
    messages:
    - "&f<&b%player_name%&f> &a$ct_messages$"
    toolTips:
    - "&f[&6%ct_lang_source%&f] &a%ct_messages%"
```

### Soporte parcial para otros plugins de chat.

```yaml
formats:
  to:
    messages:
    - '%cot_translate; es; $ct_lang_target$; &6[Traducir]%'
    - ''
    toolTips:
    - '&f[&6%ct_lang_source% &f-> &6$ct_lang_target$&f] &a%ct_messages%'
    sounds:
    - ENTITY_EXPERIENCE_ORB_PICKUP
    - ORB_PICKUP

show-native-chat:
  cancel-event: false
  clear-recipients: false
```

### Personalizacion al maximo con JSON!!

```yaml
formats:
  to:
    messages:
    - '{"text": "", "extra": [{"text": "&a%player_name%", "hoverEvent": {"action": "SHOW_TEXT", "value": "&f[&6%ct_lang_source% &f-> &6$ct_lang_target$&f]"}}, {"text": " &f> "}, {"text": "%ct_messages%", "hoverEvent": {"action": "SHOW_TEXT", "value": "&a%ct_messages%"}}]}'
    toolTips: []
    sounds:
    - ENTITY_EXPERIENCE_ORB_PICKUP
    - ORB_PICKUP
```

### Chat condicionado con ConditionalEvents(Avanzado)
Para este ejemplo en concreto, se necesita unas cuantas dependencias:
- ConditionalEvents
- ChatTranslator
- PlaceholderAPI
  - Luckperms
- Luckperms

Para usar esta configuracion tal cual, debe de tener previamente 3 grupos en Luckperms:
- default) Contiene el prefijo user
- vip) Hereda de default, y contiene el prefijo vip
- owner) Hereda de vip, y contiene el prefijo owner

```yaml
  ConfigPersonalizada_CT_CE:
    type: custom
    custom_event_data:
      event: majhrs16.cht.events.custom.Message
      player_variable: getSender()
      variables_to_capture:
      - '%from_name%;getSenderName()'
      - '%from_messages%;getMessages()'
      - '%from_lang%;getLangSource()'
      - '%from_isCancelled%;isCancelled()'

      - '%to_name%;getTo().getSenderName()'
      - '%to_lang%;getTo().getLangTarget()'
    
    conditions:
    - "'%luckperms_prefix%' != ''"
    - "'%luckperms_prefix%' != '&0[&bUser&0] &b'"
    - '%to_name% == CONSOLE execute to_owner_console'
    - '%from_isCancelled% == true execute cancel_from_and_to'
    - "'%luckperms_prefix%' == 'owner' execute from_owner"
    
    actions:
      cancel_from_and_to:
      - 'cancel_event: true'
      
      from_owner:
      - 'cancel_event: true'
      - 'console_message: %cot_broadcast; [["{from_name}", "from_owner", "{from_messages}", "from_owner", "from_owner", false, "{from_lang}", "{from_lang}", true, true],
        [null, "to_owner", "{from_messages}", "to_owner", "to_owner", false, "{from_lang}", to_lang}", true, true]]%'

      - 'console_message: %cot_sendMessageToDiscord; [["{from_name}", "from_discord", "{from_messages}", "from_discord", "from_discord", false, "{from_lang}", "{from_lang}", true, true],
        ["{from_name}", "to_discord", "{from_messages}", "to_discord", "to_discord", false, "{from_lang}", "{from_lang}", true, true]]%'
      
      to_owner_console:
      - 'cancel_event: true'
      - 'console_message: %cot_sendMessage; [["{from_name}", "from_owner", "{from_messages}", "from_owner", "from_owner", true, "{from_lang}", "{from_lang}", true, true],
        [null, "to_owner_console", "{from_messages}", "to_owner_console", "to_owner_console", false, "{from_lang}", "{to_lang}", true, true]]%'
```

La sintaxis se explica en la seccion dedicada para [CoreTranslator](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-Wiki#coretranslator)

---

## CoreTranslator
Es una expansion para PlaceholderAPI integrada en ChatTranslator, a continuacion se explicara a detalle como usarlo:

Tener en cuenta:
- CoreTranslator soporta %sub {variables}%
- Todo lo que está {encerrado} entre llaves son variables externas proporcionadas por ConditionalEvents(capturadas) o PlaceholderAPI.
- En placeholders como broadcast, en la segunda sub lista, el nick y lang_target deberian ser nulos, ya que estos seran remplazados por el/cada destinario.
- En placeholders como sendMessage, el nick y target_lang pueden ser nulos para hacer referencia a la consola.

Formato de cada grupo de formato en json:

`['Nick', 'formato_del_mensaje', 'mensajes', 'tool_tips', 'sonidos', Boolean cancelado, 'Idioma original', 'Idioma destino', Boolean color, Boolean PlaceholderAPI]`

Otro ejemplo:

`['Notch', 'from', 'Hello world', 'from', 'from', false, 'en', 'es', false, false]`

Otro ejemplo un poco mas realista:

`['Notch', '<%player_name%> %ct_messages%', 'Hello world', '%ct_lang_source%', null, false, 'en', 'es', false, false]`

Notese que:
- Se puede poner (in)directamente el formato.
- Se puede evitar los toolTips y/o sounds estableciendolos como nulos.

### Enviar un mensaje al remitente y destinario.
sendMessage permite enviar un mensaje al remitente y al destinario a la vez(Si no se cancela ninguno antes) en formato JSON.

`%cot_sendMessage; [[remitente], [destinario/consola]]%`

### Traducir un texto.
translate permite traducir un mensaje de un idioma de origen a un idioma de destino.

`%cot_translate; <sourceLang>; <targetLang>; <mensaje>%`

### Enviar un mensaje a Discord usando DST.
sendMessage permite enviar un mensaje a Discord(Si no se cancela ninguno antes) en formato JSON.

`%cot_sendMessageToDiscord; [[remitente], [destinario]]%`

Cabe mencionar que:
- El remitente a pesar de no estar cancelado, nunca se enviara. Solo se usara para acceder a sus variables.
- El destinario seria el mensaje que le llegara a config.discord.channels.chat. Y **NO** A CADA USUARIO.

### Traducir un texto.
translate permite traducir un mensaje de un idioma de origen a un idioma de destino.

`%cot_translate; <sourceLang>; <targetLang>; <mensaje>%`

### Función placeholder para broadcast personalizado
Esta función permite transmitir mensajes personalizados a múltiples jugadores de una manera configurable. Se define mediante el siguiente placeholder:

`%cot_broadcast; [[remitente], [modelo para destinarios]]%`
- remitente: Define el mensaje para el remitente.
- modelo para destinarios: Define el mensaje modelo para aplicarlo a cada destinatario.

### Obtener el idioma de un jugador.
Para obtener el idioma de origen/destino, puedes utilizar: `%cot_getLang_<player_name>%`.

Estos enfoques brindan una forma flexible de transmitir mensajes con diferentes formatos y destinatarios, mientras aprovecha las capacidades de traducción y personalización proporcionadas por ChT.