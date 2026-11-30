# 🔐 Tema 4: Seguridad en las redes

> Apuntes basados en Kurose & Ross (cap. 1 punto 1.6 y cap. 8 puntos 8.1, 8.2, 8.3 y 8.5) y en las diapositivas del tema.

## 🗺️ Mapa del tema

| Bloque | Contenido |
|---|---|
| **1** | Qué es la seguridad en redes · Alice, Bob y Trudy · Tipos de ataques |
| **2** | Principios de criptografía · Clave simétrica (DES, 3DES, AES) · Clave pública (RSA) · Perfect Forward Secrecy |
| **3** | Integridad de los mensajes · Hash · MAC / HMAC · Firmas digitales · Certificados y CAs |
| **4** | Conexiones TCP seguras: **TLS 1.3** |

---

# 📘 1. ¿Qué es la seguridad en las redes?

## 1.1 Las cuatro propiedades que se buscan

```
   ┌───────────────────┬──────────────────────────────────────────────────────────┐
   │ CONFIDENCIALIDAD  │ Solo el emisor y el receptor "entienden" el contenido    │
   │                   │ → el emisor CIFRA, el receptor DESCIFRA                  │
   ├───────────────────┼──────────────────────────────────────────────────────────┤
   │ AUTENTICACIÓN     │ Emisor y receptor confirman la IDENTIDAD del otro        │
   │                   │ → técnicas criptográficas                                │
   ├───────────────────┼──────────────────────────────────────────────────────────┤
   │ INTEGRIDAD        │ El mensaje NO ha sido alterado (en tránsito o después)   │
   │                   │ → técnicas adicionales al control de errores de los      │
   │                   │   niveles de transporte y enlace                         │
   ├───────────────────┼──────────────────────────────────────────────────────────┤
   │ ACCESO Y          │ Los servicios deben estar accesibles para los usuarios   │
   │ DISPONIBILIDAD    │ → control de acceso, autenticación, cortafuegos...       │
   └───────────────────┴──────────────────────────────────────────────────────────┘
```

## 1.2 Amigos y enemigos: Alice, Bob y Trudy

```
                  ┌───────────────── canal ──────────────────┐
   ┌───────┐      │   mensajes de datos y de control         │      ┌───────┐
   │ ALICE │──────┴──────────────────────────────────────────┴─────▶│  BOB  │
   │emisor │                         ▲  │                           │receptor│
   │ seguro│                         │  ▼                           │ seguro │
   └───────┘                       ┌───────┐                        └───────┘
                                   │ TRUDY │  intruso: puede interceptar,
                                   └───────┘  eliminar o añadir mensajes
```

**¿Quiénes pueden ser Bob y Alice?** Navegador/servidor web en una compra online, cliente/servidor de banca online, servidores DNS, **routers** que intercambian tablas de encaminamiento...

## 1.3 Tipos de intrusos y ataques

| Intruso | Qué puede hacer |
|---|---|
| **Pasivo** | **Escuchar** y recoger información que circula por la red (contraseñas, tarjetas de crédito...) |
| **Activo** | **Eliminar** mensajes y/o **añadir** otros nuevos |

| Ataque | Descripción |
|---|---|
| **Eavesdropping** (fisgoneo) | Interceptar mensajes |
| **Inserción activa** | Insertar mensajes en una conexión |
| **Suplantación (*spoofing*)** | Falsificar la **dirección origen** del paquete (o cualquier otro campo) |
| **Hijacking** | "Tomar" la conexión actual eliminando al emisor o al receptor y poniéndose en su lugar |
| **Denegación de servicio (DoS)** | Impedir que otros usen el servicio (p. ej. por **sobrecarga de recursos**) |

---

# 📗 2. Principios de la criptografía

**Criptografía:** ciencia y arte de modificar los datos para que **solo puedan ser conocidos por el emisor y el receptor deseado**. Los datos modificados son el **texto cifrado** y los originales el **texto claro (o plano)**.

## 2.1 El lenguaje de la criptografía

