# 🚚 Tema 3: El nivel de transporte

> Apuntes basados en Kurose & Ross (cap. 3, sin la sección 3.6), las diapositivas del tema, el índice de sesiones y los ejercicios (con soluciones) de la ETSINF.

## 🗺️ Mapa del tema

| Sesión | Contenido |
|---|---|
| **A8** | Nivel de transporte · Direccionamiento (puertos) · UDP |
| **A9** | Fundamentos de la transferencia fiable de datos (ARQ, parada y espera, ventana deslizante, Go-Back-N, repetición selectiva) |
| **A10** | Segmento TCP · Números de secuencia y ACK · RTT y temporizador · Retransmisión rápida · Control de flujo |
| **A11** | Gestión de la conexión TCP (SYN, FIN, RST) · Opciones TCP |
| **A12** | Control de la congestión en TCP (slow start, congestion avoidance) |

```
   ┌────────────┐                                              ┌────────────┐
   │ APLICACIÓN │  proceso ◀═══════ comunicación ═══════▶ proceso │ APLICACIÓN │
   ├────────────┤        (extremo a extremo)                   ├────────────┤
   │ TRANSPORTE │  ◀── UDP / TCP: solo en los HOSTS ──▶        │ TRANSPORTE │
   ├────────────┤                                              ├────────────┤
   │   RED (IP) │──── routers (solo hasta el nivel de red) ────│   RED (IP) │
   └────────────┘                                              └────────────┘
```

---

# 📘 SESIÓN A8: Nivel de transporte, puertos y UDP

## 1. ¿Para qué sirve el nivel de transporte?

- Ofrece un **servicio de comunicación entre dos procesos** (protocolo **extremo a extremo**: solo lo implementan los hosts, no los routers).
- **Objetivos del tema:** entender la necesidad del nivel de transporte, el servicio **sin conexión (UDP)** y el servicio **orientado a conexión (TCP)** con sus mecanismos de **control de flujo y de errores** y de **control de la congestión**.

## 2. Direccionamiento de transporte: los puertos

```
   Direccionamiento IP        →  punto de conexión de un COMPUTADOR a la red
   Direccionamiento transporte →  punto de conexión de un PROCESO a la red  (puerto)
```

```
        HOST  (IP 158.42.10.15)
   ┌──────────────────────────────────────────┐
   │  proceso   proceso   proceso   proceso   │
   │   DNS       Web      SMTP      POP3      │
   │    ▲         ▲         ▲         ▲       │
   │   53        80        25       110       │  ← PUERTOS (identifican procesos)
   │    └─────────┴────┬────┴─────────┘       │
   │            TRANSPORTE (TCP / UDP)        │
   └───────────────────┬──────────────────────┘
                       │  IP  (campo protocolo: UDP = 17, TCP = 6)
```

- **Puerto:** valor de **16 bits** (0–65535). Cada **servidor** usa un puerto concreto; el valor en el **cliente** no importa (lo asigna el SO).
- **Demultiplexación:** el nivel IP mira primero el campo **protocolo** (17 = UDP, 6 = TCP) y luego el nivel de transporte mira el **puerto**.

| Rango | Tipo | Uso |
|---|---|---|
| **0 – 1023** | **Bien conocidos** (*well-known*) | **Servidores** estándar (HTTP 80, SMTP 25, POP3 110, DNS 53...) |
| **1024 – 49151** | **Registrados** | Servicios registrados en IANA |
| **49152 – 65535** | **Privados o dinámicos** | **Clientes** (puertos efímeros) |

> Lista oficial: iana.org/assignments/port-numbers

### Cómo se identifica un socket

| | **UDP** | **TCP** |
|---|---|---|
| Un socket se identifica por | **2 valores:** (IP, puerto) | **4 valores** de la **conexión:** (IP local, puerto local, IP remota, puerto remoto) |
| Varios sockets con el mismo (IP, puerto) | No | **Sí** (por eso un servidor atiende a muchos clientes por el mismo puerto) |

```
   Cliente 1:  IP 158.42.53.27 : 1184 ─────┐
                                           ├──▶  Servidor 158.42.53.5 : 80
   Cliente 1:  IP 158.42.53.27 : 9157 ─────┤      (2 conexiones DISTINTAS, mismo puerto 80:
   (otra conexión)                         │       (158.42.53.27, 1184, 158.42.53.5, 80)
                                           │       (158.42.53.27, 9157, 158.42.53.5, 80) )
```

El host receptor usa los **4 valores** para entregar el segmento al **socket apropiado**.

### Servidor concurrente vs iterativo

| | **Iterativo (secuencial)** | **Concurrente** |
|---|---|---|
| Atención | Un cliente cada vez | Varios a la vez (un proceso/hilo por conexión) |
| Para el cliente | Debe **esperar** a que se sirva a todos los que están **en cola** antes que él | El tiempo hasta conectar es **fijo y acotado**, sea cual sea el número de clientes |

## 3. UDP (*User Datagram Protocol*, RFC 768)

- Servicio de transferencia **no fiable**, **sin conexión**, con **sobrecarga mínima**.
- Bloques de hasta **~64 KB**. Permite **difusiones** (*broadcast*). Ejemplo: **DNS**.
- No hay establecimiento de conexión, ni ACK, ni retransmisión, ni control de flujo o congestión.

