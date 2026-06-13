# 🌐 Guía de Subneteo: IPv4 e IPv6
### Recurso Pedagógico — Redes de Computadoras

> **¿Cómo usar esta guía?**
> Lee cada sección con calma, no saltes las analogías ni los ejemplos. Al final de cada bloque encontrarás un **"Momento de chequeo"** para verificar que realmente lo entendiste antes de avanzar. ¡El subneteo se aprende haciendo, no memorizando!

---

## 1. ¿Por qué subnetear? La pregunta que todo buen ingeniero debe hacerse primero

Imagina que tienes una ciudad enorme sin barrios ni sectores. Cada vez que alguien grita un mensaje, *todos* en la ciudad lo escuchan, aunque no les importe. Caótico, ¿verdad? Eso es exactamente lo que pasa en una red grande sin subneteo.

**El subneteo (subnetting)** es el proceso de dividir una red grande en redes más pequeñas llamadas **subredes (subnets)**. Sus beneficios principales son:

- **Contiene el tráfico broadcast**: los mensajes de broadcast solo "gritan" dentro de su propia subred, no en toda la red.
- **Mejora el rendimiento**: menos tráfico innecesario = red más rápida.
- **Mayor seguridad y control**: puedes aislar departamentos o servicios.

### ¿Cómo se comunican las subredes entre sí?

Un **router** actúa como el "puente" entre subredes. Cada interfaz del router tiene una dirección IPv4 que pertenece a la subred a la que está conectada, y los dispositivos de esa subred usan esa interfaz como su **default gateway** (puerta de enlace predeterminada).

> 💡 **Analogía clave:** El router es como el guardia de seguridad de un edificio de oficinas. Cada piso (subred) tiene su propio guardia, y para pasar de un piso a otro, necesariamente pasas por él.

---

## 2. Subneteo Básico en IPv4 — El Arte de "Prestar Bits"

### La idea central: prestar bits del host para crear subredes

En IPv4, una dirección tiene una porción de **red** y una porción de **host**. El subneteo funciona tomando bits prestados de la parte de host y usándolos para identificar subredes.

**Regla de oro:**

```
Número de subredes = 2^n
(donde n = número de bits prestados)
```

### Ejemplo paso a paso: Prestando 1 bit

Tomemos la red `192.168.1.0/24`.

Si prestamos **1 bit** de la parte de host:

| | Subred | Rango de IPs | Máscara |
|---|---|---|---|
| Subred 0 | `192.168.1.0/25` | 192.168.1.0 – 192.168.1.127 | 255.255.255.128 |
| Subred 1 | `192.168.1.128/25` | 192.168.1.128 – 192.168.1.255 | 255.255.255.128 |

`2^1 = 2 subredes` ✔️

> 🧠 **Truco mental:** Cada vez que prestas un bit, duplicas la cantidad de subredes pero reduces a la mitad la cantidad de hosts disponibles por subred. Es un equilibrio constante.

---

## 3. Las Fórmulas Esenciales — Tu Kit de Herramientas 🔧

No hay forma de evitarlo: estas dos fórmulas son el núcleo del subneteo. Apréndetelas bien.

### Fórmula 1: Número de Subredes

```
Subredes = 2^n
```
donde **n** = número de bits prestados del campo de host.

### Fórmula 2: Número de Hosts por Subred

```
Hosts utilizables = 2^m - 2
```
donde **m** = número de bits restantes en la porción de host.

**¿Por qué el `-2`?**
Porque en cada subred existen dos direcciones reservadas que **no pueden asignarse a hosts**:
1. La **dirección de red** (primer IP de la subred)
2. La **dirección de broadcast** (última IP de la subred)

> 💡 **Ejemplo rápido:** Si quedan 5 bits para hosts → `2^5 - 2 = 30 hosts` utilizables por subred.

---

## 4. Creando Múltiples Subredes — Escalando el Concepto

### Prestando 2 bits → 4 subredes

```
2^2 = 4 subredes
```

Sobre la red `192.168.1.0/24`, al prestar 2 bits obtienes subredes con prefijo `/26`:

| Subred | Dirección de Red | Rango de Hosts | Broadcast |
|---|---|---|---|
| Subred 0 | 192.168.1.0/26 | .1 – .62 | .63 |
| Subred 1 | 192.168.1.64/26 | .65 – .126 | .127 |
| Subred 2 | 192.168.1.128/26 | .129 – .190 | .191 |
| Subred 3 | 192.168.1.192/26 | .193 – .254 | .255 |

### Prestando 3 bits → 8 subredes

```
2^3 = 8 subredes
```

Ahora el prefijo sería `/27` y cada subred tendría `2^5 - 2 = 30 hosts` utilizables.

> 📌 **Patrón que debes ver:** A medida que aumentas los bits prestados, el prefijo de la máscara crece (`/25`, `/26`, `/27`...) y los bloques de hosts se vuelven más pequeños.

---

## 5. Subneteo Basado en Requerimientos — Diseñando desde las necesidades reales

En la vida real, el proceso es al revés: primero conoces las necesidades y luego calculas la máscara.

### Punto de partida: ¿Qué necesitas?

Siempre debes responder **dos preguntas** antes de diseñar:

1. ¿Cuántas subredes necesito?
2. ¿Cuántos hosts necesita la subred más grande?

### Proceso para definir la máscara

**Si el requerimiento es por número de subredes:**
- Busca el menor `n` tal que `2^n ≥ subredes requeridas`
- Esos `n` bits se "prestan" de la parte de host

**Si el requerimiento es por número de hosts:**
- Busca el menor `m` tal que `2^m - 2 ≥ hosts requeridos`
- Esos `m` bits deben quedar en la parte de host

> ⚠️ **Error común:** Los estudiantes olvidan el `-2`. Si necesitas 30 hosts, necesitas al menos 5 bits (2^5 - 2 = 30), no 4 bits (2^4 - 2 = 14). ¡Siempre verifica!

### Consideración clave: el balance

> _"Es importante balancear el número de subredes necesarias y el número de hosts requeridos por la red más grande, diseñando para acomodar la cantidad máxima de hosts y permitir crecimiento futuro."_

Un buen diseño de red **siempre anticipa el crecimiento**. No diseñes para hoy; diseña para el doble de dispositivos que tienes hoy.

---

## 6. VLSM — Subneteo Inteligente y Eficiente 🎯

### El problema del subneteo tradicional

El subneteo tradicional asigna el **mismo tamaño** a todas las subredes. Esto genera un gran desperdicio porque:

- Una oficina grande necesita 50 hosts → se le asigna una subred `/26` (62 hosts útiles) ✔️
- Un enlace WAN entre dos routers necesita solo **2 hosts** → también se le asigna `/26` → ¡60 direcciones desperdiciadas! ❌

### La solución: VLSM (Variable Length Subnet Mask)

**VLSM** permite dividir el espacio de red en partes de tamaños desiguales. La idea es: **subnetear una subred** (subdividirla aún más).

El proceso:
1. Empieza con tu red principal
2. Crea subredes para las necesidades más grandes primero
3. Toma una de las subredes libres y subdivídela para necesidades más pequeñas
4. Repite el proceso cuantas veces sea necesario

### Ejemplo típico de VLSM

Para una red con varias LANs y enlaces WAN:
- Cada **LAN** recibe una subred `/27` → 30 hosts utilizables
- Cada **enlace WAN** recibe una subred `/30` → solo 2 hosts utilizables (exactamente lo que necesita)

> 💡 **Analogía VLSM:** Imagina que debes cortar una pizza para un grupo. En vez de dar tajadas iguales a todos, le das 3 tajadas al que tiene más hambre y media tajada al que solo quería probar. Usas toda la pizza sin desperdiciar nada.

---

## 7. Diseño Estructurado — Planificando la Red como un Profesional 📋

Un buen ingeniero de redes no improvisa. La asignación de direcciones debe ser **planificada y documentada** para:

- Prevenir **direcciones IP duplicadas** (¡causa de muchos dolores de cabeza!)
- Controlar el **acceso** a segmentos de la red
- Facilitar el **monitoreo** de seguridad y rendimiento

