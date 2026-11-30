# 🌐 Tema 1: Introducción a las redes de computadores e Internet

> Apuntes basados en Kurose & Ross (*Computer Networking: A Top-Down Approach*), las diapositivas del tema y la hoja de ejercicios.

## 🗺️ Mapa del tema

| Sesión | Contenido |
|---|---|
| **A1** | Qué es Internet · Protocolos |
| **A2** | Borde de la red · Redes de acceso · Conmutación de paquetes · Retardos y pérdidas |
| **A3** | Conmutación de circuitos · Arquitectura en capas (TCP/IP y OSI) · Encapsulamiento |

---

# 📘 SESIÓN A1: ¿Qué es Internet?

## 1. Componentes de una red de computadores

Una red tiene **tres piezas esenciales**:

```
┌────────────┐            ┌────────────┐            ┌────────────┐            ┌────────────┐
│   HOST A   │───enlace──▶│   ROUTER   │───enlace──▶│   ROUTER   │───enlace──▶│  SERVIDOR  │
│ PC / móvil │ cobre/WiFi │            │   fibra    │            │   fibra    │   (host)   │
└────────────┘            └────────────┘            └────────────┘            └────────────┘
  1) HOSTS                 3) DISPOSITIVOS DE RED     2) ENLACES                 1) HOSTS
```

| # | Pieza | Qué es | Ejemplos |
|---|---|---|---|
| 1 | 💻 **Hosts** (sistemas terminales) | Dispositivos que **ejecutan aplicaciones de red** | PC, portátil, móvil, servidor, nevera, marco de fotos IP |
| 2 | 🔗 **Enlaces** | Medios que **unen** los dispositivos. Su velocidad se llama **ancho de banda** (bits/s) | Fibra, cobre, radio, satélite |
| 3 | 🔀 **Dispositivos de red** | Reenvían los datos por la red | **Router** (reenvía paquetes, nivel 3), **switch** (nivel 2) |

## 2. Definición de Internet (dos visiones)

```
        VISIÓN DE COMPONENTES                         VISIÓN DE SERVICIOS
   ┌──────────────────────────────┐          ┌──────────────────────────────────┐
   │  "Red de redes": muchas redes│          │  Infraestructura que permite     │
   │  interconectadas por routers │          │  APLICACIONES DISTRIBUIDAS       │
   │  (dom., institucionales,     │          │  (Web, e-mail, VoIP, juegos...)  │
   │   móviles, ISPs...)          │          │                                  │
   └──────────────────────────────┘          │  Ofrece a las aplicaciones:      │
                                             │   • entrega FIABLE               │
                                             │   • entrega "best effort" (no    │
                                             │     fiable, máximo esfuerzo)     │
                                             └──────────────────────────────────┘
```

## 3. Estructura de Internet (aproximadamente jerárquica)

```
          ┌──────────────────────────────────────────────┐
 NIVEL 1  │  ISP-1  ◀══ peering (sin cargos) ══▶  ISP-1  │◀── IXP (punto de intercambio)
          │  + grandes distribuidores de contenidos      │
          │    (Google, Akamai, Microsoft)               │
          └───────────────▲──────────────▲───────────────┘
                          │ pagan        │ pagan
          ┌───────────────┴───┐      ┌───┴───────────────┐
 NIVEL 2  │       ISP-2       │◀────▶│       ISP-2       │   (nacionales/regionales)
          └─────▲──────▲──────┘      └──────▲──────▲─────┘   también hacen peering
                │      │                    │      │
          ┌─────┴──┐ ┌─┴──────┐       ┌─────┴──┐ ┌─┴──────┐
 NIVEL 3  │ ISP-3  │ │ ISP-3  │       │ ISP-3  │ │ ISP-3  │   (locales: "último salto",
          └────▲───┘ └───▲────┘       └───▲────┘ └───▲────┘    red de acceso)
               │         │                │          │
              💻        💻               💻         💻        ← HOSTS
```

