# 🌐 Guía de Direccionamiento IPv6
### Recurso Pedagógico — Redes de Computadoras

> **¿Cómo usar esta guía?**
> Leé cada sección sin saltarte las analogías. IPv6 puede parecer intimidante al principio por sus largas direcciones, pero tiene una lógica interna muy clara. Al final de cada bloque encontrarás un **"Momento de chequeo"** para que verifiques tu comprensión antes de avanzar.

---

## 1. ¿Por qué IPv6? El agotamiento que cambió todo 📉

IPv4 nació en una época en que nadie imaginaba cuántos dispositivos habría conectados a Internet. Su espacio de direcciones —teóricamente **4.300 millones de direcciones**— parecía más que suficiente. Hoy, con miles de millones de smartphones, tablets, cámaras, sensores y electrodomésticos conectados, ese número quedó completamente corto.

### Los problemas concretos de IPv4

- **Agotamiento de direcciones**: Los cinco Registros Regionales de Internet (RIRs) agotaron sus bloques de IPv4 entre 2015 y 2020.
- **NAT como parche**: Para estirar las direcciones disponibles, se inventó el NAT (Network Address Translation), que permite que muchos dispositivos compartan una sola IP pública. Funciona, pero trae complicaciones: rompe la comunicación de extremo a extremo y complica ciertas aplicaciones.
- **La Internet de las Cosas (IoT)**: Cada sensor, cada bombillo inteligente, cada vehículo conectado necesita una dirección. IPv4 simplemente no alcanza.

### La solución: IPv6

IPv6 usa direcciones de **128 bits**, lo que entrega un espacio de **340 decillones de direcciones** (`3.4 × 10^38`). Para ponerlo en perspectiva: hay suficientes direcciones IPv6 para asignar miles de millones a cada grano de arena del planeta.

Además, IPv6 no solo es "más grande" — incluye mejoras como **ICMPv6**, que integra funciones que antes requerían protocolos separados.

> 💡 **Analogía:** IPv4 es como un edificio de apartamentos que se quedó sin números de puerta. IPv6 es reconstruir la ciudad entera con un sistema de numeración que nunca se agotará.

---

## 2. Convivencia entre IPv4 e IPv6 — La Transición 🔄

IPv4 e IPv6 no van a coexistir para siempre, pero la transición es gradual. Existen tres técnicas principales para manejar este período:

### Técnica #1: Dual-Stack (Pila Doble)

El dispositivo habla **ambos idiomas** al mismo tiempo. Tiene una dirección IPv4 Y una dirección IPv6, y usa la que corresponda según con quién se esté comunicando.

> 🎯 Es como una persona bilingüe que habla español con unos y inglés con otros, según el interlocutor.

### Técnica #2: Tunneling (Tunelización)

Cuando un paquete IPv6 necesita cruzar una red que solo entiende IPv4, se **encapsula** dentro de un paquete IPv4. Es como meter una carta en un sobre diferente para que pueda ser entregada por otro sistema postal.

> 📦 El paquete IPv6 viaja "escondido" dentro del IPv4 hasta llegar a un punto donde puede salir de su envoltura.

### Técnica #3: Translation (NAT64)

NAT64 traduce paquetes entre IPv6 e IPv4 de forma transparente. Un dispositivo que solo habla IPv6 puede comunicarse con uno que solo habla IPv4, y viceversa.

> 🗣️ Es como tener un intérprete en una reunión donde la mitad habla un idioma y la otra mitad habla otro.

---

## 3. El Sistema Hexadecimal — El Lenguaje de IPv6 🔢

Antes de leer una dirección IPv6, hay que entender el sistema en que está escrita: **hexadecimal**.

### ¿Qué es hexadecimal?

Es un sistema de numeración en **base 16**. Usa los dígitos del `0` al `9` y las letras `A` a `F`:

| Decimal | Hexadecimal | Decimal | Hexadecimal |
|---|---|---|---|
| 0 | 0 | 8 | 8 |
| 1 | 1 | 9 | 9 |
| 2 | 2 | 10 | A |
| 3 | 3 | 11 | B |
| 4 | 4 | 12 | C |
| 5 | 5 | 13 | D |
| 6 | 6 | 14 | E |
| 7 | 7 | 15 | F |

### ¿Por qué hexadecimal?

Porque **4 bits** se pueden representar con **un solo carácter hexadecimal**. Una dirección IPv6 de 128 bits necesita solo 32 caracteres hexadecimales, en lugar de 128 unos y ceros. Mucho más manejable.

