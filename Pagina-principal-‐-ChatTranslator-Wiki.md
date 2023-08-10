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

Incluso pueden estar vacios, aun que seria un poco XD.

### Nombre del grupo del formato.
Este nombre representa al grupo en si, y para usarlo debe ser con CoT y usar textualmente el mismo nombre definido.

### formats.toolTips
Este se traducira siempre y cuando sea diferente el idioma entre el remitente y destinario. Pero al mismo tiempo tendras igualmente acceso a las variables(BETA).

## Variables locales y externas.
Hay que tener en cuenta una cosa de sutal importancia. Las `%variables%` clasicas seran del remitente tanto para PAPI como para las locales. Por otro lado, Las modernas `$variables$` seran del destinario tanto para PAPI como para las locales. Y por ultimo, estos 2 tipos de variable se pueden acceder desde tooltips y mensajes entre destinario y remitente. Ah casi lo olvido! No importa LAS MAYUS o minusculas, siempre se procesaran(A peticion de DracoHero).

Variables locales:
- `%player_name%` Incluso sin PAPI, se remplazara por el nombre del remitente.
- `$player_name$` Incluso sin PAPI, se remplazara por el nombre del destinario.
- `%ct_messages%` Se remplazara por el mensaje original sin traducir.
- `$ct_messages$` Se remplazara por el mensaje ya traducido.
- `%ct_lang_source%` Se remplazara por el idioma del remitente.
- `$ct_lang_target$` Se remplazara por el idioma del destinario.

Variables externas:
- Mire el apartado de [CoT](CoT)
- Basicamente cualquier variable de PAPI esta disponible en los tooltips y messages.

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
    - "%ct_papiParse; {from_name}; luckperms_prefix% == vip execute from"
    actions:
      from:
      - 'cancel_event: true'
      - 'console_message: %ct_broadcast_[["{from_name}", "from_personalized", "{from_messages}", "from_personalized", "from_personalized", false, "es", true, true], ["", "to_personalized", "{from_messages}", "to_personalized", "to_personalized", false, "", true, true], ["", "to_personalized", "{from_messages}", "to_personalized", "to_personalized", false, "", true, true]]%'
```

La sintaxis se explica en la seccion dedicada para [CoT](CoT)

## CoreTranslator(CoT)
Es una expansion para PAPI integrada en ChatTranslator, a continuacion se explicara a detalle como usarlo:

Tener en cuenta:
- Todo lo que está {encerrado} son variables externas proporcionadas por CE o PAPI.
- CoT soporta sub {variables}

### sendMessage
Aqui tenemos 2 grupos de formato para el remitente y destinario respectivamente. El separador es la coma(,) que esta entre cada sub lista: `[...], [...]`

`%ct_sendMessage_[['{from_name}', 'formato_del_mensaje', 'mensajes', 'tool_tips', 'sonidos', Boolean cancelado, '{from_lang}', Boolean color, Boolean PAPI], ['{to_name}', 'configuación_guardada_en_ChT', 'mensajes', 'configuacion_guardada_en_ChT', 'configuacion_guardada_en_ChT', Boolean cancelado, '{to_lang}', Boolean color, Boolean PAPI]]%`

### translate
Sin mas que decir...

`%ct_translate; <sourceLang>; <targetLang>; <mensaje>%`

### getLang
Para extraer el source/target Lang se puede utilizar `%ct_getLang_<player_name>%`.