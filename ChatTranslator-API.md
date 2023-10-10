ChatTranslatorAPI es una herramienta para desarrolladores que permite utilizar la funcionalidad del complemento ChatTranslator en otros complementos de Bukkit/Spigot. Con esta API, podrás traducir mensajes de chat en tiempo real y personalizar el formato de los mensajes para adaptarlos a las necesidades de tu servidor.

---

## Uso de la API

Para utilizar la API de ChatTranslator, primero debes asegurarte de tener el complemento ChatTranslator instalado en tu servidor. Luego, puedes acceder a la API utilizando el siguiente código demostrativo y explicativo:

```java
import majhrs16.cht.translator.ChatTranslatorAPI;
import org.bukkit.Bukkit;

class Ejemplo {
    private ChatTranslatorAPI API = ChatTranslatorAPI.getInstance();

    public Ejemplo() {
      API.getLang(Bukkit.getConsoleSender()); // Obtener el idioma de la consola.
    }
}
```


### Obtener el idioma de un jugador:

```java
String lang = API.getLang(Object sender);
```

Esta función te permite obtener el idioma del jugador(offline u online) o consola pasado como argumento. Si el jugador no tiene un idioma configurado, se intentara usar el idioma de su Minecraft. Para la consola se usara el uuid guardado en config.yml para intentar obtener el idioma del almacenamiento. Pero finalmente en los 2 casos sino se encuentra, se usara el idioma predeterminado definido en la configuración del plugin(`config.default-lang`).

### Enviar un mensaje traducido a un jugador:

1.0. `sendMessage(new Message(...))`

Esta funcion te permite enviar un mensaje personalizado al remitente y destinario o solamente al remitente(en realidad tu destinario).

```java
Message from = new Message(); // Crear el mensaje totalmente personalizado // NO RECOMENDABLE, a menos que sepa lo que hace.
  from.setSender(player_or_console);
  from.setMessageFormat("%ct_messages%");
  from.setMessages(mensaje); // Quiero aclarar que cada objeto Message puede traducir y enviar mensajes personalizados independientemente del from y viceversa.
  from.setLangSource("es"); // Si traducir el mensaje.
  from.setLangTarget("en"); // Si traducir el mensaje.

API.sendMessage(from);
```

Tengo que aclarar que este codigo es infuncional debido a que le faltan varios parametros, o sino dara un error.

1.1. `sendMessage(from)`

```java
Message from = util.getDataConfigDefault(); // Crear el mensaje pre definido y personalizable.
  from.setSender(player_or_console);
  from.setMessages(mensaje); // Quiero aclarar que cada objeto Message puede traducir y enviar mensajes personalizados independientemente del from y viceversa.
  from.setLangTarget("es"); // NO traducir el mensaje.

API.sendMessage(from);
```

### Enviar un mensaje traducido a varios jugadores:

Esta función te permite enviar un mensaje personalizado al remitente y a los destinarios al mismo tiempo. Existen dos variantes del método `broadcast` con diferentes usos:

1.0. `broadcast(List<Message> messages)`

   Esta variante permite enviar un broadcast a todos los remitentes/destinarios dentro del parametro messages. Este ultimo es una lista de remitentes(Pueden ser todos iguales), cada uno con su propio destinario. Ejemplo de uso:

```java
List<Message> froms = new ArrayList<>();

String mensaje = "Hola";

Message remitente1 = util.getDataConfigDefault(); // Crear el mensaje original
  remitente1.setMessages(mensaje);
  remitente1.setLangTarget("es"); // NO traducir el mensaje para el remitente.

Message destinario1 = util.getDataConfigDefault(); // Crear el mensaje personalizado para el destinario 1
  destinario1.setMessageFormat("$ct_messages$");
  destinario1.setMessages(mensaje);
  destinario1.setLangTarget("en"); // Si traducir el mensaje para el destinario 1.

  remitente1.setTo(destinario1);
froms.add(remitente1.clone());

remitente1.setCancelledThis(true); // Esto es vital para evitar multiplicar el mensaje por cada destinario.

Message destinario2 = util.getDataConfigDefault(); // Crear el mensaje personalizado para el destinario 2
  ...

  remitente1.setTo(destinario2);
froms.add(remitente1.clone());

API.broadcast(froms); // Enviar los mensajes personalizados a los remitentes y destinatarios.
```

1.1. `broadcast(List<Message> messages, Consumer<Message> preBroadcastAction)`

   Esta variante de la anterior, permite controlar a donde se enviara cada message from usando un lambda. Ejemplo:

```java
API.broadcast(froms, from -> {
    API.sendMessage(from); // No tendra ningun control de spam...
});
```

