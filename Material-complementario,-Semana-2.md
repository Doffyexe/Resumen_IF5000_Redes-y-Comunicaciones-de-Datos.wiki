# Resumen pedagógico — Material complementario, Semana 2
## IF6000 Redes en los Negocios · ¿Cómo se nombran los equipos en una red?
### hostname · hosts · lmhosts · localhost

> **¿Qué vas a aprender?** Cómo un dispositivo obtiene su nombre y cómo ese nombre se traduce (o no) a una dirección IP. Son cuatro conceptos que usamos a diario sin pensarlo y que sirven de base para entender el DNS más adelante en el curso.

---

## Punto de partida

En la Semana 2 trabajamos con rutas y con la documentación y administración de la red. Ahora damos un paso al lado: las personas recordamos **nombres**, pero las redes funcionan con **direcciones IP**. Este material explica los cuatro elementos que conectan ambos mundos a nivel local.

**Pregunta para pensar:** ¿alguna vez escribiste `localhost:3000` en el navegador? Al final de este resumen sabrás exactamente qué pasa detrás de esa palabra.

---

## 1. hostname: la identidad del equipo

Un **hostname** es la **etiqueta legible que identifica a un dispositivo** dentro de una red, para no tener que recordar su dirección IP.

**Analogía:** es como el nombre de una persona. Te dice *quién es*, pero no *dónde vive*. Por eso el hostname **no resuelve nada por sí solo**: simplemente es el nombre del equipo.

**¿Por qué importa?**
- Facilita la administración, la lectura de registros (*logs*) y el diagnóstico de problemas.
- Forma parte de la documentación estándar de la red (tema 5.6.1).
- Debe ser **único** dentro de la red y seguir una **convención de nombres clara**.

**Ejemplo de convención:**

| Nombre | Sede | Tipo de equipo | Número |
|---|---|---|---|
| `LIB-RTR01` | LIB (Liberia) | RTR (router) | 01 |
| `LIB-SW01` | LIB (Liberia) | SW (switch) | 01 |

### hostname en la práctica

En Cisco IOS se configura en el modo de configuración global, y el prompt cambia de inmediato:

```
Router> enable
Router# configure terminal
Router(config)# hostname LIB-RTR01
LIB-RTR01(config)#
```

En una computadora se consulta así:

| Sistema operativo | Comando |
|---|---|
| Windows (CMD) | `hostname` |
| Linux | `hostname` o `hostnamectl` |
| macOS | `scutil --get ComputerName` |

---

## 2. El archivo hosts: el "abuelo" del DNS

### Un poco de historia

Antes de 1983, Internet (entonces ARPANET) **no tenía DNS**. Existía un único archivo, **HOSTS.TXT**, mantenido de forma centralizada por el **Stanford Research Institute**, con el nombre y la IP de cada equipo conectado. Cada equipo debía descargar periódicamente una copia actualizada.

Cuando la red creció a miles de equipos, ese modelo dejó de ser sostenible y en **1983 nació el DNS**.

Sin embargo, la idea de tener una **copia local** nunca desapareció: sigue viva hoy como el archivo **hosts** que todos los sistemas operativos traen por defecto.

**Analogía:** el archivo hosts es como la **agenda de contactos personal** de tu teléfono, mientras que el DNS es la **guía telefónica** de todo el país. Tu agenda solo sirve en tu teléfono, pero la consultas primero.

### ¿Dónde está y cómo se escribe?

| Sistema | Ubicación |
|---|---|
| Windows | `C:\Windows\System32\drivers\etc\hosts` |
| Linux / macOS | `/etc/hosts` |

**Formato:** `<dirección IP>   <hostname>   [alias]` → **primero la IP, después el nombre.**

```
127.0.0.1        localhost
192.168.20.10    servidor-reservas
192.168.20.15    camaras
```

### ¿Para qué se usa hoy?

- **Probar un sitio web nuevo** en el propio equipo antes de publicarlo.
- **Bloquear dominios** de publicidad o sitios maliciosos, apuntándolos a `127.0.0.1`.
- **Anular temporalmente el DNS** para hacer pruebas, sin tocar el servidor DNS real.

