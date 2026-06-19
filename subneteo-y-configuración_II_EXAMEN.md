# Guía Completa: Subneteo VLSM y Configuración de Red

> **Para quién es esta guía:** para vos, que estás aprendiendo redes y a veces sentís que el subneteo es un idioma alienígena. Tranquilo. Vamos a ir paso a paso, sin saltarnos nada, y al final vas a poder hacer este ejercicio (y otros parecidos) solo. Cada comando viene explicado: no solo *qué* escribir, sino *por qué*.

---

## 0. Antes de empezar: el mapa mental

Imaginá que una red es un **edificio de departamentos**:

- La **red base** (ej. `5.13.0.0/16`) es el **terreno completo** que te dieron.
- Cada **subred** es un **piso** que vas a construir dentro del terreno.
- Cada **host** (PC, servidor, router) es un **departamento** dentro de un piso.
- La **máscara** define **cuántos departamentos entran en cada piso**.

El problema clásico: si construís todos los pisos del mismo tamaño, desperdiciás espacio (un piso para 2 personas no necesita 2000 departamentos). Ahí entra **VLSM**.

**VLSM = Variable Length Subnet Mask** (Máscara de Subred de Longitud Variable). Traducción humana: *cada piso lo hago del tamaño exacto que necesito*. Pisos grandes para muchas personas, pisos chiquitos para enlaces de 2 equipos.

Esa es toda la idea. El resto es matemática de potencias de 2. Respirá. Vamos.

---

## 1. Entender la topología (leer el plano antes de construir)

Antes de tocar una sola IP, mirá el diagrama e identificá **tres cosas**:

### 1.1. ¿Cuántos segmentos de red hay?

Un "segmento" es cada zona que necesita su propio rango de IP. Hay dos tipos:

- **LAN / VLAN:** redes con muchos equipos (PCs, servidores).
- **Enlaces punto a punto (P2P):** el cable entre dos routers. **Siempre** tienen exactamente 2 equipos (un router en cada punta).

> 🔑 **Regla de oro:** cada cable serial entre dos routers es un segmento aparte y necesita su propia subred. Si tenés 3 routers en triángulo, son **3 enlaces P2P**.

### 1.2. ¿Cuántos hosts necesita cada segmento?

Acá va el dato de "usuarios" + el "crecimiento". Si un segmento tiene 600 usuarios y crecimiento 100%, necesitás planear para `600 + 600 = 1200`.

### 1.3. ¿Cómo se llama cada interfaz?

Cada cable tiene **dos nombres**, uno por cada punta:

```
Router RB  Gig0/0  ───────────cable───────────  Fa0/1  Switch
          (nombre en          (mismo            (nombre en
           el router)          cable)            el switch)
```

Cuando configurás el router usás el nombre del router; cuando configurás el switch usás el nombre del switch. **Pasá el mouse sobre cada punta del cable en Packet Tracer para leer el nombre real.** No lo asumas: te podés equivocar.

---

## 2. El subneteo VLSM, paso a paso

### 2.1. La matemática que necesitás (y nada más)

Toda subred reserva 2 direcciones que **no** podés darle a un equipo:
- La **dirección de red** (la primera, identifica al "piso").
- El **broadcast** (la última, sirve para hablarle a todos a la vez).

Por eso la fórmula de cuántos equipos entran es:

```
Hosts utilizables = 2^(bits de host) − 2
```

El `−2` es por esas dos direcciones reservadas.

**Tabla de bolsillo** (memorizala, te salva en el examen):

| Bits de host | Fórmula | Hosts útiles | Prefijo (en /24→/30) | Máscara |
|---|---|---|---|---|
| 11 | 2¹¹−2 | 2046 | /21 | 255.255.248.0 |
| 10 | 2¹⁰−2 | 1022 | /22 | 255.255.252.0 |
| 9 | 2⁹−2 | 510 | /23 | 255.255.254.0 |
| 8 | 2⁸−2 | 254 | /24 | 255.255.255.0 |
| 7 | 2⁷−2 | 126 | /25 | 255.255.255.128 |
| 6 | 2⁶−2 | 62 | /26 | 255.255.255.192 |
| 5 | 2⁵−2 | 30 | /27 | 255.255.255.224 |
| 4 | 2⁴−2 | 14 | /28 | 255.255.255.240 |
| 3 | 2³−2 | 6 | /29 | 255.255.255.248 |
| 2 | 2²−2 | **2** | /30 | 255.255.255.252 |