2.0. `broadcast(Message to_model)`

   Esta variante es similar a la primera. Te permite enviar un mensaje a todos los jugadores mas facilmente. El parámetro `to_model` es un modelo de mensaje que se enviará a todos los jugadores online. La función se encargará de clonar inicialmente el mensaje modelo y luego modificarlo en función de cada jugador antes de enviarlo, ademas de cancelar cada from tras su primer uso para evitar multiplicaciones inesperadas.

```java
Message to_model = util.getDataConfigDefault(); // Crear el mensaje modelo para los destinarios.
  to_model.setMessagesFormats("$ct_messages$");
  ...

Message from = util.getDataConfigDefault(); // Crear el mensaje para el remitente.
  ...
  from.setTo(to_model);

API.broadcast(from); // Enviar el mensaje de cada objeto Message a todos los jugadores en línea(Incluyendo from) usando el mensaje modelo.
```

2.0.1. `broadcast(Message to_model)` + `util.createChat(...)`

```java
Message from = createChat(sender, messages, langSource, langTarget, null); // null hace referencia al chat nativo normal.

API.broadcast(from);
```

2.1. `broadcast(Message from, Consumer<List<Message>> preBroadcastAction)`

   Esta variante de la anterior, permite ejecutar acciones antes de llamar al broadcast base, permitiendo la oportunidad de agregar por ejemplo el message de la consola u otras acciones. Ejemplo:

```java
Message from_console = to_model.clone();
  Message console = util.createChat(Bukkit.getConsoleSender(), mensaje, from_lang, API.getLang(Bukkit.getConsoleSender()), "console"); // Mas adelante explicare como usar util.createChat...

  from_console.setTo(console.getTo()); // Une el from del to_model con el to del from_console.
  from_console.setCancelledThis(true); // Evitar duplicacion para el remitente de la consola(Osea la misma consola).

API.broadcast(to_model, froms -> froms.add(from_console)); // Tener en cuenta que deberia de preconfigurarse el from_console fuera del lambda para evitar bugs.
```

En todos los casos, los mensajes se enviarán a los remitentes y destinatarios especificados con sus respectivas traducciones y personalizaciones.

3.0. `Bukkit.getPluginManager().callEvent(event);`

   Finalmente, si desea enviar al sendMessage y al mismo tiempo notificar a todos sobre este mensaje, puede hacerlo de la siguiente forma:
```java
Bukkit.getPluginManager().callEvent(from);
```

Recuerde que el objeto Message es tambien un evento ademas de contenedor tipo clase para el grupo de formato.

### Establecer el idioma de un jugador:

```java
void setLang(Object sender, String lang);
```

Este método te permite establecer el idioma de un jugador en específico tanto fuera como en linea o de la consola.

Parámetros:
- `sender`: El jugador(Player/OfflinePlayer) o consola(CommandSender) al que se le establecerá el idioma.
- `lang`: El idioma que deseas establecer. Debe ser un código de idioma válido, por ejemplo, "es" para español, "en" para inglés, etc.

**Ejemplo de uso:**

```java
Player player = ...        // Obtener el jugador al que se le establecerá el idioma
String lang = "es";        // Idioma español
API.setLang(player, lang); // Establecer el idioma del jugador

CommandSender consola = ... // Obtener la consola al que se le establecerá el idioma
String lang = "en";         // Idioma ingles
API.setLang(consola, lang); // Establecer el idioma del jugador

OfflinePlayer player = ... // Obtener el jugador offline al que se le establecerá el idioma
String lang = "auto";         // Idioma automatico
API.setLang(player, lang); // Establecer el idioma del jugador
```

Con este método, puedes asegurarte de que cada jugador o la consola tenga el idioma correcto configurado y recibir mensajes traducidos en su idioma preferido.

---

## Clase Message

La clase `Message` es un un evento custom que te permite construir y manipular mensajes de chat personalizados. Tiene varios métodos y atributos para facilitar la personalización de mensajes. A continuación, se describen los métodos más importantes:

### Constructor

```java
Message(); // Por defecto estara totalmente vacio.
```

### Métodos de configuración del mensaje

```java
void setTo(Message to)
void setSender(CommandSender sender)

void setMessageFormat(int index, String messageFormat)
void setMessages(int index, String messages)
void setToolTips(int index, String toolTips)
void setSounds(int index, String sounds)

void setMessagesFormats(String messageFormat)
void setMessages(String messages)
void setToolTips(String toolTips)
void setSounds(String sounds)

void setMessagesFormats(String... messageFormat)
void setMessages(String... messages)
void setToolTips(String... toolTips)
void setSounds(String... sounds)

void setLangSource(String lang)
void setLangTarget(String lang)

void setFormatPAPI(Boolean formatPAPI)
void setColor(Boolean color)
```

Estos métodos te permiten configurar diferentes aspectos del mensaje:
- `setTo`: Establece el destinario como otro objeto Message para este remitente.
- `setSender`: Establece el remitente.

