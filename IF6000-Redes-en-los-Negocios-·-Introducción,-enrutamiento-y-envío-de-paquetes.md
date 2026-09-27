# Resumen pedagógico — Semana 1
## IF6000 Redes en los Negocios · Introducción, enrutamiento y envío de paquetes

> **¿Qué vas a aprender?** Qué es un router y por qué importa en una empresa, cómo está construido por dentro, cómo arranca, cómo se configura por primera vez y cómo decide hacia dónde enviar cada paquete.

---

## 1. ¿Por qué estudiar el enrutamiento?

Las organizaciones trabajan con su materia prima más valiosa, la **información**, y esta viaja por redes interconectadas: redes locales (LAN), redes de área amplia (WAN) e Internet. Una oficina central, una sucursal y un centro de datos solo pueden comunicarse si algo une esas redes distintas. Ese "algo" es el **router**, y el conjunto de redes unidas por routers es lo que se conoce como la **"Red de Redes"**.

Entender el enrutamiento permite tomar mejores decisiones sobre tres aspectos clave de la infraestructura de una empresa: **continuidad** (que el servicio no se caiga), **escalabilidad** (que la red pueda crecer) y **seguridad**.

---

## 2. ¿Qué es un router?

Un router es un **dispositivo de Capa 3** (capa de red) que **interconecta redes distintas**: LAN con LAN, LAN con WAN o LAN con Internet.

**Analogía:** piensa en el router como una oficina de correos. No le importa quién escribió la carta ni qué dice; solo mira la **dirección de destino** y decide por cuál camino enviarla.

Sus ideas clave son:

- **Decide con base en la dirección IP de destino** del paquete.
- **Combina dos funciones:** el *enrutamiento* (decidir el mejor camino) y la *conmutación de paquetes* (mover el paquete hacia la interfaz de salida).
- **Funciona como gateway** (puerta de enlace): es la salida de la organización hacia el resto de las redes.

---

## 3. Componentes internos del router

Por dentro, un router se parece a una computadora. Cada componente tiene una función muy concreta:

| Componente | ¿Qué guarda o hace? | ¿Pierde datos al apagarse? |
|---|---|---|
| **CPU** | Ejecuta las instrucciones del IOS y procesa el enrutamiento. | — |
| **RAM** | Guarda la *running-config*, las tablas de enrutamiento y los búferes. | **Sí** (volátil) |
| **ROM** | Contiene el *bootstrap* y una versión mínima del IOS para recuperación. | No |
| **NVRAM** | Guarda la *startup-config*. | No |
| **Memoria Flash** | Almacena la imagen del sistema operativo IOS. | No |

**Truco para recordarlo:**
- **R**AM = **R**unning-config (lo que funciona *ahora*, y se pierde al apagar).
- **N**VRAM = la configuración que **N**o se pierde (*startup-config*).
- **F**lash = el **F**ichero del sistema operativo (IOS).

---

## 4. El proceso de arranque (bootup)

Cuando el router se enciende, sigue siempre cuatro pasos en orden:

1. **POST** (*Power-On Self Test*): revisa que el hardware funcione (CPU, memorias, interfaces). Es como un chequeo médico rápido.
2. **Bootstrap:** el código de la ROM busca dónde está el sistema operativo.
3. **Carga del IOS:** el sistema operativo se carga, generalmente desde la memoria Flash.
4. **Carga de la configuración:** se busca la *startup-config* en la NVRAM y se aplica como *running-config*.

> **Caso especial:** si **no existe** una startup-config en la NVRAM, el router entra al **diálogo de configuración inicial (Setup Mode)**.

---

## 5. Modos de operación de Cisco IOS

La interfaz de línea de comandos (CLI) está organizada por niveles, como un edificio con puertas cada vez más restringidas. **El prompt te dice dónde estás.**

| Modo | Prompt | ¿Qué permite? | ¿Cómo se entra? |
|---|---|---|---|
| Usuario | `Router>` | Consultas básicas; no permite cambios. | Al conectarse |
| Privilegiado | `Router#` | Ver toda la configuración, guardar, reiniciar. | `enable` |
| Configuración global | `Router(config)#` | Cambios que afectan a todo el equipo. | `configure terminal` |
| Sub-modos | `Router(config-if)#`, `Router(config-line)#` | Configurar una interfaz o línea específica. | `interface ...` / `line ...` |

Para retroceder: **`exit`** sube un nivel y **`end`** regresa directamente al modo privilegiado.