> 💡 **El /30 es tu mejor amigo para enlaces P2P:** da exactamente 2 hosts útiles. Justo lo que necesita un cable entre dos routers. Ni desperdiciás ni te falta.

### 2.2. El procedimiento (5 pasos)

**Paso 1 — Listá los segmentos con sus hosts (incluyendo crecimiento).**
**Paso 2 — Ordenalos de MAYOR a MENOR.** Esto es VLSM puro: siempre se asigna primero el grande. Si asignás un chico primero, después no te entra el grande y tenés que rehacer todo.
**Paso 3 — A cada uno asignale el prefijo más chico que lo contenga** (mirá la tabla de bolsillo).
**Paso 4 — Calculá el "salto"** de cada máscara (cuánto avanza la dirección de red).
**Paso 5 — Asigná las direcciones** respetando la regla que pide tu ejercicio (ver abajo).

### 2.3. ¿Qué es el "salto"?

El salto es **cada cuánto empieza la siguiente subred** del mismo tamaño. Se calcula sobre el octeto donde "trabaja" la máscara:

```
Salto = 256 − (valor del octeto de la máscara)
```

Ejemplos:
- Máscara `/21` → 255.255.**248**.0 → salto en el 3.er octeto = `256 − 248 = 8`. Las subredes van: .0, .8, .16, .24…
- Máscara `/23` → 255.255.**254**.0 → salto = `256 − 254 = 2`. Van: .0, .2, .4…
- Máscara `/25` → 255.255.255.**128** → salto en el 4.º octeto = `256 − 128 = 128`. Van: .0, .128.
- Máscara `/30` → 255.255.255.**252** → salto = `256 − 252 = 4`. Van: .0, .4, .8, .12…

---

## 3. Ejemplo resuelto con `5.13.0.0/16`

Vamos a hacer **todo el ejercicio real** con esta red. Seguí cada paso con lápiz y papel; se aprende haciéndolo, no leyéndolo.

> **Regla especial de este ejercicio:**
> - Cuando necesitás **bajar de máscara** (re-subnetear), usás la **ÚLTIMA subred utilizable** de la máscara actual y la subdividís.
> - Cuando **asignás una red** a un segmento, usás la **PRIMERA** subred disponible de ese tamaño.
>
> En criollo: "subdividí desde el final, pero entregá desde el principio".

### 3.1. Requerimientos con crecimiento

| Segmento | Usuarios | Crecimiento | Hosts a planear |
|---|---|---|---|
| VLAN 1 (LAN1) | 600 | 100% | **1200** |
| VLAN 80 | 300 | 50% | **450** |
| VLAN 90 | 200 | 50% | **300** |
| LAN 2 | 100 | 0% | **100** |
| Enlace P2P × 3 | 2 c/u | — | **2** |

### 3.2. Ordenar de mayor a menor + asignar prefijo

| Orden | Segmento | Hosts | Prefijo | Máscara | Útiles | Salto |
|---|---|---|---|---|---|---|
| 1 | VLAN 1 | 1200 | /21 | 255.255.248.0 | 2046 | 8 |
| 2 | VLAN 80 | 450 | /23 | 255.255.254.0 | 510 | 2 |
| 3 | VLAN 90 | 300 | /23 | 255.255.254.0 | 510 | 2 |
| 4 | LAN 2 | 100 | /25 | 255.255.255.128 | 126 | 128 |
| 5 | P2P 1 | 2 | /30 | 255.255.255.252 | 2 | 4 |
| 6 | P2P 2 | 2 | /30 | 255.255.255.252 | 2 | 4 |
| 7 | P2P 3 | 2 | /30 | 255.255.255.252 | 2 | 4 |

### 3.3. El proceso de subdivisión (lo importante)

Arrancamos con el terreno completo: **`5.13.0.0/16`**.

---

**🔹 Paso A — De /16 a /21 (para VLAN 1)**

Salto del /21 = 8. Las subredes /21 dentro de 5.13.x.x son:
```
5.13.0.0   5.13.8.0   5.13.16.0  ...  5.13.240.0   5.13.248.0
```

