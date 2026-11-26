# Recibe3DS

Aplicación homebrew para **Nintendo 3DS / 2DS / New 3DS** que recibe archivos
desde un PC u otro dispositivo de la **misma red local**.

La 3DS muestra su dirección IP en pantalla. En el PC se abre esa dirección en
un navegador, se arrastran los archivos y se pulsa **Enviar**. No hay que
instalar nada en el PC.

## Características

- Servidor HTTP integrado en la 3DS (puerto `8080`).
- Interfaz web sencilla: arrastrar archivos, barra de progreso, **velocidad** y varios archivos a la vez.
- Subida con **una sola conexión HTTP**. Se probó con 6 y con 3 conexiones
  paralelas, pero la 3DS no las gestiona de forma fiable; la versión final
  prioriza que funcione siempre.
- La 3DS muestra en tiempo real bytes transferidos, porcentaje, velocidad y
  **tiempo transcurrido en segundos**; al terminar aparece el total.
- Código final limpio: se quitó el módulo experimental de conexiones
  paralelas y el HTML embebido solo calcula el CRC completo del archivo.
- La SD se escribe en un **hilo secundario con una cola circular de 8 bloques
  de 64 KB**, así que la red no se detiene mientras se vuelca cada bloque. El
  archivo se preasigna con `FSFILE_SetSize()` y cada bloque se escribe con
  `FS_WRITE_FLUSH`, igual que 3hs.
- La carpeta de destino se elige dentro de la app con el pad.
- Los archivos se escriben directamente en la SD (no se cargan enteros en RAM).
- Si un archivo ya existe, se guarda como `nombre_1.ext`, `nombre_2.ext`, etc.
- Durante la transferencia la pantalla baja muestra progreso, velocidad y
  contador de segundos.
- **Verificación CRC-32:** el navegador calcula el CRC al seleccionar cada
  archivo y la 3DS lo recalcula mientras recibe. Si no coincide, borra el
  archivo y avisa del error.
- Se puede cancelar una transferencia con **START**.
- Los archivos seleccionados aparecen en la web con su CRC antes de pulsar
  **Enviar**.
- Funciona en Old 3DS / 2DS (usa `console`, sin GPU ni librerías extra).

## Requisitos

- 3DS/2DS con homebrew (HBMenu / Luma3DS) y WiFi conectado a la red local.
- El PC y la 3DS en la **misma red**, en la banda de **2,4 GHz**
  (la 3DS no soporta 5 GHz ni WPA3).
- Para compilar: **devkitARM + libctru** de devkitPro.

Instalación de devkitPro (resumen):

```bash
# Linux / macOS: descargar y ejecutar el instalador de devkitPro
# https://devkitpro.org/wiki/Getting_Started/devkitARM
wget https://apt.devkitpro.org/install-devkitpro-pacman
chmod +x install-devkitpro-pacman
sudo ./install-devkitpro-pacman
sudo dkp-pacman -S 3ds-dev
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=/opt/devkitpro/devkitARM
```

En Windows se usa el instalador de devkitPro y se compila desde MSYS2.

## Compilación

```bash
cd recibe3ds
make
```

Genera `Recibe3DS.3dsx` y `Recibe3DS.smdh`. El Makefile funciona aunque la
ruta del proyecto contenga espacios.

Si editas `romfs/index.html`, actualiza la copia embebida antes de compilar:

```bash
python3 - <<'PY'
from pathlib import Path
data = Path('romfs/index.html').read_bytes()
def esc(b):
    return b.decode('utf-8').replace('\\','\\\\').replace('"','\\"') \
            .replace('\n','\\n').replace('\r','\\r').replace('\t','\\t')
lines = ['/* Generado desde romfs/index.html. No editar a mano. */',
         '#pragma once', '', 'static const char INDEX_HTML[] =']
for i in range(0, len(data), 100):
    lines.append('    "' + esc(data[i:i+100]) + '"')
lines += ['    ;', '', '#define INDEX_HTML_LEN (sizeof(INDEX_HTML) - 1)', '']
Path('source/index_html.h').write_text('\n'.join(lines), encoding='utf-8')
PY
```

### Compilación sin instalar nada en el sistema (Docker)

Si tienes Docker, puedes usar la imagen oficial de devkitPro. No instala
paquetes en `/opt` ni modifica el sistema; solo descarga una imagen (≈2 GB):

```bash
cd "/home/dmlan/Documentos/Default Project/recibe3ds"
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/work" -w /work devkitpro/devkitarm make
```

