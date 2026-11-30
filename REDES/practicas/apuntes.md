# 1. MODELO DE CAPAS Y LA ESTRUCTURA DE LA API DE SOCKETS

Cuando escribes programa en red en C, estás construyendo una aplicación que necesita hablar con la Capa de Transporte (TCP o UDP).
<br>

La Socket API es la interfaz (el "puente") que te proporciona el sistema operativo para hacerlo.

## ¿Qué es un Socket?
Es un <mark><u>identificador</u></mark> o extremo de comunicación representado por una combinación única de:
- ***Dirección IP*** (a qué máquina nos conectamos)
- ***Puerto*** (a qué aplicación o proceso dentro de esa máquina)
- ***Protocolo*** (TCP para conexiones fiables orientadas a conexión, o UDP para datagramas rápidos sin conexión).

<br>

## El ciclo de vida de un Socket TCP (Servidor vs. Cliente)

- El Servidor (El que espera):
    1. `socket()`: Crea el socket (abre el "canal").
    1. `blind()`: asocia el socket a un <mark><u>puerto</u></mark> y una <mark><u>IP local</u></mark> (ej. el puerto 8080).
    1. `listen()`: Pone el socket a la <mark><u>escucha de posibles clientes</u></mark>.
    1. `accept()`: Bloquea el programa hasta que un cliente se conecta.  <mark><u>Devuelve un nuevo socket exclusivo para hablar con ese cliente</u></mark>.
    1. `read()` / `recv()` y `write()` / `send()`: Intercambian datos.
    1. `close()`: Cierra la conexión.

<br>

- El cliente (El que llama):
    1. `socket()`: Crea su propio socket.
    1. `connect()`: Se conecta directamente a la IP y puerto del servidor.
    1. `read()` / `recv()` y `write()` / `send()`: Envían y reciben datos.
    1. `close()`: Cierra la conexión.

> [!NOTE]
> **UDP no requiere conexión previa**
>
> - **Servidor:** `socket()` → `bind()` → `recvfrom()` / `sendto()`
> - **Cliente:** `sendto()` / `recvfrom()` directamente, sin `connect()` ni `listen()`
    
# ENDIANNESS (Orden de los Bytes)

## ¿Qué problema hay?
Imagina que guardas un número de 16 bits (dos bytes), por ejemplo, el puerto `5000` (que en hexadecimal es `1388`).

- Los ordenadores actuales (Intel, AMD, tu propio PC) suelen guardar los bytes al revés (<mark><u>Little-Endian</u></mark>): 
    1. el byte menos significativo (`88`)
    2. el más significativo (`13`)

## Funciones de conversión
traducir entre el formato de tu máquina (host) y el de la red (network):

- `htons()` (Host → Network Short): <br>
<mark><u>número corto (de 16 bits, como los puertos) del orden de tu PC</u></mark> → <mark><u>orden de la red</u></mark>.

- `htonl()` (Host → Network Long):  <br>
<mark><u>número largo (de 32 bits, como las IPs) del orden de tu PC</u></mark> → <mark><u>orden de la red</u></mark>.

- `ntohs()` (Network → Host Short):  <br>
<mark><u>un puerto recibido de la red</u></mark> → formato que entiene tu PC</u></mark>.

- `ntohl()` (Network → Host Long): <br>
<mark><u>una IP recibida de la red</u></mark> → <mark><u>formato de tu PC</u></mark>.

