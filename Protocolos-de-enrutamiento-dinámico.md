# Resumen pedagógico — Semana 3
## IF6000 Redes en los Negocios · Protocolos de enrutamiento dinámico
### Contenido del programa 5.4

> **¿Qué vas a aprender?** En la Semana 2 escribiste las rutas a mano. Ahora verás cómo los routers pueden **conversar entre ellos** para aprender las rutas solos, qué familias de protocolos existen, cómo se clasifican y cómo decide un router cuál ruta es la mejor.

---

## Punto de partida: "El juego del rumor"

Una frase se susurra de persona en persona a lo largo de una fila. Al final, casi nunca llega igual. Cada quien **solo sabe lo que le contó su vecino**, y la información puede llegar distorsionada o desactualizada.

Esa dinámica es una metáfora del **enrutamiento por vector distancia**. Su alternativa es el **estado de enlace**, donde cada router tiene **el mapa completo**.

---

## 1. ¿Qué es el enrutamiento dinámico? (5.4)

Un **protocolo de enrutamiento dinámico** es un conjunto de reglas que permite a los routers **compartir información** entre sí y **calcular automáticamente** las mejores rutas, sin que el administrador las escriba.

| Estático | Dinámico |
|---|---|
| "Yo, como administrador, decido y escribo cada ruta." | "Los routers conversan entre ellos y deciden." |

**¿Cómo funciona?**
1. Los routers vecinos intercambian mensajes (*updates* o anuncios), periódicos o por eventos.
2. Cada router usa esos mensajes para construir o actualizar su tabla de enrutamiento.
3. Si la topología cambia, los routers se enteran y se reajustan solos. Ese proceso se llama **convergencia**.

---

## 2. Ventajas y desventajas (5.4.1)

| Ventajas | Desventajas |
|---|---|
| **Adaptación automática:** si cae un enlace, los routers reconvergen sin intervención humana. | **Más consumo de CPU y memoria:** procesa actualizaciones y ejecuta algoritmos. |
| **Escalabilidad:** administrar cientos de rutas a mano sería impráctico. | **Consume ancho de banda** con mensajes de control. |
| **Menor carga administrativa:** no hay que escribir ni mantener cada ruta. | **Mayor superficie de ataque:** un protocolo mal asegurado puede recibir rutas falsas. |
| **Descubrimiento automático:** aprende redes que nunca se le indicaron. | **Más complejo** de configurar y depurar. |

> **Conexión con la Semana 2:** las desventajas del dinámico son exactamente las ventajas del estático. Por eso muchas redes reales **combinan ambos**: rutas estáticas en los bordes simples (como la salida al ISP) y protocolos dinámicos en el núcleo.

> **Pregunta rápida:** ¿una empresa con una sola sucursal y un único enlace a Internet necesita un protocolo dinámico? **No:** sin caminos alternativos, el costo adicional no se justifica.

---

## 3. El patrón común de configuración (5.4.2)

Casi todos los protocolos IGP se configuran en IOS con la misma lógica de dos pasos:

```
Router(config)# router [protocolo] [AS / id]
Router(config-router)# network [red] [wildcard]
```

1. **Entrar al modo del protocolo:** `router rip`, `router eigrp 100`, `router ospf 1`...
2. **Usar `network`** para indicar qué interfaces directamente conectadas participan.

> **Error común:** `network` **no agrega una ruta** como lo hacía `ip route`. Solo le dice al router: *"activa el protocolo en las interfaces que pertenecen a esta red y anúnciala a tus vecinos"*.

La sintaxis de cada protocolo se practicará en las próximas semanas.

---

## 4. Vector distancia vs. estado de enlace (5.4.3)

### Vector distancia: "enrutamiento por rumor"

- Cada router comparte su tabla (o un resumen de distancias) **solo con sus vecinos directos**, de forma periódica.
- **No conoce la topología completa:** solo sabe *qué tan lejos* está cada red, según lo que le contaron.
- Ejemplos: RIP, IGRP (obsoleto) y EIGRP (variante avanzada).

```
R1 ──── R2 ──── R3
"R3 está a 2 saltos"   ← R1 solo confía en lo que R2 le reporta
```

### Estado de enlace: "el mapa completo"

