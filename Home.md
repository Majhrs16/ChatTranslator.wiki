[English](https://translate.google.com/translate?sl=es&tl=en&u=https://github.com/Majhrs16/ChatTranslator/wiki&client=webapp) | [Español](https://translate.google.com/translate?sl=es&tl=es&u=https://github.com/Majhrs16/ChatTranslator/wiki&client=webapp)

# Preguntas frecuentes:

## ¿Qué son y cómo uso los textos?
   Los textos se traducirán si el idioma del remitente y el destinatario son diferentes. Puedes acceder a ellos de dos formas:
   - **Todo en uno (poco recomendable):**
     - Obtener los mensajes del remitente: `%ct_messages%`
     - Obtener los mensajes del destinatario: `$ct_messages$`
   - **Por separado (recomendable):**
     - Obtener los mensajes del grupo de formato actual: `{index}`

   ¿Qué es el `index`? Es el número (contando desde 0) del texto.

## ¿Por qué ya no hay soporte de actualización del antiguo archivo `messages.yml`?**
   Debido a tantos cambios en ese archivo, actualizarlo se ha vuelto complicado. Sin embargo, intentaré mantenerlo actualizado a partir de ahora.

## ¿Qué compone un chat?
   Un chat está formado por los grupos de formatos `from` y `to` (y otros `to` si están presentes).

## ¿Qué es `from` y `to`?
   Normalmente, se refiere al remitente y al destinatario, respectivamente. Aunque también puede referirse a los grupos de formatos `from` y `to`.

## ¿Cómo actualizo de la v1.7.12 a la v2.0?
   Recomiendo encarecidamente respaldar tus configuraciones y hacer la actualización manualmente. El plugin debería ser capaz de actualizarse automáticamente, pero si notas errores en comparación con antes, es recomendable hacerlo manualmente.

   En cualquier caso, hasta el 1 de enero de 2025, proporcionaré soporte manual para actualizaciones de los **formatos**, no del archivo `messages.yml`. Si necesitas más información, no dudes en contactarme a través de Discord.