---

## 4. Estructura de una Dirección IPv6 — Anatomía completa 🔬

Una dirección IPv6 completa luce así:

```
2001:0DB8:0000:1111:0000:0000:0000:0200
```

### Sus características:

- **128 bits de largo**
- Escrita en **32 dígitos hexadecimales**
- Dividida en **8 bloques de 16 bits** (4 hex cada uno), separados por `:` (dos puntos)
- Cada bloque se llama **hextet**
- Puede escribirse en mayúsculas o minúsculas (indistinto)

> 💡 Memorizá la palabra **hextet**: 8 hextets × 16 bits = 128 bits. ¡Esa es la dirección IPv6 completa!

---

## 5. Las Dos Reglas de Compresión — Escribir IPv6 sin volverse loco ✂️

Las direcciones IPv6 son largas. Para hacerlas más manejables existen **dos reglas de compresión**. Son fundamentales y debes dominarlas.

### Regla 1: Omitir los ceros a la izquierda

Dentro de cada hextet, los ceros que van **al inicio** pueden eliminarse:

| Forma completa | Forma comprimida |
|---|---|
| `01AB` | `1AB` |
| `09F0` | `9F0` |
| `0A00` | `A00` |
| `00AB` | `AB` |
| `0000` | `0` |

> ⚠️ Solo se omiten ceros a la **izquierda** de cada hextet. `0A00` → `A00` ✔️ (no `A`).

### Regla 2: Reemplazar hextets consecutivos de ceros con `::`

Si hay uno o más hextets **consecutivos** que son completamente `0000`, se pueden reemplazar con `::` (doble dos puntos).

**Ejemplo:**

```
Completa:    2001:0DB8:0000:0000:0000:0000:0000:0200
Regla 1:     2001:DB8:0:0:0:0:0:200
Regla 2:     2001:DB8::200
```

### ⚠️ La regla crítica: `::` solo puede usarse UNA VEZ

Si se usa dos veces, la dirección se vuelve **ambigua** porque no se sabe cuántos grupos de ceros reemplaza cada `::`.

```
❌ INCORRECTO: 2001:0DB8::ABCD::1234
✔️ CORRECTO:   2001:DB8::ABCD:0:1234  (o la variante que corresponda)
```

> 🧠 **Truco para expandir una dirección comprimida:** Contá cuántos hextets hay visibles, restalo de 8, y la diferencia son los hextets de ceros que reemplaza el `::`.

### ✅ Momento de chequeo

¿Podés comprimir esta dirección?
`FE80:0000:0000:0000:0123:4567:89AB:CDEF`

*(Respuesta: `FE80::123:4567:89AB:CDEF`)*

---

## 6. Tipos de Direcciones IPv6 — El Triángulo sin Broadcast 🔺

IPv6 tiene **tres tipos** de direcciones. Nota algo importante: **no existe el broadcast** en IPv6. Fue eliminado deliberadamente para hacer el protocolo más eficiente.

| Tipo | Descripción | Equivalente IPv4 |
|---|---|---|
| **Unicast** | Un emisor → un receptor específico | Dirección IP normal |
| **Multicast** | Un emisor → un grupo de receptores | Broadcast (parcialmente) |
| **Anycast** | Un emisor → el receptor más cercano del grupo | Sin equivalente directo |

---

## 7. Direcciones Unicast — El Tipo más Importante 🎯

Las direcciones Unicast identifican **una sola interfaz** en un dispositivo. Un paquete enviado a una unicast lo recibe únicamente ese dispositivo. Existen varios subtipos:

### 7.1 Global Unicast — La IP pública de IPv6

- Globalmente única y **ruteable en Internet**
- Equivale a las direcciones IPv4 públicas
- ICANN asigna bloques a los 5 RIRs (en Latinoamérica: **LACNIC**)
- Actualmente se asignan dentro del rango `2000::/3` (primeros 3 bits = `001`)
- Pueden asignarse estática o dinámicamente

**Estructura de una Global Unicast:**

```
| Prefijo Global (/48) | ID de Subred (16 bits) | ID de Interfaz (64 bits) |
|  Asignado por ISP    |  Lo define la empresa  |  Identifica al host       |
```

Ejemplo con `2001:0DB8:ACAD::/48`:
- Prefijo global: `2001:0DB8:ACAD` (primeros 48 bits, asignado por el ISP)
- ID de Subred: bits 49–64 (la organización los define libremente → hasta 65.536 subredes)
- ID de Interfaz: últimos 64 bits (identifica al dispositivo en la subred)

