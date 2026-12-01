### Instalación en Linux

**Pasos:**
1. Descarga las carpetas `symbols/` y `rules/` de este directorio (`linux/`).
2. Abre una terminal en la carpeta donde las descargaste y cópialas a tu directorio de usuario:

   ```bash
   mkdir -p ~/.config/xkb/symbols ~/.config/xkb/rules
   cp symbols/arcadio ~/.config/xkb/symbols/
   cp rules/evdev.xml ~/.config/xkb/rules/


4. Abre la **Configuración de Teclado** de tu sistema, busca **"Arcadio"** y agrégalo en formato **ISO (Español)** o **ANSI (US International)** *(si no aparece al instante, cierra sesión y vuelve a entrar)*.
* *Nota para gestores de ventanas (Hyprland / Sway):* Añade `kb_layout = arcadio` y `kb_variant = iso` (o `ansi`) en tu configuración de entrada.


### Desinstalación

Para eliminar Arcadio por completo, borra los dos archivos copiados:

```bash
rm -f ~/.config/xkb/symbols/arcadio ~/.config/xkb/rules/evdev.xml

```

### Installation on Linux


**Steps:**

1. Download the `symbols/` and `rules/` folders from this directory (`linux/`).
2. Open a terminal inside the downloaded folder and copy them to your user directory:

```bash
mkdir -p ~/.config/xkb/symbols ~/.config/xkb/rules
cp symbols/arcadio ~/.config/xkb/symbols/
cp rules/evdev.xml ~/.config/xkb/rules/

```

3. Open your system's **Keyboard Settings**, search for **"Arcadio"**, and add either the **ISO (Spanish)** or **ANSI (US International)** variant *(if it does not show up immediately, log out and log back in)*.
* *Note for window managers (Hyprland / Sway):* Set `kb_layout = arcadio` and `kb_variant = iso` (or `ansi`) in your input configuration.

### Uninstallation

To completely remove Arcadio, delete both files:

```bash
rm -f ~/.config/xkb/symbols/arcadio ~/.config/xkb/rules/evdev.xml
