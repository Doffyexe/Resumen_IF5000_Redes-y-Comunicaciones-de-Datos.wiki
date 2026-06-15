# 🖥️ Guía de la Capa de Aplicación
### Recurso Pedagógico — Redes de Computadoras

> **¿Cómo usar esta guía?**
> La capa de aplicación es la que más "ves" como usuario, porque es donde vive el correo, la web, el DNS y todo lo que interactúa directamente con vos. Leé con calma, los conceptos se conectan entre sí. Los **"Momentos de chequeo"** al final de las secciones clave te ayudan a verificar tu comprensión.

---

## 1. El Modelo OSI vs. TCP/IP — Ubicando la Capa de Aplicación 🗺️

Antes de entrar en detalle, es importante entender dónde estamos parados. El Modelo OSI tiene 7 capas; TCP/IP tiene 4. Las capas superiores del OSI se "comprimen" en la capa de aplicación de TCP/IP:

| Modelo OSI | Capa # | Modelo TCP/IP |
|---|---|---|
| **Aplicación** | 7 | ⬆️ |
| **Presentación** | 6 | **Capa de Aplicación** |
| **Sesión** | 5 | ⬇️ |
| **Transporte** | 4 | Capa de Transporte |
| **Red** | 3 | Capa de Internet |
| **Enlace de datos** | 2 | Capa de Acceso a Red |
| **Física** | 1 | Capa de Acceso a Red |

> 💡 Los paralelos más importantes entre ambos modelos están en las capas de **red** y **transporte**. Las capas superiores del OSI (Sesión, Presentación y Aplicación) en la práctica se funden en una sola en TCP/IP.

---

## 2. Capa de Sesión (OSI Capa 5) — El Director del Diálogo 🎭

La capa de sesión es la encargada de **crear, mantener y cerrar los diálogos** entre aplicaciones. Es como el protocolo social de una llamada telefónica: alguien inicia, se mantiene la conversación, y alguien cuelga.

### Sus funciones principales:

**Control del Diálogo:**
Define el modo de comunicación entre dos partes:
- **Full-duplex**: Ambos lados hablan y escuchan al mismo tiempo (como una videollamada)
- **Half-duplex**: Solo uno habla a la vez (como una radio walkie-talkie)

**Agrupamiento:**
El flujo de datos puede marcarse para definir grupos o unidades lógicas dentro de una sesión.

**Recuperación (checkpoints):**
Este es un mecanismo muy inteligente: la capa de sesión puede definir **puntos de control** durante la transferencia. Si algo falla a mitad del proceso, la retransmisión comienza desde el último punto de control, **no desde el principio**.

> 💡 **Analogía:** Imaginate descargando un archivo de 10 GB. Sin checkpoints, si la conexión se corta al 90%, tenés que empezar de cero. Con checkpoints, el sistema retoma desde el 80% o 90% y no perdés todo el trabajo.

### Protocolos destacados de la Capa de Sesión:

| Protocolo | Descripción |
|---|---|
| **RPC** | Remote Procedure Call — permite ejecutar funciones en un equipo remoto como si fueran locales |
| **SCP** | Similar a RPC pero agrega seguridad mediante SSH |
| **PAP** | Password Authentication Protocol — autenticación básica para PPP |
| **CHAP** | Challenge Handshake Authentication Protocol (RFC 1994) — autenticación remota más segura, usada por ISPs |

> 🔐 **CHAP vs PAP:** PAP envía la contraseña en texto claro, lo que es un riesgo de seguridad. CHAP usa un mecanismo de "desafío-respuesta" donde nunca se envía la contraseña directamente — solo una prueba de que la conocés.

---

## 3. Capa de Presentación (OSI Capa 6) — El Traductor Universal 🌐

La capa de presentación es la responsable de que los datos luzcan correctamente en el destino. Tiene tres funciones clave:

### Función 1: Codificación y Formato de Datos

Los diferentes sistemas usan diferentes formas de representar caracteres. Dos ejemplos históricos importantes:

- **ASCII** (American Standard Code for Information Interchange): El estándar más extendido. Cada letra, número o símbolo tiene un código numérico.
- **EBCDIC** (Extended Binary Coded Decimal Interchange Code): Usado principalmente en mainframes IBM.