### 7.2 Link-Local — Comunicación dentro del mismo enlace

- **Obligatoria** en toda interfaz IPv6 habilitada
- Solo funciona dentro del mismo segmento de red (no se rutea más allá)
- Rango: `FE80::/10` (desde `FE80::` hasta `FEBF::`)
- Se genera automáticamente al habilitar IPv6

> 💡 Usada internamente para que los routers se descubran entre sí y para el proceso de autoconfiguración. Pensala como una "IP local de emergencia" que siempre existe.

### 7.3 Loopback — Hablar con uno mismo

- Dirección: `::1` (o `::1/128`)
- Equivale a `127.0.0.1` en IPv4
- No se puede asignar a una interfaz física
- Usada para probar que TCP/IP funciona correctamente en el propio host

### 7.4 No Especificada (Unspecified)

- Dirección: `::` (o `::/128`)
- Representa "ninguna dirección"
- Solo se usa como dirección de **origen** cuando el dispositivo aún no tiene una dirección asignada

### 7.5 Unique Local — La IP privada de IPv6

- Equivale a las direcciones privadas IPv4 (`192.168.x.x`, `10.x.x.x`)
- Rango: `FC00::/7` hasta `FDFF::/7`
- Para uso dentro de una organización, no se rutean en Internet público

---

## 8. Prefijo de Longitud — Adiós a la Máscara de Subred 👋

En IPv6 **no existe la máscara de subred** en formato decimal punteado. En su lugar se usa el **largo de prefijo** con la misma notación que ya conocés de CIDR:

```
2001:DB8:ACAD:1::1/64
```

- El `/64` indica que los primeros 64 bits son la porción de red
- El largo de prefijo puede ir de `/0` hasta `/128`
- El valor **más común y recomendado** es `/64`

> 🎯 Con `/64`, los primeros 64 bits identifican la red y los últimos 64 bits identifican la interfaz (el host). Simple y consistente.

---

## 9. Direcciones Multicast — Grupos sin Broadcast 📢

Las direcciones multicast tienen el prefijo `FFxx::/8`. Un paquete enviado a una dirección multicast es recibido por **todos los dispositivos suscritos a ese grupo**.

### Dos grupos multicast fundamentales:

| Dirección | Nombre | ¿Quién la recibe? |
|---|---|---|
| `FF02::1` | All-nodes multicast | Todos los dispositivos IPv6 del enlace |
| `FF02::2` | All-routers multicast | Solo los routers IPv6 del enlace |

> 💡 `FF02::1` hace el trabajo del broadcast de IPv4: llega a todos, pero solo dentro del enlace local. Los routers se unen a `FF02::2` automáticamente cuando se habilita `ipv6 unicast-routing`.

---

## 10. Mapa Visual — Todo IPv6 de un Vistazo 🗺️

```
DIRECCIÓN IPv6 (128 bits = 8 hextets)
│
├── UNICAST (un destino)
│     ├── Global Unicast (2000::/3) ──── Ruteable en Internet
│     │     ├── Prefijo Global /48  ──── Asignado por ISP
│     │     ├── ID de Subred  /16   ──── Definido por organización
│     │     └── ID de Interfaz /64  ──── Identifica al host
│     │
│     ├── Link-Local (FE80::/10) ──────── Solo dentro del enlace
│     ├── Loopback (::1) ──────────────── Prueba TCP/IP local
│     ├── No especificada (::) ─────────── Sin dirección aún
│     └── Unique Local (FC00::/7) ──────── Red privada interna
│
├── MULTICAST (FFxx::/8)
│     ├── FF02::1 → Todos los nodos
│     └── FF02::2 → Todos los routers
│
└── ANYCAST
      └── Al más cercano del grupo

REGLAS DE COMPRESIÓN:
  Regla 1: Omitir ceros a la izquierda en cada hextet
  Regla 2: :: reemplaza hextets de ceros (solo una vez)

MIGRACIÓN IPv4 → IPv6:
  Dual-Stack  → Ambos protocolos activos
  Tunneling   → IPv6 dentro de IPv4
  NAT64       → Traducción entre protocolos
```

---

## 11. Comparativa rápida: IPv4 vs IPv6 ⚔️