Para limpiar los generados:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/work" -w /work devkitpro/devkitarm make clean
```

## Instalación en la SD

Copia ambos archivos a una carpeta de tu tarjeta SD:

```
SD:/3ds/Recibe3DS/Recibe3DS.3dsx
SD:/3ds/Recibe3DS/Recibe3DS.smdh
```

Arranca **HBMenu** desde la 3DS y abre **Recibe3DS**.

## Uso

### En la 3DS

1. Conecta la consola al WiFi antes de abrir la app (Ajustes del sistema).
2. Abre **Recibe3DS**. En la pantalla alta aparecerá algo como:

   ```
   === RECEPTOR ARCHIVOS 3DS === por dmlan
   WiFi: conectado
   IP:   192.168.1.50
   PC:   http://192.168.1.50:8080/
   Destino: /3ds/Recibe
   Esperando archivos...
   ```

   Después de cada envío aparece también `CRC OK XXXXXXXX` (o `CRC MAL ...`)
   y `Tiempo: N s`.

3. En la pantalla baja elige la carpeta con las flechas:
   - **↑ / ↓** — elegir subcarpeta
   - **A** — entrar en la carpeta
   - **B** — subir un nivel
   - **Y** — confirmar la carpeta actual como destino
   - **R** — ir a la raíz de la SD
   - **START** — salir

   La carpeta que se ve en pantalla es siempre el destino: al entrar o salir
   se actualiza sola. **Y** solo la confirma y muestra el aviso. Al arrancar,
   el destino es `/3ds/Recibe` (se crea sola).

### En el PC

1. Abre `http://IP:8080/` en Chrome, Firefox, Edge, Safari... Escribe la URL
   **completa con `http://`** (en Firefox evita que intente primero HTTPS).
2. Arrastra los archivos a la zona punteada (o haz clic para elegirlos).
   Verás el nombre, el tamaño y el **CRC** de cada uno; **Enviar** se activa
   cuando termina el cálculo.
3. Pulsa **Enviar**. Verás la barra de progreso y, si el CRC coincide,
   `Guardado ... (CRC ... correcto)`. Si no coincide, la 3DS borra el archivo.

La app vuelve automáticamente a "Esperando archivos..." y admite más envíos.

## Controles durante la transferencia

- **START** — cancelar y borrar el archivo parcial.
- No apagues la consola ni cierres la app hasta ver "Guardado".

## Limitaciones

- Solo funciona dentro de la LAN; el tráfico **no va cifrado**. Úsalo en una
  red de confianza.
- La 3DS necesita WiFi 2,4 GHz con WPA/WPA2 (no WPA3).
- Un archivo individual no puede superar ~4 GB (límite de FAT32).
- No hay reanudación: si se corta la red, hay que volver a enviar el archivo.
- El puerto es fijo (`8080`). Cambia `PORT` en `source/main.c` si hace falta.

## Estructura

```
recibe3ds/
├── LOGICA.md         Lógica completa para recrear el proyecto con IA
├── Makefile          Compilación (3DSX + SMDH)
├── icon.png          Icono de 48x48
├── releases/
│   ├── v1.0_20261126/ Copia íntegra de la primera versión final
│   └── v1.1_20261126/ Copia íntegra de la versión base actual
├── romfs/
│   └── index.html    Página web (se lee desde aquí, con copia embebida)
└── source/
    ├── main.c        Servidor HTTP, interfaz y explorador de carpetas
    └── index_html.h  Copia embebida de la página, generada desde romfs
```

## Versiones guardadas

- **v1.1_20261126** — versión base actual: **78 s** en el archivo de
  referencia, `Red 64798ms/1976`, `SD 27353ms/1298`,
  `Bloque SD 65504 B`, `Win TCP 65535 B`, `CRC OK`. Incluye cola de 8,
  preasignación, `FS_WRITE_FLUSH`, bloqueo NDM y bloqueo del botón Home.
  Está en `releases/v1.1_20261126/` con binario, SMDH y fuente exactos. El
  `Recibe3DS.3dsx` de la raíz es idéntico al de esta carpeta.
- **v1.0_20261126** — primera versión final: **90 s** en el archivo de
  referencia, `Red 75342ms/2138`, `SD 37892ms/1298`, `Win TCP 65535 B`,
  `CRC OK`. Está en `releases/v1.0_20261126/` con binario, SMDH y fuente
  exactos, conservada para comparar o revertir.

## Documentación de la lógica

`LOGICA.md` contiene la arquitectura, el protocolo HTTP, los algoritmos, las
constantes exactas, los estados internos y todos los experimentos descartados.
Está pensado para que otra IA pueda crear una aplicación parecida sin repetir
pruebas ya resueltas.

