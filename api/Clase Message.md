La clase `Message` es un evento custom que te permite construir y manipular mensajes de chat personalizados.
Tiene varios métodos y atributos para facilitar la personalización de mensajes.
A continuación, se describen casi todos los métodos:

### Métodos del mensaje

```java
public class Message {
//	Establece el destinario como otro objeto Message para este remitente.
	Message setTo(Message to);
//	Obtiene el destinario como otro objeto Message.
	Message getTo();

//	Establece el jugador(online) o consola.
	Message setSender(CommandSender sender);
//	Obtiene el sender.
	CommandSender getSender();

//	Cambia el nombre del sender(Solo a nivel de ChT).
	String setSenderName();
//	Obtiene el nombre del sender.
	String getSenderName();
//	Obtiene el tipo del sender.
	String getSenderType();
	
//	Obtiene los formatos de los mensajes/toolTips.
	Formats getMessages();
	Formats getToolTips();

//	Establece los sonidos.
	Message setSounds(String sounds);
//	Establece un sonido.
	Message setSound(int index, String sound);
//	Obtiene un sonido en específico.
	String getSound(int index);
//	Obtiene todos los sonidos.
	String getSounds();

//	Indica si este mensaje se mostrará o no.
	Message setCancelledThis(boolean isCancelled);

//	Indica si este chat se mostrará o no.
	Message setCancelled(boolean isCancelled);

//	Establece el idioma origen.
	Message setLangSource(TranslatorBase.LanguagesBase lang);
	Message setLangSource(String lang);
//	Obtiene el idioma de origen.
	String getLangSource();

//	Establece el idioma destino.
	Message setLangTarget(TranslatorBase.LanguagesBase lang);
	Message setLangTarget(String lang);
//	Obtiene el idioma destino.
	String getLangTarget();

//	Indica si se utilizará PlaceholderAPI para formatear el mensaje.
	Message setFormatPAPI(boolean formatPAPI);
//	Obtiene si se utilizará PlaceholderAPI.
	Boolean getFormatPAPI();

//	Indica si se forzara a usar los colores, caso contrario dependera del permiso.
	Message setForceColor(boolean color);
//	Obtiene si se forzara los colores.
	Boolean isForceColor();

//	Obtener una copia identica del mensaje.
	Message clone();

//	Obtener el UUID del mensaje.
	UUID getUUID();
}
```

### Métodos de los formatos.
```java
public class Formats {
	void setFormat(int index, String format);
	void setText(int index, String text);

	void setFormats(String... formats);
	void setTexts(String... texts);

	String getFormat(int index);
	String getText(int index);

	String[] getFormats();
	String[] getTexts();
}
```

### Método `toJson`

```java
public class Message {
	String toJson();
}
```

Este método devuelve una representación en formato JSON del mensaje actual. Es útil para guardar y cargar mensajes desde y hacia archivos de configuración.

### Método `fromJson`

```java
public class Message {
	Message fromJson(String json);
}
```

El método `fromJson` es una función estática que te permite crear una instancia de la clase `Message` a partir de una cadena de datos en formato JSON. Esta función es útil cuando deseas cargar mensajes de forma dinamica, desde archivos de configuración o guardar mensajes en una base de datos.

El parámetro `json` debe ser una cadena de datos en formato JSON que contenga la información necesaria para construir el mensaje. La cadena debe estar en el siguiente formato:

```json
{
	"from": {
		"senderName": "Juan",
		"messages": {
			"formats": ["..."],
			"texts": ["..."]
		},
		"toolTips": {
			"formats": ["..."],
			"texts": ["..."]
		},
		"sounds": ["..."],
		"isCancelled": false,
		"langSource": "es",
		"langTarget": "en",
		"isColor": true,
		"isPAPI": true
	},

	"to": {}
}

```

Este método te permite cargar mensajes previamente guardados y utilizarlos como modelos para enviar mensajes personalizados a los jugadores.
