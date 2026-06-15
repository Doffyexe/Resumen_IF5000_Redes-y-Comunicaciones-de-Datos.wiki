# 🚚 Guía de la Capa de Transporte
### Recurso Pedagógico — Redes de Computadoras

> **¿Cómo usar esta guía?**
> La capa de transporte es donde las redes se vuelven "inteligentes". Leé cada sección con atención, especialmente las analogías: te van a ayudar a visualizar procesos que ocurren en milisegundos dentro de tus dispositivos. Al final de los bloques clave encontrarás **"Momentos de chequeo"** para verificar tu comprensión.

---

## 1. ¿Qué hace la Capa de Transporte? El "director de tráfico" de las redes 🎛️

Imaginate que trabajás en una empresa grande y recibís cientos de cartas al día. Algunas son urgentes, otras no; algunas vienen de proveedores, otras de clientes; algunas necesitan acuse de recibo y otras no. Alguien tiene que organizar todo eso. Ese alguien es la **Capa de Transporte**.

La capa de transporte tiene **tres responsabilidades principales**:

1. **Seguimiento de comunicaciones individuales**: Mantiene un registro de cada conversación activa entre aplicaciones en los hosts origen y destino. Si tenés Chrome, Spotify y WhatsApp Web abiertos al mismo tiempo, ella sabe qué datos van para cada uno.

2. **Segmentación y reensamblado**: Divide los datos grandes en pedazos más pequeños llamados **segmentos** para enviarlos, y luego los vuelve a ensamblar en orden en el destino.

3. **Identificación de aplicaciones**: Sabe exactamente a qué aplicación pertenece cada flujo de datos que llega.

Para cumplir todo esto, TCP/IP usa dos protocolos: **TCP** y **UDP**.

---

## 2. Multiplexación — Muchos en Uno 🔀

¿Cómo es posible que tu computadora descargue un archivo, reproduzca música en streaming y reciba mensajes de chat al mismo tiempo, usando la misma conexión de red?

La respuesta es la **multiplexación**: la capacidad de intercalar múltiples flujos de datos de diferentes aplicaciones sobre una sola red, de forma simultánea.

Cada segmento de datos lleva en su encabezado la información necesaria para que el receptor sepa a qué aplicación pertenece. Es como si cada carta tuviera el nombre del destinatario escrito claramente en el sobre, aunque todas lleguen por el mismo buzón.

> 💡 **Analogía:** Una autopista con varios carriles. Cada carril es una comunicación diferente, pero todos comparten la misma infraestructura. La capa de transporte gestiona a cuál carril pertenece cada vehículo (paquete).

---

## 3. TCP vs UDP — El Duelo Central ⚔️

Esta es la comparativa más importante de la capa de transporte. Antes de entrar en detalle, aquí el panorama general:

| Característica | TCP | UDP |
|---|---|---|
| Conexión | Orientado a conexión | Sin conexión |
| Confiabilidad | Alta (garantiza entrega) | Baja (no garantiza) |
| Orden de datos | Garantizado | No garantizado |
| Control de flujo | Sí | No |
| Velocidad | Más lento | Más rápido |
| Sobrecarga en la red | Alta | Baja |
| Estado | Con estado (Stateful) | Sin estado (Stateless) |
| RFC | 793 | 768 |

La regla general es simple: **¿necesitás que todos los datos lleguen perfectos? → TCP. ¿Preferís velocidad aunque pierdan algo? → UDP.**

---

## 4. TCP en Profundidad — El Protocolo Confiable 🔐

### ¿Qué es TCP?

**Transmission Control Protocol (TCP)** es el protocolo que garantiza que los datos llegan al destino, completos y en el orden correcto. Para lograrlo, realiza varias funciones:

- **Orientado a la conexión**: Antes de enviar cualquier dato, establece una sesión formal entre el origen y el destino.
- **Entrega confiable**: Si un segmento se pierde o llega corrupto, TCP lo detecta y lo retransmite automáticamente.
- **Reconstrucción ordenada**: Numera cada segmento con un número de secuencia, así el destino puede reordenarlos aunque lleguen desordenados.
- **Control de flujo**: Regula cuántos datos se pueden enviar antes de recibir una confirmación, evitando saturar al receptor.
- **Stateful (con estado)**: Mantiene un seguimiento completo de la sesión de principio a fin.

