# 🌍 Tema 2: Aplicaciones en red (el nivel de aplicación)

> Apuntes basados en Kurose & Ross (cap. 2), las diapositivas del tema, el índice de sesiones y los ejercicios (con soluciones) de la ETSINF.

## 🗺️ Mapa del tema

| Sesión | Contenido |
|---|---|
| **A4** | Principios de las aplicaciones en red · Sockets · TCP vs UDP · URL y HTML |
| **A5** | La Web y HTTP · Mensajes · Conexiones persistentes · Cookies · Proxy · GET condicional |
| **A6** | Correo electrónico · SMTP · POP3 / IMAP · MIME |
| **A7** | DNS: servicio de nombres de dominio |

```
        ┌────────────────────────── NIVEL DE APLICACIÓN ───────────────────────────┐
        │   HTTP (web)      SMTP / POP3 / IMAP (correo)      DNS (nombres)   FTP   │
        └──────────────────────────────────┬───────────────────────────────────────┘
                                           │  usan los servicios de...
                              ┌────────────┴────────────┐
                              │   TRANSPORTE: TCP / UDP │
                              └─────────────────────────┘
```

---

# 📘 SESIÓN A4: Principios de las aplicaciones en red

## 1. Arquitecturas de aplicación

Una **arquitectura de aplicación** define cómo se organizan los procesos que forman la aplicación. Solo hay que programar software en los **hosts** (los routers del núcleo no ejecutan aplicaciones de usuario), lo que permite desplegar aplicaciones muy rápido.

```
      CLIENTE / SERVIDOR                  P2P (peer-to-peer)                  HÍBRIDA

   💻 ─┐                                 💻 ◀═════▶ 💻                    💻 ◀══ directo ══▶ 💻
   💻 ─┼──▶ 🖥️ servidor                   ▲ ╲      ╱ ▲                      ╲              ╱
   📱 ─┘                                 ║   ╲  ╱   ║                       ╲ consulta  ╱
                                         ▼     ╳    ▼                         ▼  dónde  ▼
                                        💻 ◀══╱ ╲══▶ 💻                         🖥️ servidor central
```

| | **Cliente/servidor** | **P2P** |
|---|---|---|
| Servidor | **Siempre activo**, IP **permanente**, atiende a muchos clientes | **No hay** servidor siempre activo (o es mínimo) |
| Clientes | Se conectan **de forma intermitente**, pueden tener IP dinámica, **no se comunican entre sí** | Los *peers* se comunican **directamente**, conectados de forma intermitente y con IP cambiante |
| Ejemplos | Web, e-mail | BitTorrent, Skype |
| Escalabilidad | Limitada por el servidor | **Auto-escalable** (cada peer aporta capacidad), pero **difícil de administrar** |

**Híbrida:** por ejemplo la mensajería instantánea o la voz sobre IP: la **conversación** es P2P (conexión directa cliente-cliente), pero hay un **servidor centralizado** para saber dónde está el otro (el usuario registra su IP al conectarse y consulta la IP del destinatario).

## 2. Comunicación entre procesos

- **Proceso:** programa ejecutándose dentro de un host.
- Dentro del **mismo host**, dos procesos se comunican mediante comunicación entre procesos del SO. En **hosts distintos**, **intercambiando mensajes** por la red.
- **Proceso cliente:** el que **inicia** la comunicación. **Proceso servidor:** el que **espera** a ser contactado.
- Las aplicaciones P2P tienen **ambos** procesos (cliente y servidor).

## 3. Sockets: la interfaz proceso ↔ red

El **socket** es la "puerta" por la que un proceso envía y recibe mensajes. Es una **API** entre la aplicación y el transporte.

```
        HOST A                                                 HOST B
 ┌──────────────────────┐                             ┌──────────────────────┐
 │  proceso cliente     │                             │   proceso servidor   │
 │         │            │                             │          ▲           │
 │     ┌───▼───┐        │  controlado por el          │      ┌───┴───┐       │
 │     │SOCKET │◀─────────── programador de la app    │      │SOCKET │       │
 │     └───┬───┘        │                             │      └───▲───┘       │
 │  ┌──────▼─────────┐  │                             │  ┌───────┴────────┐  │
 │  │ TRANSPORTE     │  │  controlado por el SO       │  │  TRANSPORTE    │  │
 │  │ (TCP / UDP)    │  │                             │  │  (TCP / UDP)   │  │
 │  └──────┬─────────┘  │                             │  └───────▲────────┘  │
 └─────────┼────────────┘                             └──────────┼───────────┘
           └──────────────── INTERNET ───────────────────────────┘
```

Con la API de sockets el programador: **(1) elige el protocolo de transporte** y **(2) puede fijar unos pocos parámetros**. El resto lo gestiona el SO.

## 4. Direccionamiento de procesos: IP + puerto

- La **dirección IP no basta** para identificar un proceso: en un mismo host se ejecutan **muchos procesos a la vez**.
- El identificador completo es **IP + número de puerto**.

```
   Para enviar un mensaje HTTP al servidor web gaia.cs.umass.edu:

        128.119.245.12   :   80
        └──────┬──────┘     └┬┘
        dirección IP      puerto (identifica el proceso)
```

| Servicio | Puerto |
|---|---|
| HTTP (servidor web) | **80** |
| SMTP (correo, envío) | **25** |
| POP3 | **110** |
| IMAP | **143** |
| DNS | **53** |
| FTP (control) | 21 |

## 5. Servicios de transporte: ¿qué necesita una aplicación?

| Necesidad | Descripción |
|---|---|
| **Pérdida de datos** | Algunas apps toleran pérdidas (audio); otras (ficheros, telnet) necesitan fiabilidad 100 % |
| **Rendimiento** | Algunas (multimedia) necesitan un mínimo; otras son **elásticas** y se adaptan |
| **Retardos** | Telefonía por Internet y juegos interactivos necesitan retardo bajo |
| **Seguridad** | Cifrado, integridad de datos... |

| Aplicación | Pérdidas | Rendimiento | Sensible a retardo |
|---|---|---|---|
| Transferencia de ficheros | No tolera | Elástico | No |
| E-mail | No tolera | Elástico | No |
| Documentos web | No tolera | Elástico | No |
| Audio/vídeo en tiempo real | Tolera | Audio 5 kbps–1 Mbps, vídeo 10 kbps–5 Mbps | Sí (100 ms) |
| Juegos interactivos | Tolera | Pocos kbps | Sí (100 ms) |

## 6. TCP vs UDP

| | **TCP** | **UDP** |
|---|---|---|
| Tipo | **Orientado a conexión** (hace falta establecerla antes) | Sin conexión |
| Fiabilidad | ✅ Transporte **fiable** entre emisor y receptor | ❌ Transporte **no fiable** |
| Control de flujo | ✅ El emisor no satura al receptor | ❌ |
| Control de congestión | ✅ Frena al emisor si la red está saturada | ❌ |
| No ofrece | Garantía de retardo, rendimiento mínimo, seguridad | Fiabilidad, control de flujo/congestión, retardos, rendimiento, seguridad |
| Para qué sirve | Datos que **no pueden perderse** | Menos sobrecarga y más rapidez; apps que toleran pérdidas |

