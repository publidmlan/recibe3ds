# Lógica completa de Recibe3DS v1.1

Documento pensado para que, en el futuro, otra IA pueda crear una aplicación
parecida partiendo de este proyecto. Describe **la lógica y las decisiones**,
no solo el manejo del programa.

La versión documentada es la guardada en `releases/v1.1_20261126/`.
La v1.0 original sigue intacta en `releases/v1.0_20261126/` para comparar.

---

## 0. Reglas innegociables del diseño

1. **La consola siempre es el servidor.** El PC es solo un navegador; no se
   instala nada en el PC.
2. **Una sola conexión HTTP por archivo.** Se probó con 3 y con 6 `POST`
   paralelos y la consola no los gestiona de forma fiable. Los archivos
   seleccionados se envían **en cola**, uno detrás de otro.
3. **Streaming a la tarjeta SD.** El archivo nunca se carga entero en RAM.
4. **CRC-32 calculado en el navegador y verificado en la consola.** Si no
   coincide, o si se cancela, se borra el archivo parcial.
5. **HTTP llano sobre TCP/IPv4.** Sin HTTPS: la consola no tiene TLS aquí.
6. **Interfaz en español** y primera línea de la pantalla alta terminada en
   `por dmlan`.
7. **No cambiar los parámetros de rendimiento sin medirlos.** Los valores
   actuales son el resultado de muchos experimentos descartados (ver §9).

---

## 1. Contrato de la aplicación

### Entrada

- Usuario de la consola: navega por carpetas con el pad y elige el destino.
- Usuario del PC: abre `http://<IP>:8080/`, arrastra archivos y pulsa Enviar.

### Salida

- Archivos escritos en la carpeta elegida de la SD, con nombres únicos.
- Progreso, velocidad, porcentaje y contador de segundos en consola y en web.
- `CRC OK` o aviso de error/cancelación.

### Controles

| Botón | Fuera de transferencia | Durante transferencia |
|---|---|---|
| ↑ / ↓ | Elegir carpeta | — |
| A | Entrar en carpeta | — |
| B | Subir un nivel | — |
| R | Ir a la raíz `/` | — |
| Y | Confirmar destino | — |
| START | Salir | Cancelar y borrar parcial |

Nota: la carpeta visible en pantalla baja **es siempre el destino**; al
navegar se actualiza sola. `Y` solo lo confirma explícitamente.

---

## 2. Arquitectura general

```
                     MISMA LAN (WiFi 2,4 GHz)
 ┌──────────────┐                         ┌──────────────────────────┐
 │ Navegador PC │  HTTP/1.0 simple        │ 3DS (SERVIDOR)           │
 │              │  POST /upload  ───────► │ main loop                │
 │ calcula CRC  │  cuerpo raw             │  ├─ server_poll()        │
 │ muestra barra│  ◄─────── 200 / error   │  ├─ handle_upload()      │
 └──────────────┘                         │  │   ├─ recv() 64 KB      │
                                          │  │   ├─ CRC incremental  │
                                          │  │   └─ submit buffer    │
                                          │  └─ hilo escritor        │
                                          │      └─ write() 64 KB    │
                                          │          a la SD         │
                                          └──────────────────────────┘
```

Componentes:

- **Bucle principal (`main`)**: entrada del pad, reintento de WiFi, dibujo,
  llamada a `server_poll()`.
- **Red (`net_try_start`, `server_poll`)**: socket TCP no bloqueante, cabeceras
  sin bloquear, hasta 4 huecos de cliente.
- **HTTP (`handle_request`, `handle_upload`)**: rutas, validación, recepción,
  CRC, respuesta.
- **Escritor (`writer_thread`)**: hilo secundario que vuelca buffers a la SD.
- **Explorador (`browser_open`, `browser_input`)**: solo carpetas, máximo 16.
- **UI (`draw_top`, `draw_browser`, `draw_transfer`, `present_frame`)**.
- **Web (`romfs/index.html` + `source/index_html.h`)**: página servida por la
  consola.

---

## 3. Flujo de datos, paso a paso

1. Al arrancar se inicializan CRC, gráficos, dos consolas, doble buffer,
   RomFS y `acInit()`. El destino por defecto es `/3ds/Recibe`; se crea si no
   existe.
2. El bucle pregunta `ACU_GetStatus()`. Si el WiFi no está listo (`status != 3`),
   reintenta cada **2000 ms**.
