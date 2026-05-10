  # 🌐 Capa de Red — Resumen Completo

  > **Materia:** Redes de Computadoras  
  > **Tema:** Capa de Red (Modelo OSI / TCP-IP)  
  > **Basado en:** Presentación "Capa de Red 2"

  ---

  ## 📋 Tabla de Contenidos

  1. [¿Por qué existe la Capa de Red?](#-por-qué-existe-la-capa-de-red)
  2. [Historia: Padres del TCP/IP](#-historia-padres-del-tcpip)
  3. [Funciones de la Capa de Red](#-funciones-de-la-capa-de-red)
  4. [Protocolos de Capa de Red](#-protocolos-de-capa-de-red)
  5. [Características del Protocolo IP](#-características-del-protocolo-ip)
  6. [Paquete IPv4](#-paquete-ipv4)
  7. [Sistema Binario y Conversión](#-sistema-binario-y-conversión)
  8. [Máscara de Subred](#-máscara-de-subred)
  9. [Tipos de Transmisión IPv4](#-tipos-de-transmisión-ipv4)
  10. [Tipos de Direcciones IPv4](#-tipos-de-direcciones-ipv4)
  11. [Tablas de Enrutamiento](#-tablas-de-enrutamiento)
  12. [Configuración de Router (IOS)](#-configuración-de-router-ios)
  13. [Default Gateway](#-default-gateway)

  ---

  ## 🤔 ¿Por qué existe la Capa de Red?

  **El problema real:** Una empresa global tiene sedes en Nueva York, Londres, Tokio y Buenos Aires. Cada ciudad tiene su propia tecnología de red. ¿Cómo logran comunicarse si hablan "idiomas" distintos?

  > 💡 **Respuesta:** La **Capa de Red** actúa como el "traductor universal" y el "GPS" del tráfico de datos. No importa qué tecnología haya debajo (WiFi, fibra, Ethernet), la Capa de Red garantiza que los paquetes lleguen de origen a destino.

  ---

  ## 📜 Historia: Padres del TCP/IP

  | Persona | Nacimiento | Rol |
  |---|---|---|
  | **Vinton Cerf** | 23 Jun 1943 | Co-diseñador del protocolo TCP/IP |
  | **Robert Kahn** | 23 Dic 1938 | Co-diseñador del protocolo TCP/IP |

  > Desarrollado en la **década de 1970** por encargo de **DARPA** (Agencia del Departamento de Defensa de EE.UU.). Hoy es la base de todo Internet. 🚀

  ---

  ## ⚙️ Funciones de la Capa de Red

  La Capa de Red realiza **5 procesos clave** para comunicar extremo a extremo:

  ```
  [Host Origen]
      │
      ▼
  1️⃣  Direccionamiento  →  Identifica la IP origen y destino
  2️⃣  Encapsulamiento   →  Empaqueta los datos en un "paquete IP"
  3️⃣  Enrutamiento      →  Elige el mejor camino por la red
      │
    [Router 1] → [Router 2] → ... → [Router N]
      │
      ▼
  4️⃣  Desencapsulamiento →  Extrae los datos al llegar al destino
  5️⃣  Transporte E2E     →  Entrega a la capa de Transporte
  [Host Destino]
  ```

  ---

  ## 📡 Protocolos de Capa de Red

  ### Protocolos Actuales ✅
  - **IPv4** → El más usado hoy en día (32 bits)
  - **IPv6** → El futuro (128 bits, resuelve el agotamiento de IPs)

  ### Protocolos Legacy ❌ (ya en desuso)
  - Novell **IPX**
  - **AppleTalk**
  - **CLNS/DECNet**

  ---

  ## 🧠 Características del Protocolo IP

  IP tiene 3 características fundamentales que todo estudiante debe memorizar:

  ### 1. 🔌 Sin Conexión (Connectionless)
  IP **no establece un circuito dedicado** antes de enviar datos.
  - Analogía: Como enviar una carta por correo postal. No llamás al destinatario antes, simplemente la mandás.
  - El receptor no avisa que está "listo" para recibirla.

  ### 2. 📦 Mejor Esfuerzo (Best Effort)
  IP **no garantiza la entrega**. Los paquetes pueden:
  - Llegar fuera de orden 🔀
  - Llegar duplicados 📬📬
  - No llegar nunca ❌

  > ⚠️ ¿Quién se encarga de la confiabilidad entonces? → La **Capa de Transporte** (TCP).

  ### 3. 🛤️ Independiente del Medio
  IP puede correr sobre **cualquier tecnología**:
  - WiFi 📶
  - Ethernet 🔌
  - Fibra óptica 💡
  - Serial 📞

  ---

  ## 📦 Paquete IPv4

  ### Campos Importantes del Encabezado

  | Campo | Descripción | Ejemplo |
  |---|---|---|
  | `Version` | Versión IP (4 o 6) | `4` |
  | `TTL` | Tiempo de vida (evita loops) | `64`, `128` |
  | `Protocol` | Protocolo de capa superior | `6`=TCP, `17`=UDP, `1`=ICMP |
  | `Source IP` | IP de origen | `192.168.1.10` |
  | `Destination IP` | IP de destino | `8.8.8.8` |
  | `DSCP` | Calidad de servicio (QoS) | Prioridad de VoIP |

  > 💡 **Tip:** El campo **TTL** se decrementa en 1 en cada router. Cuando llega a 0, el paquete se descarta y se envía un mensaje ICMP "TTL Exceeded" al origen. Así se evita que los paquetes circulen infinitamente.

  ### Limitaciones de IPv4 que impulsaron IPv6
  - ⚠️ **Agotamiento de direcciones** (solo 4.300 millones de IPs)
  - ⚠️ **Tablas de enrutamiento enormes** en Internet
  - ⚠️ **Falta de conectividad extremo a extremo** (NAT como parche)

  ---

  ## 🔢 Sistema Binario y Conversión

  Una dirección IPv4 son **32 bits** organizados en 4 octetos.

  ### Tabla de Valores por Posición

  ```
  Bit:    128  64  32  16   8   4   2   1
          │    │   │   │   │   │   │   │
  Peso:   2⁷  2⁶  2⁵  2⁴  2³  2²  2¹  2⁰
  ```

  ### Ejemplo: Convertir `192.168.1.1` a Binario

  ```
  192  →  1 1 0 0 0 0 0 0
  168  →  1 0 1 0 1 0 0 0
    1  →  0 0 0 0 0 0 0 1
    1  →  0 0 0 0 0 0 0 1
  ```

  ### Ejemplo inverso: Binario `11000000` → Decimal

  ```
  1×128 + 1×64 + 0×32 + 0×16 + 0×8 + 0×4 + 0×2 + 0×1
  = 128 + 64 = 192 ✅
  ```

  > 🧪 **Ejercicio rápido:** ¿Cuánto es `10101100` en decimal?  
  > *Respuesta: 128+32+8+4 = 172*

  ---

  ## 🎭 Máscara de Subred

  La máscara de subred es un **patrón de 32 bits** que le dice al dispositivo qué parte de la IP es **red** y qué parte es **host**.

  ### Máscaras Comunes

  | Máscara | Prefijo | Hosts disponibles | Uso típico |
  |---|---|---|---|
  | `255.0.0.0` | `/8` | 16.777.214 | Clase A (redes enormes) |
  | `255.255.0.0` | `/16` | 65.534 | Clase B (redes medianas) |
  | `255.255.255.0` | `/24` | 254 | Clase C (redes pequeñas) |
  | `255.255.255.252` | `/30` | 2 | Links punto a punto |

  ### Operación AND bit a bit

  La operación AND se usa para calcular la **dirección de red**:

  ```
  IP:      192.168.10.5   →  11000000.10101000.00001010.00000101
  Máscara: 255.255.255.0  →  11111111.11111111.11111111.00000000
                            ─────────────────────────────────────
  AND:     192.168.10.0   →  11000000.10101000.00001010.00000000
                                                            └──── Porción de Host = 0 → Red
  ```

  ### Direcciones Especiales en una Red `/24`

  | Dirección | Ejemplo | Uso |
  |---|---|---|
  | **Dirección de Red** | `192.168.10.0` | Identifica la red, no asignable |
  | **Primera IP usable** | `192.168.10.1` | Generalmente el router |
  | **Última IP usable** | `192.168.10.254` | Último host |
  | **Broadcast** | `192.168.10.255` | Llega a todos los hosts de la red |

  ---

  ## 📢 Tipos de Transmisión IPv4

  ### 1. 🎯 Unicast — Uno a Uno
  ```
  [PC1] ──────────────────────► [PC2]
        Un paquete, un destino
  ```
  - Rango: `0.0.0.0` a `223.255.255.255` (exceptuando privadas y especiales)

  ### 2. 📣 Broadcast — Uno a Todos
  ```
            ┌─► [PC1]
  [PC] ─────┼─► [PC2]
            └─► [PC3]
  ```
  - Limitado: `255.255.255.255` (no pasa routers)
  - Dirigido: `192.168.10.255` (todos en esa red)
  - ⚠️ **Los routers NO reenvían broadcasts**

  ### 3. 👥 Multicast — Uno a Grupo Selecto
  ```
            ┌─► [PC1] ✅ (suscrito al grupo)
  [PC] ─────┼─► [PC2] ❌ (no suscrito)
            └─► [PC3] ✅ (suscrito al grupo)
  ```
  - Rango reservado: `224.0.0.0` a `239.255.255.255`
  - Link-local: `224.0.0.0` a `224.0.0.255`
  - Ejemplo útil: `224.0.1.1` = NTP (Network Time Protocol)
  - Reduce tráfico vs broadcast 🔋

  ---

  ## 🗂️ Tipos de Direcciones IPv4

  ### Direcciones Privadas (RFC 1918) — No enrutables en Internet

  | Rango | CIDR | Clase original |
  |---|---|---|
  | `10.0.0.0` – `10.255.255.255` | `/8` | A |
  | `172.16.0.0` – `172.31.255.255` | `/12` | B |
  | `192.168.0.0` – `192.168.255.255` | `/16` | C |

  > 💡 Tu router de casa usa `192.168.x.x`. Para salir a Internet usa **NAT** (traduce la IP privada a pública).

  ### Direcciones Especiales

  | Rango | Propósito |
  |---|---|
  | `127.0.0.0/8` | **Loopback** — Tráfico local al mismo host |
  | `127.0.0.1` | El loopback más usado (`ping 127.0.0.1` = "¿funciona mi stack IP?") |
  | `169.254.0.0/16` | **APIPA / Link-Local** — Auto-asignada si no hay DHCP |
  | `192.0.2.0/24` | **TEST-NET** — Solo para documentación/ejemplos |
  | `240.0.0.0` – `255.255.255.254` | **Experimental** — Reservadas |

  ### Classful vs Classless

  | Modelo | Descripción |
  |---|---|
  | **Classful** (viejo) | Clases A/B/C rígidas. Muchísimo desperdicio de IPs. |
  | **Classless – CIDR** (actual) | Prefijos variables (`/25`, `/27`, etc.). Uso eficiente. |

  > 🎓 CIDR se pronuncia **"cider"** (como la sidra). Técnicamente es *Classless Inter-Domain Routing*.

  ---

  ## 🗺️ Tablas de Enrutamiento

  ### En un Host
  El host consulta su tabla local antes de enviar. Contiene:

  | Tipo de ruta | Ejemplo |
  |---|---|
  | **Conexión directa** | La red local (`192.168.1.0/24`) |
  | **Ruta por defecto** | Hacia el Gateway (`0.0.0.0/0 via 192.168.1.1`) |

  ### En un Router — `show ip route`

  ```
  R1#show ip route
  D    10.1.1.0/24 [90/2170112] via 209.165.200.226, 00:00:05, Serial0/0/0
  C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
  L    192.168.10.1/32 is directly connected, GigabitEthernet0/0
  ```

  #### Decodificando una entrada remota:

  ```
  D       10.1.1.0/24    [90/2170112]   via 209.165.200.226,  00:00:05,  Serial0/0/0
  │       │               │    │         │                     │          │
  │       │               │    │         │                     │          └─ Interfaz saliente
  │       │               │    │         │                     └─ Tiempo desde que se aprendió
  │       │               │    │         └─ Próximo salto (Next-Hop)
  │       │               │    └─ Métrica (costo del camino)
  │       │               └─ Distancia administrativa (confiabilidad del protocolo)
  │       └─ Red destino y prefijo
  └─ Protocolo (D=EIGRP, C=Conectado, S=Estático, O=OSPF, R=RIP...)
  ```

  #### Códigos de Protocolos más Comunes:

  | Código | Protocolo |
  |---|---|
  | `C` | Connected (directamente conectado) |
  | `L` | Local (IP de la interfaz del router) |
  | `S` | Static (ruta estática) |
  | `D` | EIGRP |
  | `O` | OSPF |
  | `R` | RIP |
  | `B` | BGP (el protocolo de Internet) |

  ---

  ## 🛠️ Configuración de Router (IOS)

  ### Paso 1 — Configuración Inicial

  ```bash
  Router> enable                          # Entrá al modo privilegiado
  Router# configure terminal              # Entrar al modo de configuración global
  Router(config)# hostname R1             # Nombre del router

  # Contraseñas
  R1(config)# enable secret class                   # Contraseña cifrada para modo privilegiado
  R1(config)# line console 0
  R1(config-line)# password cisco
  R1(config-line)# login
  R1(config)# line vty 0 4                          # Acceso remoto (Telnet/SSH)
  R1(config-line)# password cisco
  R1(config-line)# login
  R1(config)# service password-encryption           # Cifra todas las contraseñas en texto plano

  # Banner de advertencia
  R1(config)# banner motd #
    WARNING: Unauthorized access is prohibited!
  #

  # Guardar configuración
  R1# copy running-config startup-config
  ```

  ### Paso 2 — Configurar Interfaces LAN

  ```bash
  R1(config)# interface gigabitethernet 0/0
  R1(config-if)# ip address 192.168.10.1 255.255.255.0
  R1(config-if)# description Link to LAN-10
  R1(config-if)# no shutdown            # ¡Importante! Las interfaces vienen apagadas por defecto
  ```

  ### Paso 3 — Verificar

  ```bash
  R1# show ip interface brief            # Resumen de todas las interfaces
  R1# show ip route                      # Ver tabla de enrutamiento
  R1# ping 192.168.10.10                 # Verificar conectividad
  ```

  #### Salida esperada de `show ip interface brief`:
  ```
  Interface          IP-Address       OK? Method Status      Protocol
  GigabitEthernet0/0 192.168.10.1    YES manual up          up        ✅
  GigabitEthernet0/1 192.168.11.1    YES manual up          up        ✅
  Serial0/0/0        209.165.200.225  YES manual up          up        ✅
  Serial0/0/1        unassigned       YES NVRAM  admin down  down      ❌
  ```

  ---

  ## 🚪 Default Gateway

  ### En un Host
  Es la IP del router al que el host envía **todo el tráfico que no sea local**.

  ```
  Mi IP:      192.168.10.5
  Mi red:     192.168.10.0/24
  Gateway:    192.168.10.1   ← El router

  ¿Destino 192.168.10.20?  → Mismo segmento → Envío directo ✅
  ¿Destino 8.8.8.8?        → Otra red → Lo mando al Gateway 🚪
  ```

  ### En un Switch (para administración remota)

  ```bash
  S1(config)# interface vlan 1
  S1(config-if)# ip address 192.168.10.50 255.255.255.0
  S1(config-if)# no shutdown
  S1(config)# ip default-gateway 192.168.10.1   # ← Obligatorio para acceso remoto desde otra red
  ```

  > ⚠️ Si no configurás el default-gateway en el switch, el switch **no puede responder** a paquetes de administración que vengan de otras redes. ¡El administrador no podría conectarse remotamente!

  ---

  ## 🧪 Preguntas de Repaso (tipo examen)

  1. ¿Verdadero o Falso? Una colisión en la subcapa LLC indica que dos dispositivos usaron el medio al mismo tiempo.
  2. ¿Qué tres características definen al protocolo IP?
  3. ¿Qué campo del encabezado IPv4 evita que los paquetes circulen indefinidamente?
  4. Dado `192.168.10.100/24`: ¿Cuál es la dirección de red? ¿Cuál es el broadcast?
  5. ¿Por qué los routers no reenvían broadcasts?
  6. ¿En qué se diferencia Unicast, Broadcast y Multicast?
  7. ¿Para qué sirve el comando `no shutdown` en una interfaz?

  ---

  ## 🎥 Recurso Extra

  📺 **Video recomendado por la cátedra** (Direcciones IP y subredes):  
  [https://www.youtube.com/watch?v=SHbBso63X38](https://www.youtube.com/watch?v=SHbBso63X38)  
  > Ver al menos hasta el minuto 10 (cubre todo lo de esta unidad). Del minuto 10 en adelante entra en **subredes** que es el próximo tema.

  ---

  *📝 Resumen generado a partir de la presentación oficial de la cátedra — Capa de Red (Parte 2)*