- Cada router envía información de sus enlaces a **todos los routers del área**, mediante **inundación controlada**.
- Con esa información, cada router construye **su propio mapa completo** (base de datos de estado de enlace).
- Cada uno calcula la mejor ruta por su cuenta con el algoritmo **SPF** (*Shortest Path First*, de Dijkstra).
- Ejemplos: OSPF e IS-IS.

**Analogía:** el vector distancia es preguntar direcciones en la calle y confiar en lo que te dice cada persona. El estado de enlace es tener Waze: ves el mapa completo y calculas tu propia ruta.

### Comparación

| Criterio | Vector distancia | Estado de enlace |
|---|---|---|
| Conocimiento de la red | Solo lo que reportan los vecinos | Mapa completo de la topología |
| Velocidad de convergencia | Más lenta | **Más rápida** |
| Uso de CPU y memoria | Menor | Mayor |
| Escalabilidad | Redes pequeñas y medianas | **Redes grandes y jerárquicas** |
| Ejemplos | RIP, IGRP, EIGRP | OSPF, IS-IS |

> **Pregunta rápida:** en una red muy grande donde la recuperación ante fallas es crítica, ¿cuál conviene? **Estado de enlace**, porque converge más rápido y escala mejor.

---

## 5. IGP y EGP (5.4.4)

Un **sistema autónomo (AS)** es una red o grupo de redes **bajo una misma administración**, con su propia política de enrutamiento; por ejemplo, la red del ICE o la de una universidad. Internet es, en el fondo, miles de sistemas autónomos interconectados.

| IGP — Interior Gateway Protocol | EGP — Exterior Gateway Protocol |
|---|---|
| Opera **dentro** de un mismo AS. | Opera **entre** sistemas autónomos distintos. |
| RIP, EIGRP, OSPF, IS-IS. | Hoy el único en uso real es **BGP**. |

**Analogía:** un IGP es como las calles internas de un residencial; un EGP es como las carreteras nacionales que unen residenciales distintos.

### Reflexión nacional: Costa Rica y sus sistemas autónomos

Según la presentación, el **ICE** opera su propio sistema autónomo (**AS11830**), registrado ante **LACNIC**, el registro regional de direcciones IP de América Latina. Otros operadores del país tienen sus propios ASN y se conectan entre sí en **CRIX**, el punto de intercambio de tráfico de Internet de Costa Rica. El protocolo que usan para intercambiar rutas entre sus AS es **BGP**.

Tener un AS propio le da a un proveedor **independencia**: puede conectarse con varios operadores y no depender de uno solo para llegar a Internet.

---

## 6. Los protocolos, uno por uno (5.4.5)

### RIP e IGRP: los pioneros (vector distancia)

| | RIP | IGRP |
|---|---|---|
| Origen | Estándar abierto | Propietario de Cisco |
| Métrica | **Número de saltos** (máximo 15; **16 = inalcanzable**) | Compuesta (ancho de banda, retardo, confiabilidad, carga) |
| Situación | Simple, limitado en redes grandes | **Obsoleto**, eliminado del IOS moderno; predecesor de EIGRP |
| En el curso | Semanas 5 y 7 (RIPv1 y RIPv2) | Solo contexto histórico |

### EIGRP: "lo mejor de dos mundos"

- **Enhanced IGRP**, propietario de Cisco (parcialmente abierto desde 2016).
- Es un **híbrido**: se comporta como vector distancia (solo comparte con vecinos), pero **converge casi tan rápido como estado de enlace**.
- Lo logra con el algoritmo **DUAL** (*Diffusing Update Algorithm*), que mantiene **rutas de respaldo ya calculadas**, listas para usarse al instante si falla la principal.
- Métrica compuesta: por defecto, **ancho de banda y retardo**.
- Se estudia en las Semanas 10 y 11.

### OSPF e IS-IS: el mapa completo, a escala (estado de enlace)

| | OSPF | IS-IS |
|---|---|---|
| Origen | Estándar abierto | Estándar abierto |
| Métrica | **Costo**, basado en el ancho de banda | Similar (mismo algoritmo SPF) |
| Diseño | Jerárquico por áreas; **Área 0 = backbone** | Común en redes troncales de **grandes ISP** |
| En el curso | Semanas 13 y 14 | Solo por completitud |