3. Al estar listo: `memalign(0x1000, 0x200000)` para SOCU, `socInit()`,
   `SOCU_GetIPInfo()` validada, `socket()`, `SO_REUSEADDR`, `SO_RCVBUF=65535`
   **antes de `bind()`**, `bind(0.0.0.0:8080)`, `listen(16)` y `O_NONBLOCK`.
4. La pantalla alta muestra la IP y la URL. El usuario abre esa URL en el PC.
5. La web calcula el CRC de cada archivo **al seleccionarlo**, en trozos de
   1 MB, y muestra nombre, tamaño y CRC en hexadecimal de 8 dígitos.
6. Al pulsar Enviar, la web hace `POST /upload` con:
   - `X-File-Name`: `encodeURIComponent(nombre)`
   - `X-File-CRC`: CRC en 8 hexadecimales
   - `Content-Length`: tamaño exacto
   - cuerpo: el archivo raw, sin multipart
7. `server_poll()` acepta la conexión, lee las cabeceras sin bloquear y **guarda
   los bytes del cuerpo que vinieron en el mismo paquete** (`body0`). Eso evita
   subidas cortadas.
8. `handle_upload()` valida `Content-Length`, nombre y CRC; aplica
   `Expect: 100-continue` si hace falta; genera un nombre único; convierte la
   ruta a UTF-16; abre con `FSUSER_OpenFileDirectly()` y reserva el tamaño
   final con `FSFILE_SetSize()`.
9. Bucle de recepción:
   - `recv(fd, buf, 65536, MSG_DONTWAIT)`.
   - Si da `EAGAIN`, espera con `select()` 100 ms y vuelve a intentar.
   - Comprueba START en cada vuelta.
   - Actualiza CRC con los bytes recibidos.
   - Los junta en un bloque de 64 KB y lo mete en la cola circular de 8.
   - Cada 200 ms redibuja progreso, velocidad y segundos.
10. El hilo escritor saca bloques de la cola y los vuelca con
    `FSFILE_Write(..., FS_WRITE_FLUSH)`. El lector no espera a que termine:
    por eso se solapan red y SD sin tirones.
11. Al terminar, se envía el último trozo parcial, se espera al escritor
    (`threadJoin`), se cierra con `FSFILE_Close()` y se restauran los permisos
    de Home.
12. Se compara el CRC calculado con el esperado:
    - coincide → `CRC OK`, mensaje `200 OK`, archivo conservado;
    - no coincide / error / START → `remove(full)`, respuesta de error.
13. La app vuelve a “Esperando archivos...” y admite otro envío.

---

## 4. Constantes exactas y por qué

| Constante | Valor | Razón |
|---|---|---|
| `PORT` | `8080` | Fijo; cambiar solo si hace falta |
| `SOC_BUFFERSIZE` | `0x200000` (2 MB) | Con 1 MB solo entraban 32 KB de ventana; con 4 MB fallaba la web |
| `SOC_ALIGN` | `0x1000` | Alineación exigida por SOCU |
| `LISTEN_RCVBUF` | `65535` | Máximo aceptado: 65536 desborda y rompe; se aplica antes de `listen()` |
| `RECV_CHUNK` | `65536` | Bloque de lectura de red |
| `WRITE_CHUNK` | `65536` | Bloque de escritura SD; óptimo medido |
| Buffers de escritura | `2` | Con 3 era más lento |
| Hilo escritor | core `0`, prioridad `0x20` | Core 1 y otras prioridades empeoraban |
| `MAX_BODY` | `4*1024^3 - 1` | Límite FAT32 |
| `CLIENT_HDR` | `8192` | Cabeceras HTTP |
| `MAX_CLIENTS` | `4` | Huecos de conexión; más de 4 → `503` |
| `MAX_ENTRIES` | `16` | Carpetas visibles |
| `MAX_PATH` / `MAX_NAME` | `512` / `256` | Rutas y nombres |
| `NOTICE_MS` | `3500` | Duración de avisos |
| Timeout de cabeceras | `5000` ms | Cierra clientes lentos |
| Timeout de `select()` | `100` ms | Para poder seguir leyendo START |
| Progreso en pantalla | cada `200` ms | Compromiso entre fluidez y coste |
| Velocidad en web | media de `500` ms | Evita picos falsos |
| Reintento WiFi | `2000` ms | Espera a que `ac` esté listo |

---

## 5. Protocolo HTTP

### Rutas

| Método y ruta | Acción |
|---|---|
| `GET /` | Sirve la página (`romfs:/index.html` con copia embebida como respaldo) |
| `GET /favicon.ico` | `204 No Content` |
| `POST /upload` | Subida de un archivo |
| Cualquier otra | `404 Not Found` |

