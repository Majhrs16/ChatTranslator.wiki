Esto nos permite enviar un mensaje a uno o varios canales de Discord (si no se cancela antes el mensaje).

### Sintaxis:
`%cot_sendDiscord; <UUID>; <ChannelID>[ , <ChannelID> , ...]%`

Cabe mencionar que:
- El remitente, a pesar de no ser cancelado, nunca se enviará. Solo se usará para acceder a sus variables.
- Los destinatarios NO son cada usuario. Si no, el canal de Discord especificado.

### Ejemplo:
- `%cot_sendDiscord; <UUID>; 0123654789 , 9876543210,0123456789%`