| Característica | IPv4 | IPv6 |
|---|---|---|
| Longitud de dirección | 32 bits | 128 bits |
| Notación | Decimal punteada | Hexadecimal con `:` |
| Espacio total | ~4.300 millones | 340 decillones |
| Broadcast | ✔️ Sí | ❌ No (reemplazado por multicast) |
| Máscara de subred | Decimal punteada | Largo de prefijo (`/n`) |
| Dirección loopback | `127.0.0.1` | `::1` |
| IP privada | `10.x`, `172.16.x`, `192.168.x` | Unique Local `FC00::/7` |
| IP pública | Direcciones públicas globales | Global Unicast `2000::/3` |
| Configuración automática | DHCP externo | SLAAC integrado en el protocolo |

---

> 🚀 **Consejo final del docente:** La parte más difícil de IPv6 para los estudiantes es la compresión y expansión de direcciones. Practicá escribiendo 10 direcciones, comprimiéndolas, y luego expandiéndolas de vuelta. Cuando puedas hacerlo de forma automática, el resto de IPv6 será mucho más fácil de entender.
# 📝 Cuestionario de Direccionamiento IPv6
### Evaluación de Conocimientos — Redes de Computadoras

> **Instrucciones:** Intentá responder cada pregunta sin ver la guía. Las respuestas con su explicación están al final de cada sección. Para las preguntas de compresión/expansión, usá papel y lápiz.

---

## 🟢 Sección 1 — Fundamentos de IPv6 *(Nivel Básico)*

**Pregunta 1.**
¿Cuál fue la principal razón que motivó la creación y adopción de IPv6?

a) IPv4 era demasiado lento para redes modernas  
b) El agotamiento del espacio de direcciones IPv4  
c) IPv4 no soportaba redes inalámbricas  
d) Los routers no podían procesar direcciones IPv4  

---

**Pregunta 2.**
¿Cuántos bits tiene una dirección IPv6?

a) 32 bits  
b) 64 bits  
c) 96 bits  
d) 128 bits  

---

**Pregunta 3.**
¿Qué sistema de numeración se usa para representar las direcciones IPv6?

a) Binario (base 2)  
b) Octal (base 8)  
c) Decimal (base 10)  
d) Hexadecimal (base 16)  

---

**Pregunta 4.**
¿Cómo se llama cada uno de los 8 bloques de 16 bits que componen una dirección IPv6?

a) Octeto  
b) Hextet  
c) Nibble  
d) Segmento  

---

**Pregunta 5.**
¿Cuál de los siguientes tipos de dirección **NO existe** en IPv6?

a) Unicast  
b) Multicast  
c) Anycast  
d) Broadcast  

---

### ✅ Respuestas — Sección 1

| # | Respuesta | Explicación |
|---|---|---|
| 1 | **b)** | Los cinco RIRs agotaron sus bloques de IPv4 entre 2015 y 2020. El crecimiento de Internet y el IoT hicieron inevitable la transición. |
| 2 | **d)** | IPv6 usa 128 bits, frente a los 32 bits de IPv4. Esto permite `2^128` ≈ 340 decillones de direcciones. |
| 3 | **d)** | El hexadecimal (base 16, dígitos 0–9 y A–F) permite representar 4 bits con un solo carácter, haciendo las direcciones de 128 bits más manejables. |
| 4 | **b)** | Cada bloque de 16 bits (4 dígitos hexadecimales) se llama **hextet**. Una dirección IPv6 tiene 8 hextets. |
| 5 | **d)** | IPv6 **no tiene broadcast**. Fue eliminado intencionalmente. Su función es reemplazada por el multicast, que es más eficiente. |

---

## 🟡 Sección 2 — Compresión y Representación *(Nivel Intermedio)*

**Pregunta 6.**
Aplicando la Regla 1 (omisión de ceros a la izquierda), ¿cómo se escribe correctamente el hextet `00AB`?

a) `AB`  
b) `00AB`  
c) `A`  
d) `0AB`  

---

**Pregunta 7.**
¿Cuántas veces puede usarse el símbolo `::` dentro de una misma dirección IPv6?

a) Sin límite  
b) Dos veces  
c) Solo una vez  
d) Depende del largo de la dirección  

---

**Pregunta 8.**
¿Cuál de las siguientes direcciones IPv6 está **incorrectamente** comprimida?

a) `2001:DB8::1`  
b) `FE80::1`  
c) `2001:DB8::ABCD::1234`  
d) `::1`  

---

**Pregunta 9.**
¿Cuál es la forma comprimida correcta de la siguiente dirección?