```
          clave de cifrado                              clave de descifrado
              K_A                                            K_B
               │                                              │
               ▼                                              ▼
   texto ┌───────────┐  texto cifrado  ┌──────────────┐  texto
   plano │ algoritmo │────K_A(m)──────▶│  algoritmo   │──▶ plano
   (m) ─▶│ de cifrado│                 │ de descifrado│   m = K_B(K_A(m))
         └───────────┘                 └──────────────┘
```

- **m:** mensaje en texto plano. **K_A(m):** texto cifrado con la clave K_A.
- Normalmente **el algoritmo es conocido por todos** y **solo las claves son secretas**.

## 2.2 Esquemas de cifrado simples (sustitución)

| Esquema | Idea |
|---|---|
| **Monoalfabético** | Cada letra se sustituye **siempre por la misma otra letra**. La **clave** es el mapeo entre los 26 + 26 símbolos |
| **Cifrado de César** | Caso particular: **desplazamiento cíclico** de K posiciones en el alfabeto. La clave es **K** |
| **Polialfabético** | Se usan **n cifrados monoalfabéticos** M1…Mn según un **patrón cíclico**; cada símbolo nuevo usa el siguiente del patrón. La clave son los n cifrados y el patrón |

```
   MONOALFABÉTICO
   plano :  a b c d e f g h i j k l m n o p q r s t u v w x y z
   cifrado: m n b v c x z a s d f g h j k l p o i u y t r e w q

   "bob. i love you. alice"   →   "nkn. s gktc wky. mgsbc"

   CÉSAR (K = 3):                      POLIALFABÉTICO (patrón K=11, K=3, K=11, K=3...)
   h o l a  →  k r o d                 h o l a  →  s r w d
   (cada letra +3)                     (h+11=s, o+3=r, l+11=w, a+3=d)
```

> El número de claves de un monoalfabético es enorme (26!), pero **se rompe con análisis estadístico** (frecuencia de las letras).

## 2.3 Ataques para romper un esquema de cifrado

| Ataque | Qué tiene Trudy |
|---|---|
| **Solo texto cifrado** | Únicamente texto cifrado que puede analizar. Dos enfoques: **fuerza bruta** (probar todas las claves, distinguiendo el texto plano resultante de basura) o **análisis estadístico** |
| **Texto plano conocido** | Un texto plano que corresponde a un texto cifrado (p. ej. en un monoalfabético, Trudy deduce las parejas a↔l, l↔g...) |
| **Texto plano escogido** | Puede obtener el texto cifrado de un texto plano **que ella elige** |

## 2.4 Tres tipos de criptografía

```
   ┌───────────────────────┬─────────────────────────┬───────────────────────────┐
   │ CLAVE SIMÉTRICA       │ CLAVE PÚBLICA           │ FUNCIONES HASH            │
   │ UNA clave compartida  │ DOS claves (pública y   │ NINGUNA clave             │
   │                       │ privada)                │ "sin secreto": ¿para qué? │
   └───────────────────────┴─────────────────────────┴───────────────────────────┘
```

## 2.5 Criptografía de clave simétrica

```
              K_S (la MISMA clave)         K_S
               │                             │
   texto  ┌─────▼─────┐  texto cifrado  ┌────▼───────┐   texto
   plano  │ algoritmo │──── K_S(m) ────▶│ algoritmo  │──▶ plano
   (m) ──▶│ de cifrado│                 │ descifrado │   m = K_S(K_S(m))
          └───────────┘                 └────────────┘
```

- Alice y Bob **comparten la misma clave K_S** (por ejemplo, conocer el patrón de sustitución).
- ❓ **¿Cómo se ponen de acuerdo en la clave?** → ese es el **problema de la distribución de claves**.

**Dos tipos de cifrados simétricos:**

| Tipo | Funcionamiento |
|---|---|
| **De flujo (*stream*)** | Cifra **un bit cada vez** |
| **De bloque** | Divide el texto en **bloques de igual tamaño** y cifra **cada bloque como una unidad** |

**Estándares (NIST):**