> 🎯 **Aplicaciones típicas de TCP:** HTTP/HTTPS (web), FTP (transferencia de archivos), SSH (acceso remoto seguro), correo electrónico (SMTP, IMAP). Todas estas necesitan que los datos lleguen perfectos.

---

## 5. UDP en Profundidad — El Protocolo Veloz 🏎️

### ¿Qué es UDP?

**User Datagram Protocol (UDP)** es el protocolo minimalista de la capa de transporte. Hace lo mínimo indispensable: toma los datos y los envía, sin verificar si llegaron ni en qué orden.

Sus características:

- **Sin conexión**: No hay saludo previo. Los datos simplemente salen.
- **Entrega no confiable**: No hay confirmaciones ni retransmisiones.
- **Sin orden garantizado**: Los paquetes pueden llegar en cualquier secuencia.
- **Sin control de flujo**: Envía lo que pueda, cuando pueda.
- **Stateless (sin estado)**: No recuerda nada sobre la sesión.

### ¿Por qué usaría alguien UDP si es "no confiable"?

Porque a veces la velocidad importa más que la perfección. Pensá en una videollamada: si un frame llega tarde o se pierde, es mejor descartarlo y seguir con el siguiente que esperar a retransmitirlo — eso haría la llamada inusable.

> 🎮 **Aplicaciones típicas de UDP:** DNS, VoIP, Video Streaming, juegos online, DHCP, SNMP, TFTP. Todas priorizan velocidad y baja latencia sobre la entrega perfecta.

---

## 6. Números de Puerto — La Dirección dentro de la Dirección 🚪

Ya sabés que una dirección IP identifica un dispositivo en la red. Pero ¿cómo sabe el sistema operativo que los datos de una conexión web van para el navegador y no para el cliente de correo?

La respuesta son los **números de puerto**: identificadores numéricos (de 0 a 65535) que distinguen diferentes servicios o aplicaciones dentro de un mismo dispositivo.

Juntos, la IP y el puerto forman un **socket**: `192.168.1.10:80` — la dirección completa de un servicio específico en un dispositivo específico.

### Grupos de puertos

| Rango | Nombre | Descripción |
|---|---|---|
| 0 – 1023 | **Well-Known (conocidos)** | Reservados para servicios estándar del sistema |
| 1024 – 49151 | **Registrados** | Asignados a aplicaciones de terceros conocidas |
| 49152 – 65535 | **Dinámicos / Privados** | Usados temporalmente por clientes |

### Puertos que todo profesional debe conocer 🔑

| Puerto | Protocolo de transporte | Servicio |
|---|---|---|
| 21 | TCP | FTP (transferencia de archivos) |
| 22 | TCP | SSH (acceso remoto seguro) |
| 23 | TCP | Telnet (acceso remoto sin cifrar) |
| 25 | TCP | SMTP (envío de correo) |
| 53 | UDP/TCP | DNS (resolución de nombres) |
| 80 | TCP | HTTP (web sin cifrar) |
| 443 | TCP | HTTPS (web cifrada) |
| 8080 | TCP | HTTP alternativo / proxies |
| 67-68 | UDP | DHCP |
| 161 | UDP | SNMP |
| 3389 | TCP | RDP (escritorio remoto Windows) |
| 5900 | TCP | VNC (escritorio remoto) |
| 25565 | TCP | Minecraft |

> 💡 **Herramienta práctica:** El comando `netstat` permite ver en tiempo real todas las conexiones TCP abiertas en un host, incluyendo los puertos de origen y destino.

### ✅ Momento de chequeo

¿Podés explicar con tus palabras por qué se necesitan tanto una IP como un número de puerto para identificar una comunicación completa?

---

## 7. El Three-Way Handshake de TCP — El Apretón de Manos 🤝

Antes de enviar cualquier dato, TCP realiza un proceso de establecimiento de sesión llamado **Three-Way Handshake** (apretón de manos de tres vías). Este proceso cumple tres propósitos:

1. Verificar que el dispositivo destino está **presente en la red**
2. Confirmar que el servicio en el **puerto destino está activo** y aceptando conexiones
3. Acordar los parámetros iniciales de la sesión (números de secuencia)

### Los tres pasos:

```
CLIENTE                           SERVIDOR
   |                                  |
   |──────── SYN (Paso 1) ──────────► |   "Quiero conectarme"
   |                                  |
   | ◄──── SYN-ACK (Paso 2) ─────────|   "Acepto. Yo también quiero conectarme contigo"
   |                                  |
   |──────── ACK (Paso 3) ──────────► |   "Perfecto. ¡Empecemos!"
   |                                  |
   |         [datos fluyen]           |
```