| Nivel | Qué es | Relación |
|---|---|---|
| **ISP nivel 1** | Cobertura nacional e internacional (Sprint, AT&T, Level3...) y grandes distribuidores de contenidos | Se interconectan **como iguales (peering, sin cargos)**, de forma privada o en **IXP** |
| **ISP nivel 2** | Más pequeños, nacionales o regionales | **Pagan** a un ISP-1 (su proveedor). También hacen peering entre ellos o en IXP |
| **ISP nivel 3** | ISPs locales | Clientes de ISP-1 o ISP-2. Son el **último salto** (acceso), el más cercano a los hosts |

- Un paquete atraviesa **muchas redes** desde el host origen hasta el destino.
- **POP** (*point of presence*): punto donde el ISP conecta a sus clientes y a otros ISPs.

## 4. Identificación de los hosts: direcciones IP

- Cada ordenador tiene una **dirección** que identifica **origen y destino** de un paquete.
- **IPv4:** 32 bits, en **notación decimal con puntos** (cada número = 8 bits, de 0 a 255).
- **IPv6:** 128 bits, en hexadecimal.
- A cada IP se le puede asociar un **nombre** (ej. `www.ejemplo.com`).

```
 IPv4 →  158 . 42 . 180 . 3
          │     │     │    └─ 00000011
          │     │     └────── 10110100
          │     └──────────── 00101010
          └────────────────── 10011110        (4 × 8 = 32 bits)

 IPv6 →  2001:0db8:85a3:0000:1319:8a2e:0370:7344     (128 bits)
```

## 5. Protocolos

> **Definición:** un protocolo define el **formato** y el **orden** de los mensajes enviados y recibidos entre entidades de red, y las **acciones** que se toman al enviar o recibir un mensaje (u otro evento).

- Son necesarios porque los equipos son máquinas, y **toda la comunicación en Internet está gobernada por protocolos**.
- Ejemplos: **TCP, IP, HTTP, Skype, Ethernet**.

```
   PROTOCOLO HUMANO                      PROTOCOLO DE RED (HTTP sobre TCP)

   Ana          Luis                      Cliente              Servidor
    │ "Hola"      │                          │ solicitud conexión TCP │
    │────────────▶│                          │───────────────────────▶│
    │ "Hola"      │                          │ respuesta conexión TCP │
    │◀────────────│                          │◀───────────────────────│
    │ "¿Tienes    │                          │ GET /pagina            │
    │   hora?"    │                          │───────────────────────▶│
    │────────────▶│                          │ <archivo>              │
    │ "Las 2:00"  │                          │◀───────────────────────│
    │◀────────────│                       tiempo ↓
 tiempo ↓
```

- **Estándares de Internet:** los publica el **IETF** (*Internet Engineering Task Force*) como documentos **RFC** (*Request for Comments*), consultables en rfc-editor.org.

---

# 📗 SESIÓN A2: Borde de la red y conmutación de paquetes

## 1. Estructura general

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │  BORDE DE LA RED        REDES DE ACCESO          NÚCLEO DE LA RED   │
 │  (hosts y apps)  ──▶  (enlaces con/sin cable) ──▶ (routers, red de  │
 │   💻 📱 🖥️                 + medios físicos           redes)  🔀══🔀   │
 └─────────────────────────────────────────────────────────────────────┘
```

## 2. El borde: modelos de aplicación

```
     CLIENTE / SERVIDOR                        PEER-TO-PEER (P2P)

   💻 ─┐                                        💻 ◀══════▶ 💻
   💻 ─┼──▶ 🖥️ servidor (siempre activo)          ▲ ╲      ╱ ▲
   📱 ─┘                                         ║   ╲  ╱   ║
                                                 ▼     ╳    ▼
                                                💻 ◀══╱ ╲══▶ 💻
