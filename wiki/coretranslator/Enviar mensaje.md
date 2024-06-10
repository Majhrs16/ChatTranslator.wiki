Este método nos permite enviar un mensaje tanto al remitente como al destinatario al mismo tiempo (si no se cancela ninguno antes).

### Sintaxis:

`%cot_send; <UUID>%`

### Ejemplo:

```yaml
actions:
- '%cot_set; nuevo_uuid; {cot_new}%'
- '%cot_var; {cot_get; nuevo_uuid}; #from.format("from_My_group_format")%'
- '%cot_send; {cot_get; nuevo_uuid}%'
```