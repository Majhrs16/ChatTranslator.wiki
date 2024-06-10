`cot_var` no solo permite reformatear un mensaje sobre la marcha, sino también acceder a **cada función** del evento. Esto significa que ahora tienes total libertad para usar tu imaginación.

### Sintaxis:

`%cot_var; <UUID>; <MÉTODO>%`

### Ejemplos:

- `%cot_var; <UUID>; #from.format("from_My_group_format")%`
- `%cot_var; <UUID>; #to.format("to_My_group_format")%`
- `%cot_var; <UUID>; #to.getMessages().getText(0)%`
- `%cot_var; <UUID>; #to.getSenderName()%`