### Sobre la asignación dinámica

Las direcciones para dispositivos de usuario final (computadoras, teléfonos) generalmente se asignan de forma dinámica usando **DHCP** (Dynamic Host Configuration Protocol), evitando la configuración manual uno por uno.

---

## 8. Subneteo en IPv6 — Un mundo diferente 🌍

IPv6 fue diseñado con un espacio de direcciones tan enorme (128 bits) que la motivación para subnetear es completamente diferente.

### ¿Por qué subnetear en IPv6?

**No es para ahorrar direcciones** (hay más que suficientes para todos los dispositivos imaginables). El objetivo es **soportar un diseño jerárquico lógico** de la red.

### El ID de Subred en IPv6

En una dirección IPv6 típica `/48`, los bits del 49 al 64 se reservan para el **ID de Subred**, lo que permite hasta **65,536 subredes** dentro de un mismo prefijo de organización, sin afectar la porción de interfaz.

### Subneteo dentro del Interface ID

También es posible pedir bits prestados del **Interface ID** para crear subredes adicionales en IPv6, siguiendo una lógica similar al IPv4 pero con mucho más espacio disponible.

---

## 9. Resumen Visual — El Mapa Completo 🗺️

```
RED GRANDE (ej: 192.168.1.0/24)
│
├─── ¿Cuántas subredes necesito?
│         └── 2^n ≥ subredes necesarias
│             n bits prestados → nuevo prefijo = /24 + n
│
├─── ¿Cuántos hosts por subred?
│         └── 2^m - 2 ≥ hosts necesarios
│             m bits restantes para hosts
│
├─── ¿Tamaños diferentes? → Usar VLSM
│         └── Subdivide subredes en bloques de tamaño exacto
│
└─── ¿IPv6? → Subneteo jerárquico usando el ID de Subred
              No se hace para ahorrar, sino para organizar
```

---

## ✅ Momentos de Chequeo — ¿Realmente lo entendiste?

Antes de seguir, responde estas preguntas sin mirar la guía:

**Nivel Básico:**
1. ¿Qué pasa con el número de hosts disponibles cuando prestas más bits para subredes?
2. ¿Por qué al calcular hosts se resta 2?

**Nivel Intermedio:**
3. Si necesitas al menos 6 subredes, ¿cuántos bits debes prestar? ¿Cuántas subredes obtendrás realmente?
4. Si necesitas 100 hosts por subred, ¿cuántos bits debes dejar para hosts?

**Nivel Avanzado:**
5. Diseña un esquema VLSM para una red `10.0.0.0/24` con: un departamento de 50 hosts, uno de 25 hosts, y 2 enlaces WAN.
6. Explica con tus palabras por qué VLSM soluciona el problema de las conexiones WAN.

---

## 📖 Glosario Rápido

| Término | Definición rápida |
|---|---|
| **Subred (Subnet)** | Segmento lógico de una red más grande |
| **Máscara de subred** | Número que define cuántos bits son de red y cuántos de host |
| **VLSM** | Técnica que permite crear subredes de diferentes tamaños |
| **Default Gateway** | Interfaz del router que conecta a una subred con el resto |
| **Broadcast** | Mensaje enviado a todos los dispositivos de una red/subred |
| **DHCP** | Protocolo que asigna IPs automáticamente a los dispositivos |
| **Prefijo (/n)** | Notación que indica cuántos bits son parte de la red |

---

> 🚀 **Consejo final del docente:** El subneteo no se aprende leyendo, se aprende resolviendo ejercicios. Toma una red cualquiera, define un escenario (X subredes, Y hosts por subred) y practica hasta que los cálculos salgan de forma automática. La velocidad llegará sola con la práctica.
# 📝 Cuestionario de Subneteo: IPv4 e IPv6
### Evaluación de Conocimientos — Redes de Computadoras

> **Instrucciones:** Responde cada pregunta antes de ver la respuesta. Usa papel y lápiz para los cálculos; el subneteo se entiende de verdad cuando lo hacés a mano. Las respuestas están al final de cada sección.