La capa de presentación traduce entre estos formatos para que un sistema IBM y una computadora personal puedan comunicarse sin problemas.

> 💡 Hoy también incluye estándares modernos como **Unicode (UTF-8)** que permite representar prácticamente cualquier idioma del mundo.

### Función 2: Compresión de Datos

Los algoritmos de compresión reducen el tamaño de los datos antes de transmitirlos, haciendo el proceso más eficiente. El principio es brillante:

1. El algoritmo busca **patrones de bits que se repiten** en el archivo
2. Reemplaza esos patrones con un "token" más corto
3. En el destino, el proceso se revierte para recuperar el archivo original

> 🎯 Por eso los archivos `.zip`, `.mp3` o `.jpg` son más pequeños que los originales — usan compresión para eliminar redundancia.

### Función 3: Cifrado y Descifrado

Para proteger información sensible durante la transmisión, la capa de presentación aplica **cifrado**:

1. Una **clave de cifrado** transforma los datos legibles en datos ilegibles en el origen
2. Los datos cifrados viajan por la red sin que nadie pueda leerlos
3. En el destino, la clave correspondiente los **descifra** para volverlos legibles

> 🔒 Las transacciones financieras, el HTTPS y las VPNs dependen de este mecanismo. Es la razón por la que tu número de tarjeta de crédito no viaja "en claro" por Internet.

### ✅ Momento de chequeo

¿Podés explicar con tus palabras las tres funciones de la capa de presentación y dar un ejemplo cotidiano de cada una?

---

## 4. Capa de Aplicación — La Interfaz con el Mundo Real 🌍

La **Capa de Aplicación** es la más visible de todas: es donde los usuarios interactúan directamente con la red. Provee la **interfaz entre las aplicaciones de usuario y los servicios de red subyacentes**.

No confundas la capa de aplicación con *las aplicaciones* (Chrome, Outlook, Spotify). La capa de aplicación son los **protocolos** que esas aplicaciones usan para comunicarse.

---

## 5. Redes Peer-to-Peer — Todos son Iguales 🤝

En una red **Peer-to-Peer (P2P)**, no hay un servidor central que controla todo. Todos los dispositivos son considerados **iguales** y pueden actuar tanto como cliente como servidor, según quién haga la solicitud.

- **Los roles son dinámicos**: Un dispositivo puede pedir un archivo (cliente) y al mismo tiempo compartir otro (servidor)
- **Ambos pueden iniciar la conversación**: No hay jerarquía fija
- **Redes Ad-Hoc**: Variante de P2P para conexiones directas temporales entre dispositivos (como compartir WiFi entre dos laptops sin un router)

> 💡 **Ejemplo:** BitTorrent es el ejemplo clásico de P2P. Cuando descargás algo, simultáneamente estás subiendo partes del mismo archivo a otros usuarios. Sos cliente y servidor al mismo tiempo.

---

## 6. Protocolos de Capa de Aplicación — El Catálogo Completo 📚

Estos son los protocolos que hacen funcionar los servicios de red del día a día. Conocerlos es fundamental para cualquier profesional de redes.

### Protocolos de Acceso y Transferencia

| Protocolo | Puerto | Transporte | Función |
|---|---|---|---|
| **HTTP** | 80 | TCP | Transferir páginas web (sin cifrar) |
| **HTTPS** | 443 | TCP | HTTP con cifrado TLS/SSL |
| **FTP** | 20/21 | TCP | Transferencia de archivos entre sistemas |
| **TFTP** | 69 | UDP | Transferencia simple de archivos sin conexión |
| **Telnet** | 23 | TCP | Acceso remoto a dispositivos (sin cifrado) |
| **SSH** | 22 | TCP | Acceso remoto seguro (reemplaza Telnet) |

### Protocolos de Correo Electrónico

| Protocolo | Puerto | Función |
|---|---|---|
| **SMTP** | 25 | Envío de correos y adjuntos |
| **POP3** | 110 | Descarga correos desde servidor al cliente (los borra del servidor) |
| **IMAP** | 143 | Accede a correos sin descargarlos (los mantiene en servidor) |