```

| Modelo | Idea | Ejemplos |
|---|---|---|
| **Cliente/servidor** | El cliente **solicita y recibe** servicios de un servidor **siempre activo** | Navegador/servidor web, e-mail |
| **Peer-to-peer** | Uso **mínimo o nulo** de servidores dedicados. Los sistemas terminales se comunican **directamente** | Skype, BitTorrent |

## 3. Redes de acceso (solo lo básico)

| Tecnología | Idea clave |
|---|---|
| **Acceso telefónico (dial-up)** | Línea telefónica + módem. Muy lento (decenas de kbps) |
| **DSL** | Usa la línea telefónica existente con un enlace **dedicado** a la central. De varios a decenas de Mbps |
| **Cable (HFC)** | Híbrido fibra + coaxial. **Varios canales** en el mismo cable (banda ancha). Medio **compartido** por el vecindario |
| **Fibra óptica** | La más rápida y de mayor alcance. Muy baja tasa de error |
| **Ethernet** | Redes locales con par trenzado, de 10 Mbps a 10 Gbps |
| **WiFi** | Acceso inalámbrico en redes locales. Decenas a cientos de Mbps. Medio compartido |

## 4. Medios físicos

```
                      MEDIOS FÍSICOS
                            │
          ┌─────────────────┴─────────────────┐
     GUIADOS                             NO GUIADOS
 (la señal viaja por un sólido)     (la señal se propaga libremente)
          │                                    │
   ┌──────┼──────────┐                ┌────────┼─────────┐
 Par     Cable     Fibra            Radio   Satélite    Láser
 trenzado coaxial  óptica           terrestre
```

### Medios guiados

| Medio | Características |
|---|---|
| **Par trenzado** | Dos hilos de cobre aislados y trenzados. Cada par = un enlace |
| **Cable coaxial** | Dos conductores concéntricos separados por aislante. Hasta ~500 Mbps. **Banda base** = 1 canal por cable (Ethernet original). **Banda ancha** = varios canales (HFC) |
| **Fibra óptica** | Fibra de vidrio con pulsos de luz. Cientos de Gbps, decenas de km, menor tamaño y peso, **baja tasa de error**, **inmune al ruido electromagnético** |

Categorías de par trenzado:

| Categoría | Ethernet |
|---|---|
| Cat. 2 | 4 Mbps |
| Cat. 3 | 10 Mbps |
| Cat. 5 | 100 Mbps |
| Cat. 6 | 1 Gbps |
| Cat. 7 | 10 Gbps |

### Medios no guiados: radio

- Usa el **espectro electromagnético**, no hay cable físico, es **bidireccional**.
- Sensible al entorno: **reflexión, obstrucción, absorción por objetos e interferencias**.
- **Mayor tasa de error** que los medios guiados. Velocidades típicas: cientos de Mbps.

## 5. El núcleo: ¿cómo se transfieren los datos?

```
        CONMUTACIÓN DE CIRCUITOS                  CONMUTACIÓN DE PAQUETES
   (circuito dedicado por llamada)          (datos en "bloques" discretos)
     ej. red telefónica                        ej. Internet
```

## 6. Conmutación de paquetes

### Concepto de paquete

```
   MENSAJE de la aplicación                     se divide en paquetes
 ┌────────────────────────────────┐         ┌────────┬─────────┐
 │  ......... datos ............  │  ───▶   │Cabecera│  Datos  │  Paquete 1
 └────────────────────────────────┘         ├────────┼─────────┤
                                            │Cabecera│  Datos  │  Paquete 2
                                            ├────────┼─────────┤
                                            │Cabecera│  Datos  │  Paquete 3
                                            └────────┴─────────┘
```

- Los paquetes de distintos usuarios **comparten** los recursos de la red.
- Cada paquete usa **todo el ancho de banda** del enlace mientras se transmite.
- Los recursos se usan **a demanda**, sin reserva previa.

### Funcionamiento de un router

```
   paquetes que llegan             ROUTER                    enlace de salida
                           ┌─────────────────────┐
   A ──▶ ▪▪               │  tabla de reenvío   │
                           │  (¿por dónde sale?) │
   B ──▶ ▪       ───────▶ │   ┌─────────────┐   │ ──────▶  ▪ ▪ ▪ ▪   ──────▶ ...
                           │   │ COLA (buffer)│  │  1,5 Mb/s
   C ──▶ ▪▪▪              │   │ ▪ ▪ ▪ ▪ ▪   │   │
                           │   └─────────────┘   │
                           └─────────────────────┘
                      si el buffer se llena ──▶ ❌ PÉRDIDA de paquetes