- **SYN** (Synchronize): El cliente solicita iniciar la sesión
- **SYN-ACK**: El servidor confirma la sesión del cliente Y solicita una sesión en sentido contrario
- **ACK** (Acknowledge): El cliente confirma la sesión en sentido contrario

> 🎯 Solo después de estos tres pasos se empiezan a enviar datos. Esto garantiza que ambos lados están listos.

### Finalización de sesión TCP

Para cerrar la sesión también hay un proceso formal de **cuatro pasos** (FIN → ACK → FIN → ACK), asegurando que ambos lados terminen ordenadamente sin perder datos en tránsito.

---

## 8. Confiabilidad TCP — Números de Secuencia y ACKs 🔢

### ¿Cómo garantiza TCP que nada se pierde?

TCP asigna un **número de secuencia** a cada byte de datos enviado. El receptor usa esos números para:

1. **Reordenar** los segmentos si llegan en desorden
2. **Detectar** si falta algún segmento
3. **Solicitar retransmisión** del segmento faltante

El receptor confirma la recepción enviando un **ACK (Acknowledgement)** que indica el siguiente byte que espera recibir.

> 📌 **Ejemplo:** Si el emisor manda los bytes 1-100 y el receptor los recibe bien, responde `ACK 101`, diciéndole "recibí hasta el 100, mandame desde el 101".

### Tamaño de Ventana — El Control de Flujo

El **tamaño de ventana** define cuántos bytes puede enviar el emisor sin esperar una confirmación. Es el mecanismo principal de **control de flujo** de TCP.

- **Ventana pequeña**: El emisor espera ACK más seguido → más seguro pero más lento
- **Ventana grande**: El emisor puede enviar más datos de una vez → más rápido pero más riesgo de saturar al receptor

TCP ajusta el tamaño de ventana dinámicamente según las condiciones de la red — si detecta congestión, lo reduce; si la red está libre, lo aumenta.

> 💡 **Analogía:** Imaginate que estás pasando cajas de un almacén a un camión. Si el camión solo te dice "listo" cada vez que recibe una caja, vas muy lento. Pero si acordás que te avisa cada 10 cajas, podés trabajar más rápido. El tamaño de ventana es ese acuerdo de cuántas cajas esperás antes de pedir confirmación.

---

## 9. UDP — Sin Complicaciones, Sin Garantías 📦

### Reensamble de datagramas UDP

A diferencia de TCP, UDP no numera sus datagramas ni verifica su llegada. Si los datagramas llegan desordenados o alguno se pierde, **la aplicación debe encargarse de manejarlo** (o simplemente ignorarlo).

### ¿Cómo funciona la comunicación UDP?

1. Las aplicaciones servidor UDP tienen asignados **puertos conocidos o registrados** (fijos)
2. Los clientes UDP eligen un **puerto dinámico aleatorio** como puerto de origen
3. Los datos se envían sin establecer sesión previa
4. No hay confirmación de recepción

> 🎮 Esto es perfecto para juegos online: si se pierde el paquete que decía "el jugador movió 2 pasos a la derecha", no tiene sentido retransmitirlo 200ms después — el jugador ya se movió 10 más.

---

## 10. ¿TCP o UDP? La Decisión del Desarrollador 🧑‍💻

Los desarrolladores de aplicaciones eligen el protocolo de transporte basándose en las **necesidades de su aplicación**. No es TCP bueno y UDP malo — es saber cuándo usar cada uno.

### Usá TCP cuando:
- La pérdida de datos no es aceptable (archivos, correos, páginas web)
- El orden de los datos importa
- Estás dispuesto a sacrificar algo de velocidad por confiabilidad

### Usá UDP cuando:
- La velocidad y la baja latencia son críticas
- Pequeñas pérdidas de datos son tolerables
- Las retransmisiones harían el sistema inútil (audio/video en tiempo real)
- La aplicación implementa su propio control de errores

### El gran dilema práctico 🤔

> **"Imaginemos que estamos desarrollando un juego: ¿TCP o UDP? ¿Qué pasaría si diseñamos una aplicación de Chat?"**

**Juego online:** Casi siempre **UDP**. Los movimientos y acciones en tiempo real necesitan velocidad. Un retraso de 200ms por retransmisión arruina la experiencia. Los datos perdidos se ignoran.

**Aplicación de Chat:** Generalmente **TCP**. Un mensaje de texto que no llega o que llega corrupto es un problema real. La latencia de TCP es aceptable para mensajes de texto.

---

## 11. Mapa Visual — Todo la Capa de Transporte 🗺️

```
CAPA DE TRANSPORTE
│
├── RESPONSABILIDADES
│     ├── Seguimiento de sesiones activas
│     ├── Segmentación y reensamblado
│     └── Identificación de aplicaciones (puertos)
│
├── PROTOCOLOS
│     ├── TCP (Confiable, orientado a conexión)
│     │     ├── Three-Way Handshake (SYN → SYN-ACK → ACK)
│     │     ├── Números de secuencia y ACKs
│     │     ├── Control de flujo (ventana)
│     │     └── Usos: HTTP, HTTPS, FTP, SSH, Email
│     │
│     └── UDP (Rápido, sin conexión)
│           ├── Sin establecimiento de sesión
│           ├── Sin confirmaciones ni retransmisiones
│           └── Usos: DNS, VoIP, Streaming, Juegos, DHCP
│
└── PUERTOS
      ├── Well-Known (0–1023): servicios estándar
      ├── Registrados (1024–49151): apps de terceros
      └── Dinámicos (49152–65535): clientes
```

---

## 12. Comparativa Final: TCP vs UDP con Ejemplos Reales 🆚

| Escenario | Protocolo ideal | ¿Por qué? |
|---|---|---|
| Descargar un PDF | TCP | Necesitás el archivo completo y perfecto |
| Videollamada de Zoom | UDP | La latencia baja importa más que perder un frame |
| Consulta DNS | UDP | Es una sola pregunta y respuesta rápida |
| Compra online (HTTPS) | TCP | No puede perderse ningún dato de la transacción |
| Juego FPS online | UDP | Cada milisegundo cuenta; frames perdidos se ignoran |
| Transferencia FTP | TCP | El archivo debe llegar íntegro |
| Streaming de música | UDP | Mejor fluidez aunque haya micro-cortes |
| Chat de texto | TCP | Los mensajes deben llegar completos y en orden |

---

> 🚀 **Consejo final del docente:** El concepto del Three-Way Handshake y los números de secuencia son los más preguntados en exámenes de certificación (como CCNA). Dibujá el diagrama en papel, paso a paso, hasta que puedas hacerlo de memoria. Eso vale más que memorizar la definición.
# 📝 Cuestionario: Capa de Transporte
### Evaluación de Conocimientos — Redes de Computadoras

> **Instrucciones:** Intentá responder cada pregunta sin mirar la guía. Para las preguntas de análisis y escenarios, justificá tu respuesta. Las respuestas con su explicación están al final de cada sección.

---

## 🟢 Sección 1 — Conceptos Fundamentales *(Nivel Básico)*

**Pregunta 1.**
¿Cuáles son los dos protocolos de capa de transporte definidos en TCP/IP?

a) HTTP y FTP  
b) TCP y UDP  
c) IP y ICMP  
d) DNS y DHCP  

---

**Pregunta 2.**
¿Cuál de las siguientes es una responsabilidad de la capa de transporte?

a) Definir la ruta física que siguen los datos  
b) Asignar direcciones MAC a los dispositivos  
c) Segmentar los datos y reensamblarlos en el destino  
d) Cifrar los datos antes de enviarlos  

---

**Pregunta 3.**
¿Qué es la multiplexación en el contexto de la capa de transporte?

a) Duplicar los datos para mayor confiabilidad  
b) Intercalar múltiples comunicaciones de diferentes aplicaciones sobre la misma red simultáneamente  
c) Dividir una red física en subredes  
d) Comprimir datos para enviarlos más rápido  

---

**Pregunta 4.**
¿Cuál protocolo de transporte es **orientado a la conexión**?

a) UDP  
b) ICMP  
c) TCP  
d) DNS  

---

**Pregunta 5.**
¿Cuál de las siguientes afirmaciones sobre UDP es **correcta**?

a) UDP garantiza que todos los datos lleguen al destino  
b) UDP establece una sesión antes de enviar datos  
c) UDP tiene menor sobrecarga en la red que TCP  
d) UDP usa números de secuencia para reordenar datos  

---

### ✅ Respuestas — Sección 1

| # | Respuesta | Explicación |
|---|---|---|
| 1 | **b)** | TCP (Transmission Control Protocol) y UDP (User Datagram Protocol) son los dos protocolos de la capa de transporte en TCP/IP. HTTP, FTP, DNS y DHCP son protocolos de capa de aplicación. |
| 2 | **c)** | La segmentación de datos y su posterior reensamblado en el destino es una responsabilidad clave de la capa de transporte. El enrutamiento es capa de red; MAC es capa de enlace; el cifrado puede ser capa de aplicación. |
| 3 | **b)** | La multiplexación permite que múltiples aplicaciones compartan la misma red al mismo tiempo, identificando cada flujo con un número de puerto en el encabezado del segmento. |
| 4 | **c)** | TCP es orientado a la conexión: establece una sesión formal (Three-Way Handshake) antes de enviar cualquier dato. UDP es sin conexión. |
| 5 | **c)** | UDP tiene menor sobrecarga porque no realiza handshakes, no envía confirmaciones y no controla el flujo. Esto lo hace más rápido pero menos confiable. |

---

## 🟡 Sección 2 — Puertos y Comunicación *(Nivel Intermedio)*

**Pregunta 6.**
¿En qué rango de puertos se encuentran los **Well-Known Ports** (puertos conocidos)?

a) 1024 – 49151  
b) 0 – 1023  
c) 49152 – 65535  
d) 1000 – 5000  

---

**Pregunta 7.**
Un cliente abre un navegador y visita un sitio web seguro. ¿A qué puerto de destino se dirige ese tráfico?

a) Puerto 80  
b) Puerto 21  
c) Puerto 443  
d) Puerto 8080  

---

**Pregunta 8.**
¿Qué comando se utiliza para ver las conexiones TCP activas en un host?

a) `ipconfig`  
b) `ping`  
c) `tracert`  
d) `netstat`  

---

**Pregunta 9.**
Un cliente UDP inicia una comunicación con un servidor DNS. ¿Qué número de puerto usa el servidor DNS y qué tipo de puerto usa el cliente?

a) Servidor: Puerto 53 / Cliente: Puerto dinámico aleatorio  
b) Servidor: Puerto 80 / Cliente: Puerto 53  
c) Servidor: Puerto dinámico / Cliente: Puerto 53  
d) Ambos usan el puerto 53  

---

**Pregunta 10.**
¿Qué es un **socket** en el contexto de las redes?

a) Un tipo especial de cable de red  
b) La combinación de una dirección IP y un número de puerto que identifica una comunicación específica  
c) Un protocolo alternativo a TCP  
d) El nombre del encabezado de un segmento UDP  

---

### ✅ Respuestas — Sección 2

**Pregunta 6 → b) 0 – 1023**

Los puertos 0–1023 son los **Well-Known Ports**, reservados para servicios estándar del sistema (HTTP en 80, HTTPS en 443, FTP en 21, SSH en 22, etc.). Los puertos 1024–49151 son registrados, y los 49152–65535 son dinámicos o privados.

---

**Pregunta 7 → c) Puerto 443**

HTTPS (HTTP Secure) opera en el puerto **443**. El puerto 80 es para HTTP sin cifrar. El puerto 21 es FTP y el 8080 es un puerto alternativo para HTTP, comúnmente usado en proxies y servidores de desarrollo.

---

**Pregunta 8 → d) `netstat`**

`netstat` (Network Statistics) muestra las conexiones TCP activas, puertos escuchando, y estadísticas de la red. Los otros comandos tienen funciones diferentes: `ipconfig` muestra configuración de IP, `ping` prueba conectividad, y `tracert` muestra la ruta de los paquetes.

---

**Pregunta 9 → a) Servidor: Puerto 53 / Cliente: Puerto dinámico aleatorio**

El servidor DNS siempre escucha en el **puerto 53** (well-known). Los clientes UDP no usan puertos fijos; seleccionan **aleatoriamente un puerto del rango dinámico** (49152–65535) como puerto de origen para esa comunicación temporal.

---

**Pregunta 10 → b) La combinación de dirección IP y número de puerto**

Un socket es la dirección completa de un servicio en la red. Por ejemplo: `192.168.1.5:443` identifica de forma única el servicio HTTPS en un dispositivo específico. Es la forma en que el sistema operativo diferencia miles de conexiones simultáneas.

---

## 🔴 Sección 3 — TCP Avanzado y Análisis de Escenarios *(Nivel Avanzado)*

**Pregunta 11.**
¿Cuál es el orden correcto del Three-Way Handshake de TCP?

a) ACK → SYN → SYN-ACK  
b) SYN → SYN-ACK → ACK  
c) SYN-ACK → SYN → ACK  
d) SYN → ACK → SYN-ACK  

---

**Pregunta 12.**
Durante el Three-Way Handshake, ¿qué hace el servidor en el **Paso 2**?

a) Solo confirma la sesión del cliente  
b) Rechaza la conexión si el puerto está ocupado  
c) Confirma la sesión del cliente Y solicita una sesión en sentido inverso (servidor → cliente)  
d) Envía los primeros datos de la aplicación  

---

**Pregunta 13.**
Un segmento TCP lleva el número de secuencia 500 y contiene 100 bytes de datos. ¿Qué número de ACK debería enviar el receptor si recibió correctamente ese segmento?

a) ACK 500  
b) ACK 599  
c) ACK 600  
d) ACK 601  

---

**Pregunta 14.**
¿Cuál es el propósito del **tamaño de ventana** en TCP?

a) Definir el tamaño máximo de un segmento individual  
b) Controlar cuántos datos puede enviar el emisor antes de recibir una confirmación, regulando el flujo  
c) Determinar la velocidad máxima de la conexión física  
d) Establecer el tiempo de espera antes de retransmitir  

---

**Pregunta 15.**
¿Qué sucede en TCP cuando un segmento se pierde durante la transmisión?

a) La sesión se cierra automáticamente y debe reiniciarse  
b) El receptor lo ignora y espera el siguiente  
c) El receptor notifica al emisor mediante ACK y el emisor retransmite el segmento perdido  
d) UDP toma el control de la comunicación como respaldo  

---

**Pregunta 16 — Escenario de decisión** 🎮

Un equipo de desarrollo está creando las siguientes aplicaciones. Para cada una, indicá si usarían **TCP o UDP** y justificá la elección:

**a)** Un sistema de transferencia de historiales médicos entre hospitales  
**b)** Una plataforma de videoconferencia en tiempo real  
**c)** Un juego de disparos multijugador en línea (FPS)  
**d)** Un sistema de chat corporativo con historial de mensajes  

---

**Pregunta 17.**
¿Por qué UDP es el protocolo preferido para **DNS** a pesar de ser "no confiable"?

a) Porque DNS no necesita respuestas precisas  
b) Porque las consultas DNS son pequeñas y simples — si no llegan, se vuelven a enviar rápidamente, y UDP reduce la latencia  
c) Porque DNS es un protocolo de capa de red, no de aplicación  
d) Porque DNS usa cifrado que es incompatible con TCP  

---

**Pregunta 18 — Escenario de análisis** 🔍

Un estudiante afirma: *"Siempre deberíamos usar TCP porque es más confiable y garantiza la entrega de todos los datos."*

¿Estás de acuerdo con esta afirmación? Justificá tu respuesta con al menos dos ejemplos concretos donde TCP sería una **mala elección**.

---

### ✅ Respuestas — Sección 3

**Pregunta 11 → b) SYN → SYN-ACK → ACK**

```
Cliente ──SYN──────────► Servidor   "Quiero conectarme"
Cliente ◄──SYN-ACK────── Servidor   "Acepto, y yo también quiero"
Cliente ──ACK──────────► Servidor   "Confirmado, empecemos"
```
Este orden garantiza que ambos lados estén listos y hayan acordado los parámetros de la sesión.

---

**Pregunta 12 → c) Confirma la sesión del cliente Y solicita una sesión inversa**

El SYN-ACK del servidor hace dos cosas a la vez:
- **ACK**: Confirma que recibió el SYN del cliente (sesión cliente → servidor establecida)
- **SYN**: Solicita la apertura de la sesión en dirección contraria (servidor → cliente)

Esto convierte el handshake en una negociación bidireccional en solo 3 pasos.

---

**Pregunta 13 → c) ACK 600**

El número de ACK indica el **próximo byte esperado**. Si el segmento contenía los bytes 500–599 (500 inicial + 100 bytes = byte 599 inclusive), el receptor responde `ACK 600`, que significa: "recibí hasta el byte 599, ahora mandame el 600".

---

**Pregunta 14 → b) Controlar cuántos datos puede enviar el emisor antes de recibir una confirmación**

El tamaño de ventana es el mecanismo de **control de flujo** de TCP. Evita que el emisor sature al receptor enviando más datos de los que puede procesar. TCP ajusta el tamaño dinámicamente: lo reduce si detecta congestión y lo aumenta cuando la red está libre.

---

**Pregunta 15 → c) El receptor notifica y el emisor retransmite**

Si el receptor detecta un hueco en los números de secuencia (ej: recibió segmentos 1-100 y 201-300, pero no 101-200), envía un ACK solicitando el segmento faltante. El emisor retransmite ese segmento específico. Este mecanismo es lo que hace a TCP "confiable".

---

**Pregunta 16 — Escenario de decisión:**

**a) Historiales médicos → TCP** ✔️
Un historial médico incompleto o corrupto puede poner vidas en riesgo. La confiabilidad total es no negociable. La latencia adicional de TCP es completamente aceptable en este contexto.

**b) Videoconferencia en tiempo real → UDP** ✔️
Un frame de video que llega tarde es más dañino que uno perdido. Con TCP, la retransmisión de frames atrasados congelaría la imagen para todos. UDP permite fluidez a costa de calidad ocasional.

**c) Juego FPS multijugador → UDP** ✔️
Cada milisegundo cuenta. Si el paquete que dice "el enemigo se movió" llega 300ms tarde, el juego se vuelve injugable. Los datos obsoletos se descartan; los movimientos actuales continúan.

**d) Chat corporativo con historial → TCP** ✔️
Un mensaje que no llega o llega a medias es inaceptable en comunicación empresarial. El historial debe ser completo e íntegro. La pequeña latencia de TCP es imperceptible para mensajes de texto.

---

**Pregunta 17 → b) Las consultas DNS son simples y UDP reduce la latencia**

Una consulta DNS es básicamente una pregunta corta (`¿Cuál es la IP de google.com?`) y una respuesta breve. Con UDP:
- No hay overhead del Three-Way Handshake
- Si la respuesta no llega en cierto tiempo, el cliente simplemente vuelve a preguntar
- El proceso completo tarda decenas de milisegundos en lugar de cientos

Cuando la respuesta DNS es muy grande (como en transferencias de zonas), TCP sí puede usarse.

---

**Pregunta 18 — Análisis crítico:**

La afirmación es **incorrecta**. TCP no siempre es la mejor elección. Dos ejemplos claros donde TCP sería una mala decisión:

**Ejemplo 1 — VoIP (telefonía IP):**
En una llamada de voz, si un paquete de audio se pierde, TCP lo retransmitiría. Pero ese audio llega 300ms tarde — cuando la conversación ya avanzó. El resultado: el audio llega fuera de sincronía, creando ecos y solapamientos. UDP simplemente descarta el paquete perdido, resultando en un micro-corte casi imperceptible. TCP arruinaría la llamada.

**Ejemplo 2 — Juego online en tiempo real:**
En un FPS, el estado del juego se actualiza decenas de veces por segundo. Si TCP retransmite un paquete de posición de hace 200ms, fuerza al juego a esperar ese dato "viejo" antes de procesar los más nuevos — creando lag acumulativo. Con UDP, los paquetes viejos se ignoran y el juego responde al estado más reciente disponible.

> **Conclusión:** La elección entre TCP y UDP siempre depende de las necesidades de la aplicación. Confiabilidad vs. velocidad no es una competencia donde uno siempre gana — es un equilibrio que cada aplicación decide según sus propios requerimientos.

---

## 📊 Tabla de Autoevaluación

| Puntaje | Nivel | Interpretación |
|---|---|---|
| 0 – 5 | 🔴 Inicial | Revisá los conceptos de TCP y UDP en la guía antes de continuar |
| 6 – 10 | 🟡 En desarrollo | Buenos conceptos básicos; practicá los puertos y el handshake |
| 11 – 15 | 🟢 Competente | Buen dominio; profundizá en control de flujo y escenarios reales |
| 16 – 18 | 🏆 Avanzado | Listo para analizar y diseñar redes con criterio profesional |

---

> 💬 **Nota del docente:** La pregunta 18 es la más valiosa del cuestionario. Un buen profesional de redes no memoriza reglas — desarrolla criterio para tomar decisiones fundamentadas según el contexto. Si pudiste argumentar los dos ejemplos con claridad, ya estás pensando como un ingeniero de redes.