```
   Datos de aplicación (hasta ~64 KB)
        │
        ▼  UDP añade cabecera
   ┌─────────────┬──────────────────────┐
   │ cabecera UDP│  datos de aplicación │   ← DATAGRAMA UDP
   └─────────────┴──────────────────────┘
        │
        ▼  IP añade cabecera
   ┌────────┬─────────────┬──────────────┐
   │cab. IP │ cabecera UDP│    datos     │   ← DATAGRAMA IP
   └────────┴─────────────┴──────────────┘
```

### Estructura del segmento UDP (cabecera de 8 bytes)

```
   0                              15 16                             31
   ┌─────────────────────────────────┬─────────────────────────────────┐
   │      Puerto origen (16 bits)    │     Puerto destino (16 bits)    │
   ├─────────────────────────────────┼─────────────────────────────────┤
   │      Longitud (cab. + datos)    │      Suma de comprobación       │
   ├─────────────────────────────────┴─────────────────────────────────┤
   │                    DATOS  (cabecera + datos hasta 64 KB)          │
   └───────────────────────────────────────────────────────────────────┘
```

### Suma de comprobación (*checksum*)

Sirve para **detectar errores**.

**En el emisor:**

1. Dividir la **cabecera UDP + datos + pseudocabecera IP** (IP origen, IP destino, protocolo y longitud) en **enteros de 16 bits**.
2. **Sumar** todos en **aritmética de complemento a 1** (el **acarreo** del bit más significativo se **suma** al resultado).
3. El **complemento a 1** del resultado se pone en el campo *checksum*.

**En el receptor:**

1. Se vuelve a hacer la suma de todo (incluido el checksum recibido).
2. El resultado debe ser **todo unos** (`1111111111111111`); si no, el mensaje se considera **erróneo**.
3. ⚠️ El método **no garantiza** la ausencia de errores.

```
   Ejemplo: suma de dos enteros de 16 bits
        1110011001100110
      + 1101010101010101
   acarreo → 1 1011101110111011     (se suma el acarreo de vuelta)
   suma     = 1011101110111100
   checksum = 0100010001000011      ← complemento a 1 de la suma
```

---

# 📗 SESIÓN A9: Fundamentos de la transferencia fiable de datos

## 1. El problema

- La transferencia fiable aparece en **varios niveles** de la arquitectura.
- **Canal ideal:** todos los segmentos llegan correctos y en orden. **Canal real:** errores de transmisión, **congestión**, encaminamiento, **permutación** (desorden), pérdidas.
- **Solución:** mecanismos que garanticen la **detección** y **retransmisión** de los datos perdidos o dañados → **protocolos ARQ** (*Automatic Repeat reQuest*).

## 2. Elementos de un protocolo ARQ

| Elemento | Función |
|---|---|
| **Detección de errores** (receptor) | Códigos redundantes (p. ej. **checksum**) para saber si el segmento llegó correcto |
| **Reconocimientos (ACK)** | El receptor confirma lo recibido |
| **Retransmisión + temporizador (RTO)** | Si el ACK no llega en un tiempo (*retransmission timeout*), el emisor **reenvía** |
| **Números de secuencia** (y de ACK) | Para detectar **duplicados** y ordenar |

**¿Por qué no llega el ACK?** Se perdió el paquete, se perdió el ACK, o el paquete llegó con errores.

**Duplicados:** si vence el timer pero solo se había perdido el ACK, el receptor recibe el segmento **dos veces** → se **numeran** los paquetes (y los ACK) para que el receptor sepa que es un **duplicado**.

**ACK acumulativo:** el número de ACK indica el paquete que se **espera**, no el recibido. **ACK 4** = "han llegado bien y en orden todos hasta el 3".

## 3. Parada y espera vs ventana deslizante

```
   PARADA Y ESPERA                         VENTANA DESLIZANTE (pipelining)
   (solo 1 paquete pendiente)              (hasta N paquetes pendientes)

   E            R                          E            R
   │──dato 1───▶│                          │──dato 1───▶│
   │◀──ACK 1────│  ← espera                │──dato 2───▶│
   │──dato 2───▶│                          │──dato 3───▶│  N = 3
   │◀──ACK 2────│                          │◀──ACK 1────│
   │            │                          │──dato 4───▶│  la ventana se desliza
   Simple pero INEFICIENTE:                 │◀──ACK 2────│
   se pierde mucho ancho de banda           ▼
```

| | **Parada y espera** | **Ventana deslizante** |
|---|---|---|
| Paquetes pendientes de ACK | **1** | Hasta **N** (tamaño de la ventana de transmisión) |
| Rendimiento | Bajo | Alto |
| Emisor | Espera cada ACK | Mantiene los paquetes enviados **pendientes de reconocimiento** |

**Ventana de transmisión:** contiene los paquetes **enviados y pendientes de ACK**; longitud variable, máximo N. Al avanzar la transmisión, **se desplaza hacia la derecha** (ventana deslizante).

```
    ya reconocidos │ enviados sin ACK │ se pueden enviar │ aún no
   ────────────────┼──────────────────┼──────────────────┼─────────────
    1  2  3  4     │  5   6   7       │  8   9           │ 10 11 12 ...
                   └─── ventana N ────┘
```

### Envío continuo (utilización 100 %)

Se logra enviando suficientes paquetes para **llenar el RTT**:

> **Ventana (bits) ≥ RTT × v_trans**

(es decir, el ACK del primer paquete llega **mientras se transmite el último de la ventana**).

> **Utilización ≈ ventana / (RTT × v_trans)** (máximo 1 = 100 %)

## 4. Control de errores con ventana deslizante

