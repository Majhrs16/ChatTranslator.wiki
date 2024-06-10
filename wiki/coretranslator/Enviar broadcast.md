Esta función permite hacer un broadcast de un modelo de chat personalizado a todos los jugadores.

### Sintaxis:

`%cot_broadcast; <UUID>%`

Recuerda que el modelo debe construirse de esta manera:
- from: Un grupo de formato normal.
- to: ~~El sender y targetLang deben ser preferiblemente `null`, ya que se reemplazarán por los de cada destinatario, de lo contrario se forzara cada parametro en cada destinario~~. (**Próximamente**)

### Ejemplo:

```yaml
actions:
- '%cot_set; nuevo_uuid; {cot_new}%'

- '%cot_var; {cot_get; nuevo_uuid}; #from.format("from_My_group_format")%'
- '%cot_var; {cot_get; nuevo_uuid}; #to.format("to_My_group_format")%'
- '%cot_var; {cot_get; nuevo_uuid}; #to.setLangTarget((String) null)%'

- '%cot_broadcast; {cot_get; nuevo_uuid}%'
```