| Estándar | Características | Estado |
|---|---|---|
| **DES** (1993) | Bloques de **64 bits**, clave de **56 bits**, cifrado de bloques con **CBC** | **Retirado en mayo de 2005** |
| **3DES** | Clave de **168 bits** (3 × 56): 1ª cifra, 2ª **descifra** el bloque y 3ª vuelve a **cifrar** | En 2018 el NIST lo declaró **obsoleto** para nuevas aplicaciones; **no permitido tras 2023** |
| **AES** (2001) | Bloques de **128 bits fijos**. Claves de **128, 192 o 256 bits** con **10, 12 o 14 rondas** | **El estándar actual**; AES-256 es el más seguro. Resiste fuerza bruta y criptoanálisis diferencial y lineal |

AES se usa en: **TLS/HTTPS, VPNs, gestores de contraseñas, cifrado de discos (VeraCrypt), seguridad en la nube**.

**Conclusiones sobre la clave simétrica:**

- ✅ Permite conseguir **confidencialidad**, garantizar **integridad** y realizar **autenticación**.
- ❌ **Problema:** distribuir la clave común a emisor y receptor por un canal **inseguro**.
- ✅ **Solución:** criptografía de clave pública.

## 2.6 Criptografía de clave pública

Enfoque radicalmente distinto (**Diffie-Hellman 76, RSA 78**): emisor y receptor **no comparten ninguna clave secreta**.

- La clave de **cifrado es pública** (la conoce todo el mundo).
- La clave de **descifrado es privada** (solo la conoce el receptor).

```
        clave PÚBLICA de Bob  K⁺_B                clave PRIVADA de Bob  K⁻_B
                │                                          │
   texto  ┌─────▼─────┐  texto cifrado  ┌──────────────┐   │       texto
   plano  │ algoritmo │──── K⁺_B(m) ───▶│  algoritmo   │◀──┘──▶   plano
   (m) ──▶│ de cifrado│                 │ de descifrado│        m = K⁻_B( K⁺_B(m) )
          └───────────┘                 └──────────────┘
```

**Requisitos:**

1. Se necesitan K⁺_B( ) y K⁻_B( ) tales que **K⁻_B(K⁺_B(m)) = m**.
2. Dada la clave pública K⁺_B, debe ser **imposible calcular la clave privada** K⁻_B.

**RSA** (Rivest, Shamir y Adelson) cumple estos requisitos.

### Propiedad importante de RSA

> **K⁻_B( K⁺_B(m) ) = m = K⁺_B( K⁻_B(m) )**

El resultado es el **mismo** si se usa primero la clave pública y luego la privada, o al revés.

- Cifrar con la clave **privada** K⁻_B **no sirve para confidencialidad** (cualquiera tiene la pública), pero **permite autenticación y no repudio** → base de las **firmas digitales**.

### ¿Por qué RSA es seguro?

- Conocida la clave pública de Bob **(n, e)**, calcular la privada **d** exige esencialmente **factorizar n** (encontrar sus factores primos **p y q**).
- **Hecho:** factorizar un número grande es **muy difícil**.
- Generación de claves RSA: hay que encontrar **primos grandes p y q** (suposición + pruebas de primalidad).

### Conclusiones de la clave pública

- La **exponenciación es computacionalmente intensiva** → se limita a **pequeños bloques de datos**: **intercambio de claves secretas**, **autenticación de terminales** y **firmas digitales**.
- **AES es al menos 100 veces más rápido que RSA.**
- Esquema habitual: se usa la clave pública para acordar una **clave de sesión K_S** y después **ambos usan criptografía simétrica**.
- **TLS 1.3** usa habitualmente **ECDHE** (proporciona **PFS** y es más eficiente que RSA para intercambiar la clave simétrica).

### Comparación

| | **Simétrica** | **Pública** | **Hash** |
|---|---|---|---|
| Claves | **1** (compartida) | **2** (pública + privada) | **Ninguna** |
| Velocidad | **Rápida** (AES) | Lenta (≥ 100× más lenta) | Rápida |
| Problema | Distribución de la clave | Coste computacional | No sirve para confidencialidad |
| Usos | Cifrar los **datos** | Intercambio de claves, **firmas**, autenticación | **Integridad** |

## 2.7 Perfect Forward Secrecy (PFS)

**Idea:** las claves de sesión son **temporales**; comprometer un certificado **en el futuro no compromete sesiones antiguas**. Propiedad fundamental de **TLS 1.3**, conseguida mediante **ECDHE** (*Elliptic-Curve Diffie-Hellman Ephemeral*).