---

## 🟢 Sección 1 — Conceptos Fundamentales *(Nivel Básico)*

**Pregunta 1.**
¿Cuál es el principal motivo por el que se divide una red grande en subredes más pequeñas?

a) Para aumentar la velocidad del hardware  
b) Para contener el tráfico broadcast y mejorar el rendimiento de la red  
c) Para reducir el costo de los routers  
d) Para eliminar la necesidad de direcciones IP  

---

**Pregunta 2.**
¿Qué dispositivo es necesario para que dos subredes diferentes se comuniquen entre sí?

a) Switch  
b) Hub  
c) Router  
d) Access Point  

---

**Pregunta 3.**
En IPv4, ¿qué nombre recibe la dirección que identifica a toda la subred (primer IP del bloque)?

a) Dirección de broadcast  
b) Dirección de gateway  
c) Dirección de red  
d) Dirección de loopback  

---

**Pregunta 4.**
¿Por qué al calcular los hosts utilizables de una subred se aplica la fórmula `2^m - 2` y no simplemente `2^m`?

a) Porque el router reserva dos direcciones para su uso interno  
b) Porque la dirección de red y la dirección de broadcast no pueden asignarse a hosts  
c) Porque DHCP siempre ocupa dos direcciones por subred  
d) Porque IPv4 tiene una limitación técnica del estándar  

---

**Pregunta 5.**
¿Qué es el "default gateway" para los dispositivos de una subred?

a) La dirección IP del servidor DNS  
b) La dirección de broadcast de la subred  
c) La interfaz del router conectada a esa subred  
d) La primera IP asignable de la subred  

---

### ✅ Respuestas — Sección 1

| # | Respuesta | Explicación |
|---|---|---|
| 1 | **b)** | El subneteo contiene los broadcasts dentro de cada subred, reduciendo el tráfico innecesario en toda la red y mejorando su rendimiento general. |
| 2 | **c)** | Un router es el único dispositivo que puede enrutar tráfico entre redes y subredes diferentes. Los switches y hubs operan dentro de una misma red. |
| 3 | **c)** | La **dirección de red** es la primera IP del bloque y representa a toda la subred. No puede asignarse a ningún host. |
| 4 | **b)** | En cada subred, la primera dirección (dirección de red) y la última (broadcast) están reservadas y no se pueden asignar a dispositivos. Por eso se restan 2. |
| 5 | **c)** | El default gateway es la interfaz del router que está conectada directamente a la subred. Todos los paquetes destinados fuera de la subred pasan por ahí. |

---

## 🟡 Sección 2 — Cálculos de Subneteo *(Nivel Intermedio)*

**Pregunta 6.**
Se tiene la red `192.168.10.0/24`. Se prestan **2 bits** para crear subredes. ¿Cuántas subredes se obtienen y cuántos hosts utilizables tiene cada una?

a) 2 subredes con 126 hosts  
b) 4 subredes con 62 hosts  
c) 4 subredes con 64 hosts  
d) 8 subredes con 30 hosts  

---

**Pregunta 7.**
Un administrador necesita crear al menos **5 subredes** a partir de una red `/24`. ¿Cuántos bits debe prestar y cuál será el nuevo prefijo de la máscara?

a) 2 bits → /26  
b) 3 bits → /27  
c) 4 bits → /28  
d) 5 bits → /29  

---

**Pregunta 8.**
Se necesita una subred que soporte al menos **50 hosts**. ¿Cuántos bits deben reservarse para la porción de host?

a) 5 bits (30 hosts máx)  
b) 6 bits (62 hosts máx)  
c) 7 bits (126 hosts máx)  
d) 8 bits (254 hosts máx)  

---

**Pregunta 9.**
La red `172.16.0.0/24` se divide en 4 subredes iguales. ¿Cuál es la dirección de red de la **tercera subred**?

a) 172.16.0.64  
b) 172.16.0.96  
c) 172.16.0.128  
d) 172.16.0.192  

---

**Pregunta 10.**
¿Cuál es la dirección de **broadcast** de la subred `192.168.1.64/26`?

