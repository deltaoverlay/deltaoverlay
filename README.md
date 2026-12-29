# DeltaOverlay

**Free overlay for iRacing, Le Mans Ultimate and RaceRoom** · **Overlay gratuito para iRacing, Le Mans Ultimate y RaceRoom**

[**⬇ Download the latest version / Descargar la última versión**](https://github.com/deltaoverlay/deltaoverlay/releases/latest)

[☕ Buy me a coffee / Invítame a un café](https://ko-fi.com/deltaoverlay)

![DeltaOverlay: standings, relative, coach, delta, radar, inputs, track map and fuel](img/en/overview.png)

<sub>Images from the built-in demo race · Imágenes de la carrera de demostración incluida</sub>

[English](#english) · [Español](#español)

---

## English

DeltaOverlay is a lightweight, native overlay for iRacing, Le Mans Ultimate
and RaceRoom Racing Experience on Windows. No installer and no account: unzip
it and run it.

> Test version. DeltaOverlay is not an official product of iRacing, Le Mans
> Ultimate or RaceRoom and is not affiliated with iRacing.com Motorsport
> Simulations, Motorsport Games, Studio 397 or the makers of RaceRoom.

### Le Mans Ultimate

The game is detected on its own, and each game keeps its own widget layout
and options. In Le Mans Ultimate:

- **Relative** shows each car's class, and **Standings** adds fuel (or
  virtual energy) % and the tyre compound of every car. Online, both show
  each driver's badge (trusted, good, rookie, probation, warning…) in
  qualifying and races, and Standings shows the country flags when at
  least half of the drivers have one.
- The session flag shows the distance to the incident under a local yellow.
- **Energy**: virtual energy left, use per lap, laps it lasts, a target per
  lap to make it to the end (or to save a pit stop), how much to add and
  how many stops are needed.
- **Tyres**: temperature of each tyre against the compound's optimum
  (blue cold, green right, orange/red hot), pressure, tread left, brakes,
  the compound of each wheel, wear per lap and how many laps they last.
- **Brand logos**: the program ships none (they are trademarks of their
  owners), but when a car has no logo it downloads them by itself into a
  `Cars` folder next to the program: once, the
  [community logo pack made for TinyPedal](https://www.danrazor.net/lmu/TinyPedal/lmu_brandlogo.zip)
  (9 MB, danrazor.net) and, for brands that pack lacks, the one from
  [car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset).
  Your own PNGs in `Cars` (one per brand, named after it: `bmw.png`,
  `porsche.png`…) take priority and are never overwritten. A logo that
  would not stand out from the theme (black on a dark one) is drawn with
  its tones flipped. Turn it off in **Settings → General → Download missing
  car logos**. DeltaOverlay is not affiliated with the brands, that pack or
  that dataset.
- The radar starts turned off because the game has its own; you can turn it
  on in Settings.
- The widgets hide while the game is paused (Esc menu, offline).

### RaceRoom

- Car, class and team names come from the game's own data, so they always
  match the game.
- **Penalties** show their type: a stop and go with the seconds to stop
  (in red), or a drive-through.
- **Damage**: engine, gearbox and suspension with how much is left, and
  whether the aero is damaged.
- **Tyres**: temperature across each tyre, pressure, tread left and brakes.
- **Brand logos**: downloaded the same way as in Le Mans Ultimate. Brands
  the TinyPedal pack lacks (KTM, Volvo…) come from car-logos-dataset; for
  any still missing, add a PNG named after the brand to `Cars`.
- Online, each driver's **rating and reputation** in Standings and Relative
  (reputation as "R 77", in green, yellow or orange), and the SOF of each
  class.
- No radar (the game doesn't say who is alongside you), no country flags,
  and no fuel or tyres of other cars in Standings.

### Widgets

- **Relative** with stopwatch-style gaps, out-lap marker and lapped cars in
  colour (red: laps ahead of you · blue: lapped), with how many laps
  (+1L, −2L). The row of a car about to lap you turns red.
- **Standings** by class with SOF and number of cars, country flags,
  licence with safety rating, estimated iRating change, positions gained,
  pit stops, last stop (lap and time in the pit lane), gap to you on track,
  last and best lap and tyre compound. Pick which columns to show and in
  what order.
- **Radar** with the exact distance to the cars around you.
- **Track map** with sectors, pit lane, class colours and positions. Some
  tracks come with the map already included; on the rest it is recorded on
  your first clean lap.
- **Fuel**: average per lap, laps left (also in timed races) and fuel to add.
- **Inputs**: pedals, gear, steering, a big speed readout and the pit limiter.
- **Delta** against your best, optimal or session lap, next to your current
  lap time.
- **Lap times**: current lap in big numbers and its sectors, in purple when
  it is the best of your class, green for your personal best and yellow when
  slower, with your last and best lap.
- **Damage**: in Le Mans Ultimate, the car seen from above with each area
  of the bodywork in grey, yellow (light) or orange (heavy), punctured or
  lost wheels, and engine overheating and loose part warnings; in iRacing,
  the repair time and fast repairs left; in RaceRoom, engine, gearbox,
  aero and suspension. In all of them, engine water and oil temperature. It
  hides itself while there is no damage.
- **Session**: flag (under a yellow, how far ahead the incident is), time or
  laps left, incidents, temperatures.
- **Pit helper**: distance to the pit cones (learned), speed limit, braking
  warnings and what you asked for in the stop.
- **Track alerts**: after going off or spinning, tells you whether to wait
  or the way is clear; after a track cut, tells you to slow down. While
  driving in multiclass races, warns about a faster car from another class
  about to catch you and a slower one you are about to catch: in how many
  seconds and in which corner (or on a straight).
- **Coach**: gear, minimum speed and braking point for every corner. It
  learns your best take on each corner, even from laps with a mistake
  elsewhere, and switches to the fastest lap seen in your car when that one
  is clearly faster (you can also pick one or the other).
- **LED panels**: flag, and gear with shift lights.
- **Start lights** like a real gantry, which also warn about the pit limiter.
- **Colour themes**: thirteen dark ones (dark, carbon, night blue, high
  contrast, racing red, track green, purple, petrol, graphite, midnight,
  burgundy, copper, pink) and three light ones with dark text (light,
  paper, light grey), for everything or a different one per widget, and
  the text size of each widget. Warnings keep their colour on every theme.
- Starts with Windows if you want, and lets you know when there is a new
  version.
- Six languages: English, Spanish, French, Italian, Portuguese and German.

**Standings in iRacing** (iRating, licence, country) **and in Le Mans
Ultimate** (car model, fuel and tyres of every car):

![Standings in iRacing](img/en/standings.png)

![Standings in Le Mans Ultimate](img/en/standings_lmu.png)

| | |
|:-:|:-:|
| ![Relative](img/en/relative.png) | ![Coach](img/en/coach.png) |
| ![Pit helper](img/en/pit.png) | ![Track alerts: rejoin](img/en/rejoin.png) ![Track alerts: multiclass traffic](img/en/traffic.png) |
| ![Energy (LMU)](img/en/energy.png) | ![Tyres (LMU)](img/en/tyres.png) |
| ![Fuel](img/en/fuel.png) | ![Lap times](img/en/laps.png) |
| ![Damage](img/en/damage.png) | |
| ![Session](img/en/sessioninfo.png) | ![Track map](img/en/trackmap.png) |
| ![Delta](img/en/delta.png) | ![Inputs](img/en/inputs.png) |
| ![Start lights](img/en/ledlights.png) | ![LED flag](img/en/ledflag.png) ![LED gear](img/en/ledgear.png) |

### Getting started

1. Download `DeltaOverlay-x.y.z.zip` from
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) and
   unzip it anywhere.
2. Set the game to **borderless fullscreen** or **windowed**. No overlay can
   be seen in exclusive fullscreen.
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
  and adjust everything without opening the game.
- **Streaming with OBS**: in **Settings → OBS**, turn on "Server for OBS" and
  copy the address of each widget you want (for example
  `http://127.0.0.1:8181/standings`). In OBS, add a **Browser** source with
  that address: the widget shows with a transparent background, even with
  Game Capture, and even if it is turned off on your screen. It is only
  reachable from your own PC.
- **Your channels**: in **Settings → Socials**, write your Twitch, YouTube,
  Kick or TikTok channel and it shows with its icon in the Standings
  header, at the size you choose.

### Good to know

- It does not work in VR.
- Settings are saved in `%APPDATA%\DeltaOverlay`.
- The connections it makes: at startup it asks GitHub for the latest
  version number, to tell you about updates (turn it off in **Settings →
  General → Notify about new versions**). And when a car has no logo, it
  downloads brand logos: the TinyPedal pack from danrazor.net, once, and
  single logos through jsDelivr, which only gets the brand name (turn it
  off in **Settings → General → Download missing car logos**). Nothing
  about you is sent.
- If something goes wrong, turn on **Settings → General → Save diagnostics
  next to the program**, and send the `diagnostico` folder that appears next
  to the program, along with what you were doing. It stays on your PC until
  you send it.

### Bugs and ideas

Open an [issue](https://github.com/deltaoverlay/deltaoverlay/issues) describing
what happened.

### Support the project

DeltaOverlay is free, with nothing locked behind a payment. If it helps you
on track, you can [buy me a coffee on Ko-fi](https://ko-fi.com/deltaoverlay).

---

## Español

DeltaOverlay es un overlay nativo y ligero para iRacing, Le Mans Ultimate y
RaceRoom Racing Experience en Windows. Sin instalador y sin cuenta: se
descomprime y se ejecuta.

> Versión de prueba. DeltaOverlay no es un producto oficial de iRacing, Le
> Mans Ultimate ni RaceRoom, ni está relacionado con iRacing.com Motorsport
> Simulations, Motorsport Games, Studio 397 ni los creadores de RaceRoom.

### Le Mans Ultimate

El juego se detecta solo, y cada juego guarda su propia colocación y opciones
de los widgets. En Le Mans Ultimate:

- **Relative** enseña la categoría de cada coche, y **Standings** añade el %
  de combustible (o energía virtual) y el compuesto de neumático de todos.
  Online, los dos enseñan la insignia de cada piloto (de confianza, buen
  piloto, novato, a prueba, peligroso…) en clasificación y carrera, y
  Standings las banderas de país si al menos la mitad de los pilotos la
  tiene.
- La bandera de la sesión dice a cuántos metros está el incidente con
  amarilla local.
- **Energía**: energía virtual que queda, gasto por vuelta, vueltas que
  aguanta, objetivo por vuelta para llegar al final (o para ahorrarte una
  parada), cuánto repostar y cuántas paradas hacen falta.
- **Neumáticos**: temperatura de cada neumático respecto a la óptima del
  compuesto (azul frío, verde en su punto, naranja/rojo pasado), presión,
  banda que queda, frenos, el compuesto de cada rueda, desgaste por vuelta
  y cuántas vueltas aguantan.
- **Logos de las marcas**: el programa no trae ninguno (son marcas de sus
  dueños), pero cuando a un coche le falta el logo los baja solo a una
  carpeta `Cars` junto al programa: una vez, el
  [pack de logos hecho por la comunidad para TinyPedal](https://www.danrazor.net/lmu/TinyPedal/lmu_brandlogo.zip)
  (9 MB, danrazor.net) y, para las marcas que ese pack no tiene, el de
  [car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset).
  Tus propios PNG en `Cars` (uno por marca, con su nombre: `bmw.png`,
  `porsche.png`…) tienen prioridad y nunca se pisan. Un logo que no se
  distinguiría del tema (negro sobre uno oscuro) se pinta con los tonos al
  revés. Se desactiva en **Ajustes → General → Bajar los logos de coches
  que falten**. DeltaOverlay no tiene relación con las marcas, ni con ese
  pack ni con ese conjunto.
- El radar viene apagado porque el juego ya trae uno; puedes activarlo en
  Ajustes.
- Los widgets se ocultan con el juego en pausa (menú de Esc, fuera de
  línea).

### RaceRoom

- Los nombres de coches, clases y equipos salen de los datos del propio
  juego, así que siempre coinciden con los suyos.
- **Sanciones** con su tipo: stop and go con los segundos de parada (en
  rojo) o drive-through.
- **Daños**: motor, cambio y suspensión con lo que les queda, y si la
  aerodinámica está dañada.
- **Neumáticos**: temperatura a lo ancho de cada neumático, presión, banda
  que queda y frenos.
- **Logos de las marcas**: se bajan igual que en Le Mans Ultimate. Las
  marcas que el pack de TinyPedal no tiene (KTM, Volvo…) salen de
  car-logos-dataset; si aún falta alguna, pon en `Cars` un PNG con el
  nombre de la marca.
- Online, el **rating y la reputación** de cada piloto en Standings y
  Relative (la reputación como "R 77", en verde, amarillo o naranja), y el
  SOF de cada clase.
- Sin radar (el juego no dice quién va a tu lado), ni banderas de país, ni
  combustible ni neumáticos de los demás en Standings.

### Widgets

- **Relative** con gaps cronometrados, marca de vuelta de salida y doblados en
  color (rojo: te saca vueltas · azul: va doblado), con cuántas vueltas
  (+1V, −2V). La fila del que está a punto de doblarte se tiñe de rojo.
- **Standings** por clase con SOF y número de coches, banderas de país,
  licencia con safety rating, iRating estimado, posiciones ganadas,
  paradas, última parada (vuelta y tiempo en el pit lane), distancia a ti
  en pista, última y mejor vuelta y compuesto de neumático. Eliges qué
  columnas ver y en qué orden.
- **Radar** con la distancia exacta a los coches de alrededor.
- **Mapa del circuito** con sectores, pit lane, colores por clase y posiciones.
  Algunos circuitos traen ya el mapa; en los demás se graba en tu primera
  vuelta limpia.
- **Combustible**: media por vuelta, vueltas restantes (también en carreras
  por tiempo) y litros a repostar.
- **Inputs**: pedales, marcha, volante, velocidad grande y limitador de boxes.
- **Delta** contra tu mejor vuelta, la óptima o la de la sesión, junto al
  tiempo de la vuelta en curso.
- **Tiempos de vuelta**: la vuelta en curso en grande y sus sectores, en lila
  si es el mejor de tu clase, verde si es tu mejor y amarillo si vas más
  lento, con tu última y mejor vuelta.
- **Daños**: en Le Mans Ultimate, el coche visto desde arriba con cada zona
  de la carrocería en gris, amarillo (leve) o naranja (grave), ruedas
  pinchadas o sueltas, y avisos de motor caliente y pieza suelta; en
  iRacing, el tiempo de reparación y las reparaciones rápidas que quedan;
  en RaceRoom, motor, cambio, aerodinámica y suspensión. En todos, la
  temperatura del agua y del aceite del motor. Se oculta solo mientras no
  hay daños.
- **Sesión**: bandera (con amarilla, a cuántos metros está el incidente),
  tiempo o vueltas restantes, incidentes, temperaturas.
- **Boxes**: distancia a los conos (aprendida), límite de velocidad, avisos de
  frenada y lo pedido para la parada.
- **Avisos de pista**: al salirte o trompear, te dice si esperar o si la vía
  está libre; si recortas, te avisa de que levantes. Rodando, en carreras
  multiclase, avisa del más rápido de otra clase que te va a alcanzar y del
  más lento al que vas a alcanzar: en cuántos segundos y en qué curva (o si
  es en recta).
- **Copiloto**: marcha, velocidad mínima y punto de frenada de cada curva.
  Aprende tu mejor paso por cada curva, aunque la vuelta tenga un error en
  otro sitio, y pasa a la vuelta más rápida vista con tu coche cuando esa va
  claramente más rápido (también se puede fijar una u otra).
- **Paneles LED**: bandera y marcha con luces de cambio.
- **Semáforo de salida** como el de los circuitos, que avisa también del
  limitador de boxes.
- **Temas de color**: trece oscuros (oscuro, carbono, azul noche, alto
  contraste, rojo racing, verde pista, morado, petróleo, grafito,
  medianoche, burdeos, cobre, rosa) y tres claros con letra oscura (claro,
  papel, gris claro), para todo o uno distinto en cada widget, y el tamaño
  de letra de cada widget. Los avisos mantienen su color con cualquier tema.
- Puede arrancar con Windows y avisa cuando hay una versión nueva.
- Seis idiomas: español, inglés, francés, italiano, portugués y alemán.

**Standings en iRacing** (iRating, licencia, país) **y en Le Mans
Ultimate** (modelo de coche, combustible y neumáticos de todos):

![Standings en iRacing](img/es/standings.png)

![Standings en Le Mans Ultimate](img/es/standings_lmu.png)

| | |
|:-:|:-:|
| ![Relative](img/es/relative.png) | ![Copiloto](img/es/coach.png) |
| ![Boxes](img/es/pit.png) | ![Avisos de pista: reincorporación](img/es/rejoin.png) ![Avisos de pista: tráfico multiclase](img/es/traffic.png) |
| ![Energía (LMU)](img/es/energy.png) | ![Neumáticos (LMU)](img/es/tyres.png) |
| ![Combustible](img/es/fuel.png) | ![Tiempos de vuelta](img/es/laps.png) |
| ![Daños](img/es/damage.png) | |
| ![Sesión](img/es/sessioninfo.png) | ![Mapa](img/es/trackmap.png) |
| ![Delta](img/es/delta.png) | ![Inputs](img/es/inputs.png) |
| ![Semáforo](img/es/ledlights.png) | ![Bandera LED](img/es/ledflag.png) ![Marcha LED](img/es/ledgear.png) |

### Cómo empezar

1. Descarga `DeltaOverlay-x.y.z.zip` de
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) y
   descomprímelo donde quieras.
2. Pon el juego en **pantalla completa sin bordes** o **en ventana**. En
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
  para colocar y ajustar todo sin abrir el juego.
- **Directos con OBS**: en **Ajustes → OBS**, activa "Servidor para OBS" y
  copia la dirección de cada widget que quieras (por ejemplo
  `http://127.0.0.1:8181/standings`). En OBS, añade una **Fuente de
  navegador** con esa dirección: el widget sale con fondo transparente,
  aunque uses "Captura de juego" y aunque lo tengas desactivado en tu
  pantalla. Solo se puede abrir desde tu propio PC.
- **Tus canales**: en **Ajustes → Redes**, escribe tu canal de Twitch,
  YouTube, Kick o TikTok y sale con su icono en la cabecera de Standings,
  al tamaño que elijas.

### Conviene saber

- No funciona en realidad virtual.
- La configuración se guarda en `%APPDATA%\DeltaOverlay`.
- Las conexiones que hace: al arrancar pregunta a GitHub cuál es la última
  versión, para avisarte de las nuevas (se desactiva en **Ajustes → General
  → Avisar de versiones nuevas**). Y cuando a un coche le falta el logo,
  baja logos de marcas: el pack de TinyPedal de danrazor.net, una vez, y
  logos sueltos por jsDelivr, al que solo le llega el nombre de la marca
  (se desactiva en **Ajustes → General → Bajar los logos de coches que
  falten**). No envía nada tuyo.
- Si algo falla, activa **Ajustes → General → Guardar diagnóstico junto al
  programa** y manda la carpeta `diagnostico` que aparece junto al programa,
  contando qué hacías. Se queda en tu PC hasta que tú la mandes.

### Fallos e ideas

Abre un [issue](https://github.com/deltaoverlay/deltaoverlay/issues) contando
qué ha pasado.

### Apoya el proyecto

DeltaOverlay es gratis y no tiene nada de pago. Si te ayuda en pista, puedes
[invitarme a un café en Ko-fi](https://ko-fi.com/deltaoverlay).

---

Third-party licences / Licencias de terceros: `LICENCIAS.txt`, included in the
zip. Country flags: [flag-icons](https://github.com/lipis/flag-icons) (MIT).