**Problema sin PFS** (p. ej. intercambio de claves RSA clásico con una **única clave maestra**): quien robe esa clave puede **descifrar retroactivamente todas las sesiones pasadas capturadas**. Es el ataque ***Harvest Now, Decrypt Later*** (capturar ahora, descifrar después).

**Cómo lo soluciona el PFS:**

| Principio | Descripción |
|---|---|
| **Clave privada solo para autenticar** | La clave privada principal del servidor solo se usa para **probar su identidad**, **nunca para cifrar datos directamente** |
| **Claves efímeras de un solo uso** | En cada conexión, cliente y servidor **negocian una clave de sesión temporal** (ECDHE) |
| **Destrucción inmediata** | La clave vive **solo en la memoria RAM** mientras dura la sesión; al cerrar, ambos la **destruyen** |
| **Aislamiento total** | Cada sesión tiene **su propia clave independiente**: aunque se robe el certificado maestro, el tráfico pasado sigue siendo **matemáticamente indescifrable** |

---

# 📙 3. Integridad de los mensajes

**Integridad:** el receptor puede **detectar** si el mensaje enviado se alteró durante el tránsito. Cifrar todo el mensaje sería **costoso** (cómputo y almacenamiento).

> **Solución eficiente:** cifrar un **bloque pequeño de bits** obtenido del documento (el **resumen** del mensaje), mediante una **función hash**.

## 3.1 Función hash

```
     mensaje largo  ┌──────────┐    cadena de tamaño FIJO
   ───────m────────▶│  H( )    │──────────  H(m)     ("firma" o resumen del mensaje)
                    └──────────┘
```

**Propiedades deseables:**

| Propiedad | Significado |
|---|---|
| **Fácil de calcular** | Computacionalmente barata |
| **Irreversibilidad** | No se puede obtener **m** a partir de **H(m)** |
| **Resistencia a colisiones** | Es computacionalmente difícil encontrar **m ≠ m'** con **H(m) = H(m')** |
| **Salida aleatoria** | Debe parecer una salida aleatoria |

- Idea similar al **checksum o al CRC**, pero con seguridad criptográfica.
- **Ejemplos:** **SHA-2** (224, 256, 384, 512 bits) y **SHA-3**.

## 3.2 Código de autenticación (MAC / HMAC)

- Se basa en un **secreto compartido s** (→ problema de distribución de la clave).
- Se genera un **MAC** (*Message Authentication Code*) que se **añade al mensaje**; el receptor lo **evalúa**.
- **HMAC** (*Hash-based MAC*): el emisor calcula el **hash (SHA-2 o SHA-3) del mensaje junto con la clave**, y lo añade al mensaje.
- Lo usan **OSPF** (difusión de tablas de encaminamiento), **IPsec** y **TLS**.

```
   EMISOR                                                  RECEPTOR
                  mensaje m                                  m
   m ───┬────────────────────────▶ ┌─────────┐ ─────▶ m ───┐
        │                          │ envía   │              ▼
        ▼   (s = secreto           │ m + MAC │        ┌─────────┐   ┌──────────┐
   ┌─────────┐   compartido)       └─────────┘        │ H( m+s )│──▶│ compara  │──▶ ¿igual?
   │ H( m+s )│──── MAC ───────────────────────────────▶└─────────┘   └──────────┘
   └─────────┘                                         (s NO se envía por la red)
```

- **Autentica al emisor** y **verifica la integridad** **sin ningún cifrado**.
- El valor secreto **no se envía**. También se llama "**hash con clave**".

## 3.3 Autenticación del punto final y ataque de reproducción

Si Alice y Bob comparten un secreto, ¿basta el MAC para autenticar al punto final?

- Sabemos que **Alice creó el mensaje**… pero **¿lo envió ella?** ¿**una vez o varias**? → **ataque de reproducción (*playback / replay*)**.