a) 192.168.1.95  
b) 192.168.1.127  
c) 192.168.1.128  
d) 192.168.1.255  

---

### ✅ Respuestas — Sección 2

**Pregunta 6 → b) 4 subredes con 62 hosts**

- Bits prestados: 2 → `2^2 = 4 subredes`
- Bits restantes para hosts: 8 - 2 = 6 → `2^6 - 2 = 62 hosts`
- Nuevo prefijo: `/26`

---

**Pregunta 7 → b) 3 bits → /27**

- Con 2 bits: `2^2 = 4 subredes` → insuficiente
- Con 3 bits: `2^3 = 8 subredes` → suficiente ✔️
- Nuevo prefijo: `/24 + 3 = /27`

> ⚠️ Siempre se sube al siguiente valor de potencia que cubra el requerimiento.

---

**Pregunta 8 → b) 6 bits (62 hosts máx)**

- Con 5 bits: `2^5 - 2 = 30 hosts` → insuficiente para 50
- Con 6 bits: `2^6 - 2 = 62 hosts` → suficiente ✔️

---

**Pregunta 9 → c) 172.16.0.128**

Con 4 subredes en una `/24`, el tamaño de bloque es `256 / 4 = 64`.

| Subred | Dirección de red |
|---|---|
| 1ª | 172.16.0.0 |
| 2ª | 172.16.0.64 |
| **3ª** | **172.16.0.128** |
| 4ª | 172.16.0.192 |

---

**Pregunta 10 → b) 192.168.1.127**

La subred `192.168.1.64/26` tiene un bloque de `2^6 = 64` direcciones.
- Primera IP (red): `192.168.1.64`
- Última IP (broadcast): `192.168.1.64 + 64 - 1 = 192.168.1.127`
- Hosts utilizables: `.65` hasta `.126`

---

## 🔴 Sección 3 — VLSM y Diseño de Red *(Nivel Avanzado)*

**Pregunta 11.**
¿Cuál es la principal ventaja de VLSM sobre el subneteo tradicional de tamaño fijo?

a) Permite usar máscaras de subred más cortas  
b) Elimina la necesidad de routers en la red  
c) Permite asignar bloques de tamaño exacto a cada segmento, reduciendo el desperdicio de direcciones  
d) Hace que todas las subredes tengan el mismo número de hosts  

---

**Pregunta 12.**
En un diseño VLSM, un enlace WAN punto a punto entre dos routers necesita como mínimo ¿cuántas direcciones IP de host?

a) 1  
b) 2  
c) 4  
d) 6  

¿Cuál es la máscara ideal para ese enlace?

---

**Pregunta 13.**
Un administrador tiene la red `10.0.0.0/24` y necesita acomodar:
- Departamento A: 60 hosts
- Departamento B: 28 hosts
- Enlace WAN: 2 hosts

Usando VLSM, ¿cuál sería el orden correcto para asignar las subredes?

a) WAN → Depto B → Depto A  
b) Depto A → Depto B → WAN  
c) Depto B → Depto A → WAN  
d) No importa el orden en VLSM  

---

**Pregunta 14.**
¿Con qué propósito principal se realiza el subneteo en redes **IPv6**?

a) Para ahorrar el escaso espacio de direcciones IPv6  
b) Para soportar un diseño de red jerárquico y lógico  
c) Para reducir la longitud de las direcciones IPv6  
d) Para hacer IPv6 compatible con IPv4  

---

**Pregunta 15 — Ejercicio de diseño completo** 🏆

La empresa "TechCR" tiene asignada la red `192.168.5.0/24` y necesita:

- **Sede Central**: 100 hosts
- **Sucursal Norte**: 50 hosts
- **Sucursal Sur**: 25 hosts
- **Enlace WAN 1** (Central ↔ Norte): 2 hosts
- **Enlace WAN 2** (Central ↔ Sur): 2 hosts

Usando **VLSM**, asigná una subred a cada segmento sin desperdiciar direcciones. Indicá para cada subred: dirección de red, máscara (prefijo), rango de hosts y dirección de broadcast.