```
        GO-BACK-N (vuelta atrás)                SELECTIVE REPEAT (repetición selectiva)
   Receptor: ventana de recepción K = 1      Receptor: ventana de recepción 1 < K ≤ N
   Paquetes FUERA DE ORDEN → se RECHAZAN     Paquetes fuera de orden → se ACEPTAN
   Tras un error, se reenvía desde el        (dentro de la ventana de recepción)
   perdido en adelante                       Solo se reenvía el perdido
```

| | **Go-Back-N** | **Repetición selectiva** |
|---|---|---|
| Ventana de recepción (K) | **1** | **1 < K ≤ N** |
| Paquetes fuera de orden | Se **descartan** | Se **aceptan y guardan** |
| Retransmisiones | Más (desde el perdido) | Solo el perdido |
| Complejidad | Menor | Mayor |

**Ventana de recepción:** contiene los paquetes que el receptor **espera recibir** (longitud fija K): ya recibidos y reconocidos / **aceptables** / **no aceptables**.

> Con **ACKs acumulativos**, si un ACK se pierde pero llega uno posterior, **no pasa nada** (el posterior confirma al anterior).

## 5. Transmisión bidireccional y control de flujo

- Los mecanismos funcionan **en ambos sentidos**: cada extremo es emisor y receptor a la vez.
- **Piggybacking:** los ACK **viajan dentro de los segmentos de datos** del sentido contrario.
- **Control de flujo:** parada y espera y ventana deslizante sirven para **sincronizar la velocidad** del emisor con la del receptor (el receptor puede **no generar el ACK** para frenar al emisor; problema: retransmisiones).

---

# 📙 SESIÓN A10: El protocolo TCP (estructura y fiabilidad)

## 1. Características de TCP (RFC 793)

- Servicio **orientado a conexión**: **flujo de bytes** entre procesos, **control de flujo**, servicio **fiable**, **full duplex**.
- TCP resuelve los problemas de IP (que es *best effort*):

| Problema de IP | Solución de TCP |
|---|---|
| Longitud del datagrama limitada | **Segmentación** (MSS) |
| Pérdida de datagramas | **Retransmisiones** |
| Entrega desordenada y duplicados | **Numeración** (secuencia) |
| Errores en datagramas | **Checksum** |
| No identifica el proceso | **Puertos** |
| Congestión | **Control de la congestión** |

```
   Mensaje de aplicación  ──▶  se trocea en segmentos de ≤ MSS bytes
   ┌─────────────────────────────────────┐
   │       datos de la aplicación        │
   └─────────────────────────────────────┘
   ┌───────┬──────────┐ ┌───────┬──────────┐
   │cab TCP│ ≤ MSS    │ │cab TCP│ ≤ MSS    │   SEGMENTOS TCP   (MSS = Maximum Segment Size)
   └───────┴──────────┘ └───────┴──────────┘
```

## 2. Formato del segmento TCP

```
   0                   15 16                  31
   ┌────────────────────┬─────────────────────┐
   │ Puerto origen      │ Puerto destino      │
   ├────────────────────┴─────────────────────┤
   │ Número de SECUENCIA (32 bits)            │ ← nº del 1er byte que viaja en el segmento
   ├──────────────────────────────────────────┤
   │ Número de RECONOCIMIENTO / ACK (32 bits) │ ← siguiente byte que se espera (si ACK=1)
   ├───────┬─────────┬──────────┬─────────────┤
   │Longit.│Reservado│U A P R S F│ Ventana WIN │ ← cód. (flags) y ventana anunciada
   │cabecer│         │R C S S Y I│  (16 bits) │
   │(4 bit)│         │G K H T N N│            │
   ├───────┴─────────┴──────────┼─────────────┤
   │ Checksum (16 bits)         │ Puntero a   │
   │                            │ datos urgent│
   ├────────────────────────────┴─────────────┤
   │ Opciones (variable) + relleno            │
   ├──────────────────────────────────────────┤
   │ DATOS                                    │
   └──────────────────────────────────────────┘
```

| Campo / flag | Significado |
|---|---|
| **Longitud de cabecera** | En **palabras de 32 bits** (mínimo 5 = 20 bytes) |
| **URG** | El puntero a datos urgentes es válido |
| **ACK** | El campo de reconocimiento es válido |
| **PSH** | El segmento solicita una operación PUSH (entregar ya a la aplicación) |
| **RST** | Abortar la conexión |
| **SYN** | Establecer la conexión (sincronizar nº de secuencia) |
| **FIN** | Cerrar la conexión |
| **Ventana (win)** | Tamaño máximo de la ventana de transmisión que el emisor puede usar (memoria disponible en el receptor) |
| **Checksum** | Igual que en UDP |

## 3. ARQ en TCP: números de secuencia y ACK

- TCP usa **ARQ**: ACK + retransmisiones. Detección de errores por **checksum**. **Ventana deslizante** con longitud máxima **variable, fijada por el receptor**.
- En los RFC **no está definido** qué hacer con segmentos fuera de orden: aceptarlos (repetición selectiva) o descartarlos (Go-Back-N).
- Números de **32 bits**:
  - **Secuencia:** nº de orden del **primer byte** que viaja en el segmento.
  - **Reconocimiento:** indica el **siguiente byte esperado**. Es **acumulativo**. Válido si ACK = 1. Se usa **piggybacking**.