> **Importante:** el archivo hosts es **local**. Lo que escribas ahí solo afecta al equipo donde está el archivo, no al resto de la red.

---

## 3. lmhosts: el "primo" exclusivo de Windows

**lmhosts** es un archivo estático, **exclusivo de Windows**, que resuelve **nombres NetBIOS** (no hostnames de DNS) a direcciones IP.

- **Ubicación:** `C:\Windows\System32\drivers\etc\lmhosts.sam`. Ese archivo es solo una **plantilla de ejemplo**; para activarlo hay que **guardarlo sin extensión**, como `lmhosts`.
- **Origen:** es tecnología **heredada** de las redes Windows anteriores a Active Directory (grupos de trabajo con NetBIOS sobre TCP/IP).

### hosts vs. lmhosts

| | hosts | lmhosts |
|---|---|---|
| **Resuelve** | Nombres de host / DNS | Nombres NetBIOS |
| **Sistema operativo** | Todos | Solo Windows |
| **Vigencia** | Activa y frecuente | Legado, poco usada hoy |

---

## 4. localhost: el equipo que se apunta a sí mismo

**localhost** es un **nombre reservado** que **siempre** se refiere al propio dispositivo, sin importar a qué red esté conectado.

- Se traduce a la **dirección de loopback**: `127.0.0.1` en IPv4 y `::1` en IPv6.
- Ya viene **definido por defecto dentro del archivo hosts** de cualquier sistema operativo.

**¿Para qué sirve?**
- Probar un servidor web o una aplicación en el propio equipo antes de publicarla.
- Verificar que la **pila TCP/IP** del equipo funciona, sin depender de una tarjeta de red física ni de Internet.

**Analogía:** localhost es un **espejo**. El tráfico que se envía a localhost **nunca sale del equipo**: da la vuelta dentro de su propia pila de red y regresa.

> **Respuesta a la pregunta inicial:** cuando escribes `localhost:3000`, el navegador busca un programa que esté atendiendo en el **puerto 3000 de tu propia computadora**. Nada sale a la red.

---

## 5. Los cuatro conceptos juntos

| Concepto | ¿Qué hace? | ¿Dónde vive? | Alcance |
|---|---|---|---|
| **hostname** | Es el nombre del propio dispositivo (no resuelve nada) | Configuración del SO o del router | Se anuncia a la red |
| **hosts** | Nombres de host → IP | Archivo de texto local | Solo el equipo donde está el archivo |
| **lmhosts** | Nombres NetBIOS → IP | Archivo de texto local (solo Windows) | Solo el equipo donde está el archivo |
| **localhost** | Nombre reservado → 127.0.0.1 / ::1 | Definido dentro del archivo hosts | Siempre el propio equipo |

**Truco para recordarlo:**
- **hostname** = *quién soy*.
- **hosts** = *mi agenda de contactos*.
- **lmhosts** = *la agenda antigua de Windows*.
- **localhost** = *el espejo*.

---

## 6. Ejercicio resuelto: Hotel Rincón Guanacasteco

Un pequeño hotel en Liberia tiene una red interna con varios servidores. El dueño quiere que el personal acceda a ellos **por nombre** y no memorizando direcciones IP.

### Parte A — Relacionar conceptos

| Concepto | Definición |
|---|---|
| hostname | Etiqueta legible que identifica a un dispositivo en la red. |
| hosts | Archivo de texto que mapea nombres de host a IP de forma manual. |
| lmhosts | Archivo que resuelve nombres NetBIOS a IP en Windows. |
| localhost | Nombre reservado que siempre apunta al propio equipo (127.0.0.1). |

### Parte B — Completar el archivo hosts

Datos: servidor de reservas `192.168.20.10`, servidor de cámaras `192.168.20.15`, impresora de recepción `192.168.20.20`.

```
192.168.20.10   reservas
192.168.20.15   camaras
192.168.20.20   impresora
```

### Parte C — Análisis del caso localhost