### BGP: el "pegamento" de Internet

- Es un protocolo de **vector de ruta** (*path-vector*), una categoría propia, distinta de las otras dos.
- **Conecta los sistemas autónomos entre sí.**
- No usa una sola métrica: elige según **varios atributos** (AS-Path, preferencia local y otros).
- Se configura entre organizaciones distintas; casi nunca aparece en una red empresarial pequeña.

### Reflexión internacional: Facebook se borró de Internet (4 de octubre de 2021)

Según la presentación, durante un mantenimiento rutinario un comando erróneo desconectó los routers troncales de Facebook. Sus servidores DNS, al perder contacto con los centros de datos, **retiraron automáticamente sus anuncios BGP** por diseño. El resto de Internet dejó de saber cómo llegar a Facebook, Instagram y WhatsApp durante unas 6 horas.

**Lección:** en BGP, cada organización es responsable de anunciar sus propias rutas. A diferencia de la falla de junio de 2025 vista en la Semana 2, que afectó a decenas de empresas, este fue un error **autoinfligido** que solo afectó a los servicios de una organización.

### Panorama completo

| Protocolo | Tipo | IGP / EGP | Origen | Vigencia |
|---|---|---|---|---|
| RIP | Vector distancia | IGP | Estándar abierto | Vigente (redes pequeñas) |
| IGRP | Vector distancia | IGP | Cisco | Obsoleto |
| EIGRP | Híbrido (DUAL) | IGP | Cisco | Vigente |
| OSPF | Estado de enlace | IGP | Estándar abierto | Vigente (muy usado) |
| IS-IS | Estado de enlace | IGP | Estándar abierto | Vigente (ISP) |
| BGP | Vector de ruta | EGP | Estándar abierto | Vigente (único EGP) |

---

## 7. Métricas y distancia administrativa (5.4.6)

Estos dos conceptos se confunden con frecuencia. La clave es **qué comparan**:

| | Métrica | Distancia administrativa (AD) |
|---|---|---|
| Compara rutas... | **Del mismo protocolo** | **De protocolos distintos** |
| Gana la de... | Menor valor | Menor valor (más confiable) |

### Métricas por protocolo

| Protocolo | Métrica |
|---|---|
| RIP | Cantidad de saltos |
| EIGRP | Compuesta: ancho de banda + retardo |
| OSPF / IS-IS | Costo, según el ancho de banda |
| BGP | Varios atributos de la ruta |

### Distancias administrativas de referencia

| Origen | AD |
|---|---|
| Conectada directamente | 0 |
| Estática | 1 |
| BGP externo | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |

**Ejemplo:** si OSPF (AD 110) y RIP (AD 120) anuncian la misma red, IOS instala la ruta de **OSPF**, aunque RIP haya calculado menos saltos. Entre protocolos distintos **no se comparan métricas**, porque miden cosas diferentes.

> **Pregunta rápida:** si EIGRP y OSPF anuncian la misma red, ¿cuál gana? **EIGRP**, porque su AD (90) es menor que la de OSPF (110).

**Analogía:** la métrica es comparar dos rutas en Waze; la AD es decidir **a cuál aplicación le crees más** cuando Waze y Google Maps te dicen cosas distintas.

---

## 8. Ideas clave para llevarse

1. En el enrutamiento dinámico los routers **comparten información y calculan rutas solos**; la **convergencia** es su reajuste ante cambios.
2. Gana adaptación y escalabilidad, pero cuesta CPU, memoria, ancho de banda y complejidad. Por eso se **combina** con rutas estáticas.
3. `network` **activa y anuncia**; no crea rutas como `ip route`.
4. **Vector distancia** = rumor entre vecinos; **estado de enlace** = mapa completo con SPF.
5. **IGP** dentro de un AS; **EGP** entre AS, y hoy el único es **BGP**.
6. La **métrica** compara rutas de un mismo protocolo; la **AD** decide entre protocolos distintos.

---

# Quiz de repaso

**Instrucciones:** selecciona **una sola** respuesta correcta en cada pregunta. La clave de respuestas está al final del documento.

