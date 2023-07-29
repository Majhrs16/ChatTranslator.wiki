# ChatTranslator API

ChatTranslator API es una herramienta para desarrolladores que permite utilizar la funcionalidad del complemento ChatTranslator en otros complementos de Bukkit/Spigot. Con esta API, podrás traducir mensajes de chat en tiempo real y personalizar el formato de los mensajes para adaptarlos a las necesidades de tu servidor.

## Uso de la API

Para utilizar la API de ChatTranslator, primero debes asegurarte de tener el complemento ChatTranslator instalado en tu servidor. Luego, puedes acceder a la API utilizando el siguiente código:

```java
import majhrs16.ct.translator.API.API;

API API = new API();
```

Aun que se recomienda definir y asignar la instancia en la clase en vez de en la funcion, solo por optimizacion :)

```java
class Ejemplo {
    private API API = new API();

    ...
]
```

### Obtener el idioma de un jugador:

```java
String lang = API.getLang(CommandSender player_o_consola);
```

Esta función te permite obtener el idioma del jugador o consola pasado como argumento. Si el jugador/consola no tiene un idioma configurado, se intentara usar el idioma de su Minecraft SOLO si esta instalado PAPI, sino se utilizará el idioma predeterminado definido en la configuración del plugin.

### Enviar un mensaje traducido a varios jugadores:

Esta función te permite enviar un mensaje personalizado al remitente y a los destinarios al mismo tiempo. Existen dos variantes del método `broadcast` con diferentes usos:

1. `broadcast(List<Message> messages)`

   Esta variante te permite enviar un mensaje a una lista de mensajes destinatarios personalizados. El parámetro `messages` es una lista de objetos de la clase `Message`, cada uno representando un destinatario diferente, Tambien cada uno contiene el remitente(Father). y Puedes personalizar cada destinatario utilizando los metodos de la clase `Message` y agregarlos a la lista `messages`. Luego, la función se encargará de enviar el mensaje original para traducirlo(Opcional) al remitente y a cada uno de los destinatarios de la lista.

   Ejemplo de uso:

```java
Message from = new Message(...); // Crear el mensaje original
    from.setMessageFormat("%ct_messages%"); // NO traducir el mensaje para el remitente.

List<Message> tos = new ArrayList<>();
Message destinario1 = new Message(); // Crear el mensaje personalizado para el destinario 1
    destinario1.setFather(from);
    destinario1.setMessageFormat("$ct_messages$"); // Si traducir el mensaje para el destinario 1.
tos.add(destinario1);

Message destinario2 = new Message(from, ...); // Crear el mensaje personalizado para el destinario 2
tos.add(destinario2);

API.broadcast(tos); // Enviar los mensajes personalizados a el remitente y destinatarios.
```

2. `broadcast(Message to_model)`

   Esta variante es similar a la anterior. Te permite enviar un mensaje a todos los jugadores mas facilmente. El parámetro `to_model` es un modelo de mensaje que se enviará a todos los jugadores online. La función se encargará de clonar inicialmente el mensaje modelo y luego modificarlo en función de cada jugador antes de enviarlo.

   **Ejemplo de uso:**

   ```java
   Message from = new Message(...); // Crear el mensaje para el remitente.
   Message to_model = new Message(from, ...); // Crear el mensaje modelo para los destinarios.
   API.broadcast(to_model); // Enviar el mensaje de cada objeto Message a todos los jugadores en línea(Incluyendo from) usando el mensaje modelo.
   ```

En ambos casos, los mensajes se enviarán a los destinatarios especificados con sus respectivas traducciones y personalizaciones.

### Establecer el idioma de un jugador:

```java
void setLang(CommandSender player_o_consola, String lang);
```

Este método te permite establecer el idioma de un jugador específico. Puedes utilizarlo para cambiar el idioma de un jugador en tiempo real o para configurar manualmente el idioma de un jugador antes de enviarle un mensaje traducido.

Parámetros:
- `player_o_consola`: El jugador o consola al que se le establecerá el idioma.
- `lang`: El idioma que deseas establecer. Debe ser un código de idioma válido, por ejemplo, "es" para español, "en" para inglés, etc.

**Ejemplo de uso:**

```java
Player player = ... // Obtener el jugador al que se le establecerá el idioma
String lang = "es"; // Idioma español
API.setLang(player, lang); // Establecer el idioma del jugador

CommandSender consola = ... // Obtener el jugador al que se le establecerá el idioma
String lang = "es"; // Idioma español
API.setLang(consola, lang); // Establecer el idioma del jugador
```

Con este método, puedes asegurarte de que cada jugador o la consola tenga el idioma correcto configurado y recibir mensajes traducidos en su idioma preferido.

## Clase Message

La clase `Message` es un un evento custom que te permite construir y manipular mensajes de chat personalizados. Tiene varios métodos y atributos para facilitar la personalización de mensajes. A continuación, se describen los métodos más importantes:

### Constructores

```java
Message(); // Por defecto no estara cancelado pero estara totalmente vacio.

Message(
	Message father,
	CommandSender sender,
	String message_format,
	String messages,
	String tool_tips,
	String sounds,
	Boolean isCancelled,

	String lang,

	Boolean color,
	Boolean format_papi
);
```

### Métodos de configuración del mensaje

```java
void setMessageFormat(String message_format);
void setMessages(String messages);
void setToolTips(String tool_tips);
void setSounds(String sounds);
void setCancelled(Boolean isCancelled);

void setLang(String lang);

void setFormatMessage(Boolean format_papi);
void setColorPersonalized(Boolean color);
```

Estos métodos te permiten configurar diferentes aspectos del mensaje:

- `setMessageFormat`: Establece el formato del mensaje principal.
- `setMessages`: Establece el contenido del mensaje.
- `setToolTips`: Establece los tooltips para el mensaje.
- `setSounds`: Establece los sonidos asociados al mensaje.
- `setCancelled`: Indica si el mensaje se mostrará o no.
- `setLang`: Establece el idioma del mensaje.
- `setFormatMessage`: Indica si se utilizará PlaceholderAPI para formatear el mensaje.
- `setColorPersonalized`: Indica si se mantendrán los colores personalizados del jugador en el mensaje.

### Métodos de obtención del mensaje

```java
String getMessageFormat();
String getMessages();
String getToolTips();
String getSounds();
Boolean isCancelled();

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
["player_name", "message_format", "messages", "tool_tips", "sounds", isCancelled, "lang", color, format_papi]
```

- `player_name`: El nombre del jugador al que se enviará el mensaje.
- `message_format`: El formato del mensaje principal.
- `messages`: El contenido del mensaje.
- `tool_tips`: Los tooltips asociados al mensaje.
- `sounds`: Los sonidos asociados al mensaje.
- `isCancelled`: Un valor booleano que indica si el mensaje se mostrará o no.
- `lang`: El idioma del mensaje.
- `color`: Un valor booleano que indica si se mantendrán los colores personalizados del jugador en el mensaje.
- `format_papi`: Un valor booleano que indica si se utilizará PlaceholderAPI para formatear el mensaje.

Este método te permite cargar mensajes previamente guardados y utilizarlos como modelos para enviar mensajes personalizados a los jugadores.

---