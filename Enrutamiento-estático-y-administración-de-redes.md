# Resumen pedagógico — Semana 2
## IF6000 Redes en los Negocios · Enrutamiento estático y administración de redes
### Contenidos del programa 5.3 y 5.6

> **¿Qué vas a aprender?** La semana pasada viste cómo el router **lee** su tabla de enrutamiento. Esta semana aprendes cómo esa tabla se **llena** cuando tú escribes las rutas a mano (enrutamiento estático) y cómo se **administra, documenta y vigila** una red una vez configurada.

---

## Punto de partida: "Mi ruta hacia la U"

Piensa en la ruta que usas para llegar al recinto. Si mañana está cerrada por una obra, ¿improvisas en el momento o ya tienes una alterna pensada?

- Una **ruta fija, decidida de antemano**, es la idea de una **ruta estática**.
- **Decidir según las condiciones del día** es la idea del **enrutamiento dinámico**, que se estudiará en la Semana 3.
- Tener una **ruta alterna preparada** es la idea de una **ruta flotante** (sección 7).

### Repaso de la Semana 1

Una entrada de la tabla de enrutamiento contiene: **red de destino, máscara, siguiente salto, interfaz de salida, distancia administrativa y métrica**. El router busca la coincidencia más específica y reenvía el paquete salto por salto.

---

# BLOQUE 1 · Enrutamiento estático (5.3)

## 1. ¿Qué es una ruta estática?

Una **ruta estática** es una entrada de la tabla de enrutamiento **configurada manualmente** por la persona administradora, en lugar de aprenderse automáticamente mediante un protocolo dinámico.

- Se configura con el comando **`ip route`** en el modo de **configuración global**.
- Su **distancia administrativa (AD) por defecto es 1**: es muy confiable, casi al nivel de una red directamente conectada (AD = 0).
- **No reacciona sola** ante cambios de topología: si un enlace cambia, la persona administradora debe modificar la ruta.
- Es la base conceptual antes de estudiar RIP, EIGRP y OSPF.

**Topología de referencia de la sesión:**

```
192.168.1.0/24 ── R1 ──10.0.0.0/30── R2 ──10.0.0.4/30── R3 ── 192.168.3.0/24
                     .1          .2      .5          .6
```

---

## 2. Ventajas y desventajas

| Ventajas | Desventajas |
|---|---|
| **Más segura:** no hay actualizaciones que un atacante pueda interceptar o falsificar. | **Propensa a errores humanos** en topologías grandes. |
| **Ahorra ancho de banda:** no genera tráfico de protocolo. | Exige **conocer toda la topología** de la red. |
| **Bajo consumo de CPU y memoria:** no ejecuta algoritmos como SPF o DUAL. | **No escala:** cada cambio obliga a reconfigurar a mano. |
| **Predecible:** el camino lo define y controla el administrador. | **No se adapta** si cae un enlace, salvo que existan rutas de respaldo. |

> **Pregunta rápida:** una empresa con una sola sucursal y un único enlace a Internet, ¿estático o dinámico? **Estático:** no hay caminos alternativos que aprender, así que un protocolo dinámico solo añadiría complejidad y consumo.

---

## 3. ¿Cuándo conviene en un negocio?

1. **Redes pequeñas:** pocos routers y topología estable.
2. **Redes stub:** sucursales con **una única salida** hacia el resto de la red.
3. **Rutas por omisión:** la salida hacia el proveedor de Internet (ISP).
4. **Rutas de respaldo:** un plan B (ruta flotante) si falla el enlace principal.
5. **Enlaces críticos de seguridad:** cuando se quiere controlar explícitamente el camino del tráfico sensible.

---

## 4. Los cuatro tipos de ruta estática

