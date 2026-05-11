# 🔗 Capa de Enlace de Datos — Resumen Completo

> **Materia:** Redes de Computadoras  
> **Tema:** Capa de Enlace (Capa 2 — Modelo OSI)  
> **Basado en:** Presentación "Capa de Enlace 2"

---

## 📋 Tabla de Contenidos

1. [¿Para qué sirve la Capa de Enlace?](#-para-qué-sirve-la-capa-de-enlace)
2. [Subcapas LLC y MAC](#-subcapas-llc-y-mac)
3. [Control de Acceso al Medio — CSMA](#-control-de-acceso-al-medio--csma)
4. [La Dirección MAC](#-la-dirección-mac)
5. [La Trama Ethernet](#-la-trama-ethernet)
6. [Tipos de Direcciones MAC](#-tipos-de-direcciones-mac)
7. [MAC vs IP — ¿Cuál es la diferencia?](#-mac-vs-ip--cuál-es-la-diferencia)
8. [ARP — Protocolo de Resolución de Direcciones](#-arp--protocolo-de-resolución-de-direcciones)
9. [Control de Flujo](#-control-de-flujo)
10. [Switching](#-switching)
11. [Dominios de Colisión y Broadcast](#-dominios-de-colisión-y-broadcast)
12. [Switching Capa 2 vs Capa 3](#-switching-capa-2-vs-capa-3)
13. [Preguntas de Repaso](#-preguntas-de-repaso)

---

## 🤔 ¿Para qué sirve la Capa de Enlace?

**El problema:** Tenés varias computadoras en una oficina conectadas entre sí. Querés enviar un archivo a tu compañero. ¿Cómo sabe tu PC *a quién* mandárselo en la red local? ¿Y si dos equipos intentan enviar datos al mismo tiempo?

> 💡 La **Capa de Enlace de Datos** (Capa 2 del modelo OSI) resuelve exactamente eso: la comunicación **dentro de un mismo segmento de red local**.

### Sus 3 Funciones Principales

| Función | ¿Qué hace? |
|---|---|
| 🚦 **Control de Acceso al Medio** | Regula quién puede transmitir y cuándo para evitar colisiones |
| ✅ **Control de Errores** | Detecta tramas corruptas o dañadas en el camino |
| 🐢 **Control de Flujo** | Evita que un emisor rápido sature a un receptor lento |

---

## 🧩 Subcapas LLC y MAC

La Capa de Enlace está dividida en **dos subcapas**:

```
┌─────────────────────────────────┐
│         CAPA DE RED (L3)        │
├─────────────────────────────────┤
│  LLC  (Logical Link Control)    │  ← Software / Interfaz con capa superior
├─────────────────────────────────┤
│  MAC  (Media Access Control)    │  ← Hardware / NIC
├─────────────────────────────────┤
│        CAPA FÍSICA (L1)         │
└─────────────────────────────────┘
```

### LLC — Logical Link Control
- Actúa como **puente** entre la Capa de Red y la Capa Física.
- Toma el paquete IP y le agrega información de control para identificar qué protocolo de capa superior se usa.
- Permite que una misma NIC soporte múltiples protocolos de red.

### MAC — Media Access Control
- Implementada directamente en el **hardware de la NIC** (tarjeta de red).
- Tiene dos responsabilidades clave:
  - **Encapsulamiento de datos** → construye la trama Ethernet.
  - **Control de acceso al medio** → decide cuándo y cómo transmitir.

---

## 🚦 Control de Acceso al Medio — CSMA

**CSMA** = *Carrier Sense Multiple Access*  
Antes de transmitir, el dispositivo "escucha" si el medio está libre.

Existen dos variantes según el tipo de red:

### CSMA/CD — Collision Detection (Ethernet cableado)

```
Dispositivo quiere transmitir
        │
        ▼
¿Medio libre?
   NO ──► Espera y reintenta
   SÍ ──► Transmite
        │
        ▼
¿Se detectó colisión durante la transmisión?
   SÍ ──► Todos paran → esperan tiempo aleatorio → reintentan
   NO ──► Transmisión exitosa ✅
```

> 💡 **Dato importante:** Con los switches modernos (full-duplex), las colisiones prácticamente no ocurren. CSMA/CD existe pero es innecesario en redes actuales con switches.

---

### CSMA/CA — Collision Avoidance (WiFi / 802.11)

```
Dispositivo quiere transmitir
        │
        ▼
¿Medio libre?
   NO ──► Espera
   SÍ ──► Anuncia su intención de usar el medio
        │
        ▼
Espera breve (DIFS/SIFS) → Transmite
```

> 📡 Usado en **redes inalámbricas (WiFi)**. Como en el aire no se puede detectar una colisión mientras se transmite (problema del terminal oculto), se opta por **evitarlas** en lugar de detectarlas.

| | CSMA/CD | CSMA/CA |
|---|---|---|
| **Medio** | Ethernet cableado | WiFi (802.11) |
| **Estrategia** | Detectar colisión y retransmitir | Evitar la colisión antes de transmitir |
| **Relevancia hoy** | Obsoleto con switches | Vigente y esencial |

---

## 🪪 La Dirección MAC

### ¿Qué es?
- Valor binario de **48 bits** → expresado en **12 dígitos hexadecimales**.
- Grabada físicamente en la NIC (también llamada dirección física o dirección de hardware).
- **Única en el mundo** (en teoría).

### Estructura

```
  00 : 1A : 2B : 3C : 4D : 5E
  ──────────┬─────── ──────┬──────
            │               │
   OUI (Fabricante)    Identificador único
   (primeros 3 bytes)  (últimos 3 bytes)
```

- **OUI** = *Organizationally Unique Identifier*, asignado por IEEE al fabricante.
- Ej: `00:1A:2B` puede ser de Intel, `F8:FF:C2` de Apple, etc.

> 🧪 **Tip práctico:** Podés buscar el fabricante de cualquier MAC en: [https://macvendors.com](https://macvendors.com)  
> También en tu PC: `ipconfig /all` (Windows) o `ip link` (Linux/Mac) muestra tu MAC.

### Formatos de escritura (todos son la misma dirección):
```
00-1A-2B-3C-4D-5E   (Windows)
00:1A:2B:3C:4D:5E   (Linux/Cisco)
001A.2B3C.4D5E      (Cisco IOS)
```

---

## 📦 La Trama Ethernet

La trama es el "sobre" que usa la Capa de Enlace para empaquetar los datos.

### Estructura de la Trama Ethernet II (la usada en TCP/IP)

```
┌──────────┬─────┬───────────┬───────────┬──────────┬──────┬──────┐
│Preámbulo │ SFD │  MAC DST  │  MAC SRC  │   Tipo   │ DATA │ FCS  │
│ 7 bytes  │ 1 B │  6 bytes  │  6 bytes  │  2 bytes │46-1500B│ 4 B │
└──────────┴─────┴───────────┴───────────┴──────────┴──────┴──────┘
```

### Descripción de Cada Campo

| Campo | Tamaño | Función |
|---|---|---|
| **Preámbulo** | 7 bytes | Sincronización entre emisor y receptor (patrón `10101010...`) |
| **SFD** (Start Frame Delimiter) | 1 byte | Marca el inicio real de la trama (`10101011`) |
| **MAC Destino** | 6 bytes | ¿A quién va la trama? |
| **MAC Origen** | 6 bytes | ¿Quién la envía? |
| **Tipo/Largo** | 2 bytes | Qué protocolo de capa superior (`0x0800`=IPv4, `0x86DD`=IPv6, `0x0806`=ARP) |
| **Data + Pad** | 46–1500 bytes | El paquete IP encapsulado. Si el dato es menor a 46 bytes se agrega relleno (pad) |
| **FCS** | 4 bytes | Detección de errores mediante CRC |

### Tamaños Válidos de Trama

| Condición | Tamaño | ¿Qué pasa? |
|---|---|---|
| ✅ Válida | 64 – 1518 bytes | Se procesa normalmente |
| ❌ Runt frame | < 64 bytes | Se descarta (probable fragmento de colisión) |
| ❌ Giant frame | > 1518 bytes | Se descarta (a menos que se usen Jumbo Frames) |

### FCS — Frame Check Sequence (Detección de Errores)
```
Emisor:
  Datos → Calcula CRC → Agrega al final de la trama

Receptor:
  Recibe trama → Recalcula CRC sobre los datos → ¿Coincide con el FCS?
      SÍ → Trama válida ✅
      NO → Trama corrupta, se descarta ❌
```

> ⚠️ FCS **detecta** errores pero **no los corrige**. La corrección queda en capas superiores (TCP).

---

## 📢 Tipos de Direcciones MAC

### 🎯 Unicast — Un destino específico
- Una trama va exactamente a **una** NIC.
- El bit menos significativo del primer byte = `0`.
- Ejemplo: `00:1A:2B:3C:4D:5E`

### 📣 Broadcast — Todos en la LAN
- La trama llega a **todos** los dispositivos del segmento.
- Dirección fija: `FF:FF:FF:FF:FF:FF`
- Los routers **no reenvían** tramas broadcast de Capa 2.

### 👥 Multicast — Grupo selecto
- Va a un **grupo predefinido** de dispositivos suscritos.
- Siempre empieza con `01:00:5E` (para multicast IPv4).
- Ejemplo: `01:00:5E:00:00:01`
- Las direcciones IP multicast (`224.x.x.x`) se mapean a estas MACs.

---

## 🆚 MAC vs IP — ¿Cuál es la diferencia?

Esta es una de las preguntas más frecuentes en los exámenes:

| | Dirección MAC | Dirección IP |
|---|---|---|
| **Capa OSI** | Capa 2 (Enlace) | Capa 3 (Red) |
| **¿Cambia?** | No (grabada en hardware) | Sí (depende de la red donde estés) |
| **Analogía** | Tu **nombre** (siempre sos vos) | Tu **dirección postal** (cambia si te mudás) |
| **Asignada por** | El fabricante | El administrador de red / DHCP |
| **Ámbito** | Local (dentro del segmento) | Global (a través de redes) |
| **Nombre alternativo** | Dirección física | Dirección lógica |

> 📬 **Analogía completa:** Para enviar una carta necesitás el **nombre del destinatario** (MAC) Y su **dirección de la casa** (IP). Ambas son necesarias.

### ¿Cómo trabajan juntas? Ejemplo real:

```
PC1 (192.168.1.5) quiere enviar datos a Servidor (8.8.8.8)

PAQUETE IP:  [Src IP: 192.168.1.5] [Dst IP: 8.8.8.8]   ← No cambia en todo el recorrido
             ┌──────────────────────────────────────────┐
TRAMA Hop 1: │ Src MAC: PC1    │ Dst MAC: Router (GW)  │ ← Capa 2: solo para este tramo
             └──────────────────────────────────────────┘
             ┌──────────────────────────────────────────┐
TRAMA Hop 2: │ Src MAC: Router │ Dst MAC: Prox. Router  │ ← Nueva trama, misma IP
             └──────────────────────────────────────────┘
```

> 💡 La IP es constante de extremo a extremo. La MAC **cambia en cada salto** (hop).

---

## 🔎 ARP — Protocolo de Resolución de Direcciones

### El Problema que Resuelve

Sabés la IP de destino (ej: `192.168.1.20`) pero para construir la trama Ethernet necesitás su **MAC**. ¿Cómo la obtenés?

**→ Usás ARP.**

### Funcionamiento Paso a Paso

```
PC1 quiere enviar algo a 192.168.1.20
¿Tengo su MAC en mi tabla ARP? 
        │
    NO ─┤
        ▼
1. PC1 envía una ARP Request (broadcast)
   ┌─────────────────────────────────────────────────────┐
   │ MAC Dst: FF:FF:FF:FF:FF:FF  (¡A todos!)             │
   │ Contenido: "¿Quién tiene la IP 192.168.1.20?        │
   │            Que me responda a MAC 00:AA:BB:CC:DD:EE" │
   └─────────────────────────────────────────────────────┘
         │ todos lo reciben
         ▼
2. Solo el dueño de 192.168.1.20 responde (ARP Reply - unicast)
   ┌──────────────────────────────────────────────┐
   │ "¡Soy yo! Mi MAC es 00:11:22:33:44:55"       │
   └──────────────────────────────────────────────┘
         │
         ▼
3. PC1 guarda esa relación en su tabla ARP:
   192.168.1.20  →  00:11:22:33:44:55  (válida por X tiempo)
         │
         ▼
4. PC1 construye la trama Ethernet y la envía ✅
```

### La Tabla ARP

```bash
# Ver tabla ARP en Windows:
arp -a

# Ver tabla ARP en Linux:
ip neigh

# Ver tabla ARP en Cisco IOS:
show arp
```

Salida típica:
```
Dirección IP       MAC Address         Tipo
192.168.1.1        c8:7f:54:aa:bb:cc   dinámico
192.168.1.20       00:11:22:33:44:55   dinámico
```

### ARP en Comunicaciones Remotas (fuera de la red local)

```
PC1 (192.168.1.5) → Servidor (8.8.8.8)  [red remota]

¿PC1 le manda ARP a 8.8.8.8? 
❌ NO. No tendría respuesta (está en otra red).

✅ PC1 le manda ARP al GATEWAY (192.168.1.1)
   → Obtiene la MAC del router
   → El router se encarga del resto
```

### Problemas de Seguridad con ARP

⚠️ **ARP Spoofing / ARP Poisoning**
- ARP no tiene autenticación. Cualquier dispositivo puede responder a un ARP Request con una MAC falsa.
- Un atacante puede envenenar la tabla ARP de la víctima → redirigir el tráfico hacia sí mismo (**Man-in-the-Middle**).

**Mitigaciones:**
- **Dynamic ARP Inspection (DAI)** en switches modernos.
- **ARP estático** para dispositivos críticos (gateway, servidores).
- Segmentación de red con VLANs.

### Ciclo de Vida de las Entradas ARP
- Las entradas ARP **expiran** después de un tiempo (típicamente 4 horas en routers, 20 minutos en PCs).
- Se pueden borrar manualmente:

```bash
# Windows
arp -d *

# Cisco IOS
clear arp-cache
```

---

## 🐢 Control de Flujo

Evita que un **emisor rápido** sature la memoria del receptor.

### Técnicas

#### 1. Parada y Espera (Stop & Wait)
```
Emisor         Receptor
  │──── Trama 1 ────►│
  │◄─── ACK ─────────│  ← Espera confirmación antes de enviar la siguiente
  │──── Trama 2 ────►│
  │◄─── ACK ─────────│
```
- Simple pero muy lento. El emisor está la mitad del tiempo esperando.

#### 2. Ventana Deslizante (Sliding Window)
```
Emisor puede enviar varias tramas sin esperar ACK de cada una:

Enviados y confirmados │ En vuelo (sin ACK) │ Por enviar
─────────────────────────────────────────────────────────
  [1][2][3]              [4][5][6]             [7][8][9]
                          └──── ventana ────┘

Cuando llega ACK de [4] → la ventana se desplaza →
  [1][2][3][4]            [5][6][7]             [8][9]
```
- Mucho más eficiente que Stop & Wait.
- TCP usa esta técnica.

#### 3. Piggybacking (Incorporación)
- En vez de enviar un ACK inmediato, el receptor **espera** a tener datos propios para enviar y aprovecha ese paquete para incluir el ACK.
- Reduce el tráfico de control. Común en comunicaciones bidireccionales.

---

## 🔄 Switching

### Configuración Duplex

| Modo | Descripción | Uso |
|---|---|---|
| **Half-Duplex** | Transmite O recibe, no ambos a la vez | Hubs viejos, WiFi |
| **Full-Duplex** | Transmite Y recibe simultáneamente | Switches modernos |

> 💡 Un switch moderno opera en **full-duplex** → elimina colisiones → CSMA/CD innecesario.

### Auto-MDIX
Permite que el switch detecte automáticamente si el cable es directo o cruzado, eliminando la necesidad de preocuparse por el tipo de cable. Los switches modernos lo tienen activado por defecto.

### Métodos de Reenvío de Tramas en Switches

#### Store-and-Forward
```
Trama completa entra al switch → Se verifica el FCS → Se reenvía
```
- ✅ Detecta errores antes de reenviar (no propaga tramas corruptas).
- ❌ Mayor latencia (debe esperar la trama completa).

#### Cut-Through
```
Switch lee solo la MAC destino → Comienza a reenviar antes de que termine de entrar la trama
```
- ✅ Latencia muy baja.
- ❌ Puede propagar tramas corruptas.

**Variantes de Cut-Through:**

| Variante | ¿Qué espera antes de reenviar? | Latencia |
|---|---|---|
| **Fast-Forward** | Solo la MAC destino (primeros 14 bytes) | Mínima |
| **Fragment-Free** | Los primeros 64 bytes | Media (filtra runts) |

### Buffering de Memoria en Switches

| Método | Descripción |
|---|---|
| **Port-based** | Cada puerto tiene su propio buffer independiente |
| **Shared memory** | Un buffer compartido entre todos los puertos, más eficiente |

### Configuración del Switch: Fijo vs Modular

| | Fijo | Modular |
|---|---|---|
| **Puertos** | Cantidad fija, no expandible | Se agregan módulos según necesidad |
| **Costo** | Menor | Mayor |
| **Flexibilidad** | Baja | Alta |
| **Uso típico** | Pequeñas redes | Data centers, redes empresariales |

---

## 💥 Dominios de Colisión y Broadcast

### Dominio de Colisión
Área de la red donde **dos transmisiones simultáneas generan una colisión**.

### Dominio de Broadcast
Área de la red donde un **frame broadcast llega a todos los dispositivos**.

### Comparación por Dispositivo

| Dispositivo | Capa OSI | Dominio de Colisión | Dominio de Broadcast |
|---|---|---|---|
| **Hub** | 1 | Uno solo para todos los puertos | Uno solo |
| **Switch** | 2 | Un dominio **por puerto** | Uno solo (todos los puertos) |
| **Router** | 3 | Un dominio por interfaz | Un dominio **por interfaz** (rompe broadcasts) |

```
HUB (4 puertos):
┌──┬──┬──┬──┐
│P1│P2│P3│P4│  → 1 solo dominio de colisión
└──┴──┴──┴──┘    Si P1 y P3 transmiten al mismo tiempo → COLISIÓN 💥

SWITCH (4 puertos):
┌──┬──┬──┬──┐
│P1│P2│P3│P4│  → 4 dominios de colisión (uno por puerto)
└──┴──┴──┴──┘    P1 y P3 pueden transmitir al mismo tiempo → sin colisión ✅
                 Pero un broadcast de P1 llega a P2, P3 y P4

ROUTER:
  [LAN 1] ──[ R ]── [LAN 2]
Rompe dominios de broadcast → el broadcast de LAN 1 no pasa a LAN 2 🚫
```

> ❓ **Pregunta trampa del examen:** *"Los hubs reducen los dominios de colisión"*  
> ✅ **Respuesta: FALSO.** Los hubs **crean un único dominio de colisión grande**. Son los **switches** los que reducen los dominios de colisión al crear uno por puerto.

---

## 🧠 Switching Capa 2 vs Capa 3

| | Switch Capa 2 | Switch Capa 3 |
|---|---|---|
| **Opera en** | Capa 2 (MAC) | Capas 2 y 3 (MAC + IP) |
| **Reenvía por** | Dirección MAC | Dirección IP (puede enrutar) |
| **Separa broadcasts** | No | Sí (igual que un router) |
| **Usado en** | Redes simples / acceso | Redes empresariales / distribución |
| **Costo** | Menor | Mayor |

---

## 🧪 Preguntas de Repaso (tipo examen)

1. ¿Cuál es la diferencia entre LLC y MAC? ¿En qué parte del hardware se implementa cada una?

2. Un hub de 24 puertos recibe una señal en el Puerto 1 dirigida a un equipo en el Puerto 23. ¿A cuántos puertos reenvía la información? ¿Por qué?

3. ¿Qué diferencia hay entre CSMA/CD y CSMA/CA? ¿Qué tecnología usa cada uno?

4. ¿Verdadero o Falso? *"Los hubs reducen los dominios de colisión al segmentar la red, mientras que los switches los aumentan."* Justificá.

5. Si tu PC quiere comunicarse con `192.168.1.50` y no tiene su MAC en la tabla ARP, ¿qué tipo de trama envía primero? ¿Unicast, Broadcast o Multicast?

6. ¿Por qué la dirección MAC cambia en cada salto (hop) pero la dirección IP no?

7. ¿Qué es el campo FCS en la trama Ethernet y para qué sirve?

8. ¿Cuál método de switching tiene menor latencia pero puede propagar tramas dañadas?

9. ¿Cómo sabe ARP a quién mandarle la respuesta de un ARP Reply?

10. ¿La luz visible es usada para transmisiones de datos? Justificá. *(Pista: fibra óptica usa luz infrarroja y láser, no luz visible estrictamente; sin embargo algunos sistemas de fibra óptica usan longitudes de onda visibles como el rojo. Investigá y justificá según lo visto en clase.)*

---

*📝 Resumen generado a partir de la presentación oficial de la cátedra — Capa de Enlace de Datos (Parte 2)*