**Escenario:** un desarrollador prueba el sitio de reservas en su laptop con `http://localhost:8080` y funciona. Le pasa esa dirección a un colega, pero el colega no logra conectarse.

**Explicación:** `localhost` siempre apunta al **propio** equipo. Cuando el colega escribe esa dirección, su navegador busca el servidor **en su propia computadora**, no en la del desarrollador, y ahí no hay nada.

**¿Cómo se soluciona?** El desarrollador debe compartir la **IP real de su laptop** en la red local (por ejemplo, `http://192.168.20.x:8080`) o desplegar el sitio en un **servidor de pruebas compartido**.

---

## Lo esencial

1. **hostname** identifica al dispositivo; no resuelve nada por sí solo.
2. **hosts** resuelve nombres a IP de forma local y manual: es el antecesor del DNS.
3. **lmhosts** hace lo mismo que hosts, pero para nombres NetBIOS y solo en Windows.
4. **localhost** es el espejo: siempre apunta al propio equipo.

Estos cuatro conceptos son la base sobre la que, más adelante en el curso, se construye la resolución de nombres a gran escala: el **DNS**.

---

# Quiz de repaso

**Instrucciones:** selecciona **una sola** respuesta correcta en cada pregunta. La clave de respuestas está al final del documento.

**1. ¿Qué es un hostname?**

- a) Un archivo que traduce nombres a direcciones IP
- b) Nombre legible que identifica a un equipo
- c) La dirección de loopback del propio equipo
- d) Un nombre NetBIOS registrado en un servidor

**2. ¿Cuál de los cuatro conceptos NO resuelve nombres, sino que ES el nombre del dispositivo?**

- a) `hosts`
- b) `lmhosts`
- c) `localhost`
- d) `hostname`

**3. ¿Qué requisito debe cumplir un hostname dentro de una red?**

- a) Ser único y seguir una convención clara
- b) Coincidir con la dirección IP del equipo
- c) Estar escrito siempre en letras minúsculas
- d) Ser igual al nombre del usuario del equipo

**4. En la convención LIB-RTR01, ¿qué representa la parte "RTR"?**

- a) La sede donde está el equipo
- b) El número del equipo
- c) El tipo de equipo (router)
- d) La red a la que se conecta

**5. ¿Cuál es un beneficio de configurar hostnames claros?**

- a) Aumenta la velocidad de transmisión de la red
- b) Elimina la necesidad de direcciones IP
- c) Reemplaza por completo al servidor DNS
- d) Facilita la administración y el diagnóstico

**6. En Cisco IOS, ¿en qué modo se ejecuta el comando hostname LIB-RTR01?**

- a) Configuración global
- b) Modo privilegiado
- c) Modo usuario
- d) Configuración de interfaz

**7. ¿Qué sucede en el router inmediatamente después de ejecutar hostname LIB-RTR01?**

- a) El router se reinicia para aplicar el cambio
- b) El prompt cambia a LIB-RTR01(config)#
- c) Se crea una entrada nueva en el archivo hosts
- d) La interfaz principal cambia de dirección IP

**8. ¿Qué comando muestra el nombre de un equipo en la consola CMD de Windows?**

- a) `ipconfig`
- b) `scutil --get ComputerName`
- c) `hostname`
- d) `nslookup`

**9. ¿Qué comando se usa en macOS para consultar el nombre del equipo?**

- a) `scutil --get ComputerName`
- b) `hostnamectl set-hostname`
- c) `show running-config hostname`
- d) `ipconfig /all`

**10. En Linux, además de hostname, ¿qué otro comando permite consultar el nombre del equipo?**

- a) `lmhosts`
- b) `scutil`
- c) `ipconfig /all`
- d) `hostnamectl`

**11. Antes de la existencia del DNS, ¿cómo se resolvían los nombres en ARPANET?**

- a) Con un servidor DNS por cada universidad
- b) Con el protocolo NetBIOS sobre TCP/IP
- c) Con un único archivo llamado HOSTS.TXT
- d) Con la dirección de loopback de cada equipo

**12. ¿Qué institución mantenía el archivo HOSTS.TXT?**