| Tipo | Programa | Sintaxis |
|---|---|---|
| Siguiente salto | 5.3.1 | `ip route [red] [máscara] [IP siguiente salto]` |
| Interfaz de salida | 5.3.2 | `ip route [red] [máscara] [interfaz]` |
| Por omisión | 5.3.3 | `ip route 0.0.0.0 0.0.0.0 [...]` |
| De resumen | 5.3.3 | `ip route [red resumen] [máscara resumen] [...]` |

### 4.1 Siguiente salto (next-hop)

Se indica la **IP del router vecino** al que se envía el tráfico. Es el formato más intuitivo: *"para llegar a esta red, envía el paquete a esta IP"*. Funciona en cualquier tipo de enlace.

```
R1(config)# ip route 192.168.3.0 255.255.255.0 10.0.0.2
```

**La búsqueda recursiva:** `10.0.0.2` es una dirección IP, no un puerto físico. Por eso el router hace dos consultas:

1. Busca la red de destino y encuentra *"192.168.3.0/24 → 10.0.0.2"*.
2. **Vuelve a consultar la tabla** para saber por qué interfaz se llega a 10.0.0.2.
3. Solo entonces reenvía el paquete.

**Analogía:** te dicen "entrega el paquete en la casa de don Carlos", pero antes tienes que averiguar por cuál calle se llega a la casa de don Carlos.

### 4.2 Interfaz de salida (exit-interface)

Se indica directamente el **puerto físico local** por donde sale el tráfico. El router lo trata como una red conectada, así que **no necesita búsqueda recursiva**.

```
R1(config)# ip route 192.168.3.0 255.255.255.0 Serial0/0/0
```

### 4.3 ¿Cuál usar? Comparación

| Criterio | Siguiente salto | Interfaz de salida |
|---|---|---|
| Qué se especifica | IP del router vecino | Puerto físico local |
| Búsqueda recursiva | Sí | No |
| Enlace punto a punto (serial, PPP, HDLC) | Funciona bien | **Ideal** |
| Enlace multiacceso (Ethernet) | **Recomendado** | Evitar usarla sola |
| Carga de procesamiento | Levemente mayor | Menor |

> **¿Por qué evitar solo la interfaz en Ethernet?** En una red compartida hay varios vecinos posibles. Sin una IP de siguiente salto, el router puede generar **solicitudes ARP innecesarias** para cada destino. La buena práctica es usar la IP del siguiente salto, o combinar interfaz + IP.

### 4.4 Ruta por omisión (default route)

También llamada **gateway of last resort** (puerta de enlace de último recurso).

- Se escribe con **red 0.0.0.0 y máscara 0.0.0.0**: *cualquier red, con cualquier máscara*.
- Coincide con **cualquier paquete que no tenga una coincidencia más específica**.
- Aparece en la tabla con el código **S\***.
- Es típica en routers **stub** conectados a un solo ISP.