```

- **Store-and-forward (almacenamiento y retransmisión):** el router debe recibir el **paquete completo** antes de empezar a reenviarlo. Los paquetes dan **un salto por ciclo**.
- **Tabla de reenvío:** el router mira la dirección de destino y decide el enlace de salida.
- **Colas:** si llegan paquetes más rápido de lo que el enlace de salida puede enviar, **esperan en el buffer**.

### Multiplexación estadística vs TDM

```
 TDM (reparto fijo):        │A│B│C│D│A│B│C│D│A│B│C│D│   cada host tiene SU hueco fijo
 Estadística (a demanda):   │A│A│B│A│C│C│A│B│A│A│D│A│   se usa según la demanda (sin patrón)
```

### Ventajas e inconvenientes

| ✅ Ventajas | ❌ Inconvenientes |
|---|---|
| Muy buena para tráfico a ráfagas | Congestión excesiva → **retardos y pérdidas** |
| Comparte recursos | Requiere protocolos de **transferencia fiable** y **control de congestión** |
| Simple, **no requiere establecer llamada** | Difícil dar garantías tipo circuito (audio/vídeo) |

> **Longitud del paquete:** dividir un mensaje en más paquetes aprovecha mejor el *pipeline* (varios enlaces transmitiendo a la vez), pero cada paquete añade su **cabecera**. Si son demasiado pequeños, la sobrecarga crece. Hay un compromiso.

## 7. Retardos y pérdidas

```
   Host A                    ROUTER                                    Host B
    ┌──┐   ┌─────────────────────────────────────┐   propagación
    │  │──▶│ 1.PROCESAMIENTO → 2.COLA → 3.TRANSMISIÓN │──────────────────▶
    └──┘   └─────────────────────────────────────┘     4. PROPAGACIÓN
```

> ### **d_nodal = d_proc + d_queue + d_trans + d_prop**

| Retardo | Qué es | De qué depende |
|---|---|---|
| **Procesamiento** (d_proc) | Comprobar errores de bits y elegir enlace de salida | Del router (típicamente < 1 ms) |
| **Cola** (d_queue) | Espera en el buffer de salida | Del tráfico y la congestión |
| **Transmisión** (d_trans) | Tiempo de "empujar" todos los bits del paquete al enlace | Tamaño del paquete y velocidad del enlace |
| **Propagación** (d_prop) | Tiempo que tarda la señal en recorrer el enlace | Distancia y velocidad de propagación |

### 📐 Fórmulas clave

> **Transmisión:** `t_trans = L / v_trans`
> (L = tamaño del paquete en **bits**, cabecera + datos; v_trans = velocidad del enlace en bps)

> **Propagación:** `t_prop = D / v_prop`
> (D = longitud del enlace en m; v_prop entre 2·10⁸ y 3·10⁸ m/s)

⚠️ **No confundir:** la transmisión depende del *paquete y la velocidad del enlace*; la propagación depende de la *distancia*.

```
 t_trans: cuánto tardas en "soltar" todos los bits          t_prop: cuánto tarda 1 bit en cruzar el cable
 ┌──────────────────────────┐                               ●───────────────────────────────▶
 │ ■■■■■■■■■■■■■■■■■■ ──────▶ enlace                          origen                          destino
 └──────────────────────────┘
```

### Conceptos útiles

| Concepto | Fórmula |
|---|---|
| Tiempo de bit | `1 / v_trans` |
| Longitud de un bit (en el enlace) | `v_prop / v_trans` (si sube v_trans, la longitud del bit **disminuye**) |
| Bits que caben en el enlace | `v_trans · t_prop` |
| **RTT** (Round Trip Time) | Suma de retardos de **ida + vuelta** |

### Pérdidas de paquetes

```
 llegan paquetes más rápido que lo que sale  ──▶  la cola crece  ──▶  buffer lleno  ──▶  ❌ paquete descartado