- a) El Instituto Tecnológico de Massachusetts
- b) El Stanford Research Institute
- c) La Universidad de California
- d) Microsoft Corporation

**13. ¿Por qué se creó el DNS en 1983?**

- a) Porque Windows necesitaba nombres NetBIOS
- b) Porque el archivo hosts desapareció de los equipos
- c) Porque los routers no aceptaban hostnames
- d) Porque el archivo único dejó de ser sostenible

**14. ¿Qué pasó con la idea del archivo hosts después de la llegada del DNS?**

- a) Sobrevive como un archivo local en cada equipo
- b) Desapareció de los sistemas operativos modernos
- c) Se convirtió en el servidor DNS principal
- d) Solo existe en los routers Cisco

**15. ¿Cuál es la ubicación del archivo hosts en Windows?**

- a) `C:\Windows\hosts`
- b) `/etc/hosts`
- c) `C:\Windows\System32\drivers\etc\hosts`
- d) `C:\Program Files\Common Files\etc\hosts`

**16. ¿Cuál es la ubicación del archivo hosts en Linux y macOS?**

- a) `/usr/hosts`
- b) `/var/hosts`
- c) `/etc/hosts`
- d) `/home/hosts`

**17. ¿Cuál es el formato correcto de una línea del archivo hosts?**

- a) <hostname>  <dirección IP>
- b) <dirección IP>  <hostname>  [alias]
- c) <alias>  <hostname>  <dirección IP>
- d) <hostname>  <máscara>  <dirección IP>

**18. ¿Cuál de las siguientes líneas del archivo hosts está escrita correctamente?**

- a) reservas 192.168.20.10
- b) reservas = 192.168.20.10
- c) `192.168.20.10: reservas`
- d) `192.168.20.10   reservas`

**19. ¿Cómo se usa el archivo hosts para bloquear un dominio de publicidad?**

- a) Apuntando el dominio a 127.0.0.1
- b) Borrando el dominio del servidor DNS
- c) Cambiando el hostname del equipo
- d) Renombrando el archivo a hosts.sam

**20. ¿Qué ventaja tiene el archivo hosts para hacer pruebas?**

- a) Cambia la IP de todos los equipos de la red
- b) Modifica el DNS de toda la organización
- c) Anula el DNS sin tocar el servidor real
- d) Registra automáticamente los nombres NetBIOS

**21. ¿Cuál es el alcance de una entrada agregada al archivo hosts?**

- a) Todos los equipos de la misma LAN
- b) Solo el equipo donde está el archivo
- c) Todos los equipos que usen el mismo DNS
- d) Todos los routers de la organización

**22. ¿Qué tipo de nombres resuelve el archivo lmhosts?**

- a) Nombres de dominio de Internet
- b) Nombres de host de Linux
- c) Nombres de routers Cisco
- d) Nombres NetBIOS

**23. ¿En qué sistemas operativos se utiliza el archivo lmhosts?**

- a) En Windows, Linux y macOS
- b) Solo en Linux
- c) Solo en Windows
- d) Solo en Cisco IOS

**24. ¿Qué hay que hacer con el archivo lmhosts.sam para activarlo?**

- a) Guardarlo sin extensión, como lmhosts
- b) Copiarlo dentro del archivo hosts del equipo
- c) Moverlo a la carpeta /etc
- d) Ejecutarlo como administrador

**25. ¿Cómo se describe la vigencia actual de lmhosts?**

- a) Es la forma principal de resolver nombres
- b) Es tecnología heredada y poco usada hoy
- c) Reemplazó al DNS en las redes modernas
- d) Es obligatoria en redes con Active Directory

**26. ¿Cuál es la principal diferencia entre hosts y lmhosts?**

- a) hosts es exclusivo de Windows y lmhosts es de Linux
- b) hosts se actualiza solo y lmhosts debe editarse a mano
- c) hosts funciona solo con IPv6 y lmhosts solo funciona con IPv4
- d) hosts resuelve nombres de host y lmhosts nombres NetBIOS

**27. ¿A qué dirección IPv4 se traduce localhost?**