---

## 6. Configuración inicial básica

| Comando | Para qué sirve |
|---|---|
| `hostname R1` | Asigna el nombre del dispositivo. |
| `enable secret <clave>` | Contraseña cifrada del modo privilegiado. |
| `line console 0` → `password` → `login` | Protege el acceso por cable de consola. |
| `line vty 0 4` → `password` → `login` | Protege el acceso remoto (Telnet/SSH). |
| `banner motd # mensaje #` | Muestra un aviso legal al conectarse. |
| `service password-encryption` | Cifra las contraseñas que estaban en texto plano. |
| `copy running-config startup-config` | Guarda la configuración en la NVRAM. |

> **Error clásico:** configurar todo y olvidar el último comando. La running-config está en la RAM; si el router se reinicia sin guardar, **se pierde todo el trabajo**.

---

## 7. Configuración y verificación de interfaces

Para que una interfaz funcione hay que entrar a ella, asignarle una dirección IP y **encenderla**, porque las interfaces del router vienen apagadas:

```
R1(config)# interface g0/0/0
R1(config-if)# description Enlace a LAN de Ventas
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
```

Ejemplo de direccionamiento de la sesión:

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| PC-A | NIC | 192.168.10.10 /24 |
| R1 | G0/0/0 | 192.168.10.1 /24 |
| R1 | G0/0/1 | 10.0.0.1 /30 |
| R2 | G0/0/0 | 10.0.0.2 /30 |

Para verificar se usan `show ip interface brief` y `show running-config`. Una interfaz que funciona correctamente muestra **Status = up** y **Protocol = up**.

---

## 8. La tabla de enrutamiento

La tabla de enrutamiento es el **"mapa" del router**. Se consulta con `show ip route` y cada entrada indica:

- el **código de origen** de la ruta (cómo la aprendió);
- la **red de destino** y su máscara o prefijo;
- la **distancia administrativa y la métrica**, en formato `[DA/métrica]`;
- la **dirección del siguiente salto** (*next-hop*);
- la **interfaz de salida**.

### Códigos principales

| Código | Significado | Ejemplo |
|---|---|---|
| **C** | Red conectada directamente | `192.168.10.0/24 is directly connected, G0/0/0` |
| **L** | Local: la IP de la propia interfaz (/32) | `192.168.10.1/32 is directly connected, G0/0/0` |
| **S** | Estática | `172.16.0.0/16 [1/0] via 10.0.0.2` |
| **O** | OSPF | `10.1.1.0/24 [110/2] via 10.0.0.6` |
| **D** | EIGRP | `192.168.20.0/24 [90/156160] via 10.0.0.10` |
| **S\*** | Ruta estática por omisión | `0.0.0.0/0 [1/0] via 10.0.0.2` |

### ¿De dónde salen las rutas?

1. **Redes conectadas directamente:** se agregan solas al activar una interfaz con IP (códigos C y L).
2. **Rutas estáticas:** el administrador las escribe a mano con `ip route` (código S).
3. **Rutas dinámicas:** se aprenden de otros routers mediante protocolos como RIP, EIGRP u OSPF.

---

## 9. Determinación de ruta: la coincidencia más específica

El router compara la IP de destino con cada entrada de la tabla y elige la **coincidencia más larga** (*longest match*), es decir, la **más específica**.

**Ejemplo:** un paquete va hacia **192.168.10.35** y la tabla tiene tres candidatas:

| Entrada | ¿Coincide? | Prefijo |
|---|---|---|
| 0.0.0.0/0 | Sí (ruta por omisión, coincide con todo) | /0 |
| 192.168.0.0/16 | Sí | /16 |
| **192.168.10.0/24** | **Sí** | **/24 ← la más específica** |

**Resultado:** gana `192.168.10.0/24`.

**Analogía:** una dirección con provincia, cantón y barrio es más útil que una que solo dice "Costa Rica". El router siempre prefiere la dirección más detallada.

> Si **no hay coincidencia** y **tampoco hay ruta por omisión**, el paquete **se descarta**.

---

## 10. Conmutación de paquetes: el envío salto a salto

En cada router del camino se repite el mismo ciclo de cuatro pasos:

1. **Desencapsula:** retira el encabezado de Capa 2 de la trama recibida.
2. **Consulta la tabla:** busca la coincidencia más específica para la IP de destino.
3. **Reencapsula:** crea un nuevo encabezado de Capa 2 para el siguiente salto.
4. **Reenvía:** envía el paquete por la interfaz de salida.