- **Asigno la PRIMERA a VLAN 1** → **`5.13.0.0/21`** ✅
- Para seguir subneteando, tomo la **ÚLTIMA** → `5.13.248.0/21`

> *¿Por qué la última para seguir? Porque la consigna lo pide. La lógica: dejás el bloque grande del principio "limpio" para la red grande, y te llevás los pedacitos del final para subdividirlos.*

---

**🔹 Paso B — De /21 a /23 (para VLAN 80 y VLAN 90)**

Tomo `5.13.248.0/21` y lo divido en /23 (salto = 2):
```
5.13.248.0   5.13.250.0   5.13.252.0   5.13.254.0
```

- **VLAN 80 = PRIMERA** → **`5.13.248.0/23`** ✅
- **VLAN 90 = la siguiente del mismo tamaño** → **`5.13.250.0/23`** ✅
  *(Cuando dos segmentos usan la misma máscara, simplemente tomás subredes consecutivas.)*
- Para seguir subneteando, tomo la **ÚLTIMA** → `5.13.254.0/23`

---

**🔹 Paso C — De /23 a /25 (para LAN 2)**

Tomo `5.13.254.0/23` y lo divido en /25 (salto = 128):
```
5.13.254.0   5.13.254.128   5.13.255.0   5.13.255.128
```

- **LAN 2 = PRIMERA** → **`5.13.254.0/25`** ✅
- Para seguir subneteando, tomo la **ÚLTIMA** → `5.13.255.128/25`

---

**🔹 Paso D — De /25 a /30 (para los 3 enlaces P2P)**

Tomo `5.13.255.128/25` y lo divido en /30 (salto = 4):
```
5.13.255.128   5.13.255.132   5.13.255.136   5.13.255.140  ...
```

- **P2P 1 = PRIMERA** → **`5.13.255.128/30`** ✅
- **P2P 2 =** → **`5.13.255.132/30`** ✅
- **P2P 3 =** → **`5.13.255.136/30`** ✅

¡Listo! Todos los segmentos tienen su red.

### 3.4. Tabla final de direccionamiento

| Segmento | Red | Máscara | 1.ª IP útil | Última IP útil | Broadcast |
|---|---|---|---|---|---|
| **VLAN 1 (LAN1)** | 5.13.0.0 /21 | 255.255.248.0 | 5.13.0.1 | 5.13.7.254 | 5.13.7.255 |
| **VLAN 80** | 5.13.248.0 /23 | 255.255.254.0 | 5.13.248.1 | 5.13.249.254 | 5.13.249.255 |
| **VLAN 90** | 5.13.250.0 /23 | 255.255.254.0 | 5.13.250.1 | 5.13.251.254 | 5.13.251.255 |
| **LAN 2** | 5.13.254.0 /25 | 255.255.255.128 | 5.13.254.1 | 5.13.254.126 | 5.13.254.127 |
| **P2P 1** | 5.13.255.128 /30 | 255.255.255.252 | 5.13.255.129 | 5.13.255.130 | 5.13.255.131 |
| **P2P 2** | 5.13.255.132 /30 | 255.255.255.252 | 5.13.255.133 | 5.13.255.134 | 5.13.255.135 |
| **P2P 3** | 5.13.255.136 /30 | 255.255.255.252 | 5.13.255.137 | 5.13.255.138 | 5.13.255.139 |

> ✅ **Comprobá vos mismo:** ninguna red se solapa con otra. El bloque `5.13.8.0` – `5.13.247.255` queda libre para futuro crecimiento. Eso es VLSM bien hecho: cada quien tiene lo justo.

---

## 4. Cómo aplicar TU red (la parte genérica)

Si tu carné te asigna otra red (`5.33.0.0/16`, `5.53.0.0/16`, etc.), **el procedimiento es idéntico**: solo cambian los dos primeros octetos. Donde dice `5.13`, poné `5.XX`. Los saltos, máscaras y la lógica de "última para subdividir, primera para asignar" no cambian.

> 📝 **Tip de examen:** hacé primero la tabla en papel con TU red antes de tocar Packet Tracer. Configurar con la tabla ya resuelta es 10× más rápido y cometés menos errores.

---

## 5. Asignación de IP por interfaz