- a) `192.168.0.1`
- b) `127.0.0.1`
- c) `0.0.0.0`
- d) `255.255.255.255`

**28. ¿A qué dirección IPv6 se traduce localhost?**

- a) `::1`
- b) `fe80::1`
- c) `::`
- d) `ff02::1`

**29. ¿Dónde viene definido localhost por defecto?**

- a) En el servidor DNS del proveedor de Internet
- b) En la memoria NVRAM del router
- c) Dentro del archivo hosts del sistema
- d) Dentro del archivo lmhosts.sam

**30. ¿Qué ocurre con el tráfico enviado a localhost?**

- a) Sale al router y regresa al mismo equipo
- b) Se envía al servidor DNS para ser verificado primero
- c) Se difunde a todos los equipos de la LAN
- d) Nunca sale del equipo; da la vuelta en su pila

**31. ¿Para qué sirve hacer ping a localhost?**

- a) Verificar la conexión con el servidor DNS
- b) Verificar que la pila TCP/IP del equipo funciona
- c) Medir la velocidad real de la conexión a Internet
- d) Comprobar que el cable de red está conectado

**32. Un desarrollador abre http://localhost:8080 en su laptop y funciona, pero su colega no logra abrir esa misma dirección. ¿Por qué?**

- a) Para el colega, localhost es su propio equipo
- b) El puerto 8080 está bloqueado en toda la red del hotel
- c) El colega no tiene el archivo lmhosts activado
- d) El servidor DNS del hotel no conoce el nombre localhost

---

# Clave de respuestas

| N.º | Respuesta | Justificación |
|---|---|---|
| 1 | b | El hostname es el nombre del dispositivo, en lugar de su IP. |
| 2 | d | El hostname identifica al equipo; no traduce nada por sí solo. |
| 3 | a | Debe ser único y respetar una convención de nombres. |
| 4 | c | Formato: sede (LIB) + tipo de equipo (RTR) + número (01). |
| 5 | d | Un buen nombre ayuda a administrar y a diagnosticar problemas. |
| 6 | a | Se ejecuta en Router(config)#. |
| 7 | b | El cambio se refleja de inmediato en el prompt. |
| 8 | c | hostname funciona en Windows; en Linux también existe hostnamectl. |
| 9 | a | En macOS se usa scutil --get ComputerName. |
| 10 | d | hostnamectl es propio de Linux. |
| 11 | c | Un solo archivo centralizado contenía nombres e IP. |
| 12 | b | Lo mantenía centralmente el Stanford Research Institute. |
| 13 | d | El crecimiento de la red volvió insostenible el modelo centralizado. |
| 14 | a | Todos los sistemas operativos incluyen hoy un archivo hosts local. |
| 15 | c | Está en System32\drivers\etc. |
| 16 | c | En sistemas tipo Unix está en /etc/hosts. |
| 17 | b | Primero la IP y después el nombre. |
| 18 | d | La IP va primero, separada del nombre por espacios. |
| 19 | a | El tráfico al dominio queda dirigido al propio equipo. |
| 20 | c | El cambio es local y temporal. |
| 21 | b | El archivo es local: afecta únicamente a ese equipo. |
| 22 | d | lmhosts traduce nombres NetBIOS a direcciones IP. |
| 23 | c | Es exclusivo de Windows. |
| 24 | a | lmhosts.sam es una plantilla; se activa guardándola como lmhosts. |
| 25 | b | Proviene de redes Windows anteriores a Active Directory. |
| 26 | d | Cambia el tipo de nombre que resuelve cada archivo. |
| 27 | b | Es la dirección de loopback en IPv4. |
| 28 | a | La dirección de loopback IPv6 es ::1. |
| 29 | c | Todos los sistemas lo traen en su archivo hosts. |
| 30 | d | Funciona como un espejo dentro de la propia pila de red. |
| 31 | b | No depende de la tarjeta de red ni de Internet. |
| 32 | a | El colega busca el servidor en su propia computadora; debe usarse la IP real de la laptop. |

*Distribución de respuestas correctas: a = 8, b = 8, c = 8, d = 8.*
