Esta es una expansión para PlaceholderAPI integrada en ChatTranslator, explicada en detalle a continuación sobre cómo usarla:

Ten en cuenta:
- CoreTranslator admite %sub {variables}%
- Todo lo que está {encerrado} entre llaves son variables externas proporcionadas por ConditionalEvents (capturadas) o PlaceholderAPI.

## Modificar un mensaje sobre la marcha.
`cot_var` no solo permite reformatear un mensaje sobre la marcha, sino también acceder a **cada función** del evento. Esto significa que ahora tienes total libertad para usar tu imaginación.

Sintaxis:
`%cot_var; <uuid>; <método>%`

Ejemplos:
- `%cot_var; <uuid>; #from.format("from_My_group_format")%`
- `%cot_var; <uuid>; #to.format("to_My_group_format")%`
- `%cot_var; <uuid>; #to.getMessages().getText(0)%`
- `%cot_var; <uuid>; #to.getSenderName()%`

## Enviar un mensaje a Discord.
sendMessage permite enviar un mensaje a Discord (si no se cancela antes) en formato JSON.

`%cot_sendDiscord; <uuid>%`

Cabe mencionar que:
- El remitente, a pesar de no ser cancelado, nunca se enviará. Solo se usará para acceder a sus variables.
- El destinatario sería el mensaje que llega a config.discord.channels.chat. Y **NO** A CADA USUARIO.

## Enviar un mensaje al remitente y al destinatario.
sendMessage permite enviar un nuevo mensaje tanto al remitente como al destinatario al mismo tiempo (si no se cancela antes).

`%cot_send; <uuid>%`

## Enviar un mensaje a todos.
Esta función permite transmitir un modelo personalizado a varios jugadores de una manera muy configurable.

`%cot_broadcast; <uuid>%`

Recuerda que el modelo debe construirse de esta manera:
- from: Un formato normal.
- to: El remitente y targetLang deben ser `null`, ya que se reemplazarán por los de cada destinatario.

## Traducir un texto.
Translate permite traducir solo un mensaje de un idioma a otro.

`%cot_translate; <sourceLang>; <targetLang>; <mensaje>%`

## Obtener el idioma de un jugador.
Para obtener el idioma de un jugador, puedes usar: `%cot_lang; <nombre_del_jugador>%`.

---

Estos enfoques proporcionan una forma flexible de transmitir mensajes con diferentes formatos y destinatarios, aprovechando las capacidades de traducción y personalización proporcionadas por ChT. Para obtener más detalles sobre los métodos disponibles, puedes consultar la sección [API del Wiki](https://github.com/Majhrs16/ChatTranslator/wiki/ChatTranslator-API#clase-message) "Clase Message".