```
   ATAQUE DE REPRODUCCIÓN                       DEFENSA: número distintivo R (nonce)

   Alice ──[ "Transferir 1M de Bill                Bob ──── R ────▶ Alice  ("Soy Alice")
            a Trudy" + MAC ]──▶ Bob               Alice ──[ msg + MAC = f(msg, s, R) ]──▶ Bob

   Trudy lo CAPTURA y lo REENVÍA otra vez          R cambia cada vez → un mensaje
   → Bob lo acepta de nuevo (MAC válido)           capturado ya NO sirve en otra sesión
```

El MAC se genera como **hash del mensaje, la clave secreta y R**.

## 3.4 Firmas digitales

Técnica criptográfica análoga a las **firmas manuscritas**. Bob **firma digitalmente** el documento, estableciendo que es su **propietario/creador**. Objetivo similar al del MAC, pero con **criptografía de clave pública**.

**Verificable y no falsificable:** el receptor (Alice) puede **probar ante todos** que **solo Bob** (y nadie más, ni siquiera Alice) pudo firmar el documento.

**Firma simple:** Bob firma **m** cifrándolo con su **clave privada** → **K⁻_B(m)**.

**Firma eficiente (con hash):** se firma **H(m)** en vez de todo el mensaje.

```
   BOB envía el mensaje firmado                  ALICE verifica la firma

   m ──▶ [ H ] ──▶ H(m) ──▶ [ cifrar con ──▶ K⁻_B(H(m))        m ──▶ [ H ] ──▶ H(m) ─┐
   │                         clave PRIVADA                                              ├─ ¿IGUAL?
   │                         de Bob K⁻_B ]   (firma digital)    firma ─▶ [ descifrar con ─▶ H(m)┘
   └──────────── m + firma ─────────────────────────────────▶    clave PÚBLICA de Bob K⁺_B ]
```

**Qué comprueba Alice** (si K⁺_B(K⁻_B(m)) = m):

- ✅ **Bob firmó m** (quien haya firmado usó la clave privada de Bob).
- ✅ **Nadie más** lo hizo.
- ✅ Bob firmó **m y no m'** (integridad).
- ✅ **No repudio:** Alice puede presentar **m** y la firma **K⁻_B(m)** ante un tribunal para probar que Bob firmó **m**.

❓ **¿Cómo estar seguro de que la clave pública pertenece realmente a Bob?** → **Autoridades de certificación.**

## 3.5 Autoridades de certificación (CA) y certificados

**CA:** entrega una **clave pública a una entidad concreta E** (persona, router...).

1. E **registra su clave pública** en la CA y aporta una **prueba de identidad**.
2. La CA crea un **certificado** que une **la identidad de E con su clave pública**.
3. El certificado contiene la clave pública de E y está **firmado digitalmente por la CA** ("esto es la clave pública de E").

```
   REGISTRO                                           USO
   clave pública de Bob K⁺_B ─┐                       Alice quiere la clave pública de Bob:
   identidad de Bob ──────────┼─▶ [ CA ] ──▶            1) obtiene el certificado de Bob (de Bob o de otro)
                              │   firma con K⁻_CA        2) aplica la clave pública de la CA (K⁺_CA)
                              ▼                             al certificado
                     CERTIFICADO de Bob                  3) obtiene K⁺_B de Bob, de forma fiable
                   (K⁺_B + firma de la CA)
```

**Resumen de certificados:**

- Estándar principal: **X.509 v3 (RFC 5280)**.
- Contienen: **nombre del emisor**, **nombre de la entidad** (dirección, nombre de dominio...), **clave pública de la entidad** y **firma digital** (hecha con la clave privada del emisor).
- **PKI** (*Public Key Infrastructure*): certificados + autoridades de certificación. Suele considerarse **compleja**.

---

# 📕 4. Conexiones TCP seguras: TLS

## 4.1 Qué es TLS

- **TLS** (*Transport Layer Security*), **TLS 1.3 (RFC 8446)**. Protocolo de seguridad **ampliamente desplegado**: soportado por casi todos los navegadores y servidores web (**HTTPS**, SMTPS, IMAPS, VPNs...).
- Proporciona **confidencialidad, integridad y autenticación**.
- **Objetivos originales:** transacciones de comercio en la Web, cifrado (sobre todo de números de tarjeta de crédito), **autenticación de servidores web**, autenticación **opcional** del cliente.
- Disponible para **todas las aplicaciones TCP** (y **UDP** mediante **DTLS**). Ofrece una **interfaz de socket segura**.