```

---

# 📙 SESIÓN A3: Conmutación de circuitos y arquitectura de redes

## 1. Conmutación de circuitos

- Se **reservan recursos** (ancho de banda y capacidad de conmutación) **para cada llamada**, de extremo a extremo.
- Recursos **dedicados**: no se comparten. Si no se usan, **quedan ociosos**.
- Rendimiento **garantizado**. Requiere **establecer la llamada** antes. Ejemplo: red telefónica.

```
   FDM (frecuencia)                      TDM (tiempo)
   frecuencia ↑                          frecuencia ↑
   │ ▓▓▓▓▓▓▓▓▓▓▓ Llamada 4               │ 1│2│3│4│1│2│3│4│  ← trama que se repite
   │ ▒▒▒▒▒▒▒▒▒▒▒ Llamada 3               │ 1│2│3│4│1│2│3│4│
   │ ░░░░░░░░░░░ Llamada 2               └────────────────▶ tiempo
   │ ███████████ Llamada 1                 cada llamada tiene su ranura fija
   └─────────────▶ tiempo                  
   cada llamada tiene su banda de frecuencia
```

## 2. Circuitos vs paquetes

| | **Circuitos** | **Paquetes** |
|---|---|---|
| Recursos | Reservados (dedicados) | Compartidos, a demanda |
| Establecer llamada | Sí | No |
| Rendimiento | Garantizado | Sin garantías (colas, pérdidas) |
| Eficiencia con ráfagas | Baja (recursos ociosos) | Alta (multiplexación estadística) |
| Congestión | Se bloquea la llamada | Retardos y pérdidas |
| Mejor para | Voz, audio/vídeo con garantías | Datos |

## 3. Arquitectura en capas

**¿Por qué capas?** (analogía del viaje en avión: billete → equipaje → puertas → despegue → ruta aérea)

```
   AEROLÍNEA                            RED
   billete ─────────────────────────── aplicación
   equipaje ────────────────────────── transporte
   puertas ─────────────────────────── red
   pista ───────────────────────────── enlace
   ruta aérea ──────────────────────── físico
```

- Estructura explícita que permite identificar las piezas del sistema y sus relaciones.
- **Modularización:** facilita el mantenimiento y la actualización. Cambiar una capa es **transparente** para el resto.
- Cada capa ofrece un servicio con sus propias acciones, apoyándose en la capa inferior.
- Posible inconveniente: duplicación de funciones o capas que necesitan información de otras.

## 4. Modelo TCP/IP (5 niveles)

```
 ┌───────────────────────────────────────────────────────────────────────┐
 │ 5. APLICACIÓN   soporta las aplicaciones de red     HTTP, SMTP, FTP   │ → MENSAJE
 ├───────────────────────────────────────────────────────────────────────┤
 │ 4. TRANSPORTE   transferencia entre PROCESOS        TCP, UDP          │ → SEGMENTO
 ├───────────────────────────────────────────────────────────────────────┤
 │ 3. RED          encaminamiento origen → destino     IP, encaminamiento│ → DATAGRAMA
 ├───────────────────────────────────────────────────────────────────────┤
 │ 2. ENLACE       transferencia entre vecinos         Ethernet, WiFi,PPP│ → TRAMA
 ├───────────────────────────────────────────────────────────────────────┤
 │ 1. FÍSICO       bits "en el cable"                                    │ → BITS
 └───────────────────────────────────────────────────────────────────────┘
```

## 5. Modelo OSI (7 capas)

```
        OSI                       TCP/IP
 ┌──────────────────┐       ┌──────────────┐
 │ 7 Aplicación     │       │              │
 ├──────────────────┤       │  Aplicación  │
 │ 6 Presentación   │ ◀──── │              │   Presentación: cifrado, compresión,
 ├──────────────────┤       │              │                 formatos de datos
 │ 5 Sesión         │ ◀──── │              │   Sesión: sincronización, control y
 ├──────────────────┤       ├──────────────┤                 recuperación
 │ 4 Transporte     │       │  Transporte  │
 ├──────────────────┤       ├──────────────┤
 │ 3 Red            │       │     Red      │
 ├──────────────────┤       ├──────────────┤
 │ 2 Enlace         │       │    Enlace    │
 ├──────────────────┤       ├──────────────┤
 │ 1 Físico         │       │    Físico    │
 └──────────────────┘       └──────────────┘