## Solución de problemas

- **"sin conexion" en pantalla:** configura el WiFi en la 3DS y espera unos
  segundos; la app lo vuelve a intentar cada 2 s.
- **IP `255.255.255.255`:** versiones anteriores llamaban a `gethostid()`
  antes de `socInit()`. Ya se usa `SOCU_GetIPInfo()` y se valida la IP; si no
  es valida se sigue reintentando en vez de mostrarla.
- **Mancha diagonal en pantalla:** `consoleInit()` desactiva el doble buffer y
  deja un puntero fijo al framebuffer; al redibujar cada fotograma se pintaba
  sobre la imagen que estaba mostrando el LCD. Ahora se reactiva el doble
  buffer y se actualizan los punteros de ambos consoles después de cada swap.
- **No se ve el progreso en la 3DS durante la subida:** el bucle principal
  está ocupado dentro de `handle_upload()`. Ahora se hace `gfxSwapBuffers()`
  también desde ahí; sin eso se dibujaba el progreso en el buffer trasero pero
  nunca se presentaba en pantalla.
- **Error nada más empezar / subida cortada:** `read_headers()` leía todo lo
  que llegaba en el primer paquete. Cuando el navegador enviaba las cabeceras
  y los primeros bytes del archivo juntos, esos bytes se descartaban y el
  archivo se quedaba incompleto o la subida fallaba. Ahora se guarda el resto
  del búfer y se escribe antes de seguir recibiendo.
- **Velocidad baja (techo real):** el diagnóstico mostró `Red 78864ms/10517`
  frente a `SD 216980ms`: TCP entregaba miles de segmentos pequeños y se hacía
  una llamada al servicio FS **por cada segmento**. Ahora los datos se juntan
  en un búfer de 64 KB y se escriben en la SD de una sola vez; al final se
  vacía el resto. El `select()` tampoco se hace por bloque: se intenta
  `recv(MSG_DONTWAIT)` primero y solo se espera si no hay datos. Tras una
  transferencia se muestra `Red ... SD .../escrituras` y `Bloque SD ... B`
  para comprobar que los bloques son grandes.
- **Segundo techo (red):** con la SD ya rápida quedaban `Red 158792ms/11225`
  frente a `SD 37971ms/1298`: TCP entregaba solo ~7 KB por `recv()`. El bloque
  de lectura se amplió a 64 KB y el número de llamadas bajó mucho.
- **La clave era la ventana TCP:** `SO_RCVBUF` debe aplicarse **antes de
  `bind()`/`listen()`**, porque ahí SOCU negocia la ventana inicial. Ajustarlo
  después del `accept()` era demasiado tarde. Con 1 MB de contexto SOCU solo
  entraban 32 KB; con **2 MB** acepta **65535 B** (`Win TCP 65535 B`). 65536
  desborda un campo de 16 bits y rompe la conexión; 2,5 MB, 3 MB y 4 MB también
  fallan. **65535 es el valor final**.
- **Velocidad final (decisión):** se probó dividir cada archivo en 6 y en 3
  `POST` simultáneos con `X-Part-Index`, `X-Part-Start` y `X-Part-CRC`, tanto
  escribiendo con `lseek` en un fichero único como usando temporales por parte.
  La 3DS no gestiona varias conexiones de forma fiable: aparecían `400 Bad
  Request`, velocidades falsas y escrituras muy lentas. La versión final vuelve
  a **una sola conexión**, con 2 MB de contexto y ventana de 65535 B.
- **Último techo (SD):** con red y SD casi empatadas, se añadió un hilo escritor
  con dos buffers de 64 KB. Medición con el mismo archivo: **90 s**,
  `Red 75342ms/2138`, `SD 37892ms/1298`, `CRC OK`. Sin el hilo tardaba 118 s;
  con buffers de 128 KB en el hilo, 94 s. Por eso se conservan 64 KB.
- **Experimentos descartados después de la v1.0** (mismo archivo de referencia,
  CRC siempre OK):

  | Variación | Tiempo |
  |---|---|
  | Hilo, 32 KB | 102 s |
  | Hilo, 96 KB (sin hilo) | 119 s |
  | Hilo, 128 KB | 94 s |
  | Hilo, 128 KB + 3 buffers | 96 s |
  | Hilo, 64 KB + 3 buffers | 92 s |
  | Escritor en core 1 | 135 s |
  | Sin VBlank durante la subida | 93 s |
  | Buffers 32 KB, escrituras 64 KB | 95 s |
  | Prioridad del escritor `0x28` | 93 s |
  | Prioridad del escritor `0x18` | 95 s |
  | **v1.0: `0x20`, 2 buffers de 64 KB** | **90 s** |

  Conclusión: 64 KB, 2 buffers, core 0 y prioridad `0x20` es un óptimo local.
  Cambiar el tamaño, el número de buffers, el core, la prioridad o la espera al
  VBlank empeoró el resultado, así que esos parámetros se conservan en v1.1.