| Versión | RFC | Fecha | Estado |
|---|---|---|---|
| **TLS 1.3** | RFC 8446 | Ago 2018 | **Último estándar. Recomendada** para todas las aplicaciones |
| TLS 1.2 | RFC 5246 | Ago 2008 | Compatible, pero se aconseja migrar a 1.3 |
| TLS 1.1 | RFC 4346 | Abr 2006 | **Obsoleta** (soporte eliminado por la mayoría de navegadores) |
| TLS 1.0 | RFC 2246 | Ene 1999 | **Obsoleta** |
| SSL 3.0 | RFC 6101 | Mar 2011 | **Totalmente obsoleta. Insegura** |

## 4.2 TLS y la pila TCP/IP

```
   APLICACIÓN NORMAL              APLICACIÓN CON TLS

   ┌─────────────┐                ┌─────────────┐
   │ Aplicación  │                │ Aplicación  │
   ├─────────────┤                ├─────────────┤
   │   Socket    │                │ Socket TLS  │   ← TLS ofrece la API a las aplicaciones
   ├─────────────┤                │ ┌─────────┐ │
   │ Transporte  │                │ │Capa TLS │ │   ← TLS va ENCIMA de TCP
   │   (TCP)     │                │ └─────────┘ │
   └─────────────┘                ├─────────────┤
                                  │   Socket    │
                                  ├─────────────┤
                                  │ Transporte  │
                                  └─────────────┘
```

- Hay **librerías/clases TLS** fácilmente disponibles (C, Java).
- Se definen **puertos estándar distintos**: **HTTP 80 → HTTPS 443**, **IMAP 143 → IMAPS 993**.

## 4.3 Servicios que proporciona TLS

| Servicio | Mecanismo |
|---|---|
| **Confidencialidad** | **Cifrado simétrico** (p. ej. **AES**) de todo el tráfico. Los datos viajan como **texto cifrado** (*ciphertext*), ilegible sin la clave de sesión |
| **Autenticación del servidor** | **Certificados X.509**, validados por **CAs** (prueba la identidad del servidor al cliente) |
| **Integridad de datos** | Cifrado **autenticado con datos asociados (AEAD)**: **AES-GCM** o **ChaCha20-Poly1305**, en **cada registro**. Detecta cualquier modificación y cifra el mensaje en una sola operación |
| **Autenticación del cliente** *(opcional)* | El cliente presenta **un certificado** al servidor |

## 4.4 El handshake de TLS 1.3 (1 RTT)

### Fase 1: negociación y establecimiento

| Emisor | Mensaje | Contenido |
|---|---|---|
| **Cliente** | **ClientHello** | Versión TLS (1.3), lista de algoritmos **AEAD** admitidos, **número aleatorio (A)** y **parámetros públicos efímeros** de intercambio de claves (**Key Share**, p. ej. ECDHE) |
| **Servidor** | **ServerHello** | Versión y algoritmo **seleccionados**, **número aleatorio (B)** y su **clave pública efímera** (Key Share) |

→ **Resultado:** ambas partes ya pueden calcular el **secreto compartido (PFS)** y **cifrar el resto del handshake**.

### Fase 1 (cont.): autenticación y derivación de claves

- **Autenticación del servidor:** el servidor envía su **certificado X.509** (ya **cifrado**, para proteger la privacidad) y **firma el handshake (CertificateVerify)**. El cliente **verifica el certificado** contra su lista de **CA de confianza**.
- **Secreto maestro:** se usa el intercambio efímero (**ECDHE**) junto con los números aleatorios **A y B** → garantiza **Perfect Forward Secrecy**.

### Fase 1 (final): *Finished*

- Cliente y servidor se envían el mensaje **Finished** (cifrado) para confirmar que la negociación es válida y que el canal seguro está activo.
- Su contenido es un **HMAC calculado sobre toda la secuencia de mensajes del handshake**.
- **¿Qué verifica?** Que **ningún atacante modificó de forma sigilosa** ningún parámetro negociado (versión, algoritmos o números aleatorios). Protege contra **manipulación y degradación (*downgrade*)** de la lista de algoritmos inicial.