```
   Emisor                                      Receptor
     │── SEQ 1     (bytes 1-1000)  ───────────▶│
     │── SEQ 1001  (bytes 1001-2000) ─────────▶│
     │── SEQ 2001  (bytes 2001-2500) ─────────▶│
     │◀────────────────── ACK 1001 ────────────│   "espero el byte 1001"
     │◀────────────────── ACK 2001 ────────────│
     │◀────────────────── ACK 2501 ────────────│
```

> **Regla de oro:** `ACK = nº secuencia del último segmento + bytes de datos` (= siguiente byte esperado). SYN y FIN consumen **1** número de secuencia.

## 4. Control de flujo en TCP (ventana de recepción)

- El campo **win** indica al otro extremo cuánto puede enviar (**rwnd**).
- **No se puede superar el límite win.** Si **win = 0**, no se pueden enviar datos hasta recibir un ACK con **win > 0**.
- Cada segmento enviado activa un **temporizador**; su ACK lo desactiva; si vence, se **reenvía**.

```
   Emisor                                        Receptor      (win inicial = 2500)
     │── SEQ 1     (bytes 1-1000)  ──────────────▶│
     │── SEQ 1001  (bytes 1001-2000) ────────────▶│
     │── SEQ 2001  (bytes 2001-2500) ────────────▶│
     │◀──────────── ACK 1001, win = 1500 ─────────│
     │◀──────────── ACK 2001, win = 500  ─────────│
     │◀──────────── ACK 2501, win = 0    ─────────│   ← el emisor se PARA
     │          (la aplicación lee 2000 bytes)    │
     │◀──────────── ACK 2501, win = 2000 ─────────│   ← puede seguir
     │── SEQ 2501  (bytes 2501-3500) ────────────▶│
```

## 5. ACK retardados, duplicados y retransmisión rápida

| Mecanismo | Funcionamiento |
|---|---|
| **ACK retardado** | Para reducir tráfico, el ACK se puede **retrasar** hasta: recibir **otro segmento** (se reconocen **dos** con un solo ACK), o enviar un segmento en sentido contrario (**piggybacking**), o vencer un **temporizador** (200 ms) |
| **ACK duplicado** | Lo causa la llegada de un segmento **fuera de orden** (por desorden o pérdida). Se generan **inmediatamente** (no se retrasan) |
| **Retransmisión rápida** | Al recibir **3 ACK duplicados**, se **retransmite el segmento perdido sin esperar** a que venza su temporizador (aviso de que, muy probablemente, se perdió) |

**Cómo interpretar ACKs duplicados (ejercicio 5):** si llega `ACK 15873` y luego 3 duplicados con 15873, el segmento **32** (bytes 15873…) se perdió; de los posteriores solo se sabe que **tres han llegado**, pero no cuáles.

## 6. Estimación del RTT y del temporizador (RTO)

- **RTO > RTT**, pero el RTT **varía mucho** y rápido → hay que **estimarlo** (algoritmo de retransmisión **adaptativo**, RFC 2988).
- RTO muy **corto** → retransmisiones innecesarias. RTO muy **largo** → poco eficiente.

> **EstimaciónRTT = (1 − α) · EstimaciónRTT + α · MuestraRTT**   (α = 1/8)
> **DevRTT = (1 − β) · DevRTT + β · |MuestraRTT − EstimaciónRTT|**   (β = 1/4)
> **RTO = EstimaciónRTT + 4 · DevRTT**

### Algoritmo de Karn

Si se retransmite un segmento y llega un ACK, es **imposible saber a cuál de las copias corresponde**. Solución:

- **No** usar las muestras de RTT de los segmentos **retransmitidos**.
- Al retransmitir, **duplicar el RTO** (*exponential backoff*).

---

# 📕 SESIÓN A11: Gestión de la conexión TCP y opciones

## 1. Establecimiento: acuerdo en 3 fases (*three-way handshake*)

Con 2 fases habría problema con **SYN duplicados retardados**. Cada extremo debe **pedir** y **reconocer** la petición del otro.

```
   Cliente                                          Servidor
   s = new Socket(...)                              ss = new ServerSocket(puerto)
                                                    ss.accept()       ← apertura PASIVA
     │──── SYN, seq = x ──────────────────────────▶│
     │◀─── SYN, ACK, seq = y, ack = x+1 ───────────│
     │──── ACK, seq = x+1, ack = y+1 ─────────────▶│
     │          CONEXIÓN ESTABLECIDA               │
```

- La conexión empieza con los **números de secuencia iniciales (NSI)** x e y. El **SYN consume 1 número**.
- El SYN lleva además las **opciones** (MSS, escala de ventana, SACK...).

**Ejemplo con valores** (ejercicio 11a: NSI(pA)=1000, NSI(pB)=5000):

| Origen | Nº sec. | Flags | Nº ACK |
|---|---|---|---|
| pA | 1000 | SYN | — |
| pB | 5000 | SYN, ACK | 1001 |
| pA | 1001 | ACK | 5001 |

## 2. Cierre de la conexión

TCP cierra los **dos flujos de datos de forma independiente** (conexión *semicerrada*). Se puede hacer en **3 o 4 fases**.

```
   CIERRE EN 4 FASES                              CIERRE EN 3 FASES
   (los extremos cierran por separado)            (B cierra a la vez que reconoce)

   A                         B                    A                          B
   │── FIN, seq=x ─────────▶│                     │── FIN, seq=x ──────────▶│
   │◀── ACK, ack=x+1 ───────│  (semicerrada)      │◀── FIN,ACK, seq=y,ack=x+1│
   │◀── FIN, seq=y ─────────│  (B aún pudo        │── ACK, seq=x+1,ack=y+1 ▶│
   │── ACK, ack=y+1 ───────▶│   enviar datos)     │         CERRADA         │
   │       CERRADA          │
```