| Aplicación | Protocolo de aplicación | Transporte |
|---|---|---|
| Correo | SMTP | **TCP** |
| Terminal remoto | Telnet | **TCP** |
| Web | HTTP | **TCP** |
| Transferencia de ficheros | FTP | **TCP** |
| Streaming multimedia | HTTP, RTP | TCP o UDP |
| Telefonía por Internet | SIP, RTP, propietario | Típicamente **UDP** |
| Resolución de nombres | DNS | Típicamente **UDP** (también TCP) |

## 7. Protocolo de nivel de aplicación

Define:

- **Tipos de mensaje** intercambiados (petición, respuesta).
- **Sintaxis:** qué campos hay y cómo se delimitan.
- **Semántica:** significado de los campos.
- **Reglas:** cuándo y cómo se envían y responden mensajes.

Pueden ser de **dominio público** (definidos en **RFC**, permiten interoperabilidad: HTTP, SMTP) o **propietarios** (ej. Skype, Discord).

## 8. La Web: URL y HTML

**Página web** = un **archivo base HTML** + varios **objetos** referenciados (imágenes, audio, applets...). Cada objeto es direccionable mediante una **URL**.

### URL (*Uniform Resource Locator*)

```
   http://www.upv.es:8080/valencia/index.html
   └─┬─┘  └────┬────┘└─┬─┘└────────┬─────────┘
   protocolo  host   puerto     ruta (path)
              (opcional)
```

- **URL completa:** `http://www.upv.es/valencia/index.html`
- **URL parcial** (no hace falta indicar el servidor): `/valencia/index.html`
- Si no se indica el puerto, se usa el **por defecto** (80 para HTTP).

### HTML

Lenguaje de descripción de páginas basado en **marcadores de control** (*tags*) junto al texto. Los **hiperenlaces** conectan documentos (del mismo o de otro servidor):

```html
<TITLE> Benvingut al web </TITLE>
<A HREF="http://www.upv.es/"> Pulsa aquí para visitar la UPV </A>
```

---

# 📗 SESIÓN A5: La Web y HTTP

## 1. Generalidades

- **HTTP** (*HyperText Transfer Protocol*): protocolo de la Web, modelo **cliente/servidor**.
  - **Cliente:** navegador, que solicita, recibe y muestra objetos.
  - **Servidor:** servidor web, que envía objetos en respuesta a las peticiones.
- Usa **TCP**: el cliente abre la conexión (crea el socket) con el servidor por el **puerto 80**, el servidor la acepta, y se intercambian mensajes.
- **Protocolo "sin estado"** (*stateless*): el servidor **no guarda información** de las peticiones anteriores del cliente. Simplifica el servidor (los protocolos con estado son complejos: si cae algo, las visiones del estado pueden diferir).

| Versión | RFC | Notas |
|---|---|---|
| HTTP/1.0 | 1945 | Conexión **no persistente** por defecto |
| HTTP/1.1 | 2616 (actualizado en 9112) | Conexión **persistente** por defecto |
| HTTP/2 | 7540 (9113) | Una sola conexión, multiplexado, binario |
| HTTP/3 | 9114 | Sobre QUIC (UDP) |

## 2. Formato de los mensajes HTTP

Hay dos tipos con la misma estructura general: **petición** y **respuesta**. Son texto **ASCII**.

```
 ┌─────────────────────────────────────────────┐
 │  línea inicial   (petición o estado)        │  ← obligatoria
 ├─────────────────────────────────────────────┤
 │  Cabecera1: valor                           │
 │  Cabecera2: valor                           │  ← cabeceras (formato Nombre: valor)
 │  ...                                        │
 ├─────────────────────────────────────────────┤
 │  (línea en blanco  <CR><LF>)                │  ← marca el FIN de las cabeceras
 ├─────────────────────────────────────────────┤
 │  cuerpo (datos, p. ej. el HTML)             │  ← opcional
 └─────────────────────────────────────────────┘
   Cada línea termina en  <CR><LF>  (\r\n)
```

### Petición HTTP

```
 GET /index.html HTTP/1.1          ← línea de petición: MÉTODO  ruta  versión
 Host: www-net.cs.umass.edu        ← obligatoria en HTTP/1.1
 User-Agent: Firefox/3.6.10        ← qué navegador usa el cliente
 Accept: text/html                 ← tipos de contenido aceptados
 Accept-Language: en-us,en
 Connection: keep-alive
                                   ← línea en blanco (fin de cabeceras)
```

**Métodos:**

| Versión | Métodos | Descripción |
|---|---|---|
| 1.0 | **GET** | Pide un objeto |
| | **POST** | Envía datos al servidor (formularios), en el cuerpo |
| | **HEAD** | Pide solo las **cabeceras** (sin el objeto) |
| 1.1 | + **PUT** | Sube el fichero del cuerpo a la ruta de la URL |
| | + **DELETE** | Elimina el fichero indicado en la URL |

**Cabeceras importantes de la petición:** `User-Agent`, `Accept`, **`Host`** (obligatoria en 1.1), `Connection`, `If-Modified-Since`.

⚠️ `GET / HTTP/1.0` + línea en blanco es **correcta**, pero `GET / HTTP/1.1` + línea en blanco **no**, porque **falta la cabecera `Host:`**.

> HTTP/1.0 define 16 cabeceras (ninguna obligatoria). HTTP/1.1 define 46 y **solo `Host:` es obligatoria en peticiones**.

### Respuesta HTTP

```
 HTTP/1.1 200 OK                          ← línea de estado: versión  código  frase
 Date: Sun, 26 Sep 2010 20:09:20 GMT
 Server: Apache/2.0.52 (CentOS)
 Last-Modified: Tue, 30 Oct 2007 17:00:02 GMT
 Content-Length: 2652                     ← tamaño en bytes del cuerpo
 Content-Type: text/html; charset=ISO-8859-1   ← tipo MIME del cuerpo
 Connection: Keep-Alive
                                          ← línea en blanco
 <html> ... datos ... </html>             ← cuerpo (objeto solicitado)
```

**Códigos de estado:**

| Código | Significado | Ejemplos |
|---|---|---|
| **1xx** | Información | |
| **2xx** | Éxito | **200 OK** |
| **3xx** | Redirección | **301 Moved Permanently**, 302 Found, **304 Not Modified** |
| **4xx** | Error del **cliente** | 400 Bad Request, 401 Unauthorized, **404 Not Found** |
| **5xx** | Error del **servidor** | 500 Internal Server Error, 501 Not Implemented, 505 HTTP Version Not Supported |

**Cabeceras de la respuesta:** `Content-Type`, `Content-Length`, `Date` (obligatoria en 1.1), `Server`, `Last-Modified`.

### Probar HTTP a mano (Telnet)

```
telnet www.upv.es 80          ← abre conexión TCP al puerto 80
GET / HTTP/1.1
Host: www.upv.es
<intro><intro>                ← línea en blanco = fin de la petición
```