Esta es la traducción de "redes" a "qué IP lleva cada cable". En la topología de ejemplo hay 3 routers en triángulo: **RA** (LAN1), **RB** (VLAN 80/90) y **RC** (LAN2 + DHCP + Web/DNS).

| Equipo | Interfaz | IP | Máscara | Va hacia |
|---|---|---|---|---|
| **RA** | Gig0/0 | 5.13.0.1 | /21 | Switch LAN1 (gateway VLAN1) |
| **RA** | Se0/1/0 | 5.13.255.130 | /30 | RC (enlace 1) |
| **RA** | Se0/1/1 | 5.13.255.137 | /30 | RB (enlace 3) |
| **RB** | Gig0/0.80 | 5.13.248.1 | /23 | VLAN 80 (subinterfaz) |
| **RB** | Gig0/0.90 | 5.13.250.1 | /23 | VLAN 90 (subinterfaz) |
| **RB** | Se0/1/1 | 5.13.255.134 | /30 | RC (enlace 2) |
| **RB** | Se0/1/0 | 5.13.255.138 | /30 | RA (enlace 3) |
| **RC** | Gig0/0 | 5.13.254.1 | /25 | LAN2 (gateway servidor) |
| **RC** | Se0/1/0 | 5.13.255.129 | /30 | RA (enlace 1) |
| **RC** | Se0/1/1 | 5.13.255.133 | /30 | RB (enlace 2) |
| **Servidor** | Fa0 | 5.13.254.2 | /25 | RC Gig0/0 |

> ⚠️ **El nombre de las interfaces depende de TU diagrama.** En la topología real, `Se0/1/0` de RA iba hacia RC y `Se0/1/1` hacia RB. **Siempre verificá pasando el mouse sobre cada cable.** Lo único que no se negocia: la IP correcta tiene que ir al cable correcto (las dos puntas de un mismo cable deben estar en la misma /30).

---

## 6. Configuración paso a paso (con comandos explicados)

### 6.1. Cómo leer los comandos

```
enable                  → entrar al modo privilegiado (de "ver" a "poder")
configure terminal      → entrar al modo de configuración global
interface X             → "voy a configurar la interfaz X"
no shutdown             → ENCENDER la interfaz (vienen apagadas por defecto)
exit                    → salir un nivel
end                     → salir hasta el modo privilegiado
write memory            → GUARDAR la config (si no, se pierde al reiniciar)
```

> 🧠 **Regla mental:** `shutdown` apaga, `no shutdown` enciende. En redes Cisco, poner `no` adelante de un comando lo **deshace**. `no shutdown` = "deshacé el apagado" = encender.

---

### 6.2. Router RA (LAN1 / VLAN 1)

```bash
enable
configure terminal
hostname RtJMorales1            # nombre del router (formato del examen)
!
! --- LAN1: este es el gateway de todas las PC de VLAN 1 ---
interface gig0/0
 ip address 5.13.0.1 255.255.248.0
 ip helper-address 5.13.255.129   # ← clave: reenvía el DHCP hacia RC
 no shutdown
exit
!
! --- Enlace hacia RC ---
interface se0/1/0
 ip address 5.13.255.130 255.255.255.252
 clock rate 64000              # SOLO si esta punta es DCE (tiene el reloj 🕐)
 no shutdown
exit
!
! --- Enlace hacia RB ---
interface se0/1/1
 ip address 5.13.255.137 255.255.255.252
 no shutdown
exit
!
! --- Ruteo: sin esto, RA solo conoce SUS redes ---
router ospf 1
 network 5.0.0.0 0.255.255.255 area 0
exit
end
write memory
```

**¿Qué hace `ip helper-address`?**
Las PC de LAN1 buscan un servidor DHCP gritando un *broadcast* ("¿hay alguien que me dé IP?"). Pero los broadcasts **no cruzan routers**. El servidor DHCP está en RC, del otro lado. `ip helper-address 5.13.255.129` le dice a RA: *"cuando escuches un pedido DHCP, en vez de ignorarlo, reenvialo a RC"*. Sin esta línea, las PC de LAN1 nunca reciben IP. Es el error #1 en estos ejercicios.