**Ejemplo (ejercicio 8):** tras `DATOS (100 B), NS=5000, ACK=15500`, la secuencia hasta el cierre es:

| # | Origen | Contenido |
|---|---|---|
| 1 | A → B | DATOS (100 B), NS = 5000, ACK = 15500 |
| 2 | B → A | **FIN**, NS = 15500, ACK = **5100**, (0 datos) |
| 3 | A → B | **FIN**, NS = 5100, ACK = **15501** |
| 4 | B → A | NS = 15501, ACK = **5101** |

## 3. El bit RST (reset)

Aborta una conexión. **Causas:** números de secuencia imposibles, o el **puerto destino no está en uso** (no hay servidor escuchando).

```
   A                                  B  (puerto cerrado)
   │──── SYN, seq = x ───────────────▶│
   │◀─── RST, ACK = x+1 ──────────────│   → "Error en la aplicación: conexión NO establecida"
```

Otro uso: **SYN duplicado retardado** → A recibe un SYN,ACK de una conexión que no pidió → responde con **RST** y se rechaza la conexión.

## 4. Opciones TCP (campo de opciones)

| Opción | Para qué | Detalles |
|---|---|---|
| **MSS** (kind 2, long. 4) | Tamaño máximo de segmento | Cada extremo anuncia el suyo **en el SYN**. No se le pueden enviar segmentos > MSS. **Por defecto 536 bytes**. Ej.: `02-04-05-B4` = MSS 1460 |
| **Escala de ventana** | Ventanas > 64 KB | La ventana máxima es **65535 bytes** (campo de 16 bits). Con la opción **k**: `ventana = ventana × 2^k`, **k ≤ 14** (hasta 1 GB) |
| **SACK** (reconocimiento selectivo, RFC 2018) | Confirmar segmentos **fuera de orden** | 2 opciones: **SACK-permitted** (en SYN; kind 4, long. 2: `04-02`) e **información SACK** (**bloques** de datos recibidos, máx. 4; **3** si se usa Timestamp). Evita retransmisiones innecesarias |
| **Timestamp** (kind 8, long. 10) | Medir el RTT con más precisión | Campos **TSval** (valor del emisor) y **TSecr** (eco del valor recibido) |

⚠️ El campo de opciones se **rellena** (relleno/padding) hasta ser múltiplo de **4 bytes**, y la longitud de cabecera debe reflejarlo.

### Por qué hace falta la escala de ventana (ejercicio 3)

```
   Ventana máxima = 64 KB = 524 288 bits
   v = 1 Gbps, RTT = 2 ms  →  RTT × v = 2·10⁻³ × 10⁹ = 2·10⁶ bits ≈ 250 KB

   t_trans(64 KB) = 524288 / 10⁹ = 0,512 ms   ← se vacía la ventana
   primer ACK llega a los 2 ms → se espera 2 − 0,512 = 1,488 ms
   Utilización ≈ 0,512 / 2 ≈ 25 %

   → SÍ afecta: hace falta una ventana ≈ 250 KB (opción de escala de ventana)
```

---

# 📓 SESIÓN A12: Control de la congestión en TCP

## 1. El problema de la congestión

- Los segmentos atraviesan **routers** con **capacidad limitada** (colas/buffers). Cuando se llenan, **descartan paquetes**.
- Al aumentar la carga, se pierden más segmentos y las **retransmisiones se suman al tráfico nuevo** → el rendimiento útil **cae** (colapso por congestión).
- TCP, además de ser fiable, **reduce la congestión** y propicia un **reparto equitativo** de la capacidad entre todos los flujos TCP.

## 2. Ventanas que limitan el envío

```
   Ventana de TRANSMISIÓN efectiva  =  min( rwnd , cwnd )
                                              │       │
                          ventana anunciada ──┘       └── ventana de CONGESTIÓN
                          por el receptor (win)           (límite del emisor, depende de la red)
```

- Se miden en **bytes**, pero su efecto se piensa en **segmentos** (bytes / MSS).

## 3. Algoritmo de control de congestión

**Valores iniciales:** `cwnd = 2 segmentos` y `ssthresh = rwnd` (umbral).

| Fase | Condición | Qué hace |
|---|---|---|
| **Slow start** (arranque lento) | `cwnd < ssthresh` | Por **cada ACK nuevo**: `cwnd += 1` → **se duplica cada RTT** (crecimiento exponencial) |
| **Congestion avoidance** (evitación de la congestión) | `cwnd ≥ ssthresh` | Por **cada ACK nuevo**: `cwnd += 1/cwnd` → **+1 segmento por RTT** (crecimiento lineal) |

**Síntomas de congestión** (la pérdida de paquetes es la señal; los errores de transmisión son raros, < 1 %):

| Síntoma | Reacción |
|---|---|
| **Vence un temporizador** (*timeout*) | `ssthresh = máx(Vtrans/2, 2)`; `cwnd = 1` → vuelve a **slow start** |
| **3 ACK duplicados** | `ssthresh = máx(Vtrans/2, 2)`; `cwnd = ssthresh` → pasa directamente a **congestion avoidance** (recuperación rápida) |

*(Vtrans = ventana de transmisión en el momento de la pérdida.)*