```
2001:0DB8:0000:0000:0000:0000:0000:0001
```

a) `2001:DB8:0:0:0:0:0:1`  
b) `2001:DB8::1`  
c) `2001:DB8::0001`  
d) `2001:0DB8::1`  

---

**Pregunta 10.**
Una dirección comprimida es `FE80::123:4567:89AB:CDEF`. Al expandirla completamente, ¿cuántos hextets de ceros reemplaza el `::`?

a) 1 hextet  
b) 2 hextets  
c) 3 hextets  
d) 4 hextets  

---

### ✅ Respuestas — Sección 2

**Pregunta 6 → a) `AB`**

La Regla 1 permite omitir todos los ceros a la izquierda dentro de un hextet. `00AB` tiene dos ceros al inicio que se eliminan → `AB`.

---

**Pregunta 7 → c) Solo una vez**

Si `::` aparece más de una vez, la dirección es ambigua porque no hay forma de saber cuántos grupos de ceros reemplaza cada `::`. Por eso está estrictamente prohibido usarlo más de una vez.

---

**Pregunta 8 → c) `2001:DB8::ABCD::1234`**

Esta dirección usa `::` dos veces, lo que la hace **inválida y ambigua**. Las otras opciones son correctas: `::1` es el loopback, `2001:DB8::1` y `FE80::1` son compresiones válidas.

---

**Pregunta 9 → b) `2001:DB8::1`**

Paso a paso:
1. Regla 1: `0DB8` → `DB8`, `0001` → `1`. Los hextets `0000` → `0`
2. Queda: `2001:DB8:0:0:0:0:0:1`
3. Regla 2: Los cinco hextets `0:0:0:0:0` consecutivos → `::`
4. Resultado final: `2001:DB8::1` ✔️

---

**Pregunta 10 → b) 2 hextets**

La dirección tiene 8 hextets en total. Contando los visibles:
`FE80` + `0123` + `4567` + `89AB` + `CDEF` = 5 hextets visibles
`8 - 6 = 2` → el `::` reemplaza **2 hextets** de ceros.

Forma expandida: `FE80:0000:0000:0123:4567:89AB:CDEF`

> ⚠️ Nótese que `FE80` tiene un hextet antes del `::` y cuatro hextets después.

---

## 🔴 Sección 3 — Tipos de Direcciones y Estructura *(Nivel Avanzado)*

**Pregunta 11.**
¿Cuál es el equivalente en IPv6 de las **direcciones IP públicas** de IPv4?

a) Link-Local  
b) Unique Local  
c) Global Unicast  
d) Loopback  

---

**Pregunta 12.**
¿Cuál es el rango de prefijo de las direcciones **Link-Local** en IPv6?

a) `FF00::/8`  
b) `FC00::/7`  
c) `FE80::/10`  
d) `2000::/3`  

---

**Pregunta 13.**
Una dirección Global Unicast tiene tres partes. ¿Cuál es el orden correcto de mayor a menor (de izquierda a derecha)?

a) ID de Interfaz → ID de Subred → Prefijo Global  
b) Prefijo Global → ID de Interfaz → ID de Subred  
c) Prefijo Global → ID de Subred → ID de Interfaz  
d) ID de Subred → Prefijo Global → ID de Interfaz  

---

**Pregunta 14.**
¿Qué dirección IPv6 multicast representa al grupo **"All-Routers"** (todos los routers)?

a) `FF02::1`  
b) `FF02::2`  
c) `FE80::2`  
d) `FF00::1`  

---

**Pregunta 15.**
Una empresa recibe el prefijo global `/48` del ISP: `2001:0DB8:ACAD::/48`.  
¿Cuántos bits tiene disponibles para definir sus propios **IDs de Subred**?

a) 8 bits (256 subredes)  
b) 16 bits (65.536 subredes)  
c) 32 bits  
d) 64 bits  

---

**Pregunta 16.**
¿Cuál es la dirección de **loopback** en IPv6 y cuál es su equivalente en IPv4?

a) `::0` / `0.0.0.0`  
b) `::1` / `127.0.0.1`  
c) `FE80::1` / `169.254.0.1`  
d) `FC00::1` / `192.168.0.1`  

---

**Pregunta 17.**
Un ingeniero activa IPv6 en una interfaz de router. ¿Qué tipo de dirección IPv6 se genera **automáticamente y de forma obligatoria** en esa interfaz?

a) Global Unicast  
b) Unique Local  
c) Link-Local  
d) Multicast  