```
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

**Analogía:** es el buzón de la recepción de una empresa. Si una carta no calza con ningún departamento, siempre termina ahí.

### 4.5 Ruta de resumen (summary route)

Combina **varias rutas contiguas en una sola entrada** usando una máscara más corta.

- **Beneficio:** tabla más pequeña y búsquedas más rápidas.
- **Requisito:** redes **contiguas** que salgan por el **mismo siguiente salto o interfaz**.

| Sin resumen (4 rutas) | Con resumen (1 ruta) |
|---|---|
| 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24, 192.168.3.0/24 | `ip route 192.168.0.0 255.255.252.0 [...]` → /22 |

El cálculo detallado se estudia en la Semana 6 (VLSM y CIDR).

---

## 5. Rutas estáticas flotantes (respaldo)

Una **ruta flotante** es una ruta estática de **respaldo**: solo se activa si la ruta principal desaparece de la tabla. Se logra asignándole una **AD mayor** que la de la ruta principal, porque el router siempre prefiere la AD menor.

| Origen de la ruta | Distancia administrativa |
|---|---|
| Conectada directamente | 0 |
| Estática normal | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |
| Estática flotante (típica) | 200 |

```
R1(config)# ip route 0.0.0.0 0.0.0.0 S0/0/1 200
```

El `200` al final es la **distancia administrativa**. Mientras la ruta dinámica principal exista, esta ruta queda "flotando" sin usarse.

**Analogía:** es la llanta de repuesto. Viaja contigo siempre, pero solo se usa si se pincha la principal.

---

## 6. Ejemplo integrador

Topología: ISP ─ R1 ─ R2 ─ R3, con la LAN 192.168.10.0/24 en R1 y las LAN 192.168.20.0/24 y 192.168.21.0/24 más allá de R2.

| Tipo | Comando en R1 |
|---|---|
| Por omisión hacia el ISP | `ip route 0.0.0.0 0.0.0.0 209.17.1.1` |
| Interfaz de salida hacia la red R2–R3 | `ip route 10.0.0.4 255.255.255.252 Se0/0/1` |
| Siguiente salto hacia las LAN de R2/R3 | `ip route 192.168.20.0 255.255.254.0 10.0.0.6` |

> **Observa el tercer comando:** además de usar siguiente salto, también es una **ruta de resumen**. La máscara 255.255.254.0 (/23) agrupa las redes .20.0 y .21.0 en una sola entrada. Como 10.0.0.6 no es un vecino directo de R1, el router la alcanza mediante búsqueda recursiva, gracias a la segunda ruta.

> **Pregunta rápida:** ¿qué comando escribirías en R2 para llegar a la LAN 192.168.10.0/24 de R1? Una respuesta posible, usando la IP de R1 en el enlace compartido, es: `ip route 192.168.10.0 255.255.255.0 10.0.0.1`.

---

## 7. Resolución de problemas (5.3.4)

### Metodología "de abajo hacia arriba"

1. **Capa física:** ¿las interfaces están up/up?
2. **Capa de enlace:** ¿hay vecinos visibles con CDP?
3. **Direccionamiento IP:** ¿la IP y la máscara son correctas?
4. **Tabla de enrutamiento:** ¿la ruta aparece tal como se configuró?
5. **Conectividad extremo a extremo:** ping y traceroute.

### Errores más comunes

- Red o máscara mal escrita en el comando `ip route`.
- Interfaz de siguiente salto caída (down/down) o mal cableada.
- Siguiente salto inalcanzable: falta la ruta **hacia** esa IP.
- **Rutas asimétricas:** el destino no tiene la ruta de **regreso** hacia el origen. El paquete llega, pero la respuesta nunca vuelve.
- Confundir la máscara de red con la máscara wildcard que usan otros comandos del IOS.

### Comandos de verificación

| Comando | Para qué sirve |
|---|---|
| `show ip route` | Tabla completa: estáticas con **S**, por omisión con **S\***. |
| `show ip route static` | Solo las rutas estáticas. |
| `show running-config` | Cómo quedó escrito cada `ip route`. |
| `show ip interface brief` | Estado up/up de las interfaces. |
| `show cdp neighbors` | Conectividad de Capa 2 con los vecinos. |
| `ping` / `traceroute` | Conectividad extremo a extremo y salto donde se pierde el tráfico. |

---

# BLOQUE 2 · Administración de redes (5.6)

## 8. ¿Por qué administrar la red?

Configurar es solo el inicio. Una red empresarial vive años y cambia constantemente: nuevos equipos, usuarios, sucursales y amenazas. Sin administración, la organización **pierde visibilidad de su propia infraestructura**, y eso afecta la disponibilidad (*uptime*), el tiempo de respuesta ante incidentes y el cumplimiento normativo.

Las cuatro áreas son: **documentar (5.6.1), auditar (5.6.2), gestionar con herramientas (5.6.3) y monitorear (5.6.4).**

---

## 9. Documentar la red (5.6.1)

| Elemento | Qué contiene |
|---|---|
| **Diagramas de topología** | Física (cableado, equipos, puertos) y lógica (IP, VLAN, protocolos). |
| **Tabla de direccionamiento IP** | Cada subred, rango asignado, gateway y propósito. |
| **Respaldo de configuraciones** | Copias versionadas de running-config y startup-config. |
| **Bitácora de cambios** | Quién cambió qué, cuándo y por qué (*change management*). |
| **Línea base (baseline)** | Cómo se comporta la red en condiciones normales, para detectar anomalías después. |

**Analogía:** documentar es como el expediente médico de la red. Sin él, cada visita al "doctor" empieza desde cero.

---

## 10. Auditar la red (5.6.2)

La auditoría busca saber **qué hay realmente en la red**: todos los dispositivos, sus versiones de IOS o firmware y sus posibles vulnerabilidades. Responde preguntas como: ¿qué hay conectado? ¿coincide con lo documentado? ¿hay equipos con configuración por defecto o desactualizada?

Se apoya en **protocolos de descubrimiento de Capa 2**:

| | CDP | LLDP |
|---|---|---|
| Tipo | **Propietario de Cisco** | **Estándar abierto** (IEEE 802.1AB) |
| Funciona entre | Equipos Cisco | Equipos de distintas marcas |
| Qué descubre | Modelo, IOS, IP y puertos de los vecinos | Información equivalente |

Comandos útiles: `show cdp neighbors detail`, `show version`, `show inventory`.

---

## 11. Herramientas de administración (5.6.3)

| Categoría | Ejemplos |
|---|---|
| **Sistemas NMS** (paneles centralizados y alertas) | SolarWinds, PRTG, Cisco DNA Center, Nagios, Zabbix |
| **Protocolos de descubrimiento** | CDP y LLDP |
| **Línea de comandos** | ping, traceroute, Telnet/SSH |
| **Gestión de incidentes** | Sistemas de tickets para registrar, priorizar y dar seguimiento a fallas |

---

## 12. Protocolos de monitoreo (5.6.4)

| Protocolo | ¿Qué hace? |
|---|---|
| **SNMP** | Un gestor (NMS) **consulta** agentes en cada equipo usando una **MIB**. Los equipos también pueden enviar **traps** ante eventos. Versiones 1, 2c y 3; **solo la v3** incluye autenticación y cifrado. |
| **Syslog** | **Envía mensajes de registro** a un servidor central, en **8 niveles** de severidad: de **0 (Emergencia)** a **7 (Debug)**. |
| **NetFlow / IPFIX** | Estadísticas del tráfico: **quién habla con quién**, cuánto y con qué protocolo. |
| **NTP** | **Sincroniza el reloj** de todos los equipos. Sin hora exacta, correlacionar logs es casi imposible. |

> **Pregunta rápida:** ¿diferencia principal entre SNMP y Syslog? Con **SNMP el gestor pregunta** por el estado de los equipos (además de recibir traps); con **Syslog los equipos reportan** sus eventos a un servidor central.

---

## 13. Momentos de reflexión de la sesión

La presentación incluye cuatro casos que forman un arco: **infraestructura → falla técnica global → falla de seguridad nacional → falla operativa por error humano**.

| Caso (según la presentación) | Conexión con el tema |
|---|---|
| **ICE y el cable submarino TAM-1 (2026):** nueva ruta internacional y más capacidad de datos. | La redundancia de enlaces solo sirve si el enrutamiento sabe usarla, por ejemplo con rutas de respaldo. |
| **Falla BGP (junio 2025):** un anuncio de rutas mal propagado afectó a grandes servicios en América y Europa. | Un error de enrutamiento, en cualquier escala, puede aislar un destino por completo. |
| **Ciberataques a Costa Rica (2022–2026):** Hacienda y RECOPE, que tuvo que operar manualmente el despacho de combustible. | La documentación y la auditoría reducen el tiempo de detección y contención de un incidente. |
| **Falla de AWS (octubre 2025).** | Buena parte de las grandes caídas se deben a **errores humanos o configuraciones defectuosas**, no a ataques; el monitoreo ayuda a detectarlas antes de que escalen. |

**Idea de cierre:** la mayoría de los grandes incidentes no son exóticos ni maliciosos; son de **configuración** y de **falta de visibilidad**.

---

## 14. Ideas clave para llevarse

1. Una ruta estática se escribe a mano con `ip route`, tiene **AD = 1** y **no se adapta sola**.
2. Hay **cuatro tipos**: siguiente salto, interfaz de salida, por omisión y de resumen. Las **flotantes** son respaldos con AD alta.
3. **Siguiente salto** exige búsqueda recursiva; **interfaz de salida** es ideal en punto a punto y debe evitarse sola en Ethernet.
4. Se depura **de abajo hacia arriba** y se verifica con `show ip route`, `show ip interface brief`, `ping` y `traceroute`.
5. Administrar una red es **documentar, auditar, gestionar y monitorear**; herramientas como SNMP, Syslog, NetFlow y NTP dan visibilidad.

**Próxima semana (Semana 3):** protocolos de enrutamiento dinámico, ventajas frente al estático, vector distancia vs. estado de enlace y clasificación IGP / EGP. Para el laboratorio: traer Cisco Packet Tracer instalado y repasar la sintaxis de los cuatro tipos de ruta estática.

---

## Referencias de la sesión

- Ariganello, E. (2016). *Redes Cisco. Guía para la certificación CCNA Routing y Switching* (4.ª ed.). Ra-Ma.
- Cisco. (s. f.). *Fundamentos de enrutamiento y conmutación, CCNA1 v5 / CCNA2 v5*. Cisco Systems.
- Tanenbaum, A. S. (2021). *Computer networks* (6.ª ed., global edition). Pearson.
- Programa del curso IF6000 – Redes en los Negocios, II Ciclo 2026, Universidad de Costa Rica.

---

# Quiz de repaso

**Instrucciones:** selecciona **una sola** respuesta correcta en cada pregunta. La clave de respuestas está al final del documento.

**1. ¿Qué es una ruta estática?**

- a) Una ruta aprendida mediante un protocolo dinámico
- b) Una ruta creada al activar una interfaz con IP
- c) Una ruta que el administrador configura a mano
- d) Una ruta anunciada por el proveedor de Internet

**2. ¿Con qué comando y en qué modo se configura una ruta estática?**

- a) `ip route, en modo privilegiado`
- b) route add, en modo usuario
- c) `ip route, en configuración global`
- d) static route, en configuración de interfaz

**3. ¿Cuál es la distancia administrativa por defecto de una ruta estática?**

- a) `0`
- b) `90`
- c) `110`
- d) `1`

**4. ¿Cuál es la distancia administrativa de una red directamente conectada?**

- a) `1`
- b) `120`
- c) `0`
- d) `200`

**5. ¿Qué hace una ruta estática cuando cambia la topología de la red?**

- a) No reacciona; el administrador debe modificarla
- b) Se recalcula de forma automática con el algoritmo SPF
- c) Consulta a los vecinos mediante CDP
- d) Se reemplaza sola por una ruta de OSPF

**6. ¿Por qué el enrutamiento estático se considera más seguro?**

- a) Cifra todos los paquetes que atraviesan el router
- b) No envía actualizaciones que puedan interceptarse
- c) Bloquea el acceso remoto por Telnet y SSH
- d) Usa una distancia administrativa igual a cero

**7. ¿Por qué el enrutamiento estático consume poca CPU y memoria?**

- a) No necesita una tabla de enrutamiento
- b) No ejecuta algoritmos como SPF o DUAL
- c) Solo utiliza la memoria NVRAM del router
- d) Delega todos los cálculos al proveedor ISP

**8. ¿Cuál es una desventaja del enrutamiento estático?**

- a) Consume mucho ancho de banda con anuncios
- b) Tiene una distancia administrativa muy alta
- c) No escala: cada cambio exige reconfigurar
- d) Genera tráfico constante de actualización

**9. Una sucursal tiene una sola salida hacia la sede central. ¿Qué tipo de red es y qué conviene usar?**

- a) Red stub con enrutamiento estático
- b) Red troncal con enrutamiento dinámico
- c) Red multiacceso con enrutamiento BGP
- d) Red stub con enrutamiento OSPF

**10. En una ruta estática de siguiente salto, ¿qué se especifica?**

- a) El puerto físico local de salida
- b) La dirección MAC del vecino
- c) La IP del router vecino
- d) La máscara de la red por omisión

**11. ¿En qué consiste la búsqueda recursiva?**

- a) Enviar una solicitud ARP a todos los equipos de la red
- b) Volver a consultar la tabla para hallar la interfaz
- c) Preguntar a los vecinos CDP por la ruta
- d) Recalcular la métrica con el algoritmo SPF

**12. ¿Qué comando crea en R1 una ruta con interfaz de salida hacia 192.168.3.0/24?**

- a) `ip route 192.168.3.0 255.255.255.0 10.0.0.2`
- b) `ip route 0.0.0.0 0.0.0.0 Serial0/0/0`
- c) `ip route 192.168.0.0 255.255.252.0 Serial0/0/0`
- d) `ip route 192.168.3.0 255.255.255.0 Serial0/0/0`

**13. ¿En qué tipo de enlace se recomienda usar una ruta con interfaz de salida?**

- a) Enlaces punto a punto (serial, PPP, HDLC)
- b) Enlaces Ethernet compartidos (multiacceso)
- c) Enlaces inalámbricos con muchos vecinos
- d) Cualquier enlace con varios routers vecinos

**14. ¿Por qué no se recomienda usar solo la interfaz de salida en un enlace Ethernet?**

- a) Impide que la ruta aparezca en la tabla
- b) Aumenta la distancia administrativa a 200 o más
- c) Obliga al router a una búsqueda recursiva
- d) Puede generar solicitudes ARP innecesarias

**15. ¿Cómo se representa una ruta por omisión?**

- a) Red 255.255.255.255 con máscara /32
- b) Red 127.0.0.1 con máscara 255.0.0.0
- c) Red 192.168.0.0 con máscara /16
- d) Red 0.0.0.0 con máscara 0.0.0.0

**16. ¿Con qué otro nombre se conoce la ruta por omisión?**

- a) Gateway of last resort
- b) Floating static route
- c) Summary route
- d) Recursive lookup route

**17. ¿Con qué código aparece una ruta estática por omisión en la tabla de enrutamiento?**

- a) `S`
- b) `O*`
- c) `D*`
- d) `S*`

**18. ¿Con qué paquetes coincide una ruta por omisión?**

- a) Con los que no tienen una coincidencia más específica
- b) Solo con los dirigidos al proveedor ISP
- c) Solo con los de redes directamente conectadas
- d) Con todos, aunque exista una ruta más específica en la tabla

**19. ¿Cuál es el beneficio principal de una ruta de resumen?**

- a) Crear una ruta de respaldo ante fallas
- b) Aumentar la distancia administrativa
- c) Reducir el tamaño de la tabla de enrutamiento
- d) Evitar la búsqueda recursiva del router en cada paquete

**20. ¿Qué requisito deben cumplir las redes para resumirse en una sola ruta?**

- a) Ser contiguas y salir por el mismo camino
- b) Pertenecer a clases de red distintas
- c) Salir por interfaces de salida distintas entre sí
- d) Tener todas la misma dirección IP

**21. ¿Qué máscara resume las redes 192.168.0.0/24 a 192.168.3.0/24?**

- a) `255.255.255.0`
- b) `255.255.254.0`
- c) `255.255.248.0`
- d) `255.255.252.0`

**22. ¿Qué es una ruta estática flotante?**

- a) Una ruta de respaldo que se activa si cae la principal
- b) Una ruta que cambia sola de siguiente salto según el tráfico
- c) Una ruta dinámica aprendida mediante OSPF
- d) Una ruta hacia la dirección de loopback

**23. ¿Cómo se configura una ruta estática flotante?**

- a) Con una AD menor que la ruta principal
- b) Con una AD mayor que la ruta principal
- c) Con la red y la máscara 0.0.0.0
- d) Siempre con la IP del siguiente salto

**24. ¿Cuál es la distancia administrativa de OSPF?**

- a) `90`
- b) `120`
- c) `1`
- d) `110`

**25. ¿Cuál es la distancia administrativa de EIGRP?**

- a) `1`
- b) `90`
- c) `110`
- d) `120`

**26. En el comando `ip route 0.0.0.0 0.0.0.0 S0/0/1 200`, ¿qué representa el 200?**

- a) La métrica de la ruta hacia el destino
- b) El número de la interfaz
- c) La distancia administrativa
- d) El prefijo de la red

**27. ¿Qué enfoque se recomienda para depurar rutas estáticas?**

- a) De arriba hacia abajo, desde la aplicación
- b) De abajo hacia arriba, desde la capa física
- c) Revisando primero la tabla de enrutamiento completa
- d) Reiniciando los routers involucrados

**28. ¿Qué es una ruta asimétrica como error de configuración?**

- a) El destino no tiene la ruta de regreso al origen
- b) El router tiene dos rutas al mismo destino
- c) La ruta usa máscara /30 en un enlace serial
- d) La interfaz de salida tiene una IP duplicada en la red

**29. ¿Para qué sirve el comando `show ip route static`?**

- a) Mostrar los vecinos Cisco conectados
- b) Mostrar el estado de todas las interfaces del router
- c) Mostrar la versión del IOS instalada
- d) Mostrar solo las rutas estáticas de la tabla

**30. ¿Qué comando verifica la conectividad de Capa 2 con los routers vecinos?**

- a) `show ip route`
- b) `show cdp neighbors`
- c) `show running-config`
- d) `show ip interface brief`

**31. ¿Qué comando ayuda a localizar en qué salto se pierde el tráfico?**

- a) `ping`
- b) `show version`
- c) `traceroute`
- d) `show inventory`

**32. En la documentación de red, ¿qué es la línea base (baseline)?**

- a) El comportamiento normal de la red
- b) El registro de quién cambió qué y cuándo
- c) El diagrama físico del cableado
- d) La copia versionada de cada configuración

**33. ¿Qué registra la bitácora de cambios?**

- a) El direccionamiento IP de cada subred
- b) Quién cambió qué, cuándo y por qué
- c) El rendimiento normal de la red
- d) Los vecinos de Capa 2 de cada equipo

**34. ¿Cuál es la diferencia entre CDP y LLDP?**

- a) LLDP es propietario de Cisco y más antiguo
- b) CDP funciona con equipos de cualquier marca o fabricante
- c) LLDP es estándar abierto y funciona entre marcas
- d) CDP y LLDP trabajan en la capa de red

**35. ¿Qué estándar define a LLDP?**

- a) IEEE 802.1AB
- b) IEEE 802.1Q
- c) IEEE 802.3ab
- d) IEEE 802.11

**36. ¿Cómo funciona SNMP?**

- a) Envía mensajes de registro de eventos a un servidor central
- b) Recolecta estadísticas de quién habla con quién
- c) Un gestor consulta agentes en cada equipo con una MIB
- d) Sincroniza el reloj de todos los dispositivos

**37. ¿Qué versión de SNMP incorpora autenticación y cifrado?**

- a) Versión 1
- b) Versión 3
- c) Versión 2c
- d) Todas las versiones

**38. ¿Cómo se clasifican los mensajes de Syslog?**

- a) 8 niveles, de 0 (Debug) a 7 (Emergencia)
- b) 5 niveles, de 1 (Alerta) a 5 (Debug)
- c) 10 niveles, de 0 (Info) a 9 (Crítico)
- d) 8 niveles, de 0 (Emergencia) a 7 (Debug)

**39. ¿Por qué es importante NTP en la administración de redes?**

- a) Sin NTP no se pueden crear rutas estáticas ni flotantes
- b) Cifra los mensajes de SNMP versión 3
- c) Descubre los vecinos de Capa 2 de la red
- d) Sin hora exacta no se pueden correlacionar logs

**40. Según la presentación, ¿cuál fue la causa de buena parte de las grandes caídas de Internet de 2025?**

- a) Ataques de ransomware a los proveedores
- b) Errores humanos y configuraciones defectuosas
- c) Cortes de cables submarinos internacionales de datos
- d) Fallas eléctricas en centros de datos

---

# Clave de respuestas

| N.º | Respuesta | Justificación |
|---|---|---|
| 1 | c | La escribe a mano la persona administradora. |
| 2 | c | Se usa ip route en Router(config)#. |
| 3 | d | AD = 1: muy confiable, casi como una red conectada. |
| 4 | c | Las redes conectadas tienen AD = 0. |
| 5 | a | El router no recalcula rutas estáticas. |
| 6 | b | No hay anuncios de rutas que falsificar. |
| 7 | b | No hay cálculo de rutas en el router. |
| 8 | c | En redes grandes y cambiantes es difícil de mantener. |
| 9 | a | Sin rutas alternativas, un protocolo dinámico no se justifica. |
| 10 | c | Se indica la IP a la que se reenvía el tráfico. |
| 11 | b | El router busca por qué interfaz alcanza el siguiente salto. |
| 12 | d | La ruta termina con el nombre de la interfaz local. |
| 13 | a | En punto a punto solo hay un vecino posible. |
| 14 | d | Se genera sobrecarga de ARP hacia cada destino. |
| 15 | d | Significa cualquier red con cualquier máscara. |
| 16 | a | Es la puerta de enlace de último recurso. |
| 17 | d | S = estática; el asterisco marca la ruta por omisión. |
| 18 | a | Solo se usa cuando no hay otra coincidencia. |
| 19 | c | Varias rutas contiguas se combinan en una sola. |
| 20 | a | Contiguas y con el mismo siguiente salto o interfaz. |
| 21 | d | Cuatro redes /24 contiguas forman un /22. |
| 22 | a | Es un plan B ante la falla del enlace principal. |
| 23 | b | El router prefiere la AD menor mientras exista. |
| 24 | d | OSPF = 110. |
| 25 | b | EIGRP = 90. |
| 26 | c | AD alta = ruta flotante de respaldo. |
| 27 | b | Primero interfaces up/up, luego enlace, IP, tabla y ping. |
| 28 | a | El tráfico llega pero la respuesta no puede volver. |
| 29 | d | Filtra la tabla de enrutamiento. |
| 30 | b | CDP muestra los vecinos directamente conectados. |
| 31 | c | traceroute muestra cada salto del camino. |
| 32 | a | Sirve para detectar anomalías después. |
| 33 | b | Es la base del change management. |
| 34 | c | CDP es de Cisco; LLDP es IEEE 802.1AB. |
| 35 | a | LLDP = IEEE 802.1AB. |
| 36 | c | Los equipos también pueden enviar traps. |
| 37 | b | SNMPv3 añade seguridad. |
| 38 | d | 0 es lo más grave; 7 es depuración. |
| 39 | d | Todos los equipos deben tener el mismo reloj. |
| 40 | b | No fueron ataques externos, sino configuración. |

*Distribución de respuestas correctas: a = 10, b = 10, c = 10, d = 10.*