> 📧 **POP3 vs IMAP:** Con POP3, el correo se descarga y (usualmente) se borra del servidor — si leés desde tu laptop, no aparece en tu teléfono. Con IMAP, el correo vive en el servidor y se sincroniza en todos tus dispositivos. Por eso hoy IMAP es el estándar dominante.

### Protocolos de Gestión de Red

| Protocolo | Puerto | Transporte | Función |
|---|---|---|---|
| **DNS** | 53 | UDP/TCP | Resolver nombres de dominio a IPs |
| **DHCP** | 67/68 | UDP | Asignar IPs automáticamente a hosts |
| **BOOTP** | 67/68 | UDP | Precursor de DHCP |
| **SNMP** | 161 | UDP | Monitoreo y gestión de dispositivos de red |

---

## 7. DNS — El Traductor de Nombres de Internet 📖

### ¿Qué problema resuelve?

Las computadoras se identifican con números IP (como `142.250.65.46`). Los humanos preferimos nombres como `google.com`. El **Domain Name System (DNS)** es el servicio que traduce unos en otros.

> 💡 **Analogía perfecta:** DNS es la libreta de contactos de Internet. En vez de marcar el número de teléfono de alguien, buscás su nombre y el sistema encuentra el número por vos.

### Tipos de Registros DNS

Cuando consultás a un servidor DNS, este busca en su base de datos registros de diferentes tipos:

| Tipo | Significado | Ejemplo de uso |
|---|---|---|
| **A** | Address — dirección IPv4 de un host | `google.com → 142.250.65.46` |
| **AAAA** | Dirección IPv6 de un host | `google.com → 2607:f8b0::...` |
| **NS** | Name Server — servidor DNS autorizado para ese dominio | `google.com → ns1.google.com` |
| **CNAME** | Canonical Name — alias de otro nombre | `www.empresa.com → empresa.com` |
| **MX** | Mail Exchange — servidor de correo del dominio | `@gmail.com → smtp.google.com` |

### Jerarquía DNS — De lo General a lo Específico

DNS funciona de forma jerárquica. Cuando tu computadora no sabe cómo resolver un nombre, pregunta a servidores más "arriba" en la jerarquía:

```
Raíz (.)
    └── .com / .org / .net / .cr / .cl / .jp / .au ...
            └── google.com / cisco.com / ucr.ac.cr ...
                    └── www.google.com / mail.google.com ...
```

Si el servidor local no sabe la respuesta, consulta hacia arriba hasta encontrar quién sí sabe.

### Caché DNS — Memorizando para ser más rápido

Para no preguntar lo mismo cientos de veces, los servidores DNS guardan temporalmente las respuestas en **caché**. Esto acelera enormemente las consultas frecuentes.

### Comandos DNS esenciales

```bash
ipconfig /displaydns     # Ver el caché DNS local (Windows)
ipconfig /flushdns       # Limpiar el caché DNS local (Windows)
nslookup google.com      # Consultar manualmente un servidor DNS
```

> 🔧 `nslookup` es una herramienta de diagnóstico clave. Si una página web no carga, podés usarla para verificar si el problema es el DNS o la red.

---

## 8. DHCP — El Asignador Automático de IPs 🤖

### El problema que resuelve

Imaginate una empresa con 500 computadoras. ¿Alguien tendría que ir a configurar la IP, la máscara, el gateway y el DNS de cada una manualmente? Imposible de mantener. DHCP automatiza completamente ese proceso.

### ¿Qué asigna DHCP?

Cuando un dispositivo se conecta a la red, el servidor DHCP le asigna automáticamente:
- Dirección **IP**
- **Máscara** de subred
- **Default Gateway**
- Dirección del servidor **DNS**

### El pool de direcciones

El servidor DHCP tiene configurado un **rango (pool)** de direcciones disponibles. Cuando un host se conecta, DHCP le "arrienda" una dirección por un período de tiempo determinado. Si el host se desconecta, la dirección vuelve al pool para ser reutilizada.

### ¿Estático o DHCP?

| Tipo de dispositivo | Método de asignación | ¿Por qué? |
|---|---|---|
| Computadoras, celulares, tablets | DHCP | Cambian de red frecuentemente, no importa qué IP tienen |
| Servidores, impresoras, gateways, switches | **IP Estática** | Siempre deben ser encontrados en la misma dirección |

