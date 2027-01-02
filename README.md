# DeltaOverlay

**Free overlay for iRacing, Le Mans Ultimate and RaceRoom** · **Overlay gratuito para iRacing, Le Mans Ultimate y RaceRoom**

[**⬇ Download the latest version / Descargar la última versión**](https://github.com/deltaoverlay/deltaoverlay/releases/latest)

[💬 Discord](https://discord.gg/Skg4Rv4VqC) · [☕ Buy me a coffee / Invítame a un café](https://ko-fi.com/deltaoverlay)

![DeltaOverlay: standings, relative, coach, delta, radar, inputs, track map and fuel](img/en/overview.png)

<sub>Images from the built-in demo race · Imágenes de la carrera de demostración incluida</sub>

[English](#english) · [Español](#español)

---

## English

DeltaOverlay is a lightweight, native overlay for Windows. No installer and no
account: unzip it and run it. It detects which game is running and keeps a
separate layout for each one.

### Getting started

1. Download `DeltaOverlay-x.y.z.zip` from
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) and
   unzip it anywhere.
2. Set the game to **borderless fullscreen** or **windowed**. No overlay can
   be seen in exclusive fullscreen.
3. Run `deltaoverlay.exe`. An icon appears in the system tray, next to the
   clock, and the widgets show up when you get on track. The first time, the
   settings open too; if you run it again, they come back.

The first time, Windows may show **"Windows protected your PC"** because the
program is not signed yet: click **More info** and then **Run anyway**. Some
antivirus software may be wary for the same reason.

**Updating**: when there is a new version, the program tells you. From 0.3.11
on, press **Update now** in **Settings → General**: it downloads it, checks that
it is signed by us, installs it and opens again with everything as it was. From
an older version, download the zip once more by hand; your settings are kept.

<details>
<summary><b>Can't see the overlay? Screen settings for each game</b></summary>

Set the game to borderless, at the **same resolution as your monitor**:

- **iRacing**: in the graphics options, untick **Full Screen** and **Border**.
- **Le Mans Ultimate**: Settings → Graphics → **Window Mode** → **Borderless**.
  If the picture looks wrong or you use triple screens, try **Windowed**.
- **RaceRoom**: in the video options, set the window mode to **Borderless
  Windowed**.

If the Windows taskbar shows, click inside the game. If it stays, check that
the resolution matches your monitor's.

If nothing shows yet, remember that the widgets appear when you get on track.
To try them without a game, turn on **Demo mode** in the tray menu.

</details>

### Highlights

- **Corner coach**: gear, minimum speed and braking point for every corner. It
  learns your best take on each one and can also learn from the fastest lap
  seen in your car.
- **Multiclass traffic alerts**: which faster car is about to catch you, or
  which slower one you are about to catch, in how many seconds and in which
  corner.
- **Rejoin alerts**: after going off or spinning, whether to wait or the way
  is clear.
- **Pit strategy**: in a race, what happens if you pit now: the time you lose,
  the position you rejoin in and the cars around you.
- **Live race positions** all the way round the lap, not only at the line.
- **Made for streaming**: your Twitch, YouTube, Kick and TikTok channels, with
  their icons, in the Standings header, every widget ready for OBS and a cover
  that hides your setup when you open the garage.

### In each game

**iRacing**
- Licence with safety rating, estimated iRating change and SOF of each class.
- Country flags, and the tyre compound of every car.
- Radar with the exact distance to the cars around you and a light on the side
  where someone is.
- Repair time, fast repairs left and incidents.

**Le Mans Ultimate**
- Virtual energy: laps it lasts, a target per lap to reach the end and how
  much to add.
- Tyres: temperature against the compound's optimum, pressure, wear per lap
  and laps left.
- Damage by area of the car, seen from above.
- Fuel (or virtual energy) and tyre compound of every car in Standings.
- Online, each driver's badge in qualifying and races.
- Radar with the real position of every car around you. It starts turned off
  because the game has its own.

**RaceRoom**
- Online, each driver's rating, reputation and country flag, and the SOF of each
  class.
- The game's own flags and warnings: slow car ahead, distance to the yellow, track
  cuts and the seconds left to give back.
- Damage to engine, gearbox, aero and suspension.
- Tyres: temperature across each one, pressure, tread left and brakes.
- Penalties with their type: drive-through, or stop and go with the seconds to
  stop.
- Radar with the real position of every car around you, turned off at first
  because the game has its own.
- Not available: other cars' fuel and tyres.

### Widgets

Each one is optional and has its own size, theme and options.

- **Relative**: timed gaps, out laps, lapped cars in colour and a warning when
  someone is about to lap you.
- **Standings**: by class, with the columns you want in the order you want.
- **Track map**: sectors, pit lane, class colours and positions.
- **Fuel**: use per lap, laps left (also in timed races) and fuel to add. In
  Le Mans Ultimate, virtual energy next to it, in the same widget.
- **Delta**: against your best, optimal or session lap.
- **Lap times**: current lap and sectors, in purple, green or yellow.
- **Pit helper**: distance to the pit cones, speed limit and what you asked
  for in the stop.
- **Strategy** (off at first): besides the above, the last lap you can wait for
  with the fuel or energy you have. The time lost in the pits is measured from
  everyone's stops; until the first one it is an estimate, marked with "~".
- **Session**: your class position in big, flag, distance to the incident under a
  yellow, time or laps left and temperatures.
- **Inputs**: pedals, gear, steering, speed and pit limiter.
- **LED panels** for flag and gear, and **start lights**.
- **Coach**, **track alerts**, **radar**, **damage** and **tyres**,
  described above.

![Standings in iRacing](img/en/standings.png)

![DeltaOverlay in Le Mans Ultimate: badges, tyres, damage and energy](img/en/overview_lmu.png)

<details>
<summary><b>See the other widgets</b></summary>

| | |
|:-:|:-:|
| ![Relative](img/en/relative.png) | ![Coach](img/en/coach.png) |
| ![Pit helper](img/en/pit.png) | ![Track alerts: rejoin](img/en/rejoin.png) ![Track alerts: multiclass traffic](img/en/traffic.png) |
| ![Fuel and virtual energy (LMU)](img/en/fuel_lmu.png) | ![Tyres (LMU)](img/en/tyres.png) |
| ![Fuel](img/en/fuel.png) | ![Lap times](img/en/laps.png) |
| ![Damage](img/en/damage.png) | ![Track map](img/en/trackmap.png) |
| ![Session](img/en/sessioninfo.png) | ![Inputs](img/en/inputs.png) |
| ![Delta](img/en/delta.png) | ![LED flag](img/en/ledflag.png) ![LED gear](img/en/ledgear.png) |
| ![Start lights](img/en/ledlights.png) | ![Radar (LMU and RaceRoom)](img/en/radar_lmu.png) |
| ![Strategy](img/en/strategy.png) | |

</details>

### Controls

- **Double-click** the tray icon for settings, **right-click** for the menu.
- **Ctrl+Shift+E**: edit mode. Drag a widget by its centre to move it and by a
  corner to resize it; the mouse wheel also scales it.
- **Ctrl+Shift+H**: hide or show everything.
- **Demo mode** (tray menu): a simulated race to place everything without
  opening the game.

Available in English, Spanish, French, Italian, Portuguese and German.

### More details

<details>
<summary><b>Streaming: OBS and your channels</b></summary>

In **Settings → OBS**, turn on "Server for OBS" and copy the address of each
widget you want (for example `http://127.0.0.1:8181/standings`). In OBS, add a
**Browser** source with that address: the widget shows with a transparent
background, even with Game Capture, and even if it is turned off on your
screen. It is only reachable from your own PC.

On that same page, **Garage cover** is an opaque screen that hides your setup.
Add it as another Browser source, on top of everything and full screen: it shows
by itself when you open the garage. Le Mans Ultimate does not say when the
garage is open, so there it shows whenever you are out of the car.

In **Settings → Socials**, write your Twitch, YouTube, Kick or TikTok channel
(one or several) and it shows with its icon in the Standings header, at the
size you choose.

</details>

<details>
<summary><b>Colour themes</b></summary>

Thirteen dark themes and three light ones, for everything or a different one
per widget, and the text size of each widget. Warnings keep their colour on
every theme.

</details>

<details>
<summary><b>Track maps</b></summary>

Some tracks come with the map already included. On the rest, it is recorded on
your first clean lap.

</details>

<details>
<summary><b>Car brand logos</b></summary>

The program ships none (they are trademarks of their owners). When a car has
no logo, it downloads it into a `Cars` folder next to the program: once, the
[community logo pack made for TinyPedal](https://www.danrazor.net/lmu/TinyPedal/lmu_brandlogo.zip)
(9 MB) and, for brands that pack lacks, the one from
[car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset).

Your own PNGs in `Cars`, one per brand and named after it (`bmw.png`,
`porsche.png`…), take priority and are never overwritten. Turn downloads off in
**Settings → General → Download missing car logos**. DeltaOverlay is not
affiliated with the brands, that pack or that dataset.

</details>

<details>
<summary><b>What it connects to</b></summary>

- **GitHub**, at startup and once a day, to check for a new version. Turn it off in
  **Settings → General → Notify about new versions**. The new version is only
  downloaded if you press **Update now**.
- **danrazor.net** and **jsDelivr**, when a car has no logo. jsDelivr only gets
  the brand name. Turn it off in **Settings → General → Download missing car
  logos**.
- **game.raceroom.com**, only if you race online in RaceRoom: once a week it
  downloads the public list of drivers to show their country flags. Turn it off in
  **Settings → General → Country flags in RaceRoom**.

Nothing about you is sent. Settings are saved in `%APPDATA%\DeltaOverlay`.

</details>

### Good to know

- It does not work in VR.
- It is an early version. If something goes wrong, tell us on
  [Discord](https://discord.gg/Skg4Rv4VqC) or open an
  [issue](https://github.com/deltaoverlay/deltaoverlay/issues) describing what
  you were doing. If you are asked for data, turn on **Settings → General →
  Save diagnostics next to the program** and send the `diagnostico` folder; it
  stays on your PC until you send it.

### Support the project

DeltaOverlay is free, with nothing locked behind a payment. If it helps you on
track, you can [buy me a coffee on Ko-fi](https://ko-fi.com/deltaoverlay).

---

## Español

DeltaOverlay es un overlay nativo y ligero para Windows. Sin instalador y sin
cuenta: se descomprime y se ejecuta. Detecta a qué juego estás jugando y guarda
una colocación distinta para cada uno.

![DeltaOverlay: standings, relative, copiloto, delta, radar, inputs, mapa y combustible](img/es/overview.png)

### Cómo empezar

1. Descarga `DeltaOverlay-x.y.z.zip` de
   [Releases](https://github.com/deltaoverlay/deltaoverlay/releases/latest) y
   descomprímelo donde quieras.
2. Pon el juego en **pantalla completa sin bordes** o **en ventana**. En
   pantalla completa exclusiva no se ve ningún overlay.
3. Ejecuta `deltaoverlay.exe`. Aparece un icono en la bandeja del sistema,
   junto al reloj, y los widgets salen cuando entras a pista. La primera vez
   se abren también los ajustes; si lo ejecutas otra vez, vuelven a salir.

La primera vez Windows puede avisar con **"Windows protegió su PC"** porque el
programa aún no está firmado: pulsa **Más información** y luego **Ejecutar de
todas formas**. Algún antivirus puede desconfiar por el mismo motivo.

**Para actualizar**: cuando hay versión nueva, el programa te avisa. Desde la
0.3.11, pulsa **Actualizar ahora** en **Ajustes → General**: la descarga,
comprueba que está firmada por nosotros, la instala y se vuelve a abrir con todo
como estaba. Desde una versión anterior, descarga el zip a mano una vez más; tu
configuración se conserva.

<details>
<summary><b>¿No ves el overlay? Cómo poner la pantalla en cada juego</b></summary>

Pon el juego sin bordes y con la **misma resolución que tu monitor**:

- **iRacing**: en las opciones de gráficos, desmarca **Full Screen** y
  **Border**.
- **Le Mans Ultimate**: Ajustes → Gráficos → modo de ventana (**Window Mode**)
  → **Borderless**. Si se ve mal o usas triple pantalla, prueba con
  **Windowed**.
- **RaceRoom**: en las opciones de vídeo, pon el modo de ventana en
  **Borderless Windowed**.

Si sale la barra de Windows, haz clic dentro del juego. Si sigue ahí, revisa
que la resolución sea la de tu monitor.

Si aún no sale nada, recuerda que los widgets aparecen al entrar en pista. Para
probarlos sin juego, activa el **Modo demo** en el menú de la bandeja.

</details>

### Lo más destacado

- **Copiloto de curvas**: marcha, velocidad mínima y punto de frenada de cada
  curva. Aprende tu mejor paso por cada una y también puede aprender de la
  vuelta más rápida vista con tu coche.
- **Avisos de tráfico multiclase**: qué coche más rápido está a punto de
  alcanzarte, o a qué coche más lento vas a alcanzar tú, en cuántos segundos y
  en qué curva.
- **Avisos al volver a pista**: tras una salida o un trompo, si toca esperar o
  la vía está libre.
- **Estrategia de paradas**: en carrera, qué pasa si paras ahora: cuánto tiempo
  pierdes, en qué puesto sales y entre qué coches.
- **Posiciones en directo** en carrera durante toda la vuelta, no solo al
  pasar por meta.
- **Pensado para directos**: tus canales de Twitch, YouTube, Kick y TikTok, con
  su icono, en la cabecera de Standings, todos los widgets listos para OBS y una
  pantalla que tapa tus reglajes al abrir el garaje.

### En cada juego

**iRacing**
- Licencia con safety rating, iRating estimado y SOF de cada clase.
- Banderas de país y compuesto de neumático de cada coche.
- Radar con la distancia exacta a los coches de alrededor y una luz hacia el
  lado donde va alguien.
- Tiempo de reparación, reparaciones rápidas que quedan e incidentes.

**Le Mans Ultimate**
- Energía virtual: vueltas que aguanta, objetivo por vuelta para llegar al
  final y cuánto repostar.
- Neumáticos: temperatura respecto a la óptima del compuesto, presión,
  desgaste por vuelta y vueltas que quedan.
- Daños por zona, con el coche visto desde arriba.
- Combustible (o energía virtual) y compuesto de todos los coches en Standings.
- Online, la insignia de cada piloto en clasificación y carrera.
- Radar con la posición real de los coches de alrededor. Viene apagado porque
  el juego ya trae uno.

**RaceRoom**
- Online, rating, reputación y bandera de país de cada piloto, y SOF de cada
  clase.
- Las banderas y avisos del juego: coche lento delante, distancia a la amarilla,
  recortes y los segundos que te faltan por devolver.
- Daños de motor, cambio, aerodinámica y suspensión.
- Neumáticos: temperatura a lo ancho de cada uno, presión, banda que queda y
  frenos.
- Sanciones con su tipo: drive-through, o stop and go con los segundos de
  parada.
- Radar con la posición real de los coches de alrededor, apagado de primeras
  porque el juego ya trae uno.
- No disponible: combustible y neumáticos de los demás.

### Widgets

Cada uno es opcional y tiene su tamaño, su tema y sus opciones.

- **Relative**: gaps cronometrados, vueltas de salida, doblados en color y
  aviso cuando alguien está a punto de doblarte.
- **Standings**: por clase, con las columnas que quieras y en el orden que
  quieras.
- **Mapa del circuito**: sectores, pit lane, colores por clase y posiciones.
- **Combustible**: gasto por vuelta, vueltas restantes (también en carreras
  por tiempo) y cuánto repostar. En Le Mans Ultimate, con la energía virtual
  al lado, en el mismo widget.
- **Delta**: contra tu mejor vuelta, la óptima o la de la sesión.
- **Tiempos de vuelta**: vuelta en curso y sectores, en lila, verde o amarillo.
- **Boxes**: distancia a los conos, límite de velocidad y lo pedido para la
  parada.
- **Estrategia** (apagado de primeras): además de lo de arriba, hasta qué vuelta
  puedes esperar con el combustible o la energía que llevas. El tiempo que se
  pierde en boxes se mide con las paradas de todos; hasta la primera es una
  estimación, marcada con "~".
- **Sesión**: tu posición en la clase en grande, bandera, distancia al incidente
  con amarilla, tiempo o vueltas restantes y temperaturas.
- **Inputs**: pedales, marcha, volante, velocidad y limitador de boxes.
- **Paneles LED** de bandera y marcha, y **semáforo de salida**.
- **Copiloto**, **avisos de pista**, **radar**, **daños** y
  **neumáticos**, explicados arriba.

![Standings en iRacing](img/es/standings.png)

![DeltaOverlay en Le Mans Ultimate: insignias, neumáticos, daños y energía](img/es/overview_lmu.png)

<details>
<summary><b>Ver los demás widgets</b></summary>

| | |
|:-:|:-:|
| ![Relative](img/es/relative.png) | ![Copiloto](img/es/coach.png) |
| ![Boxes](img/es/pit.png) | ![Avisos de pista: reincorporación](img/es/rejoin.png) ![Avisos de pista: tráfico multiclase](img/es/traffic.png) |
| ![Combustible y energía virtual (LMU)](img/es/fuel_lmu.png) | ![Neumáticos (LMU)](img/es/tyres.png) |
| ![Combustible](img/es/fuel.png) | ![Tiempos de vuelta](img/es/laps.png) |
| ![Daños](img/es/damage.png) | ![Mapa](img/es/trackmap.png) |
| ![Sesión](img/es/sessioninfo.png) | ![Inputs](img/es/inputs.png) |
| ![Delta](img/es/delta.png) | ![Bandera LED](img/es/ledflag.png) ![Marcha LED](img/es/ledgear.png) |
| ![Semáforo](img/es/ledlights.png) | ![Radar (LMU y RaceRoom)](img/es/radar_lmu.png) |
| ![Estrategia](img/es/strategy.png) | |

</details>

### Manejo

- **Doble clic** en el icono de la bandeja para los ajustes, **clic derecho**
  para el menú.
- **Ctrl+Shift+E**: modo edición. Arrastra un widget por el centro para
  moverlo y por una esquina para cambiar su tamaño; la rueda del ratón también
  lo escala.
- **Ctrl+Shift+H**: ocultar o mostrar todo.
- **Modo demo** (menú de la bandeja): una carrera simulada para colocarlo todo
  sin abrir el juego.

Disponible en español, inglés, francés, italiano, portugués y alemán.

### Más detalles

<details>
<summary><b>Directos: OBS y tus canales</b></summary>

En **Ajustes → OBS**, activa "Servidor para OBS" y copia la dirección de cada
widget que quieras (por ejemplo `http://127.0.0.1:8181/standings`). En OBS,
añade una **Fuente de navegador** con esa dirección: el widget sale con fondo
transparente, aunque uses "Captura de juego" y aunque lo tengas desactivado en
tu pantalla. Solo se puede abrir desde tu propio PC.

En esa misma página, **Tapar garaje** es una pantalla opaca que esconde tus
reglajes. Añádela como otra fuente de navegador, encima de todo y a pantalla
completa: sale sola al abrir el garaje. Le Mans Ultimate no dice cuándo está
abierto, así que ahí sale siempre que no estás en el coche.

En **Ajustes → Redes**, escribe tu canal de Twitch, YouTube, Kick o TikTok
(uno o varios) y sale con su icono en la cabecera de Standings, al tamaño que
elijas.

</details>

<details>
<summary><b>Temas de color</b></summary>

Trece temas oscuros y tres claros, para todo o uno distinto en cada widget, y
el tamaño de letra de cada widget. Los avisos mantienen su color con cualquier
tema.

</details>

<details>
<summary><b>Mapas de los circuitos</b></summary>

Algunos circuitos traen ya el mapa. En los demás se graba en tu primera vuelta
limpia.

</details>

<details>
<summary><b>Logos de las marcas de coches</b></summary>

El programa no trae ninguno (son marcas de sus dueños). Cuando a un coche le
falta el logo, lo baja a una carpeta `Cars` junto al programa: una vez, el
[pack de logos hecho por la comunidad para TinyPedal](https://www.danrazor.net/lmu/TinyPedal/lmu_brandlogo.zip)
(9 MB) y, para las marcas que ese pack no tiene, el de
[car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset).

Tus propios PNG en `Cars`, uno por marca y con su nombre (`bmw.png`,
`porsche.png`…), tienen prioridad y nunca se pisan. La descarga se desactiva en
**Ajustes → General → Bajar los logos de coches que falten**. DeltaOverlay no
tiene relación con las marcas, ni con ese pack ni con ese conjunto.

</details>

<details>
<summary><b>A qué se conecta</b></summary>

- **GitHub**, al arrancar y una vez al día, para ver si hay versión nueva. Se
  desactiva en **Ajustes → General → Avisar de versiones nuevas**. La versión
  nueva solo se descarga si pulsas **Actualizar ahora**.
- **danrazor.net** y **jsDelivr**, cuando a un coche le falta el logo. A
  jsDelivr solo le llega el nombre de la marca. Se desactiva en **Ajustes →
  General → Bajar los logos de coches que falten**.
- **game.raceroom.com**, solo si corres online en RaceRoom: una vez por semana
  baja la lista pública de pilotos para poner sus banderas de país. Se desactiva
  en **Ajustes → General → Banderas de país en RaceRoom**.

No envía nada tuyo. La configuración se guarda en `%APPDATA%\DeltaOverlay`.

</details>

### Conviene saber

- No funciona en realidad virtual.
- Es una versión temprana. Si algo falla, cuéntalo en
  [Discord](https://discord.gg/Skg4Rv4VqC) o abre un
  [issue](https://github.com/deltaoverlay/deltaoverlay/issues) contando qué
  hacías. Si se te piden datos, activa **Ajustes → General → Guardar
  diagnóstico junto al programa** y manda la carpeta `diagnostico`; se queda en
  tu PC hasta que tú la mandes.

### Apoya el proyecto

DeltaOverlay es gratis y no tiene nada de pago. Si te ayuda en pista, puedes
[invitarme a un café en Ko-fi](https://ko-fi.com/deltaoverlay).

---

<sub>DeltaOverlay is not an official product of iRacing, Le Mans Ultimate or
RaceRoom and is not affiliated with iRacing.com Motorsport Simulations,
Motorsport Games, Studio 397 or the makers of RaceRoom. · DeltaOverlay no es un
producto oficial de iRacing, Le Mans Ultimate ni RaceRoom, ni está relacionado
con sus creadores.</sub>

<sub>Third-party licences / Licencias de terceros: `LICENCIAS.txt`, included in
the zip. Country flags: [flag-icons](https://github.com/lipis/flag-icons)
(MIT).</sub>