### Fase 2: derivación de claves

- A partir del **secreto compartido efímero (ECDHE)** se derivan, con la función **HKDF**, **claves independientes para cada sentido**:
  - **K_client:** clave AEAD para los datos de **cliente → servidor**.
  - **K_server:** clave AEAD para los datos de **servidor → cliente**.
- Como se usan algoritmos **AEAD**, **una misma clave por sentido** da **confidencialidad e integridad a la vez**, **sin necesidad de claves MAC separadas**.

### Fase 3: tránsito de datos

La conexión es **segura y autenticada**. Los datos de aplicación (p. ej. la página web) se transmiten con el **cifrado simétrico de alto rendimiento** acordado (**AES-256-GCM** o **ChaCha20-Poly1305**).

## 4.5 Resumen visual de TLS 1.3

```
        ALICE (Cliente)                                     BOB (Servidor)
             │                                                   │
             │── TCP SYN / SYN-ACK / ACK (establecimiento TCP) ─▶│
             │                                                   │
             │── ClientHello + KeyShare (ECDHE) ────────────────▶│  ┐
             │◀─ ServerHello + KeyShare (ECDHE) ─────────────────│  │ HANDSHAKE
             │◀─ {Certificate} {CertificateVerify} {Finished} ───│  │ (1 RTT)
             │   (ya CIFRADO con las claves derivadas)          │  │
             │── {Finished} ────────────────────────────────────▶│  ┘
             │                                                   │
             │══ Datos de aplicación cifrados (AEAD) ═══════════▶│  ┐ TRÁNSITO
             │◀═ Datos de aplicación cifrados (AEAD) ════════════│  ┘ DE DATOS
             │                                                   │
             │── {Alert: close_notify} ─────────────────────────▶│  ┐ CIERRE
             │◀─ {Alert: close_notify} ──────────────────────────│  ┘
             │── cierre de la conexión TCP ─────────────────────▶│
        { } = mensaje cifrado
```

**Resumen del handshake real (en 5 pasos):**

1. El **cliente** envía **ClientHello** (algoritmos soportados, su aleatorio, su clave pública efímera).
2. El **servidor** elige el algoritmo, responde con **ServerHello** (aleatorio + clave efímera) y **activa el cifrado**.
3. El servidor envía **(cifrados)** su **certificado X.509**, la **firma del handshake (CertificateVerify)** y **Finished (HMAC de todo el acuerdo)**.
4. El **cliente verifica** el certificado y la firma, comprueba el HMAC y envía su **Finished**.
5. **Protección contra manipulaciones:** los *Finished* cifrados garantizan que **nadie alteró ni degradó** la lista inicial de algoritmos.

---

# 🧮 Cómo estudiar este tema: preguntas "tipo test" resueltas

| Pregunta | Respuesta |
|---|---|
| ¿Qué propiedad garantiza que nadie ha alterado el mensaje? | **Integridad** (con hash/MAC/firma) |
| ¿Qué propiedad garantiza que solo el destinatario lo lee? | **Confidencialidad** (con cifrado) |
| ¿Qué clave usa Alice para cifrar un mensaje confidencial para Bob? | La **clave pública de Bob** (Bob lo descifra con su clave privada) |
| ¿Qué clave usa Bob para **firmar**? | Su **clave privada** (Alice verifica con la pública de Bob) |
| ¿Qué se firma normalmente: el mensaje o su hash? | El **hash H(m)** (más eficiente) |
| ¿Por qué se combina clave pública y simétrica? | La pública es **≥ 100× más lenta**; se usa solo para acordar la **clave de sesión K_S**, y los datos se cifran con **simétrica (AES)** |
| ¿Qué evita el *nonce* R en un MAC? | El **ataque de reproducción** |
| ¿Quién garantiza que una clave pública es de quien dice ser? | Una **CA** mediante un **certificado X.509** firmado |
| ¿Qué es PFS y qué ataque evita? | Claves de sesión **efímeras** (ECDHE); evita *Harvest Now, Decrypt Later* |
| ¿Qué contiene el mensaje *Finished*? | Un **HMAC de toda la secuencia del handshake** |
| ¿Por qué HTTPS usa el puerto 443? | TLS define **puertos estándar distintos** (HTTP 80 → 443; IMAP 143 → 993) |
| ¿Qué es AEAD? | Cifrado **autenticado**: da confidencialidad **e** integridad a la vez (AES-GCM, ChaCha20-Poly1305) |
| ¿Cuántas claves derivan en TLS 1.3 y para qué? | **Una por sentido** (K_client y K_server), con **HKDF** |