### Petición de subida

```
POST /upload HTTP/1.1
Host: <IP>:8080
Content-Length: <bytes>
X-File-Name: <nombre codificado con encodeURIComponent>
X-File-CRC: <8 hexadecimales>
Expect: 100-continue        (opcional)
Connection: close

<cuerpo raw del archivo>
```

### Respuestas

- `200 OK` → guardado correcto; incluye nombre, tamaño, segundos y CRC.
- `400 Bad Request` → falta de cabeceras, CRC inválido, error/cancelación.
- `404 Not Found`, `413 Payload Too Large`, `500 Internal Server Error`,
  `503 Service Unavailable`, `204 No Content`, `100 Continue`.

Todas las respuestas cortas llevan `Content-Type: text/html; charset=utf-8`,
`Content-Length`, `Connection: close` y `Cache-Control: no-store`.

La página se envía en trozos de **4 KB** porque SOCU no acepta `send()` grandes.

---

## 6. Algoritmos clave (pseudocódigo)

### 6.1 CRC-32

```
tabla[256] generada con polinomio reflejado 0xEDB88320
crc = 0xFFFFFFFF
para cada byte b:
    crc = tabla[(crc ^ b) & 0xFF] ^ (crc >> 8)
resultado = crc ^ 0xFFFFFFFF   (8 hexadecimales)
```

El navegador usa la misma tabla y lee el archivo en trozos de 1 MB con
`FileReader`. La consola actualiza el CRC con cada `recv()`.

### 6.2 Nombre seguro y único

```
nombre = url_decode(X-File-Name)
quitar todo lo anterior al último '/' o '\'
sustituir caracteres < 0x20, 0x7F y <>:"/\|?* por '_'
quitar espacios y puntos al final
si vacío -> "archivo.bin"
si > 100 bytes -> recortar sin partir UTF-8

para i en 0..999:
    candidato = nombre            si i == 0
                stem + "_" + i + extensión   si i > 0
    si no existe -> usar candidato
si no -> "archivo_<timestamp>.bin"
```

### 6.3 Recepción

```
body0 = bytes que llegaron después de las cabeceras
procesar body0 primero          // no descartar

mientras done < total:
    si START pulsado -> cancelar
    n = recv(MSG_DONTWAIT, 65536)
    si EAGAIN:
        select(100 ms)
        si listo: recv(0)
    si n == 0 -> error
    crc = crc32_update(crc, buf, n)
    buffer_write(buf, n)        // rellena buffer de 64 KB
    done += n
    cada 200 ms -> dibujar progreso
```

### 6.4 Cola circular de 8 bloques

```
estado: items[8], head = 0, tail = 0, count = 0

hilo escritor:
    esperar a que count > 0 o quit
    item = items[tail]; tail = (tail + 1) % 8; count--
    despertar al lector (queda un hueco libre)
    FSFILE_Write(file, offset, item.data, item.len, FS_WRITE_FLUSH)
    offset += item.len
    si hubo error -> failed = true; despertar al lector

lector:
    juntar recv() en un bloque de 64 KB
    cuando se llena: copiarlo en items[head], head = (head + 1) % 8, count++
    si count == 8, esperar a que quede un hueco
```

Al final se envía el resto parcial, se marca `quit`, se hace `threadJoin` y
solo entonces se cierra el fichero con `FSFILE_Close()`.

### 6.5 Escritura SD

Se usa la API FS de libctru, **`FSFILE_Write(..., FS_WRITE_FLUSH)`**, no
`fopen`/`fwrite` ni `write()` de newlib. Antes de recibir se llama a
`FSUSER_OpenFileDirectly()` con la ruta UTF-16 y a `FSFILE_SetSize(file, total)`
para preasignar el archivo. Mide `diag_write_ms`, `diag_write_calls` y
`diag_written` para el diagnóstico.

### 6.6 Explorador

- `opendir(cwd)`, solo entradas `S_ISDIR`, máximo 16, ordenadas con `strcmp`.
- `join_path()` evita el doble slash en la raíz (`//nombre`).
- `browser_go_up()` recorta hasta el penúltimo `/`.
- `R` abre `/`.

### 6.7 Interfaz

- `consoleInit()` en pantalla alta y baja; luego se **reactiva** el doble
  buffer y se actualizan los punteros de framebuffer tras cada swap.
- `present_frame()` hace `gfxFlushBuffers()`, `gfxSwapBuffers()`,
  `refresh_console_buffers()` y `gspWaitForVBlank()`. No quitar el VBlank.