> ⚠️ Un servidor que cambia de IP cada vez que se reinicia sería imposible de usar. Por eso los dispositivos de infraestructura siempre tienen IP fija.

### La operación DHCP en 4 pasos (DORA)

```
Cliente                              Servidor DHCP
   |                                      |
   |──── DISCOVER (¿Hay algún DHCP?) ───► |  Broadcast: "¿Alguien me da una IP?"
   |                                      |
   | ◄─── OFFER (Te ofrezco esta IP) ────|  "Te ofrezco la 192.168.1.50"
   |                                      |
   |──── REQUEST (La acepto) ──────────► |  "Quiero la 192.168.1.50"
   |                                      |
   | ◄─── ACK (Confirmado, es tuya) ────|  "Confirmado. Expira en 24 horas"
   |                                      |
```

> 💡 El acrónimo **DORA** (Discover, Offer, Request, Acknowledge) es una forma clásica de recordar estos 4 pasos.

---

## 9. Mapa Visual — Toda la Capa de Aplicación 🗺️

```
CAPAS SUPERIORES DEL MODELO OSI (= Capa de Aplicación en TCP/IP)
│
├── CAPA DE SESIÓN (OSI 5)
│     ├── Control de diálogo (full/half-duplex)
│     ├── Agrupamiento de flujo de datos
│     ├── Recuperación por checkpoints
│     └── Protocolos: RPC, SCP, PAP, CHAP
│
├── CAPA DE PRESENTACIÓN (OSI 6)
│     ├── Formateo / Codificación (ASCII ↔ EBCDIC)
│     ├── Compresión (algoritmos de patrones)
│     └── Cifrado / Descifrado (claves)
│
└── CAPA DE APLICACIÓN (OSI 7 / TCP/IP)
      │
      ├── SERVICIOS DE NOMBRE/DIRECCIÓN
      │     ├── DNS (puerto 53) → Nombres a IPs
      │     └── DHCP (puertos 67/68) → Asignación automática de IPs
      │
      ├── SERVICIOS WEB
      │     ├── HTTP (80) → Páginas web sin cifrar
      │     └── HTTPS (443) → Páginas web cifradas
      │
      ├── SERVICIOS DE ARCHIVOS
      │     ├── FTP (20/21) → Transferencia con conexión
      │     └── TFTP (69) → Transferencia sin conexión (UDP)
      │
      ├── SERVICIOS DE CORREO
      │     ├── SMTP (25) → Envío
      │     ├── POP3 (110) → Descarga del servidor
      │     └── IMAP (143) → Acceso sincronizado
      │
      └── SERVICIOS DE GESTIÓN
            ├── Telnet (23) → Acceso remoto sin cifrar
            ├── SSH (22) → Acceso remoto seguro
            └── SNMP (161) → Monitoreo de red
```

---

## 10. Comparativa Rápida de Protocolos Clave ⚖️

| Comparativa | Opción A | Opción B | ¿Cuál preferir hoy? |
|---|---|---|---|
| Acceso remoto | Telnet (23) | SSH (22) | **SSH** — Telnet no cifra |
| Correo recibido | POP3 (110) | IMAP (143) | **IMAP** — sincroniza todos los dispositivos |
| Web | HTTP (80) | HTTPS (443) | **HTTPS** — cifra la comunicación |
| Transferencia archivos | FTP (21) | SFTP/SCP | **SFTP/SCP** — FTP no cifra |
| IP automática | BOOTP | DHCP | **DHCP** — BOOTP es obsoleto |

---

> 🚀 **Consejo final del docente:** Esta capa es donde la teoría se convierte en herramientas reales. Practicá usando `nslookup` para consultar DNS, `ipconfig /displaydns` para ver el caché, y analizá con Wireshark cómo luce un mensaje DHCP real. Ver los protocolos "en vivo" es la diferencia entre memorizar y entender de verdad.
# 📝 Cuestionario: Capa de Aplicación
### Evaluación de Conocimientos — Redes de Computadoras

> **Instrucciones:** Respondé cada pregunta antes de ver la respuesta. Para los escenarios, justificá tu elección con argumentos técnicos. Las respuestas están al final de cada sección.

---

## 🟢 Sección 1 — Conceptos Fundamentales *(Nivel Básico)*