## 3. Conexiones no persistentes y persistentes

| | **No persistente** | **Persistente** |
|---|---|---|
| Por defecto en | HTTP/**1.0** | HTTP/**1.1** |
| Objetos por conexión TCP | **Como máximo uno** | **Varios** sobre la misma conexión |
| Cabecera | `Connection: close` | `Connection: keep-alive` |
| Cierre | El servidor cierra tras enviar el objeto | Tras un tiempo de inactividad o con `Connection: close` |

El **servidor** decide finalmente si cierra o no la conexión.

### RTT y tiempo de respuesta

**RTT** = tiempo de ida y vuelta de un paquete cliente ↔ servidor.

```
   Cliente                    Servidor
      │──── SYN ───────────────▶│  ┐
      │◀─── SYN+ACK ────────────│  ┘ 1 RTT  → establecer conexión TCP
      │──── ACK + GET objeto ──▶│  ┐
      │◀─── respuesta (objeto) ─│  ┘ 1 RTT  → pedir y recibir el objeto
      │                         │
   Tiempo por objeto (no persistente) = 2 RTT + t_transmisión del objeto
```

**Desventajas de la no persistente:** 2 RTT por objeto, y el SO debe gestionar cada conexión TCP (sobrecarga en el servidor). Los navegadores abren **varias conexiones en paralelo** (se aconsejan máx. **4** simultáneas al mismo servidor).

### Persistente sin y con *pipelining*

- **Sin pipelining:** el cliente hace una nueva petición **solo cuando ha recibido la respuesta anterior** → **1 RTT por objeto** referenciado (máx. recomendado: 2 conexiones simultáneas).
- **Con pipelining:** el cliente envía las peticiones **sin esperar** las respuestas. Defecto en HTTP/1.1. **1 RTT para todos los objetos** referenciados (máx. 1 conexión).

### 🧮 Comparación: página con HTML + 2 imágenes (mismo servidor)

*(1 cuadro = 1 RTT; tiempo de transmisión despreciable)*

```
 a) No persistente, secuencial      │TCP│html│TCP│img1│TCP│img2│        = 6 RTT

 b) No persistente, paralelo        │TCP│html│TCP│img1│                 = 4 RTT
                                              │TCP│img2│   (en paralelo)

 c) Persistente SIN pipelining      │TCP│html│img1│img2│                = 4 RTT

 d) Persistente CON pipelining      │TCP│html│img1+img2│                = 3 RTT
```

**Fórmulas generales** (N objetos en total, 1 HTML + N−1 imágenes, mismo servidor):

| Caso | RTTs |
|---|---|
| No persistente secuencial | **2N** |
| No persistente paralelo (k conexiones) | **2 + 2·⌈(N−1)/k⌉** |
| Persistente sin pipelining | **1 + N** |
| Persistente con pipelining | **3** (1 TCP + 1 HTML + 1 todas las imágenes) |

**Si hay imágenes en otro servidor** (ejercicio resuelto: HTML + 4 imágenes, 2 en el servidor S2), cada servidor distinto necesita **su propia conexión TCP**:

| Caso | Cálculo | Total |
|---|---|---|
| a) No persistente sin concurrencia | 2 (HTML) + 4 × 2 | **10 RTT** |
| b) No persistente, máx. 2 concurrentes | 2 (HTML) + 2 × 2 (imágenes en paralelo) | **6 RTT** |
| c) Persistente con pipelining | 2 (HTML) + 1 (imágenes de S1) + 2 (imágenes de S2) | **5 RTT** |

> 💡 **Contar conexiones TCP** (preguntas típicas): HTTP/1.0 → una por objeto (**la inicia el cliente**, **el cierre lo inicia el servidor**). HTTP/1.1 → una por servidor (si todo está en el mismo servidor, **una sola**).

## 4. HTTP/2 y HTTP/3

**Por qué HTTP/2:** HTTP/1.x abre múltiples conexiones para lograr concurrencia, y las cabeceras son repetitivas (tráfico innecesario).

| Característica | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transporte | TCP | TCP | **QUIC (sobre UDP)** |
| Conexiones | Varias, secuenciales o con pipelining limitado | **Una sola conexión persistente** por origen | Una sola, persistente |
| Multiplexación | No (pipelining propenso a bloqueo de cabeza de línea) | **Sí**, varias peticiones/respuestas simultáneas | Sí, a nivel QUIC (flujos independientes) |
| Bloqueo de cabeza de línea (HoL) | Severo | Moderado (a nivel TCP) | **Eliminado** |
| Cabeceras | Texto plano, repetitivo | **Comprimidas (HPACK)** | Comprimidas (QPACK) |
| Formato | Texto | **Binario** | Binario |
| Establecimiento | Lento (TCP + TLS por separado) | Más rápido | **Muy rápido** (0-RTT en reanudación) |
| Movilidad (cambio de red/IP) | Pobre | Pobre | **Mejorada** |

Otras características de HTTP/2: **control de flujo**, **priorización** de recursos importantes y **server push** (el servidor envía recursos antes de que se pidan). Si no se sabe si el servidor soporta HTTP/2 se usa la cabecera `Upgrade: h2c`; si lo soporta responde **`101 Switching Protocols`**.

## 5. Cookies: mantener estado

HTTP es *stateless*, pero muchos sitios necesitan recordar al usuario (carritos de compra, personalización, sesiones, perfiles).

**Cuatro componentes:**

1. Línea de cabecera **`Set-Cookie: <nombre>=<valor>`** en la **respuesta**.
2. Línea de cabecera **`Cookie: <nombre>=<valor>`** en la **petición**.
3. **Fichero de cookies** guardado en el host del usuario, gestionado por el navegador.
4. **Base de datos** en el sitio web.

```
   Cliente                                         Servidor (amazon)
      │── petición HTTP ─────────────────────────────▶│  crea ID 1678 para el usuario
      │                                               │  y una entrada en su BD
      │◀── respuesta  Set-cookie: 1678 ───────────────│
      │  (guarda "amazon 1678" en su fichero de cookies)
      │── petición  Cookie: 1678 ────────────────────▶│  acceso a BD → acción específica
      │◀── respuesta ─────────────────────────────────│
      │                 ... días después ...          │
      │── petición  Cookie: 1678 ────────────────────▶│  reconoce al usuario
```

⚠️ **Privacidad:** las cookies permiten a los servidores aprender mucho sobre ti. No son obligatorias, pero un servidor puede negarse al diálogo si las rechazas. Tienen **caducidad y ruta**.

## 6. Proxy (caché web)

**Objetivo:** satisfacer la petición del cliente **sin involucrar al servidor original**.

```
                       ┌─── objeto en caché ──▶ devuelve al cliente
   Cliente ──petición──▶ PROXY (caché)
                       └─── no está en caché ──▶ Servidor origen ──▶ PROXY (guarda copia) ──▶ Cliente
```

- El navegador se configura para enviar **todas** las peticiones al proxy.
- El proxy actúa como **cliente** (hacia el servidor origen) y como **servidor** (hacia el cliente). Lo instala normalmente el ISP, la universidad o la empresa.
- Petición **directa**: `GET /index.html HTTP/1.1` / **a través de proxy**: `GET http://www.nla.net/index.html HTTP/1.1` (URL completa).

**Ventajas:** reduce el **tiempo de respuesta**, reduce el **tráfico** en el enlace de acceso de la institución, permite **compartir** la conexión externa y **filtrar** información (seguridad).

**Contar conexiones con proxy** (ejercicio: HTML + 2 imágenes, HTTP/1.0, imágenes en caché del proxy pero no el HTML): **cliente ↔ proxy = 3** conexiones (HTML + 2 imágenes), **proxy ↔ servidor = 1** (solo el HTML).

## 7. GET condicional

Objetivo: **no enviar el objeto** si la copia en caché está actualizada.

```
   Caché (cliente/proxy)                                  Servidor
        │── GET ...  If-Modified-Since: <fecha> ──────────▶│
        │                                                  │
        │◀── HTTP/1.x 304 Not Modified  (sin objeto) ──────│   si NO ha cambiado
        │    ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
        │◀── HTTP/1.x 200 OK  + objeto nuevo ──────────────│   si SÍ ha cambiado
```

Lo usan tanto **clientes** (caché del navegador) como **proxies**.

---

# 📙 SESIÓN A6: El correo electrónico

## 1. Arquitectura

**Tres componentes:** **agentes de usuario**, **servidores de correo** y el protocolo **SMTP**.

- **Agente de usuario (AU):** el "lector de correo" (Outlook, Thunderbird...). Crea, edita y lee mensajes.
- **Servidor de correo:** tiene el **buzón** (mensajes entrantes del usuario) y una **cola de mensajes salientes**.
- **SMTP** entre servidores de correo (el que envía actúa como cliente, el que recibe como servidor).

```
   ┌────────┐         ┌──────────────┐   SMTP    ┌──────────────┐         ┌────────┐
   │ Agente │──SMTP──▶│   Servidor   │══════════▶│   Servidor   │◀─POP3───│ Agente │
   │ usuario│         │ correo emisor│  (TCP:25) │ correo recept│  IMAP   │ usuario│
   │ (Alice)│         │ [cola salida]│           │  [buzón Bob] │  HTTP   │  (Bob) │
   └────────┘         └──────────────┘           └──────────────┘         └────────┘
     ENVIAR  (push)       ENVIAR (push)               ▲                   LEER (pull)
                                                      └── almacenamiento
```

**Paso a paso (Alice → Bob):**

1. Alice crea el mensaje con su AU, dirigido a `bob@someschool.edu`.
2. El AU lo envía a **su** servidor de correo → queda en la **cola de salida**.
3. El cliente SMTP abre una **conexión TCP** con el servidor de correo de Bob.
4. Envía el mensaje por esa conexión.
5. El servidor de Bob lo deja en el **buzón** de Bob.
6. Bob lo lee con su AU (POP3, IMAP o web).

## 2. Direcciones de correo

```
   pepe@disca.upv.es
   └─┬─┘ └────┬─────┘
   buzón   dominio de correo
```

- El **buzón** suele ser un usuario del sistema destino. Se pueden crear **alias** (`profes@redes.upv.es = {joan, pepe, ana}@redes.upv.es`).
- El **dominio de correo** son nombres separados por puntos. Puede ser el nombre de un computador (`zoltar.redes.upv.es`) o no necesariamente (`disca.upv.es`). Para saber qué máquina atiende un dominio se usa el **DNS (registro MX)**.

## 3. Formato de los mensajes (RFC 822)

> ⚠️ El **formato del mensaje** (cabeceras `From:`, `To:`...) es distinto de los **comandos SMTP** (`MAIL FROM:`, `RCPT TO:`...).

```
 From: pepe@disca.upv.es            ┐
 To: juan@disca.upv.es              │  CABECERA
 Subject: leeme                     │  (líneas Nombre: valor)
 Date: Wed, 24 Jan 2010 01:56:46    ┘
                                       ← línea en blanco
 Hola,                              ┐
 bla, bla, bla.                     │  CUERPO (texto ASCII)
 Adeu                               ┘
```

| Cabecera | Significado |
|---|---|
| `From:` | Remitente |
| `To:` | Destinatarios principales |
| `Cc:` | Destinatarios secundarios |
| `Bcc:` | Copias ciegas |
| `Subject:` | Asunto |
| `Received:` | Añadida por **cada agente** que retransmite el mensaje |
| `Date:` | Fecha y hora de envío |
| `Reply-To:` | Dirección a la que responder |
| `Message-Id:` | Identificador del mensaje |
| `In-Reply-To:` | Identificador del mensaje al que se responde |

## 4. SMTP (*Simple Mail Transfer Protocol*, RFC 5321)

**Características básicas:**

- Usa **TCP**, puerto **25**.
- **Transferencia directa** del servidor emisor al servidor receptor.
- Tres fases: **saludo** → **transferencia de mensajes** → **cierre**.
- **Comandos** en ASCII, **respuestas** con código de estado de 3 dígitos + texto.
- El mensaje debe ser **ASCII de 7 bits**.
- Es un protocolo de **empuje** (*push*): sirve para **enviar**, no para descargar el buzón.
- Usa conexiones persistentes; el final del mensaje se marca con `<CR><LF>.<CR><LF>` (una línea con solo un punto).

**Órdenes del cliente** (siempre terminan en `<CR><LF>`):

| Orden | Función |
|---|---|
| `HELO dominio` | Identifica el origen de la conexión |
| `MAIL FROM: <origen>` | Remitente |
| `RCPT TO: <destino>` | Destinatario |
| `DATA` | Empieza el envío del mensaje |
| `RSET` | Aborta la transacción actual |
| `QUIT` | Cierra la conexión |
| `HELP`, `VRFY`, `EXPN` | Ayuda, verifica una dirección, expande una lista |

**Respuestas:** número de 3 dígitos + texto. Ej.: **220** servicio listo, **250** OK, **354** "empieza a enviar el mensaje, acaba con `.`", **221** cerrando conexión.

**ESMTP** (Extended SMTP): amplía el protocolo; se saluda con **`EHLO`** en vez de `HELO`, y el servidor responde con la lista de extensiones que soporta (SIZE, PIPELINING, 8BITMIME...).

### Ejemplo de sesión SMTP

```
 S: 220 hamburger.edu
 C: HELO crepes.fr
 S: 250 Hello crepes.fr, pleased to meet you
 C: MAIL FROM: <alice@crepes.fr>
 S: 250 alice@crepes.fr... Sender ok
 C: RCPT TO: <bob@hamburger.edu>
 S: 250 bob@hamburger.edu ... Recipient ok
 C: DATA
 S: 354 Enter mail, end with "." on a line by itself
 C: ¿Te apetece ir al cine?
 C: .                                   ← fin del mensaje
 S: 250 Message accepted for delivery
 C: QUIT
 S: 221 hamburger.edu closing connection
```

**Secuencia mínima** (ejercicio 4): `HELO` → `MAIL FROM` → `RCPT TO` → `DATA` → (`Subject:` + línea en blanco + texto) → `.` → `QUIT`.

### SMTP vs HTTP

| | **HTTP** | **SMTP** |
|---|---|---|
| Tipo | *Pull* (el cliente **tira** de los datos) | *Push* (el emisor **empuja**) |
| Objetos | Cada objeto en **su propio** mensaje de respuesta | Varios objetos en **un** mensaje *multipart* |
| Interacción | Comandos/respuestas ASCII con códigos de estado (ambos) | |

## 5. Protocolos de acceso al correo

SMTP **entrega** el correo al servidor del receptor, pero para **leerlo** hacen falta otros protocolos:

```
   SMTP ──▶ servidor correo receptor  ──── POP3 / IMAP / HTTP ────▶ agente usuario
   (entrega/almacena)                       (recuperación del buzón)
```

### POP3 (RFC 1939)

- Permite al usuario **descargar** el correo almacenado en su servidor. **No sirve para enviar.**
- **TCP, puerto 110.**
- **Tres fases:** **Autorización** (identificar usuario) → **Transacción** (manipular el buzón) → **Actualización** (los cambios, como los borrados, se aplican **al terminar** con `QUIT`).

| Orden | Función |
|---|---|
| `USER usuario` | Identifica al usuario |
| `PASS contraseña` | Contraseña |
| `STAT` | Nº de mensajes y tamaño total |
| `LIST` | Lista los mensajes y sus tamaños |
| `RETR n` | Lee el mensaje n |
| `DELE n` | **Marca** el mensaje n para borrar |
| `RSET` | Quita las marcas de borrado |
| `TOP n líneas` | *(opcional)* cabeceras + las líneas de cuerpo indicadas |
| `QUIT` | Termina y **borra** los mensajes marcados |

**Respuestas:** `+OK` o `-ERR` + texto. Las respuestas multilínea terminan con una línea con solo `.`

```
 S: +OK POP3 server ready
 C: user bob                    ┐ AUTORIZACIÓN
 S: +OK                         │
 C: pass hungry                 │
 S: +OK usuari connectat        ┘
 C: list                        ┐
 S: 1 498                       │
 S: 2 912                       │ TRANSACCIÓN
 S: .                           │
 C: retr 1                      │
 S: <contenido mensaje 1>       │
 S: .                           │
 C: dele 1                      ┘
 C: quit                        ← ACTUALIZACIÓN (se borran los marcados)
 S: +OK servidor POP3 desconectado
```

### IMAP (RFC 3501)

- TCP, puerto **143**. Más **complejo** que POP3.
- Mantiene **todos los mensajes en el servidor** (un único lugar), permite **organizarlos en carpetas** y **mantiene el estado entre sesiones**.

| | **POP3** | **IMAP** |
|---|---|---|
| Mensajes | Se **descargan** (modo "descargar y borrar" o "descargar y conservar") | Se **quedan en el servidor** |
| Carpetas | No | Sí |
| Estado entre sesiones | **No** lo mantiene | **Sí** |
| Cambiar de dispositivo | Problemático (si se borraron al descargar) | Cómodo |

### Correo web

El agente de usuario es el **navegador** y se accede por **HTTP** (Gmail, Hotmail...). Entre el servidor web de correo y el servidor de correo sigue usándose SMTP.

## 6. MIME (*Multipurpose Internet Mail Extensions*, RFC 2045–2049)

**Necesidad:** SMTP solo admite **ASCII de 7 bits**, pero se quieren enviar acentos, otros alfabetos, imágenes, audio, vídeo... **MIME codifica los datos no ASCII en ASCII de 7 bits** y añade cabeceras que indican cómo.

**Cabeceras MIME:**

| Cabecera | Función |
|---|---|
| `MIME-Version: 1.0` | Versión MIME |
| `Content-Type: tipo/subtipo` | Tipo y subtipo de los datos |
| `Content-Transfer-Encoding: base64` | Método de codificación usado |

**Tipos de contenido MIME:**

| Tipo | Subtipos | Descripción |
|---|---|---|
| **text** | plain, html | Texto (se indica el charset) |
| **image** | jpeg, gif | Imagen |
| **audio** | basic | Audio |
| **video** | mpeg | Vídeo |
| **application** | octet-stream, postscript | Datos binarios para una aplicación |
| **multipart** | **mixed** | Varias partes, procesamiento **secuencial** |
| | **alternative** | El **mismo mensaje en varios formatos** |
| | parallel | Partes que deben mostrarse a la vez |

### Mensaje *multipart*: varios objetos en un solo correo

```
 From: ...
 To: ...
 MIME-Version: 1.0
 Content-type: Multipart/Mixed; boundary=Message-Boundary-15761   ← separador
 Subject: datos
                                         
 --Message-Boundary-15761                ┐ PARTE 1
 Content-type: text/plain; charset=ISO-8859-1                      │ texto
 Content-transfer-encoding: Quoted-printable                       │
 Os transmito adjunto el fichero... Un saludo, Roser               ┘
 --Message-Boundary-15761                ┐ PARTE 2
 Content-type: Application/Octet-stream; name=enero.pdf            │ adjunto
 Content-transfer-encoding: BASE64                                 │
 JVBERi0xLjIgDQol4uPP0w0KIA0KOCAwIG9iag0K...                       ┘
 --Message-Boundary-15761--              ← fin (guiones finales)
```

### Codificación Base64

**24 bits** (3 bytes) se codifican como **4 caracteres de 6 bits** usando la tabla Base64 (A–Z = 0–25, a–z = 26–51, 0–9 = 52–61, `+` = 62, `/` = 63).

```
   000100001001010001110010          ← 24 bits
   └─┬──┘└─┬──┘└─┬──┘└─┬──┘
   000100 001001 010001 110010       ← 4 grupos de 6 bits
     4      9      17     50         ← valores
     E      J      R      y          ← caracteres Base64   →   "EJRy"
```

---

# 📕 SESIÓN A7: DNS (*Domain Name System*)

## 1. Necesidad y objetivo

- Las personas usan **nombres** (`www.yahoo.com`), pero los routers usan **direcciones IP** (32 bits) para enrutar.
- **DNS** traduce **nombre ↔ dirección IP**. Es una **base de datos distribuida**, implementada en una **jerarquía** de muchos servidores de nombres, y un **protocolo de nivel de aplicación**.

**Servicios DNS:**

- Traducción de **nombre de host → IP**.
- **Alias** de host (nombre canónico y alias).
- **Alias de servidor de correo** (registro MX).
- **Distribución de carga:** servidores web replicados, un **conjunto de IPs para un único nombre canónico**.

**¿Por qué no un único servidor centralizado?** Sería un **punto único de fallo**, soportaría un volumen de tráfico enorme, estaría lejos de muchos usuarios y sería difícil de mantener. **No es escalable.**

## 2. Sintaxis de un nombre de dominio

```
   www . redes . upv . es .
    │      │     │    │   └─ raíz
    │      │     │    └───── TLD (dominio de primer nivel)
    │      │     └────────── dominio de segundo nivel
    │      └──────────────── subdominio
    └─────────────────────── nombre del host
```

**Dominios de primer nivel (TLD):**

| Tipo | Ejemplos |
|---|---|
| **Genéricos** | `com` (comercial), `edu` (educación), `net` (redes), `org` (otras organizaciones), `info` (uso no restringido) |
| **Geográficos** (códigos de 2 letras, ISO 3166-1) | `es` (España), `uk` (Reino Unido), `fr` (Francia), `jp` (Japón)... |

## 3. Jerarquía de servidores de nombres

```
                           ┌──────────────────────┐
                           │  SERVIDORES RAÍZ     │   13 en todo el mundo
                           │      (root)          │   (a ... m), con muchas réplicas
                           └─────────┬────────────┘
             ┌───────────────────────┼───────────────────────┐
     ┌───────▼───────┐       ┌───────▼───────┐       ┌───────▼───────┐
     │ TLD .com      │       │ TLD .org      │       │ TLD .es  .edu │      SERVIDORES TLD
     └───────┬───────┘       └───────┬───────┘       └───────┬───────┘
     ┌───────▼───────┐       ┌───────▼───────┐       ┌───────▼───────┐
     │ amazon.com    │       │ pbs.org       │       │ upv.es        │      SERVIDORES AUTORIZADOS
     │ yahoo.com ... │       │               │       │ umass.edu ... │      (de cada organización)
     └───────────────┘       └───────────────┘       └───────────────┘
```

| Servidor | Función |
|---|---|
| **Raíz** | Lo contacta el servidor local cuando **no puede resolver** un nombre. Devuelve los servidores **TLD** adecuados |
| **TLD** | Responsables de `com`, `org`, `net`, `edu`... y de los dominios de país (`es`, `uk`, `fr`...). Devuelven los servidores **autorizados** de la organización |
| **Autorizado** | Servidores DNS de la organización: dan los nombres de host **autorizados** (web, correo...) con su IP. Los gestiona la organización o su proveedor |
| **Local** (por defecto) | **No pertenece estrictamente a la jerarquía.** Cada ISP/empresa/universidad tiene uno. Recibe las consultas del host y actúa como **proxy**, encaminándolas por la jerarquía |

## 4. Resolución de un nombre: iterativa vs recursiva

El **host** envía una consulta **recursiva** a su **servidor local** (UDP o TCP, **puerto 53**, lo más habitual **UDP**). El servidor local resuelve haciendo el papel de cliente.

```
   CONSULTA ITERATIVA                                  CONSULTA RECURSIVA
   (el servidor contactado responde                    (el servidor contactado resuelve
   "no lo sé, pregunta a este otro")                    todo y devuelve la respuesta final)

                 ┌──────────┐                                       ┌──────────┐
            2 ──▶│  RAÍZ    │                                  2 ──▶│  RAÍZ    │
        ┌── 3 ◀──└──────────┘                                       │    │ 3   │
        │        ┌──────────┐                                       │    ▼     │
        │   4 ──▶│  TLD     │                                       │ ┌──────┐ │
   ┌────┴─┐ 5 ◀──└──────────┘                                       │ │ TLD  │ │
   │LOCAL │       ┌──────────┐                                      │ │  │   │ │
   │dns.. │  6 ──▶│AUTORIZADO│                                      │ │  ▼   │ │
   └──▲───┘  7 ◀──└──────────┘                                      │ │ AUT. │ │
   1  │  8                                                          │ └──────┘ │
 host ┘ ◀                                                           └──────────┘
 cis.poly.edu             Carga pesada si todo es recursivo (por eso la raíz usa respuesta iterativa)
```

**Resolución típica** (host `cis.poly.edu` quiere la IP de `gaia.cs.umass.edu`):

1. El host pregunta a su servidor local (**recursiva**).
2. El local pregunta a un **raíz** → este le dice "pregunta al TLD `.edu`".
3. El local pregunta al **TLD** → este le dice "pregunta al autorizado `dns.cs.umass.edu`".
4. El local pregunta al **autorizado** → devuelve la **IP**.
5. El local devuelve la IP al host.

### Caché DNS

- Cuando un servidor aprende una resolución, la **guarda en caché** (con su TTL; los registros **caducan**).
- Los servidores TLD suelen estar en la caché de los servidores locales → los **raíz casi no se visitan**.
- Si la respuesta sale de caché, el servidor avisa de que es **no autoritativa** (*non-authoritative*), e indica el servidor que la proporcionó.

## 5. Registros de recursos (RR) y mensajes DNS

Formato del registro: **(nombre, valor, tipo, TTL)**

| Tipo | **Nombre** | **Valor** | Para qué sirve |
|---|---|---|---|
| **A** | nombre de host | **IPv4** (32 bits) | Traducir nombre → IP |
| **AAAA** | nombre de host | **IPv6** (128 bits) | Igual, para IPv6 |
| **NS** | **dominio** (p. ej. `foo.com`) | nombre del host del **servidor de nombres autorizado** del dominio | Delegar un dominio |
| **CNAME** | **alias** | **nombre canónico** (real) | `www.ibm.com` → `servereast.backup2.ibm.com` |
| **MX** | dominio de correo | nombre del **servidor de correo** | Saber dónde entregar el correo |
| **PTR** | dirección IP | nombre de dominio | Resolución **inversa** (IP → nombre) |

### Registro MX: interpretación

```
 disca.upv.es MX preference = 10, mail exchanger = smtp1.cc.upv.es       ← se prueba PRIMERO
 disca.upv.es MX preference = 15, mail exchanger = smtp2.cc.upv.es       ← si falla el anterior
 disca.upv.es MX preference = 25, mail exchanger = mail.rediris.es       ← último recurso
 smtp1.cc.upv.es internet address = 158.42.250.32     ← registros A adicionales
 smtp2.cc.upv.es internet address = 158.42.250.31         (para no tener que hacer
 mail.rediris.es internet address = 130.206.1.2            otra consulta)
```

- **Menor preferencia = mayor prioridad.**
- Un **servidor SMTP** hace consultas **MX** cuando tiene que enviar a un destinatario de **otro dominio**.
- Una consulta **NS** sobre `upv.es` devuelve los servidores de nombres del dominio; una **MX**, sus servidores de correo.

### Mensajes DNS

Consultas y respuestas tienen **el mismo formato**:

```
 ┌───────────────────┬─────────────────────────────┐
 │  Identificación   │  Flags                      │   QR: consulta(0)/respuesta(1)
 ├───────────────────┼─────────────────────────────┤   AA: respuesta autoritativa
 │ Nº de cuestiones  │ Nº de respuestas            │   RD: recursión deseada
 ├───────────────────┼─────────────────────────────┤   RA: recursión disponible
 │ Nº de autoridades │ Nº de adicionales           │   RCODE: código de respuesta (4 bits)
 ├───────────────────┴─────────────────────────────┤
 │ Cuestiones     (nº variable)                    │
 │ Respuestas     (registros de recurso)           │
 │ Autoridades    (registros de recurso)           │
 │ Información adicional (registros de recurso)    │
 └─────────────────────────────────────────────────┘
```

## 6. Registrar un nombre

Se solicita un nombre bajo un TLD a un **agente registrador** (acreditado por ICANN para `.com`, `.org`, `.net`, `.info`, `.biz`; para **`.es`**, el **ES-NIC**, www.nic.es). Después la empresa puede nombrar sus máquinas como quiera (`porras.madrid.xurreria.es`).

Para que funcione, hay que dar de alta en el servidor autorizado **registros NS + A** (servidores de nombres) y los que haga falta (A para web, MX para correo...).

**Ejemplo (ejercicio 9):** una empresa con web `avionet.com`, correo `smtp.avionet.com` y DNS `dns1.avionet.com` y `dns2.avionet.com`:

| Tipo | Nombre | Valor |
|---|---|---|
| **NS** | `avionet.com` | `dns1.avionet.com` |
| **NS** | `avionet.com` | `dns2.avionet.com` |
| **A** | `dns1.avionet.com` | IP del servidor dns1 |
| **A** | `dns2.avionet.com` | IP del servidor dns2 |
| **A** | `avionet.com` (o `www.avionet.com`) | IP del servidor web |
| **MX** | `avionet.com` | `smtp.avionet.com` |
| **A** | `smtp.avionet.com` | IP del servidor SMTP |

## 7. Herramienta: `nslookup`

```
 > set d2                  → modo depuración (ver registros de autorización)
 > set type=MX             → cambiar el tipo de consulta (A, NS, CNAME, MX, PTR...)
 > set norecurse           → modo NO recursivo (el servidor solo responde lo que sabe;
                              si no lo sabe, devuelve "Served by:" con el siguiente servidor)
 > server x.x.x.x          → cambiar el servidor DNS consultado
 > 23.4.42.158.in-addr.arpa   → consulta PTR (resolución inversa: la IP escrita al revés)
```

Ejercicio 8: con `norecurse`, preguntar a un servidor local por `www.uni-bonn.de` devuelve los **servidores raíz** → se pregunta al raíz → devuelve los **servidores del TLD `.de`** (`DNS.DENIC.de`) → **siguiente paso:** preguntar al TLD, que devolverá el servidor **autorizado** de `uni-bonn.de`, y a este se le pregunta la IP.

---

# 🧮 Ejercicios tipo y cómo resolverlos

## 1. Analizar una respuesta HTTP (ejercicio 1)

```
 1. HTTP/1.0 404 Not Found                         ← LÍNEA DE ESTADO (obligatoria)
 2. Date: Fri, 27 Mar 2009 07:00:01 GMT            ┐
 3. Server: Apache/1.3.26 (Unix) ...               │ CABECERAS (opcionales en 1.0)
 4. Content-Type: text/html                        ┘
 5.                                                ← LÍNEA EN BLANCO (obligatoria)
 6-13. <html> ... </html>                          ← CUERPO (opcional)
```

- **Cierre de la conexión:** como la petición era HTTP/1.0 (no persistente), **el servidor** cierra la conexión **justo después de enviar la respuesta completa**.

## 2. Detectar errores en un diálogo SMTP (ejercicio 5)

```
 HELO lab1.poipoi.es
 USER adolfo            ❌ USER y PASS son órdenes de POP3, no de SMTP
 PASS secreto           ❌
 MAIL FROM: <adolfo@poipoi.es>
 RCPT TO: <lamonda@asdasd.es>
 DATA
 Esto es un mensaje de prueba
 Adios.                 ❌ falta la línea con "." que marca el fin del mensaje
 EXIT                   ❌ la orden correcta es QUIT
```

## 3. Corregir un diálogo HTTP (ejercicio resuelto 1)

- Petición HTTP/1.1 sin `Host:` → **falta la cabecera `Host:`** (obligatoria).
- Respuesta sin **línea de estado** (`HTTP/1.x 404 Not Found`) y sin **línea en blanco** entre cabeceras y cuerpo.

## 4. Secuencia de mensajes DNS (ejercicios 6 y 12)

**Método:** el cliente → su DNS local (**recursiva**) → el DNS local pregunta **iterativamente** (raíz/TLD/autorizado). Si el local ya tiene el TLD en caché, se salta la raíz.

Ejemplo (usuario de ONO descarga `www.redes.upv.es`; el local `dns.ono.com` conoce el TLD `.es`):

| Origen | Destino | Tipo | Rec./Iter. | Objeto |
|---|---|---|---|---|
| usuario.ono.com | dns.ono.com | A | **Recursiva** | Pregunta la IP de `www.redes.upv.es` |
| dns.ono.com | TLD.es | A | **Iterativa** | Pregunta la IP de `www.redes.upv.es` |
| TLD.es | dns.ono.com | NS + A | Iterativa | Devuelve los servidores de nombres de `upv.es` y sus IPs |
| dns.ono.com | dns.upv.es | A | Iterativa | Pregunta la IP |
| dns.upv.es | dns.ono.com | A | Iterativa | Responde la IP |
| dns.ono.com | usuario.ono.com | A | Recursiva | Responde la IP |

Para la **imagen** de `www.upv.es`: se repite, pero **sin pasar por el TLD** (el local ya conoce `dns.upv.es` por la caché).

## 5. Correo completo entre dominios (ejercicio resuelto 5)

Usuario `emisor@upv.es` (servidores `smtp.upv.es` e `imap.upv.es`) escribe a `receptor@ya.com`:

| # | Origen → Destino | Protocolo | Objetivo |
|---|---|---|---|
| 1-2 | pc.upv.es ↔ dns.upv.es | DNS | Registro **A** de `smtp.upv.es` (petición y respuesta) |
| 3 | pc.upv.es → smtp.upv.es | **SMTP** | Enviar el mensaje |
| 4 | smtp.upv.es → dns.upv.es | DNS | Registro **MX** de `ya.com` |
| 5-6 | dns.upv.es ↔ TLD `.com` | DNS | Petición MX → respuesta con **NS + A** del DNS de `ya.com` |
| 7-8 | dns.upv.es ↔ dns.ya.com | DNS | Petición MX → respuesta **MX + A** |
| 9 | dns.upv.es → smtp.upv.es | DNS | Respuesta con **MX + A** |
| 10 | smtp.upv.es → smtp.ya.com | **SMTP** | Enviar el mensaje |

> Cada conexión TCP (del establecimiento al cierre) cuenta como **una interacción**; cada datagrama UDP, como otra.

## 6. Tabla servicios ↔ protocolos (ejercicio 10)

| Servicio | Protocolo de aplicación | Transporte |
|---|---|---|
| Transferencia de ficheros | **FTP** | TCP |
| Web | **HTTP** | TCP |
| Correo electrónico | **SMTP** (envío), **POP3 / IMAP** (acceso) | TCP |
| Traducción de nombres | **DNS** | **UDP** (y TCP) |
| Terminal remoto | **Telnet** | TCP |

## 7. ¿A qué protocolo pertenece cada orden? (ejercicio 11)

| Orden | Protocolo | Significado |
|---|---|---|
| `GET` | HTTP | Pide un objeto al servidor |
| `HEAD` | HTTP | Pide solo las cabeceras (sin el objeto) |
| `PORT` | **FTP** | Indica al servidor el puerto/IP del cliente para la conexión de datos |
| `HELO` | SMTP | Identifica al cliente |
| `MAIL FROM` | SMTP | Indica el remitente |
| `RCPT TO` | SMTP | Indica el destinatario |
| `DATA` | SMTP | Empieza el envío del mensaje |
| `STAT` | POP3 | Nº de mensajes y tamaño total del buzón |
| `LIST` | POP3 (y FTP) | Lista los mensajes (en FTP, los ficheros) |
| `RETR` | POP3 (en FTP, descarga un fichero) | Recupera/lee el mensaje indicado |

## 8. FTP: conexiones (ejercicio resuelto 7)

```
   Cliente FTP                          Servidor FTP
      │══ conexión de CONTROL (puerto 21) ══│   1 durante toda la sesión: órdenes y respuestas
      │══ conexión de DATOS (fichero 1) ════│  ┐
      │══ conexión de DATOS (fichero 2) ════│  │ 1 por cada fichero descargado
      │══ conexión de DATOS (fichero 3) ════│  ┘
```

Descargar **3 ficheros** con FTP = **4** conexiones TCP (1 control + 3 datos). Con **HTTP**: 3 conexiones si es **no persistente** (HTTP/1.0), **1** si es **persistente** (HTTP/1.1).

## 9. Preguntas conceptuales resueltas

| Pregunta | Respuesta breve |
|---|---|
| ¿Para qué sirve MIME? | Para enviar **datos no ASCII** (binarios) por SMTP, que solo admite ASCII de 7 bits. Añade `MIME-Version`, `Content-Type` y `Content-Transfer-Encoding` |
| ¿Cómo se envían varios objetos en un correo? | Con el tipo **`multipart`**; cada objeto lleva su propia cabecera `Content-Type` |
| ¿Qué es un proxy y su ventaja? | Intermediario con **caché**: reduce el tiempo de respuesta y el tráfico al repetirse peticiones de un mismo recurso |
| ¿Para qué sirve POP3? Alternativas | Descargar el correo del buzón. Alternativas: **IMAP** y **acceso web (HTTP)** |
| ¿Qué ofrece POP3 que SMTP no? | **Descargar** los mensajes del servidor a la máquina del cliente (SMTP solo **envía**) |
| ¿Qué papel tiene el cliente? | **Activo:** inicia la conexión y realiza las peticiones al servidor |
| ¿Cómo sabe un servidor web qué navegador usa el cliente? | Por la cabecera **`User-Agent:`**. **No siempre**, porque no es obligatoria |
| ¿Debe un servidor SMTP aceptar clientes externos? | **Sí**, para recibir correo de otros servidores, pero **solo** para entregar a destinatarios **de su propia organización** (no debe hacer de *relay* para terceros) |
| MX para `upv.es` y NS para `upv.es` | MX → servidores de **correo**; NS → servidores de **nombres** |
| ¿Cuándo hace consultas MX un servidor SMTP? | Al enviar a un destinatario de **otro dominio**, para saber qué servidor lo recibe |

---

# 📖 Mini-glosario

| Término | Significado |
|---|---|
| **Socket** | Interfaz (API) entre un proceso de aplicación y el transporte |
| **Puerto** | Número que identifica un proceso dentro de un host (IP + puerto = proceso) |
| **P2P** | Arquitectura sin servidor siempre activo; los hosts se comunican directamente |
| **HTTP** | Protocolo de la Web, sin estado, sobre TCP, puerto 80 |
| **Stateless** | El servidor no recuerda peticiones anteriores |
| **Persistente** | Varios objetos por conexión TCP (HTTP/1.1 por defecto) |
| **Pipelining** | Enviar varias peticiones sin esperar la respuesta de cada una |
| **Cookie** | Mecanismo para mantener estado (`Set-Cookie` / `Cookie`) |
| **Proxy / caché web** | Intermediario que guarda copias de objetos |
| **GET condicional** | Petición con `If-Modified-Since`; respuesta `304 Not Modified` si no cambió |
| **SMTP** | Envío de correo (TCP 25), *push* |
| **POP3 / IMAP** | Acceso al buzón (puertos 110 / 143) |
| **MIME** | Extensiones para enviar contenido no ASCII por correo |
| **Base64** | 3 bytes → 4 caracteres ASCII |
| **DNS** | Servicio de nombres: nombre ↔ IP (puerto 53, normalmente UDP) |
| **TLD** | Dominio de primer nivel (`com`, `es`...) |
| **Servidor autorizado** | Servidor DNS que tiene los registros "oficiales" de un dominio |
| **Consulta recursiva / iterativa** | Resuelve todo por ti / te dice a quién preguntar |
| **RR** | Registro de recurso DNS: (nombre, valor, tipo, TTL) |
| **A, AAAA, NS, CNAME, MX, PTR** | Tipos de registros DNS |
| **TTL** | Tiempo de vida de un registro en caché |
| **RFC** | Documento de estándar de Internet |

---

# ❓ Preguntas típicas de repaso

1. ¿Por qué la dirección IP no basta para identificar un proceso? ¿Qué se añade?
2. Diferencias entre arquitectura cliente/servidor y P2P. ¿Qué es "auto-escalabilidad"?
3. ¿Cuándo conviene TCP y cuándo UDP? Pon ejemplos de cada uno.
4. Estructura de una petición y de una respuesta HTTP. ¿Qué marca el fin de las cabeceras?
5. ¿Por qué `GET / HTTP/1.1` sin `Host` no es válida?
6. Calcula los RTT para una página con HTML + N imágenes en los cuatro casos (no persistente secuencial/paralelo, persistente con/sin pipelining).
7. ¿Qué significa que HTTP sea "sin estado"? ¿Cómo lo resuelven las cookies?
8. ¿Cómo reduce un proxy el tiempo de respuesta? ¿Qué es un GET condicional?
9. Describe la secuencia de órdenes SMTP para enviar un mensaje y la de POP3 para leerlo.
10. ¿Qué diferencia hay entre los comandos SMTP y las cabeceras del mensaje?
11. ¿Para qué sirve MIME y cómo funciona Base64?
12. Diferencias entre POP3 e IMAP.
13. ¿Qué tipos de servidores DNS hay y qué hace cada uno? ¿Qué es la caché DNS?
14. Diferencia entre consulta DNS recursiva e iterativa. Dibuja la resolución de un nombre.
15. ¿Para qué sirven los registros A, NS, CNAME, MX y PTR?
16. ¿Cómo interpretas un registro MX con varias "preferencias"?