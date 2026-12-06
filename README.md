# DeltaOverlay

**Free overlay for iRacing** · **Overlay gratuito para iRacing**

[**⬇ Download the latest version / Descargar la última versión**](https://github.com/deltaoverlay/deltaoverlay/releases/latest)

<!-- Capturas: añadir aquí imágenes de los widgets (por ejemplo images/relative.png). -->

[English](#english) · [Español](#español)

---

## English

DeltaOverlay is a lightweight, native overlay for iRacing on Windows. No
installer, no account, no internet connection: unzip it and run it.

> Test version. DeltaOverlay is not an official iRacing product and is not
> affiliated with iRacing.com Motorsport Simulations.

### Widgets

- **Relative** with stopwatch-style gaps, out-lap marker and lapped cars in
  colour (red: lapping you · blue: a lap down).
- **Standings** by class with SOF, country flags, estimated iRating change,
  positions gained, pit stops, last and best lap.
- **Radar** with the exact distance to the cars around you.
- **Track map** with sectors, pit lane, class colours and positions. Some
  tracks come with the map already included; on the rest it is recorded on
  your first clean lap.
- **Fuel**: average per lap, laps left (also in timed races) and fuel to add.
- **Inputs**: pedals, gear, steering, a big speed readout and the pit limiter.
- **Delta** against your best, optimal or session lap.
- **Session**: flag, time or laps left, incidents, temperatures.
- **Pit helper**: distance to the pit cones (learned), speed limit, braking
  warnings and what you asked for in the stop.
- **Rejoin**: after going off or spinning, tells you whether to wait or the
  way is clear; after a track cut, tells you to slow down.
- **Coach**: gear, minimum speed and braking point for every corner. It
  learns your best take on each corner, even from laps with a mistake
  elsewhere (or uses the fastest lap seen in your car).
- **LED panels**: flag, gear with shift lights, and start lights.
- Six languages: English, Spanish, French, Italian, Portuguese and German.

### Getting started

1. Download `DeltaOverlay-x.y.z.zip` from
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) and
   unzip it anywhere.
2. Set iRacing to **borderless fullscreen** or **windowed**. No overlay can be
   seen in exclusive fullscreen.
3. Run `deltaoverlay.exe`. An icon appears in the system tray, next to the
   clock. The widgets show up when you get on track.

The first time, Windows may show **"Windows protected your PC"**, because the
program is not signed yet: click **More info** and then **Run anyway**. Some
antivirus software may be wary for the same reason.

### Controls

- **Double-click** the tray icon: settings.
- **Right-click** the tray icon: menu (enable widgets, demo mode, exit…).
- **Ctrl+Shift+E**: edit mode. Drag a widget by its centre to move it and by
  a corner to resize it; the mouse wheel also scales it.
- **Ctrl+Shift+H**: hide or show everything.
- **Demo mode** (tray menu or Settings → General): a simulated race, to place
  and adjust everything without opening iRacing.

### Good to know

- It does not work in VR.
- Settings are saved in `%APPDATA%\DeltaOverlay`.
- Nothing is sent anywhere. If something goes wrong, turn on **Settings →
  General → Save diagnostics next to the program**, and send the `diagnostico` folder that appears
  next to the program, along with what you were doing.

### Bugs and ideas

Open an [issue](https://github.com/deltaoverlay/deltaoverlay/issues) describing
what happened.

---

## Español

DeltaOverlay es un overlay nativo y ligero para iRacing en Windows. Sin
instalador, sin cuenta y sin conexión a internet: se descomprime y se ejecuta.

> Versión de prueba. DeltaOverlay no es un producto oficial de iRacing ni está
> relacionado con iRacing.com Motorsport Simulations.

### Widgets

- **Relative** con gaps cronometrados, marca de vuelta de salida y doblados en
  color (rojo: te dobla · azul: va una vuelta por detrás).
- **Standings** por clase con SOF, banderas de país, iRating estimado,
  posiciones ganadas, paradas, última y mejor vuelta.
- **Radar** con la distancia exacta a los coches de alrededor.
- **Mapa del circuito** con sectores, pit lane, colores por clase y posiciones.
  Algunos circuitos traen ya el mapa; en los demás se graba en tu primera
  vuelta limpia.
- **Combustible**: media por vuelta, vueltas restantes (también en carreras
  por tiempo) y litros a repostar.
- **Inputs**: pedales, marcha, volante, velocidad grande y limitador de boxes.
- **Delta** contra tu mejor vuelta, la óptima o la de la sesión.
- **Sesión**: bandera, tiempo o vueltas restantes, incidentes, temperaturas.
- **Boxes**: distancia a los conos (aprendida), límite de velocidad, avisos de
  frenada y lo pedido para la parada.
- **Reincorporación**: al salirte o trompear, te dice si esperar o si la vía
  está libre; si recortas, te avisa de que levantes.
- **Copiloto**: marcha, velocidad mínima y punto de frenada de cada curva.
  Aprende tu mejor paso por cada curva, aunque la vuelta tenga un error en
  otro sitio (o usa la vuelta más rápida vista con tu coche).
- **Paneles LED**: bandera, marcha con luces de cambio y semáforo de salida.
- Seis idiomas: español, inglés, francés, italiano, portugués y alemán.

### Cómo empezar

1. Descarga `DeltaOverlay-x.y.z.zip` de
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) y
   descomprímelo donde quieras.
2. Pon iRacing en **pantalla completa sin bordes** o **en ventana**. En
   pantalla completa exclusiva no se ve ningún overlay.
3. Ejecuta `deltaoverlay.exe`. Aparece un icono en la bandeja del sistema,
   junto al reloj. Los widgets salen cuando entras a pista.

La primera vez Windows puede avisar con **"Windows protegió su PC"**, porque el
programa aún no está firmado: pulsa **Más información** y luego **Ejecutar de
todas formas**. Algún antivirus puede desconfiar por el mismo motivo.

### Manejo

- **Doble clic** en el icono de la bandeja: ajustes.
- **Clic derecho** en el icono: menú (activar widgets, modo demo, salir…).
- **Ctrl+Shift+E**: modo edición. Arrastra un widget por el centro para
  moverlo y por una esquina para cambiar su tamaño; la rueda del ratón también
  lo escala.
- **Ctrl+Shift+H**: ocultar o mostrar todo.
- **Modo demo** (menú de la bandeja o Ajustes → General): una carrera simulada
  para colocar y ajustar todo sin abrir iRacing.

### Conviene saber

- No funciona en realidad virtual.
- La configuración se guarda en `%APPDATA%\DeltaOverlay`.
- No se envía nada a ningún sitio. Si algo falla, activa **Ajustes → General →
  Guardar diagnóstico junto al programa** y manda la carpeta `diagnostico` que aparece junto al
  programa, contando qué hacías.

### Fallos e ideas

Abre un [issue](https://github.com/deltaoverlay/deltaoverlay/issues) contando
qué ha pasado.

---

Third-party licences / Licencias de terceros: `LICENCIAS.txt`, included in the
zip. Country flags: [flag-icons](https://github.com/lipis/flag-icons) (MIT).
