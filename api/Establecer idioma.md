## Establecer el idioma en un sender:

**Sintaxis:**
```java
public interface Lang {
	void setLang(
//		Jugador(Player/OfflinePlayer) o consola(CommandSender).
		Object sender,

//		Debe ser un código de idioma válido, definido en la interfaz Languages del traductor.
		String lang
	);
}
```

**Ejemplo de uso:**
```java
import me.majhrs16.cht.translator.ChatTranslatorAPI;

import org.bukkit.Bukkit;

class Example {
	private ChatTranslatorAPI API = ChatTranslatorAPI.getInstance();

	Example() {
		String lang;

		lang = "es";
		API.setLang(Player, lang);

		lang = "en";
		API.setLang(CommandSender, lang);

		lang = "auto";
		API.setLang(OfflinePlayer, lang);
	}
}
```