**Pregunta 1.**
En el modelo TCP/IP, ¿cuáles tres capas del modelo OSI se consolidan en la "Capa de Aplicación"?

a) Física, Enlace y Red  
b) Red, Transporte y Sesión  
c) Sesión, Presentación y Aplicación  
d) Transporte, Sesión y Presentación  

---

**Pregunta 2.**
¿Cuál es la función principal de la **Capa de Presentación** (OSI Capa 6)?

a) Establecer y cerrar sesiones entre aplicaciones  
b) Codificar, comprimir y cifrar los datos de la capa de aplicación  
c) Enrutar paquetes entre redes  
d) Asignar direcciones IP a los hosts  

---

**Pregunta 3.**
¿Qué protocolo se usa para **asignar automáticamente** una dirección IP, máscara, gateway y DNS a un host?

a) DNS  
b) SMTP  
c) DHCP  
d) FTP  

---

**Pregunta 4.**
¿Cuál es la diferencia entre una red **cliente-servidor** y una red **Peer-to-Peer**?

a) En P2P todos los dispositivos son iguales y pueden actuar como cliente y servidor; en cliente-servidor hay roles fijos  
b) En P2P solo hay servidores; en cliente-servidor solo hay clientes  
c) En cliente-servidor los dispositivos no tienen dirección IP  
d) En P2P se usa UDP y en cliente-servidor se usa TCP  

---

**Pregunta 5.**
¿Qué protocolo se usa para **enviar** correos electrónicos?

a) POP3  
b) IMAP  
c) SMTP  
d) FTP  

---

### ✅ Respuestas — Sección 1

| # | Respuesta | Explicación |
|---|---|---|
| 1 | **c)** | Las capas de Sesión (5), Presentación (6) y Aplicación (7) del OSI se unen en la única Capa de Aplicación del modelo TCP/IP. Las capas de red y transporte tienen correspondencia directa entre ambos modelos. |
| 2 | **b)** | La Capa de Presentación tiene tres funciones: codificación/conversión de datos (ASCII, EBCDIC), compresión y cifrado/descifrado. La Capa de Sesión se encarga de crear y mantener diálogos. |
| 3 | **c)** | DHCP (Dynamic Host Configuration Protocol) asigna dinámicamente IP, máscara, gateway y DNS a los hosts. DNS resuelve nombres; SMTP envía correo; FTP transfiere archivos. |
| 4 | **a)** | En P2P todos los dispositivos son iguales ("peers") y los roles de cliente/servidor cambian según quién hace la solicitud. Ambos pueden iniciar conversaciones. |
| 5 | **c)** | SMTP (Simple Mail Transfer Protocol, puerto 25) es el protocolo de **envío** de correos. POP3 e IMAP son para **recibir/leer** correos desde un servidor. |

---

## 🟡 Sección 2 — Protocolos y Puertos *(Nivel Intermedio)*

**Pregunta 6.**
Un administrador necesita acceder remotamente a la línea de comandos de un router. ¿Qué protocolo debería usar para garantizar seguridad en la comunicación?

a) Telnet (puerto 23)  
b) FTP (puerto 21)  
c) SSH (puerto 22)  
d) HTTP (puerto 80)  

---

**Pregunta 7.**
¿Cuál es la diferencia principal entre **POP3** e **IMAP** para la recepción de correos?

a) POP3 usa TCP y IMAP usa UDP  
b) POP3 descarga los correos al cliente (y los borra del servidor); IMAP los mantiene en el servidor y sincroniza en todos los dispositivos  
c) POP3 es para enviar correos e IMAP para recibirlos  
d) IMAP es más antiguo y POP3 es el estándar actual  

---

**Pregunta 8.**
¿Qué tipo de registro DNS deberías consultar para saber cuál es el servidor de correo de un dominio?

a) Registro A  
b) Registro NS  
c) Registro CNAME  
d) Registro MX  

---

**Pregunta 9.**
¿Cuál es la secuencia correcta del proceso DORA de DHCP?

a) Discover → Acknowledge → Offer → Request  
b) Discover → Offer → Request → Acknowledge  
c) Request → Discover → Offer → Acknowledge  
d) Offer → Discover → Acknowledge → Request  

---