---

**Pregunta 18 — Escenario de migración** 🏗️

La empresa "NetCR" está migrando de IPv4 a IPv6. Tienen servidores que aún solo hablan IPv4 y nuevos clientes que solo hablan IPv6.

¿Cuál técnica de migración permite la comunicación **directa** entre un dispositivo solo-IPv6 y uno solo-IPv4?

a) Dual-Stack  
b) Tunneling  
c) NAT64  
d) SLAAC  

¿Por qué las otras opciones no aplican en este escenario?

---

### ✅ Respuestas — Sección 3

**Pregunta 11 → c) Global Unicast**

Las direcciones Global Unicast son globalmente únicas, ruteables en Internet y equivalen a las IP públicas de IPv4. Son asignadas por los ISPs a través de los RIRs (LACNIC para Latinoamérica).

---

**Pregunta 12 → c) `FE80::/10`**

El rango link-local abarca desde `FE80::` hasta `FEBF::`. Los primeros 10 bits son fijos: `1111 1110 10`. Toda interfaz IPv6 activa tiene una dirección en este rango.

---

**Pregunta 13 → c) Prefijo Global → ID de Subred → ID de Interfaz**

| Parte | Bits | Quién la define |
|---|---|---|
| Prefijo Global | /48 | Asignado por ISP/RIR |
| ID de Subred | 16 bits | Definido por la organización |
| ID de Interfaz | 64 bits | Identifica al dispositivo |

---

**Pregunta 14 → b) `FF02::2`**

- `FF02::1` → All-nodes (todos los dispositivos IPv6 del enlace)
- `FF02::2` → All-routers (solo los routers IPv6 del enlace)

Los routers se unen automáticamente al grupo `FF02::2` cuando se activa `ipv6 unicast-routing`.

---

**Pregunta 15 → b) 16 bits (65.536 subredes)**

Una dirección IPv6 tiene 128 bits. Con un prefijo global de /48:
- 48 bits: Prefijo global (fijo, asignado por ISP)
- **16 bits: ID de Subred** (libre para la organización → `2^16 = 65.536 subredes`)
- 64 bits: ID de Interfaz

---

**Pregunta 16 → b) `::1` / `127.0.0.1`**

`::1` es la forma comprimida de `0000:0000:0000:0000:0000:0000:0000:0001`. Solo el último bit es 1. Se usa para hacer ping al propio stack TCP/IP, exactamente como `127.0.0.1` en IPv4.

---

**Pregunta 17 → c) Link-Local**

Toda interfaz habilitada para IPv6 **debe** tener una dirección link-local en el rango `FE80::/10`. Esta se genera automáticamente, incluso si no se configura ninguna otra dirección IPv6. Es indispensable para el funcionamiento del protocolo (descubrimiento de vecinos, autoconfiguración, etc.).

---

**Pregunta 18 → c) NAT64**

Análisis de cada opción:

| Técnica | ¿Aplica? | ¿Por qué? |
|---|---|---|
| **Dual-Stack** | ❌ No | Requiere que ambos dispositivos soporten los dos protocolos. Aquí uno es solo-IPv4 y otro solo-IPv6. |
| **Tunneling** | ❌ No | Encapsula IPv6 dentro de IPv4 para cruzar redes IPv4. No traduce entre protocolos. |
| **NAT64** | ✔️ Sí | Traduce activamente paquetes entre IPv6 e IPv4, permitiendo la comunicación cruzada. |
| **SLAAC** | ❌ No | Es un mecanismo de autoconfiguración de direcciones, no de migración. |

---

## 📊 Tabla de Autoevaluación

| Puntaje | Nivel | Qué hacer |
|---|---|---|
| 0 – 5 | 🔴 Inicial | Volvé a leer la guía desde la sección 1, sin saltarte nada |
| 6 – 10 | 🟡 En desarrollo | Dominás los conceptos básicos; practicá más compresión/expansión |
| 11 – 15 | 🟢 Competente | Buen dominio; repasá los tipos de dirección y sus rangos |
| 16 – 18 | 🏆 Avanzado | Preparado para configurar IPv6 en equipos reales |

---

> 💬 **Nota del docente:** El mayor obstáculo en IPv6 no es la cantidad de información, sino romper el hábito mental de IPv4. Cada vez que pienses "¿dónde está la máscara de subred?", recordá que en IPv6 se reemplazó por el largo de prefijo. Pequeños ajustes mentales, gran diferencia en la comprensión.