- `print_tail()` limita la longitud para evitar el scroll del console de
  libctru, que deja una mancha diagonal.

---

## 7. Estados que hay que mantener

### `AppState`

- `dest`, `last_name`, `last_size`, `have_last`, `last_ok`
- `notice`, `notice_until`
- `diag_recv_ms`, `diag_write_ms`, `diag_calls`, `diag_write_calls`,
  `diag_written`, `diag_rcvbuf`
- `last_crc`, `crc_ok`, `last_secs`

### `Server`

- `fd`, `listening`, `transferring`, `transfer_start`, `soc_buf`,
  `next_retry`, puntero a `AppState`.

### `ClientSlot`

- `used`, `fd`, `hdr[8192]`, `len`, `body_off`, `body_len`, `hdr_done`,
  `deadline`.

### `Writer`

- `fd`, puntero a `AppState`, `bufs[2][WRITE_CHUNK]`, `len[2]`,
  `ready`, `writing`, `quit`, `failed`, `err[128]`, `lock`, `cond`, `thread`.

### `Browser`

- `cwd`, `names[16][256]`, `count`, `sel`, `first`.

---

## 8. Web (lógica del navegador)

- `input[type=file][multiple]` oculto; zona de arrastre y botón Enviar.
- `addFiles()` calcula CRC de cada archivo de forma secuencial y desactiva
  Enviar hasta terminar.
- `renderPending()` muestra `nombre (tamaño) CRC xxxxxxxx`.
- `upload(entry)` crea un `XMLHttpRequest`:
  - `xhr.open('POST', '/upload', true)`
  - cabeceras `X-File-Name`, `X-File-CRC`
  - `xhr.upload.onprogress` → barra, porcentaje y velocidad
  - `xhr.send(file)`
- Los archivos se envían en un bucle `for ... await`, uno por uno.
- La velocidad se promedia en ventanas de 500 ms.
- Si `status === 200` → mensaje verde `CRC correcto`; si no → mensaje rojo.

La página se edita en `romfs/index.html`. Tras cambiarla hay que regenerar
`source/index_html.h` (el README tiene el script) o la consola servirá la
página antigua.

---

## 9. Decisiones y experimentos descartados

**No repetir estos experimentos sin una razón nueva.** Todos se midieron con el
mismo archivo de referencia y el CRC siempre salió bien salvo que se indique.

| Experimento | Resultado | Conclusión |
|---|---|---|
| Sin hilo escritor, 64 KB | 118 s | El hilo es la mejora clave |
| Con hilo, 128 KB | 94 s | Bloque grande frena la red |
| Con hilo, 96 KB (y sin hilo) | 119 s | Peor |
| Con hilo, 32 KB | 102 s | SD se dispara |
| 3 buffers de 64 KB | 92 s | Más buffers no ayudan |
| 3 buffers de 128 KB | 96 s | Igual |
| Escritor en core 1 + `APT_SetAppCpuTimeLimit(30)` | 135 s | Nunca usar core 1 |
| Sin `gspWaitForVBlank()` en la subida | 93 s | Mantener VBlank |
| Leer 32 KB y escribir 64 KB | 95 s | La duración del `write()`, no el buffer de lectura, manda |
| Prioridad escritor `0x28` | 93 s | Peor |
| Prioridad escritor `0x18` | 95 s | Peor |
| 3 o 6 `POST` paralelos | `400`, velocidades falsas | Una sola conexión |
| `SO_RCVBUF` después de `accept()` | ventana no negociada | Antes de `bind()` |
| 1 MB de contexto SOCU | ventana 32 KB | 2 MB |
| 2,5 / 3 / 4 MB de contexto | fallos de conexión | 2 MB |
| Ventana 65536 | `ERR_EMPTY_RESPONSE` | 65535 |
| `SO_RCVBUF` 131071 | `setsockopt()` = −2, ventana 8192 B, 137 s | 65535 |
| Bloqueo WiFi/NDM estilo 3hs | 78 s, `Red 62200ms/1855` | Mantenerlo |
| 2 `POST` + escritor por parte | 80 s, `Red 51162ms` | No compensa |
| 2 `POST` + cola circular de 8 | 88 s, CRC incorrecto | Descartado |
| Cola 8 + `FSFILE_SetSize` + `FS_WRITE_FLUSH` + Home lock | 78 s, `Red 64798ms`, `SD 27353ms` | SD más rápida y velocidad estable; red sigue mandando |

