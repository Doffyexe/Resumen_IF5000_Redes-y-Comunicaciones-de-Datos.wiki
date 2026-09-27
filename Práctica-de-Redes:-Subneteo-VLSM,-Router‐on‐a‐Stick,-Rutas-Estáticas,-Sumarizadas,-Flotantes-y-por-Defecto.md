# 🌐 Práctica de Redes: Subneteo VLSM, Router-on-a-Stick, Rutas Estáticas, Sumarizadas, Flotantes y por Defecto

> Guía paso a paso para entender **qué** se configura y, sobre todo, **por qué** se configura así.
> Realizada en **Cisco Packet Tracer**.

---

## 📑 Tabla de contenido

1. [Enunciado de la práctica](#-1-enunciado-de-la-práctica)
2. [Topología](#-2-topología)
3. [Conceptos previos](#-3-conceptos-previos-lo-que-necesitas-saber-antes)
4. [Paso 1 – Subneteo](#-paso-1--subneteo)
5. [Paso 2 – Configurar las PCs](#-paso-2--configurar-las-pcs)
6. [Paso 3 – Switch0: VLANs y trunk](#-paso-3--switch0-vlans-y-trunk)
7. [Paso 4 – Router1: Router-on-a-stick y ruta por defecto](#-paso-4--router1-router-on-a-stick-y-ruta-por-defecto)
8. [Paso 5 – Switch capa 3: rutas estáticas y ruta flotante](#-paso-5--switch-capa-3-mls-rutas-estáticas-y-ruta-flotante)
9. [Paso 6 – Router0: ruta sumarizada](#-paso-6--router0-lan-1-y-ruta-sumarizada)
10. [Paso 7 – Router2: rutas de regreso](#-paso-7--router2-rutas-de-regreso)
11. [Paso 8 – Verificación](#-paso-8--verificación)
12. [Errores reales que cometimos (y cómo los resolvimos)](#-errores-reales-que-cometimos-y-cómo-los-resolvimos)
13. [Preguntas de repaso](#-preguntas-de-repaso)
14. [Resumen rápido de comandos](#-resumen-rápido-de-comandos)

---

## 📝 1. Enunciado de la práctica

Con la red **10.0.0.0/8**:

- Realizar el subneteo, usando una subred de **300 hosts para la LAN 1**.
- Asignar direcciones correctas a cada **enlace punto a punto** (PP1, PP2, PP3 y PP4).
- Configurar **rutas estáticas**.
- Hacer que desde el **Router0** se llegue a la **VLAN 1** y a la **VLAN 2** mediante una **ruta sumarizada**.
- Realizar una **ruta flotante** del **Switch capa 3** hacia el **Router2**.
- Hacer del **Router1** al **Switch capa 3** una **ruta por defecto**.

Las VLANs ya vienen definidas en la topología:

| VLAN | Red |
|---|---|
| VLAN 1 | 192.168.25.0/24 |
| VLAN 2 | 192.168.26.0/24 |

---

## 🗺️ 2. Topología

> 💡 Sube la captura de tu topología al repositorio con el nombre `topologia.png` para que se muestre aquí.

![Topología de la práctica](topologia.png)

Representación simplificada:

```mermaid
graph LR
    PC0["PC0<br/>VLAN 1"] --- SW0["Switch0<br/>2960"]
    PC1["PC1<br/>VLAN 1"] --- SW0
    PC4["PC4<br/>VLAN 2"] --- SW0
    PC5["PC5<br/>VLAN 2"] --- SW0
    SW0 ---|"Trunk"| R1["Router1"]
    R1 ---|"PP1"| MLS["Switch capa 3<br/>3560"]
    MLS ---|"PP2 · principal"| R2["Router2"]
    MLS -.-|"PP3 · flotante"| R2
    MLS ---|"PP4"| R0["Router0"]
    R0 --- SW1["Switch1<br/>2960"]
    SW1 --- PC2["PC2<br/>LAN 1"]
    SW1 --- PC3["PC3<br/>LAN 1"]
```

En esta guía, **MLS** (*Multilayer Switch*) significa el Switch capa 3.

---

## 📚 3. Conceptos previos (lo que necesitas saber antes)

Antes de escribir un solo comando, conviene entender estas ideas. Todo lo que viene después se apoya en ellas.

| Concepto | Explicación sencilla | Analogía |
|---|---|---|
| **Dirección IP** | Identifica a un equipo dentro de una red. | La dirección de una casa. |
| **Máscara de subred** | Indica qué parte de la IP es "la red" y qué parte es "el equipo". | Separa el nombre de la calle del número de la casa. |
| **Gateway** | Router al que un equipo envía todo lo que no pertenece a su red. | La puerta de salida del barrio. |
| **Subneteo** | Dividir una red grande en redes más pequeñas. | Dividir un terreno en lotes. |
| **VLSM** | Usar máscaras de distinto tamaño según lo que necesita cada red. | Lotes grandes para edificios, lotes pequeños para casetas. |
| **VLAN** | Red lógica separada dentro de un mismo switch. | Pisos de un edificio que comparten ascensor pero no oficinas. |
| **Trunk** | Enlace que transporta varias VLANs por un solo cable. | Una autopista con carriles por destino. |
| **Ruta estática** | Camino escrito a mano: "para llegar a X, entrégalo a Y". | Indicaciones que le das a un taxista. |
| **Ruta por defecto** | "Todo lo que no conozcas, mándalo aquí". | "Si no sabes dónde queda, pregunta en la oficina central". |
| **Ruta sumarizada** | Una sola ruta que representa varias redes. | Decir "zona norte" en lugar de nombrar cada barrio. |
| **Ruta flotante** | Ruta de respaldo que solo se activa si la principal falla. | La llanta de repuesto. |
| **Distancia administrativa (AD)** | Número que indica qué tan confiable es una ruta. Gana el **menor**. | Preferir la recomendación de quien mejor conoces. |

### 🔑 Tres reglas de oro del enrutamiento

1. **Un router solo conoce, por sí mismo, las redes conectadas a sus interfaces.** Todo lo demás hay que enseñárselo con rutas.
2. **Un ping necesita camino de ida y de vuelta.** Muchas veces el paquete llega bien, pero la respuesta no sabe regresar.
3. **El router siempre elige la ruta más específica** (la de máscara más larga). A esto se le llama *longest match*.

---

## 🧮 Paso 1 – Subneteo

### 1.1 Subred para la LAN 1 (300 hosts)

**Pregunta clave:** ¿cuántos bits de host necesito para que quepan 300 equipos?

Usamos la fórmula:

$$2^n - 2 \geq \text{hosts}$$

Se restan 2 porque en toda red hay dos direcciones que **no** se asignan a equipos: la dirección de **red** (la primera) y la de **broadcast** (la última).

| n (bits de host) | 2ⁿ − 2 | ¿Alcanza para 300? |
|---|---|---|
| 8 | 254 | ❌ No |
| **9** | **510** | ✅ **Sí** |

Con 9 bits de host, el prefijo es **32 − 9 = /23**.

**¿Cómo se convierte /23 en máscara decimal?** Se escriben 23 unos seguidos de ceros:

```
11111111.11111111.11111110.00000000
   255  .   255  .   254  .    0      →  255.255.254.0
```

**¿Cada cuánto salta una subred /23?** El salto se calcula restando a 256 el octeto de la máscara que no es ni 255 ni 0: 256 − 254 = **2**. Ese salto ocurre en el **tercer octeto**:

```
10.0.0.0/23, 10.0.2.0/23, 10.0.4.0/23, ... , 10.255.254.0/23
```

**¿Cuántas subredes /23 salen?** Partimos de /8 y llegamos a /23, así que prestamos 23 − 8 = 15 bits. Eso da 2¹⁵ = **32 768 subredes**.

Tomamos la **primera** para la LAN 1:

| Dato | Valor |
|---|---|
| Red | 10.0.0.0/23 |
| Máscara | 255.255.254.0 |
| Primer host | 10.0.0.1 → gateway (Router0) |
| Último host | 10.0.1.254 |
| Broadcast | 10.0.1.255 |
| Hosts disponibles | 510 |

> 🤔 **¿Por qué el rango llega hasta 10.0.1.255?** Una red /23 equivale a dos bloques de 256 direcciones. Por eso ocupa 10.0.**0**.x y 10.0.**1**.x.

### 1.2 Los enlaces punto a punto: VLSM usando la última subred

Un enlace entre dos equipos de red solo necesita **2 direcciones**, una para cada extremo. Si le diéramos un /23, desperdiciaríamos 508 direcciones.

Con **/30** hay 2 bits de host: 2² − 2 = **2 hosts**, exactamente lo necesario.

| Dato | Valor |
|---|---|
| Prefijo | /30 |
| Máscara | 255.255.255.252 |
| Salto | 256 − 252 = **4** (cuarto octeto) |

**¿De dónde sacamos estas redes?** El método visto en clase consiste en tomar la **última subred /23** y volver a subnetearla en /30. A esto se le llama **VLSM** (*Variable Length Subnet Mask*): dentro de la misma red principal conviven máscaras de distinto tamaño.

**¿Cómo encontrar la última subred /23?**

- El segundo octeto llega hasta su máximo: **255**.
- En el tercer octeto el salto es de 2, así que el último múltiplo de 2 que no pasa de 255 es **254**.
- Resultado: **10.255.254.0/23**.

Al dividirla en bloques /30 obtenemos:

| Enlace | Red | Extremo A | Extremo B |
|---|---|---|---|
| PP1 | 10.255.254.0/30 | Router1 Gig0/0 → **10.255.254.1** | MLS Fa0/4 → **10.255.254.2** |
| PP2 (principal) | 10.255.254.4/30 | MLS Fa0/1 → **10.255.254.5** | Router2 Gig0/0 → **10.255.254.6** |
| PP3 (flotante) | 10.255.254.8/30 | MLS Fa0/2 → **10.255.254.9** | Router2 Gig0/1 → **10.255.254.10** |
| PP4 | 10.255.254.12/30 | MLS Fa0/3 → **10.255.254.13** | Router0 Gig0/0 → **10.255.254.14** |

> ⚠️ En cada /30, la primera dirección (.0, .4, .8, .12) es la **red** y la última (.3, .7, .11, .15) es el **broadcast**. Ninguna de las dos se asigna a una interfaz.

### 1.3 ¿Y las VLANs?

Las VLANs **no se toman del 10.0.0.0/8**, porque el enunciado ya les asigna sus redes (192.168.25.0/24 y 192.168.26.0/24). Lo importante es entender que **cada VLAN es una red distinta**. Si dos VLANs compartieran la misma red, el router no podría distinguirlas ni enrutar entre ellas.

### 1.4 Tabla de direccionamiento completa

| Equipo | Interfaz | IP | Máscara | Gateway |
|---|---|---|---|---|
| Router1 | Gig0/0 | 10.255.254.1 | 255.255.255.252 | — |
| Router1 | Gig0/1.1 (VLAN 1) | 192.168.25.1 | 255.255.255.0 | — |
| Router1 | Gig0/1.2 (VLAN 2) | 192.168.26.1 | 255.255.255.0 | — |
| MLS | Fa0/4 | 10.255.254.2 | 255.255.255.252 | — |
| MLS | Fa0/1 | 10.255.254.5 | 255.255.255.252 | — |
| MLS | Fa0/2 | 10.255.254.9 | 255.255.255.252 | — |
| MLS | Fa0/3 | 10.255.254.13 | 255.255.255.252 | — |
| Router2 | Gig0/0 | 10.255.254.6 | 255.255.255.252 | — |
| Router2 | Gig0/1 | 10.255.254.10 | 255.255.255.252 | — |
| Router0 | Gig0/0 | 10.255.254.14 | 255.255.255.252 | — |
| Router0 | Gig0/1 | 10.0.0.1 | 255.255.254.0 | — |
| PC0 | Fa0 | 192.168.25.2 | 255.255.255.0 | 192.168.25.1 |
| PC1 | Fa0 | 192.168.25.3 | 255.255.255.0 | 192.168.25.1 |
| PC4 | Fa0 | 192.168.26.2 | 255.255.255.0 | 192.168.26.1 |
| PC5 | Fa0 | 192.168.26.3 | 255.255.255.0 | 192.168.26.1 |
| PC2 | Fa0 | 10.0.0.2 | 255.255.254.0 | 10.0.0.1 |
| PC3 | Fa0 | 10.0.0.3 | 255.255.254.0 | 10.0.0.1 |

> 💡 **Consejo:** llena esta tabla **antes** de configurar cualquier equipo. La mayoría de los errores de una práctica vienen de improvisar direcciones sobre la marcha.

---

## 💻 Paso 2 – Configurar las PCs

En cada PC entra a **Desktop → IP Configuration**, selecciona **Static** y escribe los datos de la tabla.

**¿Por qué importa tanto la máscara en la PC?** La PC usa la máscara para decidir si el destino está en **su misma red** o si debe mandarlo al **gateway**:

- Si PC0 tuviera máscara 255.255.0.0, creería que 192.168.26.2 está en su misma red.
- Entonces intentaría hablarle directamente, sin pasar por el router, y el ping fallaría.

**¿Por qué importa el gateway?** Sin gateway, la PC solo puede comunicarse con su propia red. No tiene a quién entregarle el tráfico hacia otras redes.

---

## 🔀 Paso 3 – Switch0: VLANs y trunk

```
enable
configure terminal
hostname Switch0
vlan 2
 name VLAN2
 exit
interface range fa0/4 - 5
 switchport mode access
 switchport access vlan 2
 exit
interface fa0/1
 switchport mode trunk
 exit
end
write
```

### ¿Por qué cada comando?

| Comando | Propósito |
|---|---|
| `vlan 2` / `name VLAN2` | Crea la VLAN 2. La VLAN 1 no se crea porque **existe por defecto**. |
| `interface range fa0/4 - 5` | Configura varios puertos a la vez (PC4 y PC5). |
| `switchport mode access` | Un puerto **de acceso** pertenece a **una sola VLAN**. Es lo normal para conectar una PC. |
| `switchport access vlan 2` | Asigna esos puertos a la VLAN 2. |
| `switchport mode trunk` | El puerto hacia el router debe transportar **ambas VLANs** por el mismo cable. |
| `write` | Guarda la configuración para que no se pierda al reiniciar. |

> 🤔 **¿Por qué Fa0/2 y Fa0/3 no se configuran?** Porque todos los puertos pertenecen a la VLAN 1 desde fábrica, y PC0 y PC1 deben estar justamente en la VLAN 1.

> 🏷️ **¿Cómo sabe el trunk a qué VLAN pertenece cada trama?** Le agrega una **etiqueta** según el estándar **802.1Q**. La excepción es la **VLAN nativa** (por defecto, la VLAN 1), que viaja **sin etiqueta**.

---

## 🛜 Paso 4 – Router1: Router-on-a-stick y ruta por defecto

### El problema que resuelve

Los equipos de VLANs distintas **no pueden comunicarse sin un router**, porque son redes diferentes. Pero Router1 tiene **un solo cable** hacia Switch0.

La solución es **Router-on-a-stick**: dividir esa interfaz física en **subinterfaces virtuales**, una por VLAN. Cada subinterfaz funciona como el gateway de su VLAN.

```
enable
configure terminal
hostname Router1
interface gig0/1
 no shutdown
 exit
interface gig0/1.1
 encapsulation dot1Q 1 native
 ip address 192.168.25.1 255.255.255.0
 exit
interface gig0/1.2
 encapsulation dot1Q 2
 ip address 192.168.26.1 255.255.255.0
 exit
interface gig0/0
 ip address 10.255.254.1 255.255.255.252
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 10.255.254.2
end
write
```

### ¿Por qué cada comando?

| Comando | Propósito |
|---|---|
| `interface gig0/1` + `no shutdown` | Las interfaces de un router vienen **apagadas**. Si la física está apagada, sus subinterfaces tampoco funcionan. |
| `interface gig0/1.1` | Crea una subinterfaz. El número después del punto es solo un **nombre**; por orden, se usa el mismo número de la VLAN. |
| `encapsulation dot1Q 1 native` | Indica que esta subinterfaz atiende la **VLAN 1**, que es la nativa del trunk (viaja sin etiqueta). |
| `encapsulation dot1Q 2` | Indica que esta subinterfaz atiende la **VLAN 2**. **Este número es el que realmente manda.** |
| `ip address ...` | La IP de cada subinterfaz es el **gateway** de su VLAN. |
| `ip route 0.0.0.0 0.0.0.0 10.255.254.2` | **Ruta por defecto** hacia el Switch capa 3, como pide el enunciado. |

> ❓ **¿Por qué la interfaz física Gig0/1 no lleva IP?** Porque funciona solo como el "tubo" que transporta las VLANs. Las IPs van en las subinterfaces. En `show ip interface brief` verás Gig0/1 como **unassigned**, y eso es **correcto**.

> ❓ **¿Por qué no aparece "Vlan2" en `show ip interface brief`?** En Router-on-a-stick las VLANs aparecen como **subinterfaces** (Gig0/1.1 y Gig0/1.2), no como interfaces "Vlan". Si ves una interfaz **Vlan1** sin asignar, puedes ignorarla: no participa en esta práctica.

### La ruta por defecto de Router1

`0.0.0.0 0.0.0.0` significa **"cualquier destino"**, porque una máscara de ceros no exige que coincida ningún bit.

Router1 solo tiene dos salidas: las VLANs, que ya conoce porque están conectadas, y el Switch capa 3. Por eso, en lugar de escribir una ruta para cada red remota, basta con decirle: *"todo lo que no conozcas, entrégaselo al MLS"*.

---

## 🧠 Paso 5 – Switch capa 3 (MLS): rutas estáticas y ruta flotante

El MLS es el **centro de la topología**: todo el tráfico entre zonas pasa por él.

```
enable
configure terminal
hostname MLS
ip routing
interface fa0/4
 no switchport
 ip address 10.255.254.2 255.255.255.252
 exit
interface fa0/1
 no switchport
 ip address 10.255.254.5 255.255.255.252
 exit
interface fa0/2
 no switchport
 ip address 10.255.254.9 255.255.255.252
 exit
interface fa0/3
 no switchport
 ip address 10.255.254.13 255.255.255.252
 exit
ip route 192.168.25.0 255.255.255.0 10.255.254.1
ip route 192.168.26.0 255.255.255.0 10.255.254.1
ip route 10.0.0.0 255.255.254.0 10.255.254.14
ip route 0.0.0.0 0.0.0.0 10.255.254.6
ip route 0.0.0.0 0.0.0.0 10.255.254.10 5
end
write
```

### 5.1 Comandos propios de un switch capa 3

| Comando | Propósito |
|---|---|
| `ip routing` | Activa el enrutamiento. **Sin este comando, el switch no enruta**, aunque tenga rutas configuradas. |
| `no switchport` | Convierte un puerto de switch en un **puerto de router**, que acepta una dirección IP. Sin él, el comando `ip address` da error. |

> 💡 A diferencia de los routers, los puertos del MLS no necesitan `no shutdown`: vienen encendidos.

### 5.2 Anatomía de una ruta estática

```
ip route  192.168.25.0   255.255.255.0   10.255.254.1   [5]
          └ red destino  └ su máscara    └ siguiente    └ distancia administrativa
                                           salto          (opcional, por defecto 1)
```

Se lee como una frase: ***"Para llegar a la red X, entrégale el paquete a Y."***

**¿Qué es el siguiente salto?** Es la IP del **vecino directo** que recibirá el paquete. Debe pertenecer a una red **conectada** al equipo. Por eso siempre es una IP de algún punto a punto.

### 5.3 ¿Qué hace cada ruta del MLS?

El MLS solo conoce, por sí mismo, sus cuatro enlaces /30. No conoce las VLANs ni la LAN 1, así que hay que enseñárselas:

| Ruta | Se lee como… | ¿Por qué ese siguiente salto? |
|---|---|---|
| `192.168.25.0 255.255.255.0 10.255.254.1` | "Para llegar a la VLAN 1, entrégalo a Router1." | Router1 tiene la VLAN 1 conectada. |
| `192.168.26.0 255.255.255.0 10.255.254.1` | "Para llegar a la VLAN 2, entrégalo a Router1." | Router1 tiene la VLAN 2 conectada. |
| `10.0.0.0 255.255.254.0 10.255.254.14` | "Para llegar a la LAN 1, entrégalo a Router0." | Router0 tiene la LAN 1 conectada. |
| `0.0.0.0 0.0.0.0 10.255.254.6` | "Todo lo desconocido, mándalo a Router2 por PP2." | Es la **ruta principal**. |
| `0.0.0.0 0.0.0.0 10.255.254.10 5` | "Si PP2 falla, manda lo desconocido a Router2 por PP3." | Es la **ruta flotante**. |

> ⚠️ **La máscara debe ser la de la red destino.** La LAN 1 es /23, así que su ruta usa 255.255.254.0. Si escribieras 255.255.255.0, las direcciones 10.0.1.x quedarían sin camino.

### 5.4 ¿La ruta por defecto no "choca" con las otras?

No, gracias a la regla del ***longest match***. Por ejemplo, si llega un paquete para 10.0.0.2:

| Ruta | Prefijo | ¿Coincide? | Resultado |
|---|---|---|---|
| 10.0.0.0/23 → Router0 | /23 | Sí | ✅ **Gana** (más específica) |
| 0.0.0.0/0 → Router2 | /0 | Sí | Pierde |

La ruta por defecto solo se usa cuando **ninguna otra** coincide.

### 5.5 La ruta flotante y la distancia administrativa

Cuando un equipo tiene **dos rutas al mismo destino con la misma máscara**, las desempata con la **distancia administrativa (AD)**. **Gana el número más bajo.**

| Tipo de ruta | AD |
|---|---|
| Red directamente conectada | 0 |
| Ruta estática | **1** |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

Así funciona la ruta flotante:

```mermaid
flowchart TD
    A["Dos rutas 0.0.0.0/0<br/>PP2 con AD 1 · PP3 con AD 5"] --> B{"¿PP2 funciona?"}
    B -- "Sí" --> C["Gana AD 1<br/>Tráfico por PP2<br/>La de AD 5 queda oculta"]
    B -- "No" --> D["La ruta de AD 1 se elimina<br/>Entra la de AD 5<br/>Tráfico por PP3"]
    D --> E{"¿PP2 vuelve?"}
    E -- "Sí" --> C
```

- La ruta de AD 5 **no aparece** en `show ip route` mientras la principal esté activa. Está guardada en la configuración, "flotando" por encima, esperando su turno.
- El valor 5 es una convención. Puede ser cualquier número **mayor que el de la ruta principal** (1) y menor que 255.

---

## 📦 Paso 6 – Router0: LAN 1 y ruta sumarizada

```
enable
configure terminal
hostname Router0
interface gig0/1
 ip address 10.0.0.1 255.255.254.0
 no shutdown
 exit
interface gig0/0
 ip address 10.255.254.14 255.255.255.252
 no shutdown
 exit
ip route 192.168.24.0 255.255.252.0 10.255.254.13
ip route 10.255.254.0 255.255.255.240 10.255.254.13
end
write
```

### 6.1 ¿Qué es sumarizar y para qué sirve?

Sumarizar es **reemplazar varias rutas por una sola** que las contiene a todas. Así las tablas de rutas quedan más pequeñas y fáciles de administrar. Es como decir "zona norte" en lugar de nombrar cada barrio.

### 6.2 Cálculo paso a paso

**Paso A.** Escribe las redes a sumarizar. Solo cambia el tercer octeto:

```
192.168.25.0
192.168.26.0
```

**Paso B.** Pasa ese octeto a binario:

```
25  =  0 0 0 1 1 0 0 1
26  =  0 0 0 1 1 0 1 0
```

**Paso C.** Cuenta los bits iguales **de izquierda a derecha**, hasta el primero que cambie:

```
25  =  0 0 0 1 1 0 | 0 1
26  =  0 0 0 1 1 0 | 1 0
       ───────────
       6 bits iguales
```

**Paso D.** Calcula el prefijo: 16 bits (los dos primeros octetos, que son iguales) + 6 = **/22**.

**Paso E.** Calcula la red: se copian los bits comunes y el resto se pone en cero.

```
0 0 0 1 1 0 0 0  =  24   →   192.168.24.0/22
```

**Paso F.** Calcula la máscara: /22 = 11111111.11111111.11111100.00000000 = **255.255.252.0**.

| Resultado | Valor |
|---|---|
| Red sumarizada | **192.168.24.0/22** |
| Máscara | **255.255.252.0** |
| Rango que cubre | 192.168.24.0 – 192.168.27.255 |

> 🤔 **Observa:** la sumarizada también cubre 192.168.24.0 y 192.168.27.0, que no existen en la topología. Esto es normal. Una sumarización siempre abarca un bloque de tamaño potencia de 2.

### 6.3 La segunda ruta (hacia los punto a punto)

`10.255.254.0 255.255.255.240` (/28) cubre de .0 a .15, es decir, **los cuatro enlaces /30** en una sola ruta. No la pide el enunciado, pero permite que la LAN 1 alcance las interfaces de Router1 y Router2, lo cual es útil para verificar.

---

## 🔁 Paso 7 – Router2: rutas de regreso

```
enable
configure terminal
hostname Router2
interface gig0/0
 ip address 10.255.254.6 255.255.255.252
 no shutdown
 exit
interface gig0/1
 ip address 10.255.254.10 255.255.255.252
 no shutdown
 exit
ip route 10.0.0.0 255.0.0.0 10.255.254.5
ip route 192.168.24.0 255.255.252.0 10.255.254.5
ip route 10.0.0.0 255.0.0.0 10.255.254.9 5
ip route 192.168.24.0 255.255.252.0 10.255.254.9 5
end
write
```

### ¿Por qué estas rutas?

Router2 recibe tráfico, pero necesita saber **cómo responder** (regla de oro n.º 2). Usamos dos sumarizaciones para escribir pocas rutas:

| Ruta | Cubre | Razonamiento |
|---|---|---|
| `10.0.0.0 255.0.0.0` | LAN 1 y todos los PP | La LAN 1 (10.0.x) y los PP (10.255.254.x) están en extremos opuestos de la red, así que la forma más sencilla de cubrir ambos es la red completa /8. |
| `192.168.24.0 255.255.252.0` | VLAN 1 y VLAN 2 | Es la misma sumarizada que calculamos en Router0. |

Cada ruta se repite con **AD 5** por PP3. Así, si PP2 falla, **el regreso también** usa el enlace de respaldo.

> ❓ **¿No es un problema que 10.0.0.0/8 incluya las redes conectadas de Router2?** No. Una red conectada (/30) es **más específica** que la /8, así que siempre gana (*longest match*).

---

## ✅ Paso 8 – Verificación

### 8.1 Comandos de diagnóstico

| Comando | ¿Qué revisa? | ¿Qué esperar? |
|---|---|---|
| `show ip interface brief` | IPs y estado de las interfaces | Interfaces usadas en **up / up**, con la IP correcta. |
| `show ip route` | Tabla de rutas | **C** = conectada, **S** = estática, **S\*** = ruta por defecto. |
| `show vlan brief` | VLANs y puertos del switch | Fa0/4 y Fa0/5 en la VLAN 2. |
| `show interfaces trunk` | Enlaces trunk | Fa0/1 en estado *trunking*. |
| `tracert <IP>` (desde una PC) | Recorrido del paquete | Muestra cada salto; el último que responde indica dónde se corta. |

### 8.2 Tabla de rutas esperada en el MLS

```
Gateway of last resort is 10.255.254.6 to network 0.0.0.0

S    10.0.0.0/23 [1/0] via 10.255.254.14
C    10.255.254.0/30 is directly connected, FastEthernet0/4
C    10.255.254.4/30 is directly connected, FastEthernet0/1
C    10.255.254.8/30 is directly connected, FastEthernet0/2
C    10.255.254.12/30 is directly connected, FastEthernet0/3
S    192.168.25.0/24 [1/0] via 10.255.254.1
S    192.168.26.0/24 [1/0] via 10.255.254.1
S*   0.0.0.0/0 [1/0] via 10.255.254.6
```

En **[1/0]**, el primer número es la **distancia administrativa** y el segundo es la **métrica**.

### 8.3 Pruebas de conectividad

| Desde | Hacia | Comprueba |
|---|---|---|
| PC0 | 192.168.25.1 | Gateway de la VLAN 1 |
| PC4 | 192.168.26.1 | Gateway de la VLAN 2 |
| PC0 | PC4 (192.168.26.2) | Enrutamiento entre VLANs |
| PC2 | PC0 (192.168.25.2) | Ruta sumarizada de Router0 |
| PC0 | PC2 (10.0.0.2) | Ruta por defecto de Router1 |
| PC2 | 10.255.254.6 | Ruta principal hacia Router2 |

> 💡 El primer ping puede fallar mientras se resuelve **ARP** (la traducción de IP a dirección MAC). Si pasa, repítelo.

Recorrido esperado de PC2 hacia PC0 con `tracert 192.168.25.2`:

```
1   10.0.0.1         Router0
2   10.255.254.13    MLS
3   10.255.254.1     Router1
4   192.168.25.2     PC0
```

### 8.4 Prueba de la ruta flotante

1. En el MLS, `show ip route`: la S\* debe apuntar a **10.255.254.6**.
2. Simula la caída del enlace principal:
   ```
   configure terminal
   interface fa0/1
    shutdown
   end
   show ip route
   ```
3. La S\* ahora debe decir `[5/0] via 10.255.254.10`. ¡La ruta flotante entró en acción!
4. Desde PC0, haz `ping 10.255.254.10` para confirmar que el tráfico pasa por el respaldo.
5. Restaura el enlace con `no shutdown` en Fa0/1 y verifica que la ruta principal regrese.

---

## 🐞 Errores reales que cometimos (y cómo los resolvimos)

Equivocarse es parte del aprendizaje. Estos son los errores que aparecieron al hacer esta práctica y lo que enseña cada uno.

### Error 1: `% 192.168.0.0 overlaps with GigabitEthernet0/1.1`

**Causa:** se configuraron las subinterfaces con máscara **255.255.0.0** en lugar de **255.255.255.0**.

| Subinterfaz | IP | Máscara usada | Red resultante |
|---|---|---|---|
| Gig0/1.1 | 192.168.25.1 | 255.255.0.0 | 192.168.0.0 |
| Gig0/1.2 | 192.168.26.1 | 255.255.0.0 | 192.168.0.0 ❌ La misma |

Con /16 solo cuentan los dos primeros octetos, así que ambas subinterfaces quedaban en la **misma red**. Un router no permite dos interfaces en la misma red, y la IP de Gig0/1.2 **nunca se guardó**.

**Solución:** corregir primero la .1 y luego asignar la .2, ambas con 255.255.255.0.

**📌 Lección:** la máscara define la red. Una máscara incorrecta puede hacer que redes distintas "parezcan" la misma.

### Error 2: usar la dirección de red como IP de interfaz

**Causa:** se intentó `ip address 192.168.25.0 ...`.

**📌 Lección:** la dirección .0 identifica a la red y no se asigna a ningún equipo. El gateway debe ser una dirección de host, como **.1**.

### Error 3: `encapsulation dot1Q native` → `% Invalid input`

**Causa:** faltaba el número de VLAN.

**📌 Lección:** `encapsulation dot1Q` **siempre** lleva el número de VLAN. La forma correcta es `encapsulation dot1Q 1 native`.

### Error 4: un error de tecleo que rompió toda la comunicación

**Síntoma:** PC2 no hacía ping a PC0. En el MLS, `show ip route` mostraba:

```
C    10.225.254.0/30 is directly connected, FastEthernet0/4
```

**Causa:** se escribió **10.225.254.2** en lugar de **10.255.254.2**. Con eso, el MLS y Router1 quedaron en **redes distintas**, aunque el cable estuviera conectado. Hubo dos consecuencias:

- Las rutas del MLS hacia las VLANs (siguiente salto 10.255.254.1) **no aparecían en la tabla**, porque el siguiente salto era inalcanzable.
- La ruta por defecto de Router1 (hacia 10.255.254.2) apuntaba a una IP que no existía.

**📌 Lección:** si una ruta estática **no aparece** en `show ip route` aunque la escribiste, casi siempre es porque **su siguiente salto no pertenece a ninguna red conectada**. En ese caso, revisa las IPs de las interfaces antes que las rutas.

### Error 5: confundir qué hace la ruta por defecto del MLS

**Duda:** "¿La S\* no debería apuntar a .3?"

**Aclaración:** no. La ruta por defecto del MLS debe ir hacia **Router2** (10.255.254.6), como pide el enunciado. Además, 10.255.254.3 es la dirección de **broadcast** de PP1 y no puede asignarse a ningún equipo.

**📌 Lección:** antes de corregir una ruta, pregúntate *"¿hacia qué equipo debe ir este tráfico?"* y busca la IP de **ese vecino** en la tabla de direccionamiento.

### Método de diagnóstico que funcionó

```mermaid
flowchart TD
    A["El ping falla"] --> B["¿La PC llega a su gateway?"]
    B -- "No" --> B1["Revisa IP, máscara y gateway de la PC,<br/>VLANs, trunk y subinterfaces"]
    B -- "Sí" --> C["¿Los routers vecinos se hacen ping<br/>en cada enlace punto a punto?"]
    C -- "No" --> C1["Revisa IPs de interfaces,<br/>no shutdown, no switchport y cables"]
    C -- "Sí" --> D["Revisa show ip route en cada equipo<br/>¿Están todas las rutas S?"]
    D --> E["Usa tracert para ver dónde se corta<br/>y revisa también el camino de vuelta"]
```

---

## 🧪 Preguntas de repaso

Intenta responder antes de abrir la respuesta.

<details>
<summary><b>1. ¿Por qué la LAN 1 usa /23 y no /24?</b></summary>

Porque una /24 solo tiene 254 hosts, y se necesitan 300. Con /23 hay 2⁹ − 2 = 510 hosts.
</details>

<details>
<summary><b>2. ¿Por qué los enlaces punto a punto usan /30?</b></summary>

Porque solo hay dos equipos en el enlace, y /30 ofrece exactamente 2 hosts utilizables. Cualquier máscara más grande desperdiciaría direcciones.
</details>

<details>
<summary><b>3. ¿Qué pasaría si olvidas <code>ip routing</code> en el switch capa 3?</b></summary>

El switch no enrutaría el tráfico entre sus interfaces, aunque tuviera IPs y rutas configuradas. Ningún ping entre zonas funcionaría.
</details>

<details>
<summary><b>4. Si a la ruta flotante le pusieras AD 1, ¿seguiría siendo flotante?</b></summary>

No. Las dos rutas tendrían la misma AD, así que ambas entrarían a la tabla y el tráfico se repartiría entre los dos enlaces (balanceo de carga). Para que sea de respaldo, su AD debe ser **mayor** que la de la principal.
</details>

<details>
<summary><b>5. ¿Qué red sumarizada cubriría 192.168.8.0/24 y 192.168.9.0/24?</b></summary>

8 = 00001000 y 9 = 00001001, que tienen 7 bits iguales. Entonces el prefijo es 16 + 7 = /23, y la ruta es **192.168.8.0/23** (255.255.254.0).
</details>

<details>
<summary><b>6. ¿Por qué Router1 no necesita rutas específicas hacia la LAN 1?</b></summary>

Porque su única salida hacia el resto de la red es el MLS. Una ruta por defecto hacia el MLS cubre cualquier destino desconocido, incluida la LAN 1.
</details>

<details>
<summary><b>7. PC0 llega a su gateway, pero no a PC2. En el MLS falta la ruta 10.0.0.0/23. ¿En qué sentido falla el ping?</b></summary>

Falla la **ida**: el paquete llega al MLS, pero este no sabe cómo alcanzar la LAN 1. Tampoco podría funcionar la vuelta de un ping iniciado desde PC2, porque la respuesta pasaría por el mismo MLS.
</details>

---

## 📋 Resumen rápido de comandos

| Objetivo | Comando |
|---|---|
| Entrar al modo privilegiado | `enable` |
| Entrar al modo de configuración | `configure terminal` |
| Encender una interfaz de router | `no shutdown` |
| Crear una VLAN | `vlan 2` |
| Asignar un puerto a una VLAN | `switchport mode access` + `switchport access vlan 2` |
| Crear un trunk | `switchport mode trunk` |
| Subinterfaz de la VLAN nativa | `encapsulation dot1Q 1 native` |
| Subinterfaz de otra VLAN | `encapsulation dot1Q 2` |
| Activar enrutamiento en un switch capa 3 | `ip routing` |
| Convertir un puerto de switch en puerto de router | `no switchport` |
| Ruta estática | `ip route <red> <máscara> <siguiente salto>` |
| Ruta por defecto | `ip route 0.0.0.0 0.0.0.0 <siguiente salto>` |
| Ruta flotante | `ip route <red> <máscara> <siguiente salto> <AD mayor>` |
| Eliminar un comando | Anteponer `no` al comando |
| Ejecutar un `show` desde modo configuración | `do show ...` |
| Guardar la configuración | `write` o `copy running-config startup-config` |

---

## 🛠️ Herramientas

- **Cisco Packet Tracer**
- Equipos: Router Cisco 1941, Switch Cisco 2960-24TT y Multilayer Switch Cisco 3560-24PS

---

> ✍️ *"Un comando que entiendes vale más que diez que copias."* Si algo de esta guía no te quedó claro, vuelve a los [conceptos previos](#-3-conceptos-previos-lo-que-necesitas-saber-antes): casi siempre la respuesta está ahí.