En un trayecto PC-1 → R1 → R2 → R3 → PC-2 se generan **cuatro tramas distintas**, una por cada tramo.

> **Idea clave:** las **direcciones IP de origen y destino no cambian** durante todo el viaje; lo que se **reescribe en cada salto es el encabezado de Capa 2**. Es como un paquete de encomienda que cambia de camión en cada centro de distribución, pero conserva siempre la misma etiqueta de destino.

---

## 11. Ideas clave para llevarse

1. Un router **interconecta redes** y **decide el mejor camino** usando su tabla de enrutamiento.
2. La tabla se llena con rutas **conectadas, estáticas y dinámicas**, cada una con su código.
3. Enviar un paquete combina **determinación de ruta** (coincidencia más específica) y **conmutación** (desencapsular y reencapsular en cada salto).
4. Lo que no se guarda con `copy running-config startup-config` **se pierde al reiniciar**.

**Próxima sesión:** enrutamiento estático (tema 5.3): rutas por siguiente salto, por interfaz de salida, rutas por omisión y rutas de resumen.

---

## Referencias de la sesión

- Ariganello, E. (2016). *Redes Cisco. Guía para la certificación CCNA Routing y Switching* (4.ª ed.). Ra-Ma.
- Cisco Networking Academy. *CCNA v7 — Introduction to Networks (ITN) y Enterprise Networking (ENSA)*, módulo de conceptos de enrutamiento.
- Tanenbaum, A. S. (2021). *Computer networks* (6.ª ed., global). Pearson.

---

# Quiz de repaso

**Instrucciones:** selecciona **una sola** respuesta correcta en cada pregunta. La clave de respuestas está al final del documento.

**1. ¿En qué capa del modelo OSI opera principalmente un router?**

- a) Capa 1 (física)
- b) Capa 2 (enlace de datos)
- c) Capa 3 (red)
- d) Capa 4 (transporte)

**2. ¿Con base en qué dato toma un router la decisión de envío de un paquete?**

- a) La dirección IP de destino
- b) La dirección MAC de origen
- c) La dirección IP de origen
- d) El número de puerto de origen

**3. ¿Qué dos funciones esenciales combina un router?**

- a) Enrutamiento y asignación de direcciones MAC
- b) Conmutación de tramas y filtrado de puertos
- c) Cifrado de datos y compresión de paquetes
- d) Enrutamiento y conmutación de paquetes

**4. ¿Qué papel cumple el router respecto a la red de una organización?**

- a) Almacena la información y los archivos de la organización
- b) Es el gateway que conecta la organización con otras redes
- c) Une los equipos de una misma LAN sin salir de ella
- d) Bloquea todo el tráfico que llega desde Internet

**5. ¿Qué componente ejecuta las instrucciones del IOS y procesa el enrutamiento?**

- a) CPU
- b) RAM
- c) NVRAM
- d) Memoria Flash

**6. ¿En qué memoria se almacena la running-config?**

- a) NVRAM
- b) ROM
- c) Memoria Flash
- d) RAM

**7. ¿Cuál es una característica de la memoria RAM del router?**

- a) Conserva su contenido al reiniciar el equipo
- b) Guarda de forma permanente la imagen del IOS
- c) Pierde su contenido al apagarse el equipo
- d) Contiene el código bootstrap de arranque

**8. ¿Qué memoria guarda la startup-config?**

- a) RAM
- b) NVRAM
- c) ROM
- d) Memoria Flash

**9. ¿Dónde se almacena normalmente la imagen del sistema operativo IOS?**

- a) ROM
- b) NVRAM
- c) RAM
- d) Memoria Flash

**10. ¿Qué contiene la memoria ROM de un router?**

- a) El bootstrap y un IOS mínimo para recuperación
- b) La running-config y las tablas de enrutamiento
- c) La startup-config y sus archivos de respaldo
- d) La imagen completa del IOS y sus actualizaciones

**11. ¿Cuál es el primer paso del proceso de arranque de un router?**

- a) Carga del IOS
- b) Bootstrap
- c) POST
- d) Carga de la configuración

**12. ¿Cuál es el propósito del POST?**

- a) Cargar el sistema operativo desde la Flash
- b) Verificar el hardware del router
- c) Buscar la configuración en la NVRAM
- d) Aplicar la configuración de las interfaces

**13. ¿Cuál es el orden correcto del proceso de arranque?**