**Pregunta 10.**
¿Para qué sirve el comando `ipconfig /flushdns` en Windows?

a) Para asignar una nueva IP al dispositivo  
b) Para consultar manualmente un servidor DNS  
c) Para limpiar el caché de respuestas DNS almacenadas localmente  
d) Para renovar el contrato de dirección DHCP  

---

### ✅ Respuestas — Sección 2

**Pregunta 6 → c) SSH (puerto 22)**

SSH (Secure Shell) cifra toda la comunicación, protegiendo las credenciales y los comandos transmitidos. Telnet (puerto 23) hace exactamente lo mismo pero **sin cifrado** — todo viaja en texto claro y puede ser interceptado. En redes profesionales, Telnet está prácticamente obsoleto.

---

**Pregunta 7 → b) POP3 descarga; IMAP sincroniza**

Con **POP3**: el correo se descarga a tu dispositivo y generalmente se borra del servidor. Si leés desde tu laptop, no lo verás en tu celular.

Con **IMAP**: el correo vive en el servidor. Todos tus dispositivos (laptop, celular, tablet) ven exactamente el mismo estado de tu bandeja. Por eso hoy IMAP domina en servicios como Gmail y Outlook.

---

**Pregunta 8 → d) Registro MX**

El registro **MX** (Mail Exchange) mapea un nombre de dominio a sus servidores de correo. Por ejemplo, el registro MX de `gmail.com` apunta a `smtp.google.com`. Los otros registros tienen funciones distintas:
- **A** → dirección IPv4 del host
- **NS** → servidor DNS autorizado del dominio
- **CNAME** → alias de otro nombre

---

**Pregunta 9 → b) Discover → Offer → Request → Acknowledge**

```
D ─ Discover:    El cliente broadcast "¿Hay algún servidor DHCP?"
O ─ Offer:       El servidor responde "Te ofrezco la IP X.X.X.X"
R ─ Request:     El cliente acepta "Quiero esa dirección"
A ─ Acknowledge: El servidor confirma "Es tuya por N horas"
```
El acrónimo **DORA** es la forma estándar de recordar este proceso.

---

**Pregunta 10 → c) Limpiar el caché DNS local**

`ipconfig /flushdns` borra todas las entradas almacenadas temporalmente en el caché DNS local. Es útil cuando:
- Un sitio cambió de IP y tu equipo sigue yendo a la antigua
- Tenés problemas de resolución de nombres
- Querés forzar una consulta fresca al servidor DNS

El complemento `ipconfig /displaydns` te muestra el contenido del caché antes de limpiarlo.

---

## 🔴 Sección 3 — Análisis, Diseño y Escenarios *(Nivel Avanzado)*

**Pregunta 11.**
La capa de sesión puede configurar el diálogo en modo **full-duplex** o **half-duplex**. ¿Cuál es la diferencia y cuál aplica en una videollamada?

a) Full-duplex: ambos hablan al mismo tiempo / Half-duplex: uno a la vez. Una videollamada usa half-duplex.  
b) Full-duplex: ambos hablan al mismo tiempo / Half-duplex: uno a la vez. Una videollamada usa full-duplex.  
c) Ambos son lo mismo en la práctica moderna  
d) Full-duplex es más lento porque divide el ancho de banda  

---

**Pregunta 12.**
¿Por qué los **servidores, impresoras y gateways** deben tener dirección IP estática en lugar de usar DHCP?

a) Porque DHCP no funciona con esos dispositivos  
b) Porque si su IP cambia cada vez que se reinician, otros dispositivos no podrían encontrarlos de forma confiable  
c) Porque las IPs estáticas son más seguras que las dinámicas  
d) Porque DHCP solo funciona con dispositivos móviles  

---

**Pregunta 13.**
Un usuario reporta que puede acceder a sitios web usando su dirección IP directamente (`https://142.250.65.46`) pero no usando el nombre (`https://google.com`). ¿Cuál es el diagnóstico más probable?

a) El problema está en el servidor web de Google  
b) El cable de red está defectuoso  
c) El servicio DNS no está funcionando correctamente  
d) El protocolo HTTP está deshabilitado  

---

**Pregunta 14.**
¿Cuál es la ventaja de la **Caché DNS** y cuál sería un escenario donde podría causar problemas?