---

# 📖 Mini-glosario

| Término | Significado |
|---|---|
| **Confidencialidad** | Solo emisor y receptor entienden el mensaje |
| **Integridad** | El mensaje no ha sido alterado |
| **Autenticación** | Confirmar la identidad del otro extremo |
| **Texto plano / cifrado** | Mensaje original / mensaje transformado |
| **Clave simétrica** | Una sola clave compartida (AES, DES, 3DES) |
| **Clave pública / privada** | Par de claves: la pública la conoce todo el mundo, la privada solo su dueño (RSA) |
| **RSA** | Algoritmo de clave pública; su seguridad se basa en la dificultad de factorizar n = p·q |
| **AES** | Estándar simétrico actual (bloques de 128 bits; claves 128/192/256) |
| **Hash (SHA-2, SHA-3)** | Resumen de tamaño fijo de un mensaje; irreversible y resistente a colisiones |
| **MAC / HMAC** | Código de autenticación basado en un secreto compartido (+ hash) |
| **Nonce (R)** | Número distintivo que cambia cada vez; evita ataques de reproducción |
| **Firma digital** | Hash del mensaje cifrado con la clave privada del firmante |
| **No repudio** | El firmante no puede negar haber firmado |
| **CA / certificado X.509 / PKI** | Autoridad que firma el vínculo identidad ↔ clave pública / formato del certificado / infraestructura completa |
| **ECDHE** | Intercambio de claves Diffie-Hellman efímero con curvas elípticas |
| **PFS** | *Perfect Forward Secrecy*: comprometer la clave maestra no descifra sesiones pasadas |
| **AEAD** | Cifrado autenticado con datos asociados (AES-GCM, ChaCha20-Poly1305) |
| **HKDF** | Función de derivación de claves de TLS 1.3 |
| **TLS / DTLS** | Seguridad sobre TCP / sobre UDP |
| **Spoofing, hijacking, DoS, eavesdropping** | Suplantación, secuestro de conexión, denegación de servicio, fisgoneo |

---

# ❓ Preguntas típicas de repaso

1. ¿Qué cuatro propiedades persigue la seguridad en redes? Explica cada una.
2. Diferencia entre intruso pasivo y activo. Enumera los ataques típicos.
3. ¿Qué es un cifrado monoalfabético, un cifrado de César y uno polialfabético? ¿Cómo se rompen?
4. Diferencia entre ataque de solo texto cifrado, de texto plano conocido y de texto plano escogido.
5. Compara criptografía simétrica y de clave pública: claves, velocidad, ventajas e inconvenientes.
6. ¿Qué son DES, 3DES y AES? ¿Cuál se usa hoy y por qué?
7. Explica la propiedad K⁻_B(K⁺_B(m)) = m = K⁺_B(K⁻_B(m)) de RSA y para qué se usa cada orden.
8. ¿Por qué RSA es seguro? ¿Por qué no se usa para cifrar todos los datos?
9. ¿Qué es Perfect Forward Secrecy y qué problema resuelve (*Harvest Now, Decrypt Later*)?
10. Propiedades de una función hash. ¿Para qué se usa en integridad?
11. ¿Cómo funciona un HMAC? ¿Qué ataque no evita por sí solo y cómo se soluciona?
12. Explica cómo firma Bob un mensaje con hash y cómo verifica Alice la firma. ¿Qué es el no repudio?
13. ¿Qué es una CA y qué contiene un certificado X.509?
14. ¿Qué servicios ofrece TLS y en qué lugar de la pila TCP/IP se sitúa?
15. Describe el handshake de TLS 1.3 (ClientHello, ServerHello, Certificate, CertificateVerify, Finished) y la derivación de claves.
16. ¿Qué verifica el mensaje *Finished* y qué ataque evita?