**1. ¿Qué es un protocolo de enrutamiento dinámico?**

- a) Un comando para escribir cada ruta a mano en el router
- b) Una tabla fija que el administrador copia a cada router
- c) Reglas para que los routers compartan y calculen rutas
- d) Un archivo local que traduce nombres de host a direcciones IP

**2. ¿Cómo se llama el proceso por el que los routers se reajustan solos tras un cambio de topología?**

- a) Encapsulación
- b) Búsqueda recursiva
- c) Resumen de rutas
- d) Convergencia

**3. ¿Cuál es una ventaja del enrutamiento dinámico?**

- a) Consume menos CPU que una estática
- b) No genera tráfico de control
- c) Es más sencillo de depurar
- d) Se adapta solo si cae un enlace

**4. ¿Qué significa que el enrutamiento dinámico permite el descubrimiento automático?**

- a) Un router aprende redes que nunca se le indicaron
- b) El router detecta el cableado físico de la red
- c) El router asigna direcciones IP a los equipos
- d) El router descubre las contraseñas de sus vecinos

**5. ¿Cuál es una desventaja del enrutamiento dinámico?**

- a) No se adapta cuando cae un enlace
- b) Requiere escribir cada ruta a mano
- c) Mayor consumo de CPU y memoria
- d) No escala a redes con muchos routers

**6. ¿Por qué un protocolo dinámico mal asegurado aumenta la superficie de ataque?**

- a) Publica las contraseñas del router en Internet
- b) Puede ser manipulado con rutas falsas
- c) Desactiva el cifrado de las interfaces seriales
- d) Elimina las rutas estáticas de la configuración

**7. ¿Cómo combinan muchas redes reales el enrutamiento estático y el dinámico?**

- a) Dinámico en los bordes y estáticas en el núcleo
- b) Solo estáticas, porque son más seguras siempre
- c) Estáticas en bordes simples y dinámico en el núcleo
- d) Solo dinámico, porque las estáticas ya son obsoletas

**8. ¿Cuál es el primer paso para configurar un protocolo IGP en IOS?**

- a) Escribir la ruta con el comando ip route
- b) Activar la interfaz con el comando no shutdown
- c) Entrar al modo router del protocolo
- d) Guardar la configuración en la memoria NVRAM

**9. ¿Qué hace el comando `network` dentro de un protocolo de enrutamiento?**

- a) Activa el protocolo en las interfaces de esa red
- b) Agrega una ruta estática hacia esa red, como ip route
- c) Asigna una dirección IP a la interfaz
- d) Crea una ruta por omisión hacia el ISP

**10. ¿En qué prompt se escribe el comando `network`?**

- a) `Router(config-if)#`
- b) `Router(config)#`
- c) `Router(config-router)#`
- d) `Router(config-network)#`

**11. En un protocolo de vector distancia, ¿con quién comparte información cada router?**

- a) Con todos los routers del área
- b) Solo con sus vecinos directos
- c) Con todos los sistemas autónomos
- d) Solo con el router del ISP

**12. ¿Qué conoce un router que usa vector distancia?**

- a) El mapa completo de la topología de la red
- b) La dirección MAC de todos los equipos de la red remota
- c) El estado de todos los enlaces del área
- d) Qué tan lejos está cada red, según sus vecinos

**13. ¿Qué concepto ilustra la dinámica de apertura "El juego del rumor"?**

- a) El estado de enlace
- b) El vector distancia
- c) El protocolo BGP
- d) La distancia administrativa

**14. En un protocolo de estado de enlace, ¿a quién envía cada router la información de sus enlaces?**

- a) A todos los routers del área
- b) Solo a sus vecinos directos
- c) Solo al router designado del ISP
- d) A los sistemas autónomos vecinos

**15. ¿Qué algoritmo usan los protocolos de estado de enlace para calcular la mejor ruta?**

- a) DUAL
- b) SPF (Dijkstra)
- c) Bellman-Ford (RIP)
- d) AS-Path

**16. ¿Qué construye cada router en un protocolo de estado de enlace?**

- a) Su propio mapa completo de la topología
- b) Una lista de saltos que le dio su vecino
- c) Una tabla de direcciones MAC por puerto
- d) Un resumen de rutas hacia el ISP