---

### ✅ Respuestas — Sección 3

**Pregunta 11 → c)**
VLSM permite crear subredes de distintos tamaños dentro del mismo espacio de direcciones. Un enlace WAN que necesita solo 2 hosts recibe un `/30` en vez de un `/26`, evitando desperdiciar 60 direcciones.

---

**Pregunta 12 → b) 2 hosts — Máscara /30**

Un enlace punto a punto necesita exactamente 2 IPs: una para cada extremo del router.

- Con `/30`: `2^2 - 2 = 2 hosts utilizables` → ajuste perfecto ✔️
- Con `/29` o mayor se desperdiciarían direcciones innecesariamente.

---

**Pregunta 13 → b) Depto A → Depto B → WAN**

En VLSM siempre se asignan primero las subredes más grandes. Esto garantiza que los bloques grandes queden alineados correctamente y no fragmenten el espacio de direcciones de forma ineficiente.

> 💡 Regla práctica: **de mayor a menor necesidad de hosts**.

---

**Pregunta 14 → b)**
IPv6 tiene un espacio de `2^128` direcciones — una cantidad tan enorme que el ahorro de direcciones no es una preocupación. El subneteo en IPv6 se hace para organizar la red en una jerarquía lógica que facilite el enrutamiento y la administración.

---

**Pregunta 15 — Solución VLSM para TechCR** 🏆

**Paso 1: Ordenar por necesidad de hosts (mayor a menor)**

| Segmento | Hosts necesarios | Bits de host | Prefijo | Hosts útiles |
|---|---|---|---|---|
| Sede Central | 100 | 7 bits (`2^7-2=126`) | /25 | 126 |
| Sucursal Norte | 50 | 6 bits (`2^6-2=62`) | /26 | 62 |
| Sucursal Sur | 25 | 5 bits (`2^5-2=30`) | /27 | 30 |
| WAN 1 | 2 | 2 bits (`2^2-2=2`) | /30 | 2 |
| WAN 2 | 2 | 2 bits (`2^2-2=2`) | /30 | 2 |

**Paso 2: Asignación de bloques (sin solaparse)**

| Segmento | Dirección de Red | Prefijo | Rango de Hosts | Broadcast |
|---|---|---|---|---|
| Sede Central | 192.168.5.0 | /25 | .1 – .126 | .127 |
| Sucursal Norte | 192.168.5.128 | /26 | .129 – .190 | .191 |
| Sucursal Sur | 192.168.5.192 | /27 | .193 – .222 | .223 |
| WAN 1 | 192.168.5.224 | /30 | .225 – .226 | .227 |
| WAN 2 | 192.168.5.228 | /30 | .229 – .230 | .231 |

**Verificación de espacio usado:**
- Sede Central: 128 IPs
- Sucursal Norte: 64 IPs
- Sucursal Sur: 32 IPs
- WAN 1: 4 IPs
- WAN 2: 4 IPs
- **Total usado: 232 de 256** → quedan 24 IPs libres para crecimiento futuro ✔️

> 🏆 Si llegaste aquí resolviendo el ejercicio por tu cuenta, ¡dominás el subneteo a nivel profesional!

---

## 📊 Tabla de Autoevaluación

Contá tus respuestas correctas y ubicate:

| Puntaje | Nivel | Interpretación |
|---|---|---|
| 0 – 5 | 🔴 Inicial | Revisá los conceptos básicos de la guía antes de continuar |
| 6 – 9 | 🟡 En desarrollo | Vas bien en conceptos, practicá más los cálculos |
| 10 – 13 | 🟢 Competente | Buen dominio general, pulí VLSM con más ejercicios |
| 14 – 15 | 🏆 Avanzado | Estás listo para aplicar subneteo en entornos reales |

---

> 💬 **Nota del docente:** Si te equivocaste en alguna pregunta, no pases a la siguiente sección sin entender por qué fallaste. El subneteo es acumulativo: un concepto mal entendido se arrastra hasta los ejercicios más complejos. Revisá, practicá, y volvé a intentarlo.