```
   cwnd
   (segm.)
     40 ┤                                  ★ 3 ACK duplicados
        │                              ╱╲  (ssthresh = Vtrans/2, cwnd = ssthresh)
     32 ┤                          ╱ ╱    ╲
        │                      ╱  ╱        ╲╲
     20 ┤                  ╱ ╱                ╲ ← CONGESTION AVOIDANCE (lineal)
        │      ╱ ╱ ╱ ╱ ╱                       ╲
     16 ┤   ╱         ssthresh ·············· ╲
        │  ╱  SLOW START                       ✖ TIMEOUT: cwnd = 1, ssthresh = Vtrans/2
      4 ┤╱  (exponencial)                       ╲___ vuelve a SLOW START
      1 ┤─────────────────────────────────────────────────────────────▶ tiempo (RTTs)
```

## 4. Cómo leer los ejercicios de gráficas de cwnd

1. **Crecimiento exponencial** (2, 4, 8, 16...) → **slow start**. **Crecimiento lineal** (+1 por RTT) → **congestion avoidance**.
2. **Caída brusca a 1** → **timeout** (y después slow start). **Caída a la mitad** → **3 ACK duplicados** (sigue en congestion avoidance).
3. El **umbral** tras una pérdida = **Vtrans/2** (Vtrans = ventana en el momento de la pérdida).
4. **Segmentos enviados hasta un RTT:** sumar la ventana de cada RTT. Ej.: en slow start, 2 + 4 + 8 + 16 + 32 = 62 segmentos en los 5 primeros RTT, así que el segmento 70 se envía en el **RTT 6**.

**Respuestas del ejercicio 9** (gráfica de 26 RTT):

| Pregunta | Respuesta |
|---|---|
| a) Slow start | RTT 1–5 y RTT 23–25 |
| b) Congestion avoidance | RTT 5–16, 17–22 y parte del 25–26 |
| c) Detección de pérdida | Tras RTT 16: **3 ACK duplicados**. Tras RTT 22: **vence un temporizador** |
| d) Umbral en RTT 2 | 32 segmentos |
| e) Umbral en RTT 18 | 16 segmentos |
| f) Umbral en RTT 24 | 10,5 segmentos (21/2, por el timeout del RTT 22) |
| g) ¿En qué RTT se envía el segmento 70? | RTT 6 |
| h) 3 ACK duplicados tras RTT 26 (se enviaban 8 segmentos) | Umbral = 8/2 = **4**; cwnd = **4** |

**Respuestas del ejercicio 10** (rwnd = 100 segmentos):

| Pregunta | Respuesta |
|---|---|
| a) Mecanismos | Slow start de RTT 0 a 5; congestion avoidance de RTT 6 a 10 |
| b) ¿Qué ocurre en el RTT 5? | Se pierde un segmento, detectado por **3 ACK duplicados** |
| c) Umbral en RTT 3 / RTT 8 | 100·MSS / 32·MSS |
| d) Timeout en el RTT 10 | cwnd = **1·MSS**, umbral = Vtrans/2 = **18·MSS** |

**Ejercicio 14** (cwnd inicial = 2, rwnd = 64, siempre hay datos): ssthresh = rwnd = 64.

| RTT | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ventana de transmisión | 2 | 4 | 8 | 16 | 32 | 64 | 64 | 64 | 64 | 64 | 64 |

La ventana se **estanca en 64 (rwnd)**. Si en RTT = 10 vence un temporizador: **ssthresh = 64/2 = 32** y **cwnd = 1**; después 1, 2, 4, 8, 16, 32 (RTT 11–16) y luego crecimiento lineal.

## 5. TCP vs UDP y equidad

- Muchas aplicaciones multimedia **usan UDP** porque no quieren que su velocidad se reduzca por el control de congestión (y toleran pérdidas).
- Eso **no es justo** para las aplicaciones TCP. Tampoco lo es abrir **varias conexiones TCP en paralelo** entre los mismos hosts (como hacen los navegadores).

> **Resumen:** una conexión está limitada por el **receptor (rwnd)** y por el **emisor (cwnd)**. TCP descubre la capacidad con **slow start** y la ajusta con **congestion avoidance**; ante pérdidas, **reduce el umbral** y (si fue timeout) vuelve a slow start, o (si fueron 3 ACK duplicados) sigue en congestion avoidance.

---

# 🧮 Ejercicios tipo y cómo resolverlos

## 1. Identificar conexiones TCP (ejercicio 1)

**Situación:** clientes en A (puerto 4025) y C (puerto 8736) se conectan al servidor TCP del host B (puerto 93).

| Pregunta | Respuesta |
|---|---|
| a) ¿Cómo distingue B las dos conexiones? | Cada cliente es servido por un **socket distinto**; TCP identifica la conexión con **4 valores** (IP origen, IP destino, puerto origen, puerto destino). Las IP y puertos de los clientes son diferentes → no hay ambigüedad |
| b) ¿Y si C usara también el puerto 4025? | Tampoco hay ambigüedad: la **IP origen** es distinta |
| c) ¿Problema por un servidor **UDP** en el puerto 93? | **No.** IP demultiplexa primero por el campo **protocolo** (UDP/TCP) y solo después se inspecciona el puerto |
| d) Concurrente vs iterativo, desde el cliente | Ver la tabla de la sesión A8 |

## 2. Los cinco errores de una cabecera TCP (ejercicio 2)

Primer segmento (SYN) de una conexión HTTP estándar:

| Campo | Valor dado | Error |
|---|---|---|
| Puerto origen | **120** | Un cliente usa un puerto **dinámico** (≥ 1024; idealmente 49152+). 120 es un puerto **bien conocido** |
| Nº de reconocimiento / flag **ACK = 1** | ACK = 1 con ack = 0 | En el **primer SYN** **no hay nada que reconocer**: **ACK debe ser 0** |
| Longitud de cabecera | **5** | Hay opciones (MSS = 4 B + SACK-permitted = 2 B = 6 B → con relleno 8 B), así que la cabecera mide 20 + 8 = 28 B = **7** palabras |
| Ventana | **86535** | El campo es de **16 bits** → máximo **65535** |
| Relleno | "sin relleno" | Las opciones ocupan 6 bytes: hay que **rellenar 2 bytes** (hasta múltiplo de 4) |

*(Resuelto por mí a partir de la teoría, ya que la hoja no trae la solución de este ejercicio.)*

## 3. Tabla de segmentos: apertura, datos y cierre (ejercicios 4, 11, 12)

**Reglas para rellenar la tabla (Origen / Nº sec. / Flags / Nº ACK / Datos):**

1. **Apertura:** `SYN (x)` → `SYN,ACK (y, ack x+1)` → `ACK (x+1, ack y+1)`.
2. **Datos:** el nº de secuencia es el del **primer byte**; el ACK del otro lado = **último byte + 1**. Se envía en segmentos de **min(MSS, ventana disponible)**.
3. **ACK retardado:** el receptor reconoce **cada 2 segmentos** (o al agotar el temporizador); **sin** ACK retardado, un ACK por segmento.
4. **Cierre:** `FIN,ACK` → `FIN,ACK` → `ACK` (el FIN consume 1 número).
5. En **slow start** con cwnd inicial: se envía primero 1 o 2 segmentos (según el enunciado) y después se duplica.

**Ejercicio 4a** (sin ACK retardado, MSS = 100, NSI(P) = 0, NSI(Q) = 13500, WIN(Q) = 30 → P envía segmentos de **30 bytes**):

| Proceso | Nº sec. | Flags | Nº ACK | Datos |
|---|---|---|---|---|
| P | 0 | SYN | — | — |
| Q | 13500 | SYN, ACK | 1 | — |
| P | 1 | ACK | 13501 | — |
| P | 1 | ACK | 13501 | 1..30 |
| Q | 13501 | ACK | 31 | — |
| P | 31 | ACK | 13501 | 31..60 |
| Q | 13501 | ACK | 61 | — |
| P | 61 | ACK | 13501 | 61..90 |
| Q | 13501 | ACK | 91 | — |
| P | 91 | ACK | 13501 | 91..100 |
| Q | 13501 | ACK | 101 | — |
| P | 101 | FIN, ACK | 13501 | — |
| Q | 13501 | FIN, ACK | 102 | — |
| P | 102 | ACK | 13502 | — |

**Ejercicio 4b** (P pierde **1 de cada 3** segmentos que envía; RTO = 2 RTT): igual que el anterior, pero los segmentos de P **nº 3, 6, 9...** (contando también las retransmisiones) **se pierden y se reenvían tras vencer el temporizador**. En el ejercicio resuelto se pierden: el **primer segmento de datos (1..30)**, el **tercer segmento de datos (61..90)** y el **FIN**; cada uno se retransmite idéntico.

**Ejercicio 11b** (WIN = 300, MSS = 100, ACK retardado, slow start, pA envía 700 bytes; NSI(pA) = 1000):

| Origen | Nº sec. | Flags | Nº ACK | Datos |
|---|---|---|---|---|
| pA | 1001 | ACK | 5001 | 1001..1100 |
| pA | 1101 | ACK | 5001 | 1101..1200 |
| pB | 5001 | ACK | **1201** | — (1 ACK por 2 segmentos) |
| pA | 1201 | ACK | 5001 | 1201..1300 |
| pA | 1301 | ACK | 5001 | 1301..1400 |
| pA | 1401 | ACK | 5001 | 1401..1500 |
| pB | 5001 | ACK | 1401 | — |
| pA | 1501 | ACK | 5001 | 1501..1600 |
| pA | 1601 | ACK | 5001 | 1601..1700 |
| pB | 5001 | ACK | 1501 | — |
| pB | 5001 | ACK | 1701 | — |

**Ejercicio 12** (petición de 30 B, respuesta de 1476 B, MSS = 512, NSI(C) = 7000, NSI(S) = 15000, WIN = 2048, cwnd inicial = 2 MSS, ACK retardado):

| Origen | Nº sec. | Flags | Nº ACK | Datos |
|---|---|---|---|---|
| C | 7000 | SYN | — | — |
| S | 15000 | SYN, ACK | 7001 | — |
| C | 7001 | ACK | 15001 | — |
| C | 7001 | ACK | 15001 | 1..30 (7001..7030) |
| S | 15001 | ACK | 7031 | 1..512 (15001..15512) |
| S | 15513 | ACK | 7031 | 513..1024 (15513..16024) |
| C | 7031 | ACK | 16025 | — |
| S | 16025 | ACK | 7031 | 1025..1476 (16025..16476) |
| C | 7031 | ACK | 16477 | — |
| S | 16477 | FIN, ACK | 7031 | — |
| C | 7031 | FIN, ACK | 16478 | — |
| S | 16478 | ACK | 7032 | — |