**17. Comparado con el vector distancia, ¿cómo es la convergencia del estado de enlace?**

- a) Más lenta
- b) Exactamente igual
- c) Inexistente
- d) Más rápida

**18. ¿Qué enfoque consume más CPU y memoria?**

- a) Estado de enlace
- b) Vector distancia
- c) Enrutamiento estático
- d) Ambos consumen lo mismo

**19. Para una red muy grande donde la recuperación rápida es crítica, ¿qué enfoque conviene?**

- a) Vector distancia
- b) Rutas estáticas
- c) Estado de enlace
- d) Solo rutas por omisión

**20. ¿Qué es un sistema autónomo (AS)?**

- a) Un router que funciona sin ningún administrador
- b) Redes bajo una misma administración y política
- c) Un protocolo que se configura por sí solo
- d) Una red que no se conecta a Internet

**21. ¿Dónde opera un IGP?**

- a) Entre sistemas autónomos distintos
- b) Solo en los enlaces hacia el proveedor ISP
- c) Solo en redes con un único router
- d) Dentro de un mismo sistema autónomo

**22. ¿Cuál es el único EGP en uso real hoy?**

- a) OSPF
- b) BGP
- c) EIGRP
- d) IS-IS

**23. Según la presentación, ¿cuál es el número de sistema autónomo del ICE?**

- a) `AS15169`
- b) `AS27817`
- c) `AS11830`
- d) `AS1000`

**24. ¿Qué es CRIX?**

- a) El punto de intercambio de tráfico de Costa Rica
- b) El registro de direcciones IP para América Latina
- c) El sistema autónomo principal del ICE
- d) El protocolo de enrutamiento del país

**25. ¿Qué organización es el registro regional de direcciones IP para América Latina?**

- a) ICANN
- b) LACNIC
- c) RIPE NCC
- d) ARIN

**26. ¿Cuál es la métrica de RIP?**

- a) Costo por ancho de banda
- b) Ancho de banda y retardo
- c) Número de saltos
- d) Atributos como AS-Path

**27. En RIP, ¿qué indica un conteo de 16 saltos?**

- a) Que la ruta es la preferida
- b) Que la red está conectada
- c) Que es la ruta por omisión
- d) Que la red es inalcanzable

**28. ¿Qué caracteriza a IGRP?**

- a) Es estándar abierto y muy usado en la actualidad
- b) Es propietario de Cisco y ya es obsoleto
- c) Es de estado de enlace y usa SPF
- d) Es el único protocolo EGP vigente

**29. ¿Por qué se dice que EIGRP es un protocolo híbrido?**

- a) Combina rutas estáticas y dinámicas en un mismo comando
- b) Comparte con vecinos pero converge casi como estado de enlace
- c) Funciona dentro y fuera de los sistemas autónomos
- d) Usa al mismo tiempo los algoritmos SPF y Bellman-Ford para calcular

**30. ¿Qué permite el algoritmo DUAL de EIGRP?**

- a) Construir el mapa completo del área
- b) Anunciar rutas entre sistemas autónomos
- c) Contar el número de saltos hasta 15
- d) Tener rutas de respaldo ya calculadas

**31. ¿Qué valores usa por defecto la métrica de EIGRP?**

- a) Ancho de banda y retardo
- b) Número de saltos
- c) Solo el costo
- d) AS-Path y preferencia local

**32. ¿Cuál es la métrica de OSPF?**

- a) Número de saltos hasta el destino
- b) Ancho de banda más retardo
- c) Costo basado en el ancho de banda
- d) Varios atributos de la ruta

**33. En OSPF, ¿cómo se llama el área 0?**

- a) Stub
- b) Área local
- c) Backbone
- d) Área de resumen

**34. ¿Dónde es más común el protocolo IS-IS?**

- a) En redes empresariales pequeñas
- b) En redes domésticas con un router
- c) En enlaces entre sistemas autónomos
- d) En redes troncales de grandes ISP

**35. ¿A qué categoría pertenece BGP?**

- a) Vector de ruta (path-vector)
- b) Vector distancia (distance-vector)
- c) Estado de enlace
- d) Híbrido (DUAL)