- **Bloqueo WiFi/NDM estilo 3hs:** mantener `aptSetSleepAllowed(false)` y
  `NDMU_EnterExclusiveState(NDM_EXCLUSIVE_STATE_INFRASTRUCTURE)` durante la
  subida bajó a **78 s** (`Red 62200ms/1855`, `SD 38215ms/1298`), sin tocar la
  ventana de 65535 B. Es la configuración base actual.
- **Dos `POST` paralelos (2 MB/s):** con dos conexiones y un escritor por parte
  dio 80 s; con una cola circular de 8 × 64 KB dio 88 s y CRC incorrecto (la
  cabecera `X-File-CRC` aceptaba por prefijo `X-File-CRC-Total`). Descartado:
  la red baja pero el total no mejora. Se volvió a **una sola conexión**.
- **Errores en rojo:** si el CRC falla, la pantalla alta muestra `ERROR` y
  `CRC MAL - archivo borrado` en rojo, y el aviso de la pantalla baja también
  se pinta en rojo. El archivo parcial se borra siempre.
- **Imitación completa de 3hs (configuración actual):** cola circular de 8 ×
  64 KB, `FSUSER_OpenFileDirectly()` + `FSFILE_SetSize()` antes de recibir,
  `FSFILE_Write(..., FS_WRITE_FLUSH)` y `aptSetHomeAllowed(false)` durante la
  subida. Medición: **78 s**, `Red 64798ms/1976`, `SD 27353ms/1298`,
  `CRC OK`. La SD bajó de 39 s a 27 s y la velocidad sale más constante, pero
  la red sigue mandando: el total no mejora respecto a los 78/79 s anteriores.
- La velocidad de la web se promedia en ventanas de 500 ms para evitar picos
  falsos de decenas de MB/s. La 3DS muestra además `Tiempo: N s` en directo y
  el total al terminar.
- **No aparecen carpetas en la raíz `/`:** `join_path()` generaba `//nombre`
  al concatenar la raíz con un subdirectorio. Ya evita el doble slash, así que
  `opendir("/")` y `stat()` funcionan correctamente.
- **El navegador abre en blanco / "conexión reiniciada":** antes se usaba
  `fseek`/`ftell` sobre `romfs:` para calcular `Content-Length`; si daba 0, el
  navegador no pintaba nada. Ahora se lee el fichero directamente, se calcula
  la longitud real y hay una copia embebida de la página como respaldo. Además
  el cuerpo se envía en bloques de 4 KB y la conexión se cierra con `shutdown`
  (un `close` con datos sin leer producía un RST en Firefox).
- **Firefox no carga la página pero Chrome/Brave sí:** Firefox (136+) usa
  *HTTPS-First*: prueba `https://IP:8080/` antes que `http://` y espera unos
  segundos antes de reintentar. Escribe siempre `http://IP:8080/` completo; si
  sigue fallando, desactiva en Firefox *HTTPS-Only Mode* y pon
  `browser.fixup.fallback-to-https = false` en `about:config`. La app ya corta
  enseguida las conexiones TLS y solo espera 5 s, así que el reintento http
  entra sin problema.
- **El navegador no carga la página:** comprueba la IP, que ambos equipos estén
  en la misma red y que el firewall del PC no bloquee la salida al puerto 8080.
- **No puedo cambiar de carpeta después de elegir:** ahora la carpeta mostrada
  en la pantalla baja **es** el destino. Entrar con **A** o subir con **B**
  actualiza el destino automáticamente; **Y** solo lo confirma. Durante una
  transferencia la navegación queda bloqueada para no cambiar el destino a
  medias.
- **Error al crear el archivo:** elige una carpeta con permisos de escritura
  (por ejemplo `/3ds/Recibe`) pulsando **Y** sobre ella.
- **El archivo llega con otro nombre:** ya existía uno igual; se añadió `_1`,
  `_2`, etc. para no sobrescribirlo.
- **`CRC incorrecto` / `CRC MAL`:** los datos recibidos no coinciden con los
  calculados por el navegador. La 3DS borra el archivo parcial; repite la subida.
  Si falla siempre con el mismo archivo, comprueba que usas la página nueva
  (recarga con Ctrl+F5) y que la SD no esté llena.
