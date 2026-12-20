# GCO Drums - Mirifico v1.3.4

Un sampler de batería multimicrófono (VST3, AU, CLAP y Standalone) de GCO Studios, grabado en Mirifico Estudio, La Plata, Argentina. Usa el mismo motor que [GCO Drums - Studio A](https://github.com/juangasco/StudioA-Drums).

Descarga: https://github.com/juangasco/GCO-DRUMS-Mirifico/releases (ver [Instalación](#instalación)).

## Novedades de la 1.3.4
- La nota del canal master ("Main out only...") ahora va debajo del botón FX en vez de quedar tapada.

## La batería y los micrófonos

| Cuerpo | En el plugin |
|---|---|
| Bombo | Kick (GM 35/36) |
| Redoblante: Brass | Snare (GM 38/40, con bordona) y Snare Off (GM 37, sin bordona), se elige con el selector **Snare** |
| Redoblante: Supraphonic Low | Snare (GM 38/40, con bordona) y Snare Off (GM 37, sin bordona), se elige con el selector **Snare** |
| Tom 1 | Tom 1 (GM 48/50) |
| Tom 2 | Tom 2 (GM 45/47) |
| Tom 3 (de piso) | Tom 3 (GM 41/43) |

**Canales**: Kick In, Kick Out, Kick Sub, Snare Top, Snare Bot, Tom 1-3 (mics cercanos), más los compartidos OH Mono, OH (estéreo), Room Mono, Room Far (estéreo) y Corridor (estéreo).

## Todo lo que trae esta versión

**Batería y ejecución**
- Bombo, dos redoblantes (Brass y Supraphonic Low, cada uno con y sin bordona, que se eligen con el menú **Snare** debajo del pad del redoblante) y 3 toms, con capas de velocity y round robins al azar (nunca la misma toma dos veces seguidas). Dentro de cada capa el volumen varía levemente, así el paso entre capas es suave.
- Mapa de notas GM: 35/36 bombo, 38/40 redoblante, 37 redoblante sin bordona, 50/48 tom 1, 47/45 tom 2, 43/41 tom 3. Cualquier canal MIDI.
- Pads para tocar con el mouse (cuanto más arriba hacés clic, más fuerte el golpe). El MIDI que entra y los clics en los pads salen por la salida MIDI.
- Dos sets de samples: Normalized (más fuerte, mismo balance) y Original (los niveles grabados), que se eligen con el menú **Normalized / Original** al lado de **Samples folder...**.
- Todos los mics de un golpe arrancan en la misma muestra, así la fase entre mics cercanos, overheads y rooms es la misma que en la grabación.

**Mixer**
- 13 canales: Kick In, Kick Out, Kick Sub, Snare Top, Snare Bot, Tom 1-3, más los compartidos OH Mono, OH, Room Mono, Room Far y Corridor.
- Cada canal tiene volumen, paneo, solo, mute, fase y selector de salida.
- Kick Bus y Snare Bus, cada uno con su fader, paneo, mute, solo, fase, EQ / compresor y salida.
- 34 salidas (17 pares estéreo): Main 1-2, después un par por canal en el orden del mixer (Kick In 3-4, Kick Out 5-6, ...) y al final los buses. Por defecto cada canal va al Main (o a su bus); elegí el par "Out" de un canal para mezclarlo en tu DAW.

**FX (en cada canal, los buses y el master)**
- EQ de 4 bandas (pasa altos, shelf grave, campana, shelf agudo, pasa bajos) con curva interactiva y analizador en tiempo real.
- Compresor: Clean, 1176, LA-2A, dbx 160 y GCO Bus (un modelo de mi Gyraf G-Comp), con medidor de reducción de ganancia.
- Transient designer (ataque / sustain) y Drive (Tape, Tube, Transistor, Hard Clip, Fuzz, Lo-Fi; oversampling 2x).
- Limitador en el master con ganancia de entrada, techo y release (lookahead de 1.5 ms).

**EDIT (cada canal de micrófono)**
- Samples: reemplazá cualquier sample del canal. Una grilla de capas de velocity x RR1-RR3 por cuerpo; hacé clic o soltá un archivo en un slot, la X o el clic derecho lo deja vacío, y con Cmd/Ctrl-clic o arrastrando copiás un slot a otro. Clear all vacía todos los slots y Reset all vuelve a poner los samples del plugin. Los slots vacíos se saltean, así ningún golpe queda mudo. Se guarda con la sesión y en los presets.
- Pitch: +/-12 semitonos por canal. Los overheads y rooms siguen la afinación del mic cercano principal de cada cuerpo.
- Envolvente (ADSR) por mic, con Link kick mics / Link snare mics y Link OH & rooms (para cortar también las colas de los rooms).

**SEND (cada mic cercano)**
- Una perilla por cada mic de OH / room: cuánto suena ese cuerpo en ese mic. Los mics del bombo comparten un juego, los del redoblante otro (con y sin bordona) y cada tom tiene el suyo.

**Trigger**
- 5 entradas de trigger de audio (bombo, redoblante, tom 1, tom 2 y tom de piso) para tocar la batería desde tus pistas: elección del cuerpo, gate open / close, tiempo de retrigger, dinámica, y Thru para escuchar la entrada misma. Mandá tus pistas de batería a las entradas side-chain / extra del plugin. Los golpes disparados salen por la salida MIDI. En Logic los instrumentos tienen una sola entrada side-chain, así que solo está disponible la entrada 1.

**Otros**
- Presets (guardar y cargar toda la mezcla), ventana redimensionable y la versión debajo del nombre del plugin.
- Con los samples normalizados el plugin suena fuerte: empezá con el fader master cerca de -12 dB.

## Instalación

Descargá los archivos de la página de [Releases](https://github.com/juangasco/GCO-DRUMS-Mirifico/releases). Hay dos formas:

### Con el instalador (recomendado)

| Sistema | Archivo |
|---|---|
| macOS | `GCO-Drums-Mirifico-Installer-Mac.pkg` |
| Windows | `GCO-Drums-Mirifico-Installer-Windows.exe` |
| Linux | `GCO-Drums-Mirifico-Installer-Linux.run` |

El instalador pone los formatos del plugin en las carpetas estándar y los samples (los dos sets) en `Music/GCO Drums Mirifico/Samples`, donde el plugin los encuentra solo. Elegí qué set suena con el menú **Normalized / Original** al lado de **Samples folder...** en el plugin.

Los instaladores no están firmados, así que la primera vez el sistema te avisa:

- **macOS**: si dice que no se puede abrir el instalador, andá a **Ajustes del Sistema > Privacidad y seguridad** y tocá **Abrir de todos modos** (en macOS más viejos, clic derecho en el .pkg y **Abrir**). Para instalar solo algunas partes, usá **Personalizar**.
- **Windows**: si SmartScreen dice "Windows protegió su PC", tocá **Más información > Ejecutar de todas formas**.
- **Linux**: ejecutalo desde una terminal: `chmod +x GCO-Drums-Mirifico-Installer-Linux.run && ./GCO-Drums-Mirifico-Installer-Linux.run`. Se instala para tu usuario (`~/.vst3`, `~/.clap`, `~/.local/bin`, y los samples en tu carpeta Música).

Después reiniciá tu DAW y volvé a escanear los plugins.

### Instalación manual (zip)

Descargá el zip del plugin para tu sistema (`GCO-Drums-Mirifico-Mac.zip`, `-Windows.zip` o `-Linux.zip`) y un zip de samples (ver [Samples](#samples)).

**macOS**: descomprimilo y copiá los plugins a las carpetas del sistema:

```
sudo mkdir -p /Library/Audio/Plug-Ins/VST3 /Library/Audio/Plug-Ins/Components /Library/Audio/Plug-Ins/CLAP
sudo cp -R "VST3/GCO Drums - Mirifico.vst3" /Library/Audio/Plug-Ins/VST3/
sudo cp -R "AU/GCO Drums - Mirifico.component" /Library/Audio/Plug-Ins/Components/
sudo cp -R "CLAP/GCO Drums - Mirifico.clap" /Library/Audio/Plug-Ins/CLAP/
```

Los plugins no están firmados ni notarizados, así que macOS puede bloquearlos la primera vez. Para habilitarlos:

```
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/VST3/GCO Drums - Mirifico.vst3"
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/Components/GCO Drums - Mirifico.component"
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/CLAP/GCO Drums - Mirifico.clap"
```

**Windows**: copiá `GCO Drums - Mirifico.vst3` a `C:\Program Files\Common Files\VST3` y `GCO Drums - Mirifico.clap` a `C:\Program Files\Common Files\CLAP`.

**Linux**: descomprimilo y ejecutá `./install.sh` (instala los plugins para tu usuario), o copialos vos:

```
mkdir -p ~/.vst3 ~/.clap
cp -R "VST3/GCO Drums - Mirifico.vst3" ~/.vst3/
cp -R "CLAP/GCO Drums - Mirifico.clap" ~/.clap/
```

La app standalone es `Standalone/GCO Drums - Mirifico` (si hace falta, hacela ejecutable con `chmod +x`).

## Samples

Los instaladores ya incluyen los samples. Para instalarlos a mano, bajá los zips de samples del [release v1.1.0](https://github.com/juangasco/GCO-DRUMS-Mirifico/releases/tag/v1.1.0) (las versiones nuevas arman sus instaladores con esos). Son archivos WAV de 24 bits / 48 kHz, en dos sets con los mismos archivos:

- **Normalized** (`GCO-Drums-Mirifico-Samples-Normalized.zip`): una ganancia por micrófono para toda la librería, así el golpe más fuerte de cada mic queda en -1 dBFS. Se mantienen las capas de velocity y el balance de cada cuerpo en los overheads y rooms. Con este set el plugin suena más fuerte: empezá con el fader master cerca de -12 dB.
- **Original** (`GCO-Drums-Mirifico-Samples-Original.zip`): los niveles tal como se grabaron.

Descomprimí uno o los dos sets en la ubicación por defecto, donde el plugin los encuentra solo. Si están los dos, elegí cuál suena con el menú **Normalized / Original** al lado de **Samples folder...**. También podés elegir cualquier carpeta con **Samples folder...**.

- macOS: `~/Music/GCO Drums Mirifico/Samples`
- Windows: `C:\Users\<tu usuario>\Music\GCO Drums Mirifico\Samples`
- Linux: `~/Music/GCO Drums Mirifico/Samples`

El plugin busca en la carpeta y sus subcarpetas archivos con el nombre `PREFIJO_MIC_V<capa>_RR<n>.wav`:

| Prefijo | Cuerpo |
|---|---|
| `KIK` | Bombo |
| `SNRB` / `SNRBO` | Redoblante Brass (con / sin bordona) |
| `SNRS` / `SNRSO` | Redoblante Supraphonic Low (con / sin bordona) |
| `TOM1`...`TOM3` | Toms, de agudo a grave |

Nombres de mics: `KICK_IN`, `KICK_OUT`, `KICK_SUB`, `SN_TOP`, `SN_BOT`, `TOM_1`...`TOM_3`, `OH_MONO`, `OH`, `ROOM_MONO`, `ROOM_FAR`, `CORRIDOR`. Las tomas o capas nuevas se cargan solas si siguen estos nombres.

## Historial de versiones

- **1.3.4**: la nota del canal master ahora va debajo del botón FX.
- **1.3.3**: **SEND** en cada mic cercano (cuánto suena el cuerpo en cada mic de overhead y room). Nuevo orden de los canales: nombre, EDIT, FX, SEND, paneo, solo / mute / fase, fader, salida.
- **1.3.2**: los slots de samples vacíos se saltean, así ningún golpe queda mudo.
- **1.3.1**: los overheads y rooms siguen la afinación de cada cuerpo. Links de envolvente: Link kick mics, Link snare mics y Link OH & rooms.
- **1.3.0**: la ventana **EDIT** por canal de micrófono (samples, pitch y envolvente juntos): reemplazar cualquier sample por capa de velocity y round robin, slots vacíos, Clear all / Reset all, copiar slots. Vuelve el **Thru** del trigger, con gate open y close. 34 salidas separadas activas por defecto. La versión aparece debajo del nombre del plugin.

## Licencia de los samples

Los samples se pueden usar libremente en tu música y tus producciones, también comerciales. La única condición: siempre que se pueda, mencioná que los usaste, por ejemplo *"Batería: GCO Drums - Mirifico de GCO Studios"*. Ver [LICENSE-SAMPLES.md](https://github.com/juangasco/GCO-DRUMS-Mirifico/blob/main/LICENSE-SAMPLES.md).