**36. ¿Cómo elige BGP la mejor ruta?**

- a) Evalúa varios atributos como el AS-Path
- b) Cuenta el número de saltos hasta 15
- c) Calcula el costo de cada enlace con el algoritmo SPF
- d) Suma el ancho de banda y el retardo

**37. En el incidente de Facebook de 2021, ¿qué hizo que el resto de Internet no supiera llegar a sus servicios?**

- a) Un ataque de denegación de servicio externo
- b) Un corte de cables submarinos
- c) Una falla del DNS de otro proveedor
- d) Se retiraron sus propios anuncios BGP

**38. ¿Para qué sirve la métrica de un protocolo?**

- a) Comparar rutas de protocolos distintos
- b) Comparar rutas de un mismo protocolo
- c) Medir la velocidad de la conexión
- d) Contar los routers de un sistema autónomo

**39. Si OSPF (AD 110) y RIP (AD 120) anuncian la misma red, ¿qué ruta se instala?**

- a) La de RIP, si tiene menos saltos
- b) Las dos, repartiendo el tráfico
- c) La que se haya aprendido primero
- d) La de OSPF, por tener menor AD

**40. Si EIGRP y OSPF anuncian la misma red, ¿cuál gana?**

- a) EIGRP, porque su AD es 90
- b) OSPF, porque su AD es 110
- c) OSPF, porque es estándar abierto
- d) EIGRP, porque tiene menos saltos

---

# Clave de respuestas

| N.º | Respuesta | Justificación |
|---|---|---|
| 1 | c | Los routers conversan entre sí y deciden las rutas. |
| 2 | d | Todos los routers vuelven a tener una visión coherente de la red. |
| 3 | d | Los routers reconvergen sin intervención humana. |
| 4 | a | Las rutas llegan en los anuncios de los vecinos. |
| 5 | c | Procesa actualizaciones y ejecuta algoritmos. |
| 6 | b | Un atacante podría inyectar anuncios falsos. |
| 7 | c | Por ejemplo, una ruta estática hacia el ISP. |
| 8 | c | Por ejemplo: router ospf 1. |
| 9 | a | No agrega rutas como ip route; activa y anuncia. |
| 10 | c | Es el modo de configuración del protocolo. |
| 11 | b | Cada router le cuenta a su vecino lo que sabe. |
| 12 | d | No ve la topología, solo distancias y direcciones. |
| 13 | b | La información pasa de vecino en vecino y puede distorsionarse. |
| 14 | a | Se usa inundación controlada. |
| 15 | b | Shortest Path First, de Dijkstra. |
| 16 | a | Es la base de datos de estado de enlace. |
| 17 | d | Cada router tiene el mapa y calcula por su cuenta. |
| 18 | a | Mantiene el mapa completo y ejecuta SPF. |
| 19 | c | Escala mejor y converge más rápido. |
| 20 | b | Por ejemplo, la red del ICE o de una universidad. |
| 21 | d | Interior Gateway Protocol. |
| 22 | b | BGP conecta los sistemas autónomos de Internet. |
| 23 | c | Está registrado ante LACNIC. |
| 24 | a | Ahí se conectan los operadores costarricenses. |
| 25 | b | LACNIC registra, por ejemplo, el AS del ICE. |
| 26 | c | Hop count. |
| 27 | d | El máximo válido es 15. |
| 28 | b | Fue el predecesor de EIGRP. |
| 29 | b | Gracias al algoritmo DUAL. |
| 30 | d | Si falla la principal, usa el respaldo al instante. |
| 31 | a | Es una métrica compuesta. |
| 32 | c | También la usa IS-IS. |
| 33 | c | OSPF usa un diseño jerárquico por áreas. |
| 34 | d | Es de estado de enlace, similar a OSPF. |
| 35 | a | Es una categoría propia. |
| 36 | a | No usa una sola métrica simple. |
| 37 | d | Fue una falla autoinfligida durante un mantenimiento. |
| 38 | b | Gana la de menor valor dentro del protocolo. |
| 39 | d | Entre protocolos distintos decide la AD, no la métrica. |
| 40 | a | 90 es menor que 110. |

*Distribución de respuestas correctas: a = 10, b = 10, c = 10, d = 10.*