- a) POST → bootstrap → carga del IOS → carga de configuración
- b) Bootstrap → POST → carga de configuración → carga del IOS
- c) POST → carga del IOS → bootstrap → carga de configuración
- d) Carga del IOS → POST → bootstrap → carga de configuración

**14. ¿Qué ocurre si el router no encuentra una startup-config en la NVRAM?**

- a) Se apaga por falta de una configuración válida
- b) Carga la running-config guardada en la Flash
- c) Ingresa al diálogo de configuración inicial
- d) Usa la configuración almacenada en la ROM

**15. Durante el arranque, ¿qué sucede con la startup-config?**

- a) Se copia de la RAM y se guarda en la NVRAM
- b) Se borra de la NVRAM y se crea una nueva
- c) Se carga desde la ROM y se guarda en la Flash
- d) Se lee de la NVRAM y se aplica como running-config

**16. ¿Qué modo indica el prompt Router#?**

- a) Modo usuario
- b) Modo privilegiado
- c) Configuración global
- d) Configuración de interfaz

**17. ¿Qué comando permite pasar del modo usuario al modo privilegiado?**

- a) configure terminal
- b) login
- c) exit
- d) enable

**18. ¿Cuál es el prompt del modo de configuración global?**

- a) Router(config)#
- b) Router#
- c) Router>
- d) Router(config-if)#

**19. ¿Qué hace el comando hostname R1?**

- a) Asigna la dirección IP del router R1
- b) Asigna el nombre R1 al dispositivo
- c) Crea un usuario llamado R1
- d) Define una ruta hacia el router R1

**20. ¿Qué comando establece una contraseña cifrada para el modo privilegiado?**

- a) enable password
- b) service password-encryption
- c) enable secret
- d) line console 0

**21. ¿Qué tipo de acceso protege la configuración de line vty 0 4?**

- a) El acceso remoto por Telnet o SSH
- b) El acceso físico por cable de consola
- c) El acceso al modo de configuración global
- d) El acceso a las interfaces Gigabit Ethernet

**22. ¿Qué hace el comando service password-encryption?**

- a) Crea una contraseña para el modo privilegiado
- b) Elimina las contraseñas guardadas en el equipo
- c) Obliga a usar SSH en todas las conexiones
- d) Cifra las contraseñas que están en texto plano

**23. ¿Para qué se utiliza el comando banner motd?**

- a) Asignar una descripción a una interfaz
- b) Cambiar el nombre del dispositivo
- c) Mostrar un aviso legal al conectarse
- d) Guardar la configuración en la NVRAM

**24. ¿Qué comando guarda la configuración de forma permanente?**

- a) copy startup-config running-config
- b) copy running-config startup-config
- c) show running-config
- d) copy running-config flash

**25. Un técnico configura un router, no guarda y lo reinicia. ¿Qué ocurre?**

- a) Se conservan, porque la running-config está en la NVRAM
- b) Se conservan, porque el IOS se guarda en la Flash
- c) Se pierden, porque la running-config estaba en la RAM
- d) Se pierden, porque la ROM borra la configuración

**26. ¿Qué comando activa una interfaz del router?**

- a) no shutdown
- b) shutdown
- c) interface g0/0/0
- d) enable

**27. Con show ip interface brief, ¿cuál es el estado esperado de una interfaz operativa?**

- a) Status = down, Protocol = up
- b) Status = up, Protocol = up
- c) Status = up, Protocol = down
- d) Status = administratively down, Protocol = down

**28. En la tabla de enrutamiento, ¿qué representa una ruta con código L?**

- a) Una ruta aprendida mediante un protocolo dinámico
- b) Una red conectada directamente a una interfaz
- c) Una ruta definida manualmente por el administrador
- d) La dirección IP asignada a la propia interfaz

**29. ¿Qué representa la entrada S* 0.0.0.0/0 via 10.0.0.2?**

- a) Una ruta OSPF hacia todas las redes
- b) Una ruta estática por omisión
- c) Una red conectada directamente
- d) Una ruta local de la interfaz

**30. En la entrada O 10.1.1.0/24 [110/2] via 10.0.0.6, ¿qué representa el valor 110?**

- a) La distancia administrativa
- b) La métrica de la ruta
- c) El número de saltos al destino
- d) El prefijo de la red de destino

**31. ¿Cómo se agregan las rutas dinámicas a la tabla de enrutamiento?**