```

**Diferencia:** Internet "olvidó" presentación y sesión. Si se necesitan, las implementan las **propias aplicaciones**.

## 6. Encapsulamiento en TCP/IP

Al **bajar** por la pila, cada capa **añade su cabecera**. Al **subir** en el destino, cada capa **la retira**.

```
                          ┌───────────────────────┐
 5 Aplicación             │           M           │ → MENSAJE
                          └───────────────────────┘
                     ┌────┬───────────────────────┐
 4 Transporte        │ Ht │           M           │ → SEGMENTO (TCP) / datagrama (UDP)
                     └────┴───────────────────────┘
               ┌────┬────┬───────────────────────┐
 3 Red         │ Hn │ Ht │           M           │ → DATAGRAMA IP
               └────┴────┴───────────────────────┘
          ┌────┬────┬────┬───────────────────────┐
 2 Enlace │ Hl │ Hn │ Ht │           M           │ → TRAMA
          └────┴────┴────┴───────────────────────┘
 1 Físico: se envían los bits

 Ht = cabecera de transporte · Hn = cabecera de red (IP) · Hl = cabecera de enlace
```

### ¿Hasta qué capa llega cada dispositivo?

```
  ORIGEN            SWITCH            ROUTER           DESTINO
 ┌────────┐       ┌────────┐       ┌────────┐       ┌────────┐
 │Aplicac.│       │        │       │        │       │Aplicac.│
 │Transp. │       │        │       │        │       │Transp. │
 │Red     │       │        │       │Red     │       │Red     │
 │Enlace  │──────▶│Enlace  │──────▶│Enlace  │──────▶│Enlace  │
 │Físico  │       │Físico  │       │Físico  │       │Físico  │
 └────────┘       └────────┘       └────────┘       └────────┘
  5 capas        solo 1-2         solo 1-2-3         5 capas
```

- **Hosts:** implementan las 5 capas.
- **Router:** hasta el nivel de **red** (mira la IP y decide el siguiente salto).
- **Switch:** solo hasta el nivel de **enlace**.

---

# 🧮 Resumen de fórmulas y técnicas para los ejercicios

## Fórmulas básicas

| Magnitud | Fórmula |
|---|---|
| Tiempo de transmisión | `t_trans = L / v_trans` |
| Tiempo de propagación | `t_prop = D / v_prop` |
| Recibir un paquete completo en B (1 enlace) | `t_trans + t_prop` |
| Tiempo de bit | `1 / v_trans` |
| Longitud de un bit | `v_prop / v_trans` |
| Bits que caben en el enlace | `v_trans · t_prop` |
| RTT | retardos de ida + vuelta |

⚠️ **Cuidado con las unidades:** bytes → bits (**×8**), 1 Mbps = 10⁶ bps, 1 Gbps = 10⁹ bps, metros con m/s.

## Posición de los bits (Ejercicio 1 c, d, e)

```
 En t = t_trans el ÚLTIMO bit acaba de salir de A.

 Caso t_prop > t_trans:   A ■■■■■■■■■■ ─────────────▶ B
                          el 1er bit AÚN VIAJA por el enlace (a v_prop · t_trans de A)

 Caso t_prop < t_trans:   A ■■■■■■■■■■ ──▶ B ■
                          el 1er bit YA HA LLEGADO a B (el paquete aún se está transmitiendo)