**¿Qué hace `router ospf 1` + `network`?**
OSPF es el "GPS" de los routers: les enseña a llegar a redes que no son las suyas. La línea `network 5.0.0.0 0.255.255.255 area 0` significa: *"anunciá todas mis interfaces que empiecen con 5.x.x.x"*. El `0.255.255.255` es una **wildcard** (máscara invertida): donde hay 0 = "tiene que coincidir", donde hay 255 = "me da igual". Como todas tus redes son `5.algo`, con una sola línea las cubrís todas.

---

### 6.3. Router RB (VLAN 80 y 90 — Router-on-a-Stick)

```bash
enable
configure terminal
hostname RtJMorales2
!
! --- La interfaz física NO lleva IP: solo transporta ---
interface gig0/0
 no ip address
 no shutdown
exit
!
! --- Subinterfaz para VLAN 80 ---
interface gig0/0.80
 encapsulation dot1Q 80           # "esta subinterfaz atiende la VLAN 80"
 ip address 5.13.248.1 255.255.254.0
exit
!
! --- Subinterfaz para VLAN 90 ---
interface gig0/0.90
 encapsulation dot1Q 90
 ip address 5.13.250.1 255.255.254.0
exit
!
! --- Enlaces seriales ---
interface se0/1/1
 ip address 5.13.255.134 255.255.255.252
 no shutdown
exit
interface se0/1/0
 ip address 5.13.255.138 255.255.255.252
 no shutdown
exit
!
router ospf 1
 network 5.0.0.0 0.255.255.255 area 0
exit
end
write memory
```

**¿Qué es "Router-on-a-Stick" y por qué subinterfaces?**
Tenés DOS VLANs (80 y 90) que necesitan comunicarse, pero **un solo cable** baja del router al switch. La solución: dividir esa interfaz física en **subinterfaces** virtuales, una por VLAN. Cada subinterfaz es el gateway de su VLAN.

**¿Qué hace `encapsulation dot1Q 80`?**
Por ese único cable viajan paquetes de las dos VLANs mezclados. `dot1Q` (802.1Q) es el sistema que le pega una **etiqueta** a cada paquete diciendo de qué VLAN viene. `encapsulation dot1Q 80` significa: *"esta subinterfaz se hace cargo de los paquetes etiquetados como VLAN 80"*. Sin la etiqueta, el router no sabría a qué VLAN pertenece cada paquete.

> ⚠️ La interfaz física (`gig0/0`) lleva `no ip address` a propósito: ella no enruta, solo deja pasar. Las que tienen IP son las subinterfaces.

---

### 6.4. Router RC (DHCP + LAN2 + servidor)

```bash
enable
configure terminal
hostname RtJMorales3
!
! --- LAN2: gateway del servidor ---
interface gig0/0
 ip address 5.13.254.1 255.255.255.128
 no shutdown
exit
!
! --- Enlaces seriales ---
interface se0/1/0
 ip address 5.13.255.129 255.255.255.252
 clock rate 64000              # esta punta suele ser DCE (verificá el 🕐)
 no shutdown
exit
interface se0/1/1
 ip address 5.13.255.133 255.255.255.252
 clock rate 64000
 no shutdown
exit
!
! --- DHCP para LAN1 ---
ip dhcp excluded-address 5.13.0.1 5.13.0.10   # NO repartir estas 10 IP
!
ip dhcp pool LAN1
 network 5.13.0.0 255.255.248.0   # rango que va a repartir
 default-router 5.13.0.1          # gateway que entrega a las PC (= Gig0/0 de RA)
 dns-server 5.13.254.2            # servidor DNS que entrega a las PC
exit
!
router ospf 1
 network 5.0.0.0 0.255.255.255 area 0
exit
end
write memory
```

**¿Qué hace `ip dhcp excluded-address`?**
Le dice al DHCP: *"este rango NO lo repartas"*. Se usa para reservar las primeras IP a equipos fijos (routers, servidores, impresoras). El requisito pedía excluir las **10 primeras**, por eso `5.13.0.1` a `5.13.0.10`. Va **fuera** del pool (es global).

**¿Qué hace cada línea del pool?**
- `network` → el rango de IP que el DHCP puede entregar.
- `default-router` → el gateway que las PC van a usar. ¡Ojo! Es la IP de **RA** (`5.13.0.1`), porque las PC de LAN1 salen por RA, no por RC. Aunque el DHCP viva en RC, el gateway es el router al que están físicamente conectadas las PC.
- `dns-server` → qué servidor DNS van a usar las PC para resolver nombres.