## 4. Interpretar ACKs duplicados (ejercicio 5)

| Caso | Conclusión |
|---|---|
| ACK 15873 + 3 duplicados | Segmentos **1–31** recibidos. El **32** (bytes 15873..16384) **se perdió**. De los posteriores, solo se sabe que **3 llegaron**, pero no cuáles |
| Tras reenviar el 32 llega **ACK 18433** (36·512) | Segmentos **32–36** recibidos (el 33–36 habían llegado). Del **37** no hay ACK: **se asume perdido**. De los posteriores al 37 no hay información |

## 5. Escenarios de apertura (ejercicios 6 y 7)

**Ejercicio 7** (no hay servidor en B):

| Origen | Nº sec. | Flags | Nº ACK | Datos |
|---|---|---|---|---|
| A | 51 | SYN | — | — |
| B | (cualquiera) | **RST, ACK** | **52** | — |

**Ejercicio 6** (resuelto por mí siguiendo las diapositivas; la hoja no trae solución):

| Escenario | Segmentos |
|---|---|
| a) SYN (seq 34) a un puerto **sin servidor** | B responde **RST, ACK 35** → A recibe error, **conexión no establecida** |
| b) SYN (seq 34) con servidor, y llega una **retransmisión** del SYN antes de completar | B responde **SYN, ACK 35** al primer SYN; el SYN duplicado **no crea una segunda conexión**: B reenvía/ignora y la conexión se completa con **un único ACK** de A |
| c) B envía SYN (seq 75) a A y B recibe SYN (seq 34) de A | Son **dos aperturas en sentidos opuestos**: A responde **SYN, ACK 76** a B, y B responde **SYN, ACK 35** a A; cada una se completa con su ACK (**apertura simultánea** si fueran los mismos puertos) |
| d) A se reinicia tras enviar el SYN | A recibe un **SYN, ACK** de una conexión que no conoce → responde **RST** y B **rechaza/aborta** la conexión |

---

# 📖 Mini-glosario

| Término | Significado |
|---|---|
| **Puerto** | Número de 16 bits que identifica un proceso en un host |
| **Socket TCP** | Se identifica con 4 valores: IP/puerto local y remoto |
| **UDP** | Transporte sin conexión, no fiable, cabecera de 8 bytes |
| **Checksum** | Suma de comprobación en complemento a 1 (detecta errores) |
| **ARQ** | *Automatic Repeat reQuest*: ACK + temporizador + retransmisión |
| **RTO** | *Retransmission TimeOut* (temporizador de retransmisión) |
| **ACK acumulativo** | Confirma todo hasta el byte anterior al indicado |
| **Piggybacking** | ACK incluido en un segmento de datos del otro sentido |
| **Ventana deslizante** | Hasta N paquetes enviados sin esperar ACK |
| **Go-Back-N / Selective Repeat** | Rechazar / aceptar los paquetes fuera de orden |
| **MSS** | *Maximum Segment Size*: máximo de datos por segmento |
| **rwnd / win** | Ventana anunciada por el receptor (control de flujo) |
| **cwnd** | Ventana de congestión (límite del emisor) |
| **ssthresh** | Umbral entre slow start y congestion avoidance |
| **Slow start** | Crecimiento exponencial de cwnd |
| **Congestion avoidance** | Crecimiento lineal de cwnd |
| **Retransmisión rápida** | Reenvío tras 3 ACK duplicados, sin esperar al timer |
| **Algoritmo de Karn** | No medir RTT de segmentos retransmitidos; duplicar el RTO |
| **SYN / FIN / RST** | Flags: abrir / cerrar / abortar la conexión |
| **SACK** | Reconocimiento selectivo de bloques fuera de orden |
| **Escala de ventana** | Opción que multiplica la ventana por 2^k (k ≤ 14) |
| **Timestamp** | Opción para medir el RTT con precisión |

---

# ❓ Preguntas típicas de repaso

1. ¿Qué es un puerto y cómo se clasifican? ¿Por qué hace falta además de la IP?
2. ¿Cómo se identifica un socket UDP y una conexión TCP? ¿Cómo atiende un servidor a muchos clientes por el mismo puerto?
3. Estructura de la cabecera UDP. ¿Cómo se calcula y se verifica el checksum?
4. ¿Qué elementos necesita un protocolo ARQ? ¿Para qué sirven los números de secuencia?
5. Compara parada y espera con ventana deslizante. ¿Qué ventana hace falta para utilización del 100 %?
6. Go-Back-N frente a repetición selectiva: ventana de recepción y comportamiento.
7. Campos del segmento TCP y significado de los flags. ¿Cómo se relacionan secuencia y ACK?
8. ¿Qué son los ACK retardados, los ACK duplicados y la retransmisión rápida?
9. ¿Cómo se estima el RTO? ¿Qué dice el algoritmo de Karn?
10. Dibuja el establecimiento (3 fases) y el cierre (3 o 4 fases) de una conexión TCP con números de secuencia.
11. ¿Cuándo se usa RST?
12. Opciones TCP: MSS, escala de ventana, SACK y Timestamp. ¿Por qué hace falta la escala de ventana en redes rápidas?
13. ¿Qué es cwnd y cómo se relaciona con rwnd? Explica slow start y congestion avoidance.
14. ¿Qué hace TCP ante un timeout y ante 3 ACK duplicados (umbral y cwnd)?
15. ¿Por qué el tráfico UDP multimedia y las conexiones TCP en paralelo plantean problemas de equidad?