- `setMessageFormat`: Establece el formato de un mensaje pre definido.
- `setMessagesFormats`: Establece el formato de los mensajes.
- `setMessages`: Establece el contenido del mensaje.
- `setToolTips`: Establece los tooltips para el mensaje.
- `setSounds`: Establece los sonidos asociados al mensaje.
- `setCancelled`: Indica si el mensaje se mostrará o no.

- `setLangSource`: Establece el idioma origen del mensaje.
- `setLangTarget`: Establece el idioma destino del mensaje.

- `setColor`: Indica si se mantendrán los colores personalizados del jugador en el mensaje.
- `setFormatPAPI`: Indica si se utilizará PlaceholderAPI para formatear el mensaje.

### Métodos de obtención del mensaje

```java
Message getTo()
CommandSender getSender()
String getSenderName()

String getMessageFormat(int index)
String getMessage(int index)
String getToolTip(int index)
String getSound(int index)

String getMessagesFormats()
String getMessages()
String getToolTips()
String getSounds()

String getLangSource()
String getLangTarget()

Boolean getFormatPAPI()
Boolean getColor()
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
Message valueOf(String json);
```

El método `valueOf` es una función estática que te permite crear una instancia de la clase `Message` a partir de una cadena de datos en formato JSON. Esta función es útil cuando deseas cargar mensajes desde archivos de configuración o guardar mensajes en una base de datos.

El parámetro `json` debe ser una cadena de datos en formato JSON que contenga la información necesaria para construir el mensaje. La cadena debe estar en el siguiente formato:

```json
["player_name", "message_format", "messages", "tool_tips", "sounds", "is_cancelled", "lang_source", "lang_target", "color", "format_papi"]
```

- `player_name`: El nombre del jugador al que se enviará el mensaje.
- `message_format`: El formato del mensaje principal.
- `messages`: El contenido del mensaje.
- `tool_tips`: Los tooltips asociados al mensaje.
- `sounds`: Los sonidos asociados al mensaje.
- `isCancelled`: Un valor booleano que indica si el mensaje se mostrará o no.
- `lang_source`: El idioma origen del mensaje.
- `lang_target`: El idioma destino del mensaje.
- `color`: Un valor booleano que indica si se mantendrán los colores personalizados del jugador en el mensaje.
- `format_papi`: Un valor booleano que indica si se utilizará PlaceholderAPI para formatear el mensaje.

Este método te permite cargar mensajes previamente guardados y utilizarlos como modelos para enviar mensajes personalizados a los jugadores.

---

## Clase util:

Primero que nada, todos los metodos de esta clase son estaticos.

### Obtener la version del servidor.

```java
double util.getMinecraftVersion();
```

Este devolvera la version como un double pero sin el primer `1.`, por ejemplo 16.5, 8.8, 20.1, etc. TENER CUIDADO CON LA 1."7.10", pues la unica forma de comprobarlo es `if (value > 7.9) {...}`
  Sorry, pequenia limitacion por ahora...

### Comprobar si existe y si es true una config booleana.

```java
boolean util.IF(FileConfiguration cfg, String path);
```

### Lanzar excepcion junto con un texto si el idioma no esta soportado.

```java
void assertLang(String lang, String text);
```

O tambien se puede llamar sin el text pero este sera: `"El lenguaje '" + lang + "' no esta soportado."`:

```java
void assertLang(String lang);
```

### Obtener un Message por defecto para el idioma nativo(Por defecto `es`) e ideal para consola.

```java
  public static Message _getDataConfigDefault() {
    Message from = new Message();
      from.setTo(null); // Necesario para evitar crashes.
      from.setSender(Bukkit.getConsoleSender());
      from.setMessagesFormats("%ct_messages%");
      from.setLangSource(plugin.messages.get().getString("native-lang"));
      from.setLangTarget(plugin.storage.getDefaultLang());
      from.setColor(true);
      from.setFormatPAPI(false);

    return from;
  }

  public static Message getDataConfigDefault() {
    Message from = _getDataConfigDefault();
      from.setLangTarget(API.getLang(Bukkit.getConsoleSender()));

    return from;
  }
```

Uso para otro sender, por ejemplo:
```java
Message from = util.getDataConfigDefault();
  from.setSender(Player);
  from.setLangTarget(API.getLang(Player));
```

### Crear chat pre definido en config.yml.

```java
Message createChat(CommandSender sender, String messages, String langSource, String langTarget, String path)
```

A este punto, se deberia de entender todos los argumentos excepto `path`. Este ultimo sirve para acceder al grupo de formato solo nombrandolo sin el `from_` ni `to_`. Este metodo se encarga de crear el `from` y `to` necesario para ser usado en broadcast.

---