El CRC del último ensayo falló porque `find_header()` comparaba solo el
prefijo: `X-File-CRC` devolvía el valor de `X-File-CRC-Total`. Ahora exige
longitud exacta del nombre de cabecera.

**Configuración actual (v1.1):** 78 s, `Red 64798ms/1976`,
`SD 27353ms/1298`, `Bloque SD 65504 B`, `Win TCP 65535 B`, `CRC OK`.
**v1.0 histórica:** 90 s, `Red 75342ms/2138`, `SD 37892ms/1298`, `CRC OK`.
**v1.0 + NDM lock:** 78 s, `Red 62200ms/1855`, `SD 38215ms/1298`.

Configuración ganadora: **cola de 8 × 64 KB, `FSFILE_SetSize()` +
`FSFILE_Write(..., FS_WRITE_FLUSH)`, NDM lock, Home lock, core 0,
prioridad 0x20, ventana 65535, 2 MB SOCU, VBlank activo**.

---

## 10. Errores y cancelación

- Cabecera inválida o incompleta en 5 s → cierra ese cliente.
- Más de 4 conexiones → `503`.
- `Content-Length` > 4 GB → `413`.
- Falta nombre/CRC o CRC no hexadecimal → `400`.
- START durante la subida → `cancelled = true`, `remove(full)`,
  mensaje `Cancelado desde la 3DS.`
- Error de red, `write()` fallido o CRC distinto → `remove(full)` y
  mensaje con el detalle.
- Los avisos de error (incluido `CRC MAL - archivo borrado`) se pintan en rojo
  en ambas pantallas; los avisos informativos siguen en amarillo.
- En todos los casos se libera el hilo escritor antes de cerrar el archivo.

---

## 11. Cómo reutilizar esta lógica en otra aplicación

Para una app parecida, mantén la estructura y cambia solo el dominio:

1. Conserva el modelo **dispositivo servidor / navegador cliente**.
2. Conserva el contrato `POST /upload` con cabeceras `X-File-*` y cuerpo raw.
3. Conserva CRC en el cliente + verificación en el servidor + borrado del
   parcial.
4. Conserva el patrón **lector + cola circular de 8 bloques + hilo escritor**
   si el destino es una tarjeta SD o almacenamiento lento.
5. Ajusta los colores, textos y carpeta destino, pero no los parámetros de
   red/SD que dimos en §9.
6. Si cambias la web, regenera la copia embebida.
7. Compila con devkitARM/libctru (Docker permitido) y verifica con
   `gcc -fsyntax-only` usando los stubs y `node --check` para el JS extraído.

### Prompt semilla para una IA futura

> Crea una aplicación homebrew para 3DS que sirva una página web en la LAN y
> reciba archivos por `POST /upload`. La 3DS siempre será el servidor HTTP en
> el puerto 8080, sin HTTPS. El navegador calculará CRC-32 IEEE (8 hex) al
> seleccionar cada archivo y lo enviará en `X-File-CRC`, con el nombre en
> `X-File-Name` y el archivo como cuerpo raw con `Content-Length`. La 3DS debe
> recibir en bloques de 64 KB, meterlos en una cola circular de 8 y escribir en
> la SD en un hilo secundario con `FSFILE_Write(..., FS_WRITE_FLUSH)` tras
> preasignar con `FSFILE_SetSize()`, verificar el CRC mientras recibe, borrar el parcial
> si falla o si se pulsa START, y mostrar progreso, velocidad y segundos en
> consola y en la web. Mantén una sola conexión por archivo, nombres únicos
> `nombre_1.ext`, español, y la primera línea de la pantalla alta terminada en
> `por dmlan`. Usa 2 MB de contexto SOCU y `SO_RCVBUF=65535` antes de
> `bind()`/`listen()`. No uses conexiones paralelas, core 1, bloques de 96/128 KB
> ni quites el VBlank: todo eso se probó y empeoró el tiempo.

---

## 12. Archivos que contienen la lógica

| Archivo | Qué contiene |
|---|---|
| `source/main.c` | Toda la lógica de red, HTTP, CRC, SD, hilos y UI |
| `source/index_html.h` | Copia embebida de la web, generada desde `romfs` |
| `romfs/index.html` | Página editable: CRC, cola, barra, velocidad |
| `Makefile` | Compilación 3DSX + SMDH |
| `README.md` | Uso, compilación, límites y experimentos |
| `releases/v1.1_20261126/` | Copia exacta y autónoma de esta versión |
| `releases/v1.0_20261126/` | Copia exacta de la versión anterior |
| `LOGICA.md` | Este documento |