---

### 6.5. Switch de VLAN 80/90 (lado RB)

```bash
enable
configure terminal
hostname SwRB
!
vlan 80
 name VLAN80
vlan 90
 name VLAN90
exit
!
! --- Puertos de las PC (acceso): ajustá según dónde conectaste cada una ---
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 80
exit
interface range fa0/5 - 6
 switchport mode access
 switchport access vlan 90
exit
!
! --- Puerto de subida al router (TRUNK): verificá el nombre real (Fa0/1) ---
interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 80,90
exit
end
write memory
```

**¿Diferencia entre `access` y `trunk`?**
- Un puerto **access** pertenece a **una sola VLAN**. Ahí conectás las PC: cada PC vive en una VLAN.
- Un puerto **trunk** transporta **varias VLANs a la vez** (etiquetadas con dot1Q). Es el puerto que sube al router, porque por ahí tienen que pasar la VLAN 80 **y** la 90.

> 🔑 El trunk del switch (Fa0/1) se conecta con la interfaz física del router (Gig0/0) que tiene las subinterfaces. Son las dos mitades del mismo mecanismo Router-on-a-Stick.

---

### 6.6. Switch de LAN1 (lado RA)

Como **toda LAN1 es VLAN 1** (la VLAN por defecto), este switch casi no necesita configuración. El puerto de subida va en modo **acceso**, no trunk (hay una sola VLAN, no hay nada que "troncalizar").

```bash
enable
configure terminal
hostname SwRA
!
interface fa0/1               # puerto de subida hacia RA Gig0/0
 switchport mode access
 switchport access vlan 1
exit
interface range fa0/3 - 5     # puertos de las PC
 switchport mode access
 switchport access vlan 1
exit
end
write memory
```

> De hecho, este switch funcionaría **sin tocar nada**, porque todo nace en VLAN 1 por defecto. Lo configuramos solo por prolijidad.

---

### 6.7. Servidor Web + DNS (LAN2)

No es por consola, es por las pestañas gráficas:

**Desktop → IP Configuration (Static):**
```
IP:      5.13.254.2
Máscara: 255.255.255.128
Gateway: 5.13.254.1
DNS:     5.13.254.2          (apunta a sí mismo)
```

**Services → HTTP:** dejalo en **On** (la página index.html ya viene cargada).

**Services → DNS:** ponelo en **On** y agregá el registro:

| Name | Type | Address |
|---|---|---|
| www.largavidayprosperidad.com | A Record | 5.13.254.2 |

No olvides el botón **Add** después de escribir los datos.

**¿Qué es un "A Record"?**
Es una traducción **nombre → IP**. Cuando una PC escribe `www.largavidayprosperidad.com`, le pregunta al DNS "¿qué IP es esto?" y el DNS responde `5.13.254.2`. Sin este registro, el nombre no apunta a ningún lado y el navegador dice *"Host Name Unresolved"*.

---

## 7. Verificación (cómo saber si funcionó)

### 7.1. En los routers

```bash
show ip interface brief    # ¿todas las interfaces en "up / up"?
show ip route              # ¿aparecen rutas con "O" (OSPF) hacia redes remotas?
show ip dhcp binding       # (en RC) ¿qué IP entregó a las PC de LAN1?
```

**Cómo leer `show ip interface brief`:**
- `up / up` → perfecto, la interfaz funciona.
- `down / down` → el cable o el enlace no levanta. En seriales: falta `clock rate` en el DCE.
- `administratively down` → te olvidaste el `no shutdown`.

**Cómo leer `show ip route`:**
- `C` = red **C**onectada directamente (tus propias interfaces).
- `L` = IP **L**ocal exacta de tu interfaz.
- `O` = red aprendida por **O**SPF (otra red, llegás gracias al ruteo).
- Si solo ves `C` y `L` pero **ningún `O`** → **falta el ruteo**. Ese es tu problema.

### 7.2. En las PC (prueba de comunicación escalonada)

La técnica del "ping escalonado": pingueá saltando de a uno, alejándote. El **primero que falla** marca dónde está el problema.