*(Pregunta de desarrollo — respondé en 3-4 oraciones)*

---

**Pregunta 15.**
Un registro **CNAME** en DNS apunta `www.empresa.com` hacia `empresa.com`. ¿Por qué esto es útil? ¿Qué pasaría si la IP del servidor cambia?

---

**Pregunta 16 — Escenario de diseño empresarial** 🏢

La empresa "TechCR" está configurando su red interna. Tienen:
- 200 computadoras de empleados
- 5 servidores web
- 3 impresoras de red
- 1 router de salida a Internet
- 1 servidor de correo

Para cada grupo de dispositivos, indicá si deben usar **DHCP o IP estática** y justificá la elección técnicamente.

---

**Pregunta 17.**
¿Cuál es la diferencia técnica entre **PAP** y **CHAP** como protocolos de autenticación? ¿Cuál es más seguro y por qué?

---

**Pregunta 18 — Escenario integrador** 🔍

Un usuario en la empresa escribe `https://intranet.techcr.com` en su navegador. Describí paso a paso qué protocolos de capa de aplicación intervienen desde que presiona Enter hasta que ve la página cargada en pantalla. Considerá que es la primera vez que visita ese sitio hoy.

---

### ✅ Respuestas — Sección 3

**Pregunta 11 → b) Full-duplex: ambos al mismo tiempo / videollamada = full-duplex**

- **Full-duplex**: Ambas partes pueden enviar y recibir datos simultáneamente. Como una conversación telefónica normal.
- **Half-duplex**: Solo uno puede transmitir a la vez. Como una radio walkie-talkie donde decís "cambio" para ceder el turno.

Una videollamada **requiere full-duplex**: mientras estás hablando, también querés ver y escuchar al otro. El half-duplex haría imposible interrumpir o solapar la conversación naturalmente.

---

**Pregunta 12 → b) Si su IP cambia, otros no pueden encontrarlos**

Cuando un cliente quiere imprimir, busca la impresora por su IP fija. Si esa IP cambiara cada vez que la impresora se reinicia, cada vez habría que reconfigurar todos los que la usan. Lo mismo aplica a servidores: si la IP de tu servidor web cambia, las DNS dejarían de apuntar correctamente. La **previsibilidad** es la razón técnica de las IPs estáticas en infraestructura.

---

**Pregunta 13 → c) El servicio DNS no está funcionando**

Si la IP directa funciona pero el nombre no, el problema está exclusivamente en la resolución de nombres: el sistema no puede traducir `google.com` a su dirección IP. La red funciona bien (por eso la IP directa conecta). Solución: verificar la configuración del servidor DNS asignado y usar `nslookup` para diagnosticar.

---

**Pregunta 14 — Caché DNS:**

**Ventaja:** La caché DNS almacena temporalmente las respuestas a consultas anteriores. Cuando volvés a visitar `google.com`, tu equipo ya sabe la IP y no necesita consultar el servidor DNS de nuevo — la respuesta es instantánea. Esto reduce la latencia y la carga en los servidores DNS.

**Escenario problemático:** Si una empresa migra su sitio web a nuevos servidores con diferente IP, algunos usuarios seguirán yendo a la IP antigua que tienen en caché, aunque el DNS ya fue actualizado. En ese caso, `ipconfig /flushdns` fuerza al equipo a consultar el servidor DNS actualizado y obtener la IP correcta.

---

**Pregunta 15 — Utilidad del CNAME:**

