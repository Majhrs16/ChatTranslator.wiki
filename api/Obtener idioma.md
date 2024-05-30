## Obtener el idioma de un sender:

**Sintaxis:**
```java
public class Lang {
	void getLang(
//		Jugador(Player/OfflinePlayer) o consola(CommandSender).
		Object sender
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
		String player     = API.getLang(Player);
		String console    = API.getLang(CommandSender);
		String off_player = API.getLang(OfflinePlayer);
	}
}
```

Funcionamiento de la deteccion del idioma:
Si el jugador no tiene un idioma configurado, se intentará usar el idioma de su cliente Minecraft.
Para la consola se usará el UUID guardado en config.yml para intentar obtener el idioma del almacenamiento.
Pero finalmente en los 2 casos si no se encuentra, se usará el idioma predeterminado definido en la configuración del plugin(`config.default-lang`).
