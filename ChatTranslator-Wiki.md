## Grupo de formato de chat.
Los "Grupos de formatos de chats" son increiblemente utiles y flexibles gracias a su modularidad, No dependen de su estructura tipica, como por ejemplo:
```yaml
formats:
  NombreDelGrupo:
    messages:
    - "Aqui van los mensajes que se enviaran"
    toolTips:
    - "Aqui van los tooltips que se enviaran"
    sounds:
    - "Aqui van los sonidos que se enviaran"
```

Incluso pueden estar vacíos, aunque sería un poco... xd.

### Nombre del grupo del formato.
Este nombre representa al grupo en si, y para usarlo, debe ser con CoT y utilizar exactamente el mismo nombre definido.

### formats.toolTips
Este se traducira siempre y cuando sea diferente el idioma entre el remitente y destinario. Pero al mismo tiempo tendras igualmente acceso a las variables(BETA).

## Variables locales y externas.
Hay que tener en cuenta unas cosas importantes:
- Estos 2 tipos de variable se pueden acceder desde tooltips y mensajes entre destinario y remitente.
  - Las modernas `$variables$` seran del destinario tanto para PAPI como para las locales.
  - Las `%variables%` clasicas seran del remitente tanto para PAPI como para las locales.
- No importa las MAYUS o minusculas, siempre se procesaran(A peticion de DracoHero).
- ChT admite sub {variables}.


Variables locales:
- `%ct_expand%` Expande horizontalmente hasta el maximo del ancho del chat(Se puede usar varias veces).
- `%player_name%` Incluso sin PAPI, se remplazara por el nombre del remitente.
- `$player_name$` Incluso sin PAPI, se remplazara por el nombre del destinario.
- `%ct_messages%` Se remplazara por el mensaje original sin traducir.
- `$ct_messages$` Se remplazara por el mensaje ya traducido.
- `%ct_lang_source%` Se remplazara por el idioma del remitente.
- `$ct_lang_target$` Se remplazara por el idioma del destinario.

Variables externas:
- Consulta la sección de [CoT](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-Wiki#coretranslatorcot) para más detalles sobre las variables externas.
- Basicamente cualquier variable de PAPI esta disponible en formats.messages y formats.toolTips.

## Ejemplos de uso:
### Sin chat, ideal para lobbys de login ;D
```yaml
formats:
  from:
    messages:
    - "&cNo permitido chatear&f."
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

Para que esto funcione correctamente, por favor instalar la dependencia: [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) junto con su expansion Player para facilitar la deteccion del idioma y evitar crashes.​

```yaml
formats:
  to:
    messages:
    - '%ct_translate; es; $ct_lang_target$; &6[Traducir]%'
    - ''
    toolTips:
    - '&f[&6%ct_lang_source% &f-> &6$ct_lang_target$&f] &a$ct_messages$'
    sounds:
    - ENTITY_EXPERIENCE_ORB_PICKUP
    - ORB_PICKUP

show-native-chat:
  cancel-event: false
  clear-recipients: false
```

### Chat condicionado(Avanzado)
Para este ejemplo en concreto, se necesita unas cuantas dependencias:
- ConditionalEvents
- ChatTranslator
- PlaceholderAPI
  - Luckperms
  - Player (Solo para evitar fallos)
- Luckperms

ADVERTENCIA: Esto cambiara ligeramente en la v1.7.4.

```yaml
  Config_personalizada_ChT:
    type: custom
    custom_event_data:
      event: majhrs16.cht.events.custom.Message
      player_variable: getPlayer()
      variables_to_capture:
      - '%from_name%;getFather().getPlayerName()'
      - '%from_messages%;getFather().getMessages()'
      - '%from_lang%;getFather().getLang()'
      - '%to_name%;getPlayerName()'
      - '%to_messages%;getMessages()'
      - '%to_lang%;getLang()'
    conditions:
    - "%ct_papiParse; {from_name}; luckperms_prefix% == vip execute vip"
    actions:
      vip:
      - 'cancel_event: true'
      - 'console_message: %ct_broadcast_[["{from_name}", "from_vip", "{from_messages}", "from_vip", "from_vip", false, "{from_lang}", true, true], ["", "to_vip", "{from_messages}", "to_vip", "to_vip", false, "", true, true], ["", "to_vip", "{from_messages}", "to_vip", "to_vip", false, "", true, true]]%'
```

La sintaxis se explica en la seccion dedicada para [CoT](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-Wiki#coretranslatorcot)

## CoreTranslator(CoT)
Es una expansion para PAPI integrada en ChatTranslator, a continuacion se explicara a detalle como usarlo:

Tener en cuenta:
- CoT soporta sub {variables}
- Todo lo que está {encerrado} son variables externas proporcionadas por CE o PAPI.

Formato de cada grupo de formato en json:

`['Nick', 'formato_del_mensaje', 'mensajes', 'tool_tips', 'sonidos', Boolean cancelado, 'Codigo de idioma', Boolean color, Boolean PAPI]`

Otro ejemplo:

`['Notch', 'from', 'Hello world', 'from', 'from', false, 'en', false, false]`

Otro ejemplo un poco mas realista:

`['Notch', '<%player_name%> %ct_messages%', 'Hello world', '%ct_lang_source%', '', false, 'en', false, false]`

Notese que se puede poner (in)directamente el formato.

### sendMessage
sendMessage permite enviar un mensaje al destinario(Si no se cancela) y al destinario(Si no se cancela) a la vez.

`%ct_sendMessage_[[remitente], [destinario]]%`

### translate
translate permite traducir un mensaje de un idioma de origen a un idioma de destino.

`%ct_translate; <sourceLang>; <targetLang>; <mensaje>%`

### Función placeholder para broadcast personalizado
Esta función permite transmitir mensajes personalizados a múltiples jugadores de una manera configurable. Se define mediante el siguiente placeholder:

`%ct_broadcast_[[from], [to], [term]]%`
from: Define el mensaje y sus detalles para el remitente.
to: Define el mensaje y sus detalles para los destinatarios.
term: Define el mensaje y sus detalles para una entidad específica (por ejemplo, la consola).

Este enfoque brinda una forma flexible de transmitir mensajes con diferentes formatos y destinatarios, mientras aprovecha las capacidades de traducción y personalización proporcionadas por el plugin ChatTranslator.

### getLang
Para obtener el idioma de origen/destino, puedes utilizar: `%ct_getLang_<player_name>%`.