```bash
ping <tu gateway>          # ej. 5.13.248.1  → ¿llegás a tu router?
ping <router lejano>       # ej. 5.13.255.133 → ¿cruzás el enlace serial?
ping <gateway del server>  # ej. 5.13.254.1  → ¿llegás a la LAN del server?
ping <servidor>            # ej. 5.13.254.2  → ¿llega al server final?
ping www.largavidayprosperidad.com   # ¿el DNS resuelve el nombre?
```

| ¿Dónde se corta? | Diagnóstico |
|---|---|
| En tu propio gateway | Problema **local**: el puerto del switch no está en tu VLAN, o la subinterfaz del router está mal/down |
| Al cruzar el serial | Problema de **enlace o ruteo**: falta `clock rate` o falta OSPF |
| En el gateway del server | RC no tiene ruta, o su gig0/0 está down |
| Solo en el servidor (IP) | Problema **del servidor**: IP, máscara o gateway mal configurados |
| Solo el ping al **nombre** falla | Problema **de DNS**: falta el A Record o falta el campo DNS Server en la PC |

> 🧠 **Clave diagnóstica:** si el ping a la **IP** del servidor funciona pero al **nombre** falla, NO es un problema de red — es DNS. Y al revés: si ni la IP responde, el DNS no tiene nada que ver, es ruteo.

---

## 8. Los 7 errores más comunes (y cómo evitarlos)

1. **IP y gateway en redes distintas.** La PC tiene `5.13.248.10` pero gateway `5.13.250.1`. El gateway DEBE estar dentro de la misma red que la IP. → *Alineá IP y gateway al mismo segmento.*

2. **Olvidar `no shutdown`.** La interfaz queda `administratively down`. → *Siempre encendé cada interfaz.*

3. **`clock rate` mal escrito o en el lado equivocado.** Es `64000`, no `6400`. Y va solo en el extremo **DCE** (el del reloj 🕐). → *Si el serial está `down/down`, revisá esto.*

4. **Falta `ip helper-address`.** El DHCP está en otro router y las PC no reciben IP. → *Va en la interfaz LAN, apuntando al router que tiene el pool.*

5. **Falta el ruteo (OSPF).** Las interfaces están up pero no hay ping entre redes. → *`show ip route`: si no ves `O`, falta configurar OSPF.*

6. **Confundir nombres de interfaz.** Configurar `gig0/1` cuando el cable real va a `fa0/1`. → *Pasá el mouse sobre cada cable y leé el nombre real.*

7. **Olvidar el campo DNS Server en PCs estáticas.** El ping a la IP anda, pero el nombre da "Unresolved". → *Toda PC estática necesita `DNS Server: <IP del DNS>`.*

---

## 9. Checklist final del examen

Antes de entregar, recorré esta lista:

- [ ] **Subneteo:** tabla VLSM completa, sin solapamientos, dentro de tu /16.
- [ ] **Nombres de routers:** formato `Rt + 1.ª letra nombre + Apellido + #` (ej. `RtJMorales1`).
- [ ] **Req. 1 — DHCP en RC para LAN1**, excluyendo las 10 primeras IP. Las PC de LAN1 en DHCP reciben IP.
- [ ] **Req. 2 — Web:** desde una PC de **cada** LAN, el navegador abre `www.largavidayprosperidad.com`.
- [ ] **Req. 3 — DNS:** el A Record existe y `ping www.largavida...` resuelve a la IP del server.
- [ ] **Req. 4 — VLANs:** VLAN 1, 80 y 90 creadas, puertos de acceso correctos, trunk en su lugar, subinterfaces en RB.
- [ ] **Req. 5 — Comunicación total:** todas las interfaces `up/up`, OSPF con rutas `O`, ping exitoso entre todas las redes.
- [ ] **Guardar:** archivo nombrado con tu carné y `write memory` en cada equipo.

---

## 10. Resumen en una frase

> **Subnetear es repartir un terreno en pisos del tamaño justo (VLSM), nombrar cada cable con la IP que le toca, encender todo (`no shutdown`), enseñarle el camino a los routers (OSPF), y verificar saltando de ping en ping hasta encontrar dónde se corta.**

Si entendiste eso, entendiste la materia. El resto es práctica. 💪