- a) Al activar una interfaz con dirección IP
- b) Mediante el comando ip route del administrador
- c) Al copiar la startup-config en la RAM
- d) Mediante protocolos como RIP, EIGRP u OSPF

**32. Un paquete va hacia 192.168.10.35 y la tabla tiene 0.0.0.0/0, 192.168.0.0/16 y 192.168.10.0/24. ¿Qué ruta se usa?**

- a) 0.0.0.0/0
- b) 192.168.0.0/16
- c) 192.168.10.0/24
- d) Ninguna; el paquete se descarta

**33. ¿Qué hace el router si no hay coincidencia en la tabla ni ruta por omisión?**

- a) Lo envía por todas sus interfaces
- b) Lo reenvía por la ruta de mayor métrica
- c) Lo guarda en la RAM hasta hallar una ruta
- d) Descarta el paquete

**34. Al recibir una trama, ¿cuál es el primer paso del proceso de envío?**

- a) Retirar el encabezado de Capa 2
- b) Generar un nuevo encabezado de Capa 2
- c) Reenviar por la interfaz de salida
- d) Consultar la tabla de enrutamiento

**35. ¿Qué cambia en cada salto mientras el paquete viaja hacia su destino?**

- a) La dirección IP de destino
- b) El encabezado de Capa 2
- c) La dirección IP de origen
- d) El contenido de los datos

**36. ¿A qué protocolo corresponde el código D en la tabla de enrutamiento?**

- a) OSPF
- b) RIP
- c) EIGRP
- d) Estática

---

# Clave de respuestas

| N.º | Respuesta | Justificación |
|---|---|---|
| 1 | c | El router es un dispositivo de Capa 3: trabaja con direcciones IP. |
| 2 | a | El router busca en su tabla la red que coincide con la IP de destino. |
| 3 | d | Determina la ruta (routing) y mueve el paquete a la interfaz de salida (switching). |
| 4 | b | El router es la puerta de enlace hacia el resto de la "Red de Redes". |
| 5 | a | La CPU es el procesador del router. |
| 6 | d | La configuración en uso vive en la RAM, junto con las tablas y los búferes. |
| 7 | c | La RAM es volátil. |
| 8 | b | La NVRAM no es volátil: conserva la startup-config al reiniciar. |
| 9 | d | La Flash guarda uno o varios archivos de imagen del IOS. |
| 10 | a | La ROM tiene el código de arranque y una versión mínima del IOS. |
| 11 | c | Primero se ejecuta el Power-On Self Test. |
| 12 | b | El POST revisa CPU, memorias e interfaces. |
| 13 | a | Verificar hardware, localizar el IOS, cargarlo y aplicar la configuración. |
| 14 | c | Entra al Setup Mode. |
| 15 | d | La startup-config pasa a ser la configuración en uso. |
| 16 | b | El símbolo # sin paréntesis corresponde al modo privilegiado. |
| 17 | d | enable lleva de Router> a Router#. |
| 18 | a | Se llega con configure terminal desde el modo privilegiado. |
| 19 | b | Cambia el nombre del equipo; el prompt pasa a R1. |
| 20 | c | enable secret guarda la clave con cifrado fuerte. |
| 21 | a | Las líneas VTY son las terminales virtuales remotas. |
| 22 | d | Oculta las claves visibles en la configuración. |
| 23 | c | Muestra un mensaje del día a quien se conecta. |
| 24 | b | Copia la configuración en uso (RAM) a la NVRAM. |
| 25 | c | La RAM es volátil y los cambios no pasaron a la NVRAM. |
| 26 | a | Las interfaces del router vienen apagadas por defecto. |
| 27 | b | Ambos campos deben estar en up. |
| 28 | d | L = local, con prefijo /32. |
| 29 | b | S = estática; el asterisco y 0.0.0.0/0 indican ruta por omisión. |
| 30 | a | El formato es [distancia administrativa/métrica]. |
| 31 | d | Los protocolos de enrutamiento intercambian rutas entre routers. |
| 32 | c | Se elige la coincidencia más larga (más específica): /24. |
| 33 | d | Sin ruta posible, el paquete se descarta. |
| 34 | a | Orden: desencapsular, consultar la tabla, reencapsular, reenviar. |
| 35 | b | Las IP se mantienen; la trama de Capa 2 se reescribe en cada salto. |
| 36 | c | D = EIGRP; O = OSPF; S = estática. |

*Distribución de respuestas correctas: a = 9, b = 9, c = 9, d = 9.*