```

**Ejemplo (Ej. 1f):** `t_prop = t_trans`, L = 100 bits, v_trans = 100 kbps.
t_trans = 100 / 100 000 = 1 ms → D = 2,5·10⁸ · 10⁻³ = **250 km**.

**Ejemplo (Ej. 2):** 50 m, 100 Mbps, v_prop = 2,5·10⁸ m/s.
t_prop = 0,2 µs → caben 10⁸ · 2·10⁻⁷ = **20 bits** → longitud de bit = 50 / 20 = **2,5 m**.

## Un paquete por varios enlaces (store-and-forward)

> **T = Σ (t_trans,i + t_prop,i)** sobre cada enlace

El paquete se retransmite **completo** en cada salto. Si los enlaces tienen velocidades distintas, calcula el `t_trans` de **cada uno por separado**.

## N paquetes iguales, Q enlaces (pipeline)

> **T = (N + Q − 1) · t_trans + Q · t_prop**

Idea: el primer paquete tarda `Q · (t_trans + t_prop)` y cada paquete adicional añade **un t_trans**.

| Variante | Qué cambia |
|---|---|
| `t_prop = 0` | Desaparece el término `Q · t_prop` |
| `t_router > 0` | Se suman `Q − 1` veces el t_proc al primer paquete (los demás se solapan) |
| Un enlace **más lento** (v_trans / 4) | Es el **cuello de botella**: los paquetes salen a su ritmo (dibuja el diagrama) |
| Un enlace **más rápido** (4 · v_trans) | No mejora el ritmo global, solo reduce el t_trans de ese tramo |

## 🧭 Método: diagrama espacio-temporal

1. Calcula **t_trans y t_prop de cada enlace** para cada tamaño de paquete.
2. Dibuja los nodos (A, R, B...) y el tiempo hacia abajo.
3. Para cada paquete y enlace marca: inicio → fin de transmisión (+ t_trans) → llegada (+ t_prop).
4. Un router **no reenvía hasta tener el paquete completo**, ni transmite dos paquetes a la vez por el mismo enlace de salida (hacen cola).
5. El tiempo total es cuando llega el **último bit del último paquete** al destino.

```
 Ejemplo (Ej. 7): 5000 B → paquetes de 2000, 2000 y 1000 B
 A–R: 100 Mbps, 20 km (t_prop = 100 µs)    R–S: 1 Gbps, 10 km (t_prop = 50 µs)

 Paquete      t_trans A–R    t_trans R–S
 2000 B         160 µs          16 µs
 1000 B          80 µs           8 µs

 El paquete 3 termina de salir de A en 400 µs → llega a R a 500 µs
 → sale a S en 8 µs → llega 50 µs después:   TOTAL = 558 µs  ✔ (coincide con la solución)
```

**RTT (Ej. 5):** suma el tiempo de **ida** (paquete de 1000 bits) y el de **vuelta** (paquete de 200 bits), pasando cada uno por los dos enlaces con *store-and-forward*.

---

# 📖 Mini-glosario

| Término | Significado |
|---|---|
| **Host** | Dispositivo que ejecuta aplicaciones de red |
| **Router** | Reenvía paquetes según la IP (nivel 3) |
| **Switch** | Reenvía tramas en una red local (nivel 2) |
| **ISP** | Proveedor de servicios de Internet |
| **IXP** | Punto donde se interconectan ISPs |
| **Ancho de banda** | Velocidad de transmisión del enlace (bps) |
| **Protocolo** | Reglas de formato, orden y acciones de la comunicación |
| **RFC / IETF** | Documentos de estándares / organismo que los produce |
| **Paquete** | Cabecera + datos |
| **Datagrama** | Paquete del nivel de red |
| **Trama** | Paquete del nivel de enlace |
| **Store-and-forward** | El router recibe el paquete entero antes de reenviarlo |
| **Multiplexación estadística** | Reparto del enlace a demanda entre paquetes |
| **FDM / TDM** | Multiplexación por frecuencia / por tiempo |
| **RTT** | Tiempo de ida y vuelta |
| **Best effort** | Servicio sin garantías de entrega |

---

# ❓ Preguntas típicas de repaso

1. ¿Qué diferencia hay entre `t_trans` y `t_prop`? Pon un caso en que domine cada uno.
2. ¿Por qué un router necesita *store-and-forward*?
3. ¿Por qué la conmutación de paquetes aprovecha mejor la red con tráfico a ráfagas?
4. ¿Por qué se pierden paquetes?
5. ¿Qué capas procesan un switch y un router?
6. ¿Qué capas de OSI no existen en TCP/IP y quién hace sus funciones?
7. Explica el encapsulamiento de un mensaje desde la aplicación hasta el cable.
8. ¿Qué es un ISP de nivel 1, 2 y 3 y cómo se pagan entre ellos?