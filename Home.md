# ChatTranslator API

ChatTranslator API es una herramienta para desarrolladores que permite utilizar la funcionalidad del complemento ChatTranslator en otros complementos de Bukkit/Spigot. Con esta API, podrás traducir mensajes de chat en tiempo real y personalizar el formato de los mensajes para adaptarlos a las necesidades de tu servidor.

## Uso de la API

Para utilizar la API de ChatTranslator, primero debes asegurarte de tener el complemento ChatTranslator instalado en tu servidor. Luego, puedes acceder a la API utilizando el siguiente código:

```java
API API = new API();
```

### Obtener el idioma de un jugador:

```java
String lang = API.getLang(Player player);
```

Esta función te permite obtener el idioma del jugador pasado como argumento. Si el jugador no tiene un idioma configurado, se utilizará el idioma predeterminado definido en la configuración del complemento.

### Enviar un mensaje traducido a varios jugadores:

Esta función te permite enviar un mensaje traducido a varios jugadores al mismo tiempo. Existen dos variantes del método `broadcast` con diferentes usos:

1. `broadcast(Message from, List<Message> tos)`

   Esta variante te permite enviar un mensaje original traducido a una lista de mensajes destinatarios personalizados. El parámetro `from` representa el mensaje original que se traducirá, mientras que el parámetro `tos` es una lista de objetos de la clase `Message`, cada uno representando un destinatario diferente. Puedes personalizar cada mensaje destinatario utilizando objetos `Message` y agregarlos a la lista `tos`. Luego, la función se encargará de enviar el mensaje original traducido a cada uno de los destinatarios de la lista.

   Ejemplo de uso:

```java
Message from = new Message(...); // Crear el mensaje original
List<Message> tos = new ArrayList<>();
Message destinario1 = new Message(...); // Crear el mensaje personalizado para el destinario 1
Message destinario2 = new Message(...); // Crear el mensaje personalizado para el destinario 2
tos.add(destinario1);
tos.add(destinario2);
API.broadcast(from, tos); // Enviar el mensaje original traducido a los destinatarios personalizados
```

2. `broadcast(Message from, Message to_model)`

   Esta variante te permite enviar un mensaje original traducido a varios jugadores. El parámetro `from` representa el mensaje original que se traducirá, mientras que `to_model` es un modelo de mensaje que se enviará a los jugadores. Puedes personalizar el mensaje modelo utilizando un objeto de la clase `Message`. La función se encargará de clonar el mensaje modelo para cada jugador en línea y luego modificarlo en función de cada jugador antes de enviarlo.

   **Ejemplo de uso:**

   ```java
   Message from = new Message(...); // Crear el mensaje original
   Message to_model = new Message(...); // Crear el mensaje modelo
   API.broadcast(from, to_model); // Enviar el mensaje original traducido a todos los jugadores en línea usando el mensaje modelo
   ```

En ambos casos, los mensajes se enviarán a los destinatarios especificados con sus respectivas traducciones y personalizaciones.

### Establecer el idioma de un jugador:

```java
void setLang(Player player, String lang);
```

Este método te permite establecer el idioma de un jugador específico. Puedes utilizarlo para cambiar el idioma de un jugador en tiempo real o para configurar manualmente el idioma de un jugador antes de enviarle un mensaje traducido.

Parámetros:
- `player`: El jugador al que se le establecerá el idioma.
- `lang`: El idioma que deseas establecer para el jugador. Debe ser un código de idioma válido, por ejemplo, "es" para español, "en" para inglés, etc.

**Ejemplo de uso:**

```java
Player player = ... // Obtener el jugador al que se le establecerá el idioma
String lang = "es"; // Idioma español
API.setLang(player, lang); // Establecer el idioma del jugador
```

Con este método, puedes asegurarte de que cada jugador tenga el idioma correcto configurado y recibir mensajes traducidos en su idioma preferido.

## Clase Message

La clase `Message` es una clase personalizada que te permite construir y manipular mensajes de chat personalizados. Tiene varios métodos y atributos para facilitar la personalización de mensajes. A continuación, se describen los métodos más importantes:

### Constructor

```java
Message();
```

El constructor de la clase `Message` crea una instancia vacía del mensaje sin ningún formato o contenido.

### Métodos de configuración del mensaje

```java
void setMessageFormat(String message_format);
void setMessages(String messages);
void setToolTips(String tool_tips);
void setSounds(String sounds);
void setShow(Boolean show);
void setLang(String lang);
void setFormatMessage(Boolean format_papi);
void setColorPersonalized(Boolean color);
```

Estos métodos te permiten configurar diferentes aspectos del mensaje:

- `setMessageFormat`: Establece el formato del mensaje principal.
- `setMessages`: Establece el contenido del mensaje.
- `setToolTips`: Establece los tooltips para el mensaje.
- `setSounds`: Establece los sonidos asociados al mensaje.
- `setShow`: Indica si el mensaje se mostrará o no.
- `setLang`: Establece el idioma del mensaje.
- `setFormatMessage`: Indica si se utilizará PlaceholderAPI para formatear el mensaje.
- `setColorPersonalized`: Indica si se mantendrán los colores personalizados del jugador en el mensaje.

### Métodos de obtención del mensaje

```java
String getMessageFormat();
String getMessages();
String getToolTips();
String getSounds();
Boolean getShow();
String getLang();
Boolean getFormatMessage();
Boolean getColorPersonalized();
```

Estos métodos te permiten obtener los valores actuales de los atributos del mensaje.

### Clonación del mensaje

```java
Message clone();
```

Este método crea una copia exacta del mensaje actual, lo que te permite modificar la copia sin afectar al mensaje original.

### Método toString

```java
String toString();
```

Este método devuelve una representación en formato JSON del mensaje actual. Es útil para guardar y cargar mensajes desde y hacia archivos de configuración.

### Método `valueOf`

```java
Message valueOf(String data);
```

El método `valueOf` es una función estática que te permite crear una instancia de la clase `Message` a partir de una cadena de datos en formato JSON. Esta función es útil cuando deseas cargar mensajes desde archivos de configuración o guardar mensajes en una base de datos.

El parámetro `data` debe ser una cadena de datos en formato JSON que contenga la información necesaria para construir el mensaje. La cadena debe estar en el siguiente formato:

```json
["player_name", "message_format", "messages", "tool_tips", "sounds", "show", "lang", "color", "format_papi"]
```

- `player_name`: El nombre del jugador al que se enviará el mensaje.
- `message_format`: El formato del mensaje principal.
- `messages`: El contenido del mensaje.
- `tool_tips`: Los tooltips asociados al mensaje.
- `sounds`: Los sonidos asociados al mensaje.
- `show`: Un valor booleano que indica si el mensaje se mostrará o no.
- `lang`: El idioma del mensaje.
- `color`: Un valor booleano que indica si se mantendrán los colores personalizados del jugador en el mensaje.
- `format_papi`: Un valor booleano que indica si se utilizará PlaceholderAPI para formatear el mensaje.

Este método te permite cargar mensajes previamente guardados y utilizarlos como modelos para enviar mensajes personalizados a los jugadores.

---