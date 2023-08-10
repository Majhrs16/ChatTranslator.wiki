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