El CNAME permite que `www.empresa.com` sea un **alias** de `empresa.com`. Si la IP del servidor cambia, solo hay que actualizar el registro **A** de `empresa.com` — el CNAME sigue apuntando a `empresa.com` y automáticamente hereda el cambio. Sin CNAME, habría que actualizar múltiples registros A por separado, lo que aumenta el riesgo de errores y olvidos. Es una práctica de **administración DRY** (Don't Repeat Yourself) aplicada a DNS.

---

**Pregunta 16 — Diseño de red TechCR:**

| Dispositivo | Asignación | Justificación técnica |
|---|---|---|
| **200 computadoras de empleados** | **DHCP** | Cambian de ubicación, se conectan y desconectan. No importa qué IP tienen; DHCP facilita la gestión masiva sin intervención manual. |
| **5 servidores web** | **IP Estática** | Los registros DNS apuntan a su IP. Si cambia, los usuarios no pueden encontrarlos. Requieren disponibilidad predecible y constante. |
| **3 impresoras de red** | **IP Estática** | Todos los equipos deben configurarse con la IP de cada impresora. Si cambia, habría que reconfigurar todos los clientes. |
| **1 router de salida** | **IP Estática** | Es el default gateway de toda la red. Si su IP cambia, todos los dispositivos dejarían de tener salida a Internet hasta reconfigurar. |
| **1 servidor de correo** | **IP Estática** | El registro MX del DNS apunta a él. Además, otros servidores de correo externos necesitan conocer su IP para entregar mensajes. |

---

**Pregunta 17 — PAP vs CHAP:**

| Característica | PAP | CHAP |
|---|---|---|
| Método | Envía usuario y contraseña en texto claro | Usa un "desafío-respuesta" criptográfico |
| Contraseña en la red | Sí, visible | Nunca viaja por la red |
| Vulnerabilidad | Interceptable fácilmente | Muy resistente a intercepción |
| Seguridad | ❌ Baja | ✔️ Alta |

**CHAP es más seguro** porque funciona así: el servidor envía un "desafío" (número aleatorio), el cliente combina ese desafío con su contraseña usando una función hash, y envía solo el resultado. El servidor hace el mismo cálculo y compara. Si coincide, la autenticación es exitosa — **sin que la contraseña haya viajado nunca por la red**.

---

**Pregunta 18 — Flujo integrador de protocolos:**

Cuando el usuario escribe `https://intranet.techcr.com` y presiona Enter:

1. **DNS (puerto 53, UDP):** El navegador necesita saber la IP de `intranet.techcr.com`. Verifica primero el caché DNS local. Como es la primera visita del día, no hay caché → hace una consulta UDP al servidor DNS configurado. El servidor responde con la IP del servidor de intranet (ej: `10.0.0.10`).

2. **TCP Three-Way Handshake (Capa de Transporte):** Con la IP resuelta, el navegador inicia una conexión TCP al servidor en el puerto **443** (HTTPS): SYN → SYN-ACK → ACK.

3. **TLS/SSL Handshake (Capa de Presentación):** Como es HTTPS, se negocia el cifrado. El servidor presenta su certificado digital, se acuerda un algoritmo de cifrado y se establece la clave de sesión. A partir de aquí, todo viaja cifrado.

4. **HTTP (puerto 443, dentro del túnel TLS):** El navegador envía una solicitud HTTP GET al servidor: `GET / HTTP/1.1 Host: intranet.techcr.com`. El servidor procesa la solicitud y responde con el HTML de la página.

5. **Capa de Presentación (decodificación):** El navegador recibe los datos cifrados, los descifra con la clave de sesión TLS, y si el HTML incluye recursos comprimidos (gzip), los descomprime.

6. **Capa de Aplicación (render):** El navegador interpreta el HTML, CSS y JavaScript y muestra la página al usuario.

> 💡 En todo este proceso intervinieron: DNS, TCP, TLS (Presentación), HTTP y posiblemente DHCP (para tener la IP en primer lugar). La capa de aplicación no trabaja sola — orquesta múltiples capas simultáneamente.

---

## 📊 Tabla de Autoevaluación

| Puntaje | Nivel | ¿Qué hacer? |
|---|---|---|
| 0 – 5 | 🔴 Inicial | Revisá las secciones de DNS, DHCP y tipos de protocolos en la guía |
| 6 – 10 | 🟡 En desarrollo | Buen manejo básico; practicá identificar protocolos por puerto y función |
| 11 – 15 | 🟢 Competente | Sólido conocimiento; reforzá los escenarios de diseño y diagnóstico |
| 16 – 18 | 🏆 Avanzado | Listo para diseñar y diagnosticar redes empresariales reales |

---

> 💬 **Nota del docente:** La pregunta 18 es la más completa del cuestionario porque integra todo lo que aprendiste: DNS, TCP, TLS (Presentación), HTTP. En un examen de certificación o entrevista técnica, esta capacidad de trazar el flujo completo de una comunicación desde cero es lo que distingue a quien realmente entiende redes de quien solo memorizó definiciones.
