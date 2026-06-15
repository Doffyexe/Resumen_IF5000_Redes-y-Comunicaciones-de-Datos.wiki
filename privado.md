# Capa 2 (Enlace) y Capa 7 (Aplicación) — Esquema + borrador de trabajo

> Documento de apoyo para Roberth. **No es la entrega final.** Está pensado para que lo reescribas en tus palabras y puedas defender cada decisión en el avance oral del 22 de junio.

---

## A. Cómo usar este documento

1. **Reescribí, no pegues.** Si el profesor te pregunta "¿por qué VTPv3 y no VTP clásico?" o "¿dónde ponés el root bridge?", el texto prestado no se defiende solo. Usá esto para entender *cómo* se construye la sección, y bajalo a tu voz.
2. **Páginas de las citas:** no inventé números de página. Abrí tus ejemplares de Forouzan, Kurose & Ross y Stallings y agregá la página de cada idea parafraseada, como hizo Benjamín (ej. `(Forouzan, 2013, p. ___)`). Darte páginas falsas sería peor que no dártelas.
3. **Fuentes:** usé solo las que ya están en la bibliografía del grupo. Lo marcado `[FALTA fuente Cisco/CCNA]` necesita una referencia nueva (la vas a usar igual en el anexo de VTP de la práctica). Una opción real y citable: la guía oficial de configuración de VTP de Cisco, o un texto de CCNA (Odom).
4. **Límite de 2 páginas por sección.** Lo marcado `[recortable]` es lo primero que se va si te pasás de espacio.
5. **Tablas:** no cuentan contra el límite de 2 diagramas por IA. Usalas libremente; reserven los 2 diagramas para la topología física.

---

## B. CAPA 2 (ENLACE) — Esquema

- **2.2 Introducción a la capa** — función: tramas entre nodos del mismo segmento, direcciones MAC, control de acceso al medio, detección de errores. Se implementa sobre switches Ethernet (802.3). Es donde viven las VLANs y el grueso de la seguridad de acceso a la red cableada.
- **2.2.1 Diseño de VLANs y segmentación** — qué son, por qué segmentar (rendimiento + aislamiento clínico/administrativo/invitados = exigencia de la Ley 8968). Referencia al diseño del grupo (14 VLANs, IDs por piso + transversales, 802.1Q). Tabla por criticidad. **Aclarar:** aquí va la *segmentación*; el *filtrado* entre subredes es Capa 3 (Daniel).
- **2.2.2 Troncales y propagación con VTP** — 802.1Q entre MDF e IDF; VTP para propagar VLANs; el riesgo del número de revisión; mitigación (VTPv3 / transparente / reset de revisión).
- **2.2.3 Alta disponibilidad** — por qué las áreas críticas (UCI, urgencias) necesitan redundancia; enlaces y/o equipos redundantes; RSTP para evitar bucles y converger en <1 s; root bridge en el MDF; EtherChannel/LACP.
- **2.2.4 Seguridad en la capa de enlace** — port-security, DHCP snooping, Dynamic ARP Inspection, anti–VLAN-hopping, BPDU/Root Guard, `[recortable]` 802.1X/NAC. Cierre con Ley 8968.

---

## C. CAPA 2 (ENLACE) — Borrador

### 2.2 Capa de Enlace

La capa de enlace de datos constituye el segundo nivel del modelo OSI y es responsable de la transferencia de tramas entre nodos directamente conectados dentro de un mismo segmento de red, del direccionamiento físico mediante direcciones MAC, del control de acceso al medio y de la detección de errores en el enlace (Forouzan, 2013). En la infraestructura de la clínica, esta capa se implementa sobre conmutadores Ethernet (IEEE 802.3) y es el nivel donde se materializa la segmentación lógica de la red mediante VLANs y donde se concentra la mayor parte de los controles de seguridad de acceso a la red cableada.

#### 2.2.1 Diseño de VLANs y segmentación

Una VLAN (red de área local virtual) permite dividir una misma infraestructura física de conmutación en varios dominios de difusión lógicos e independientes entre sí (Forouzan, 2013). Esta segmentación cumple dos objetivos en el centro médico. En el plano del rendimiento, reduce el tamaño de los dominios de difusión y contiene el tráfico de cada área. En el plano de la seguridad y el cumplimiento, aísla el tráfico clínico del administrativo y del de los pacientes invitados, de modo que un equipo de la red de visitantes no pueda alcanzar los sistemas que contienen información médica. Este aislamiento no es solo una buena práctica de diseño: la custodia de la confidencialidad de los datos de salud es una obligación derivada de la Ley n.º 8968 de Protección de la Persona frente al tratamiento de sus datos personales (Asamblea Legislativa de Costa Rica, 2011).

El diseño propuesto define catorce VLANs por sucursal, identificadas con un esquema que asocia el primer dígito al piso (11–14 para el primer piso, 21–23 para el segundo y 31–32 para el tercero) y reserva el rango 90–94 para las VLANs transversales de servicios e infraestructura. El etiquetado de las tramas entre conmutadores se realiza mediante el estándar IEEE 802.1Q. La agrupación responde al doble criterio de función y criticidad, según se resume a continuación.

**Tabla 2**
*Agrupación de las VLANs de la clínica según su criticidad*

| Criticidad | VLANs representativas | Justificación del tratamiento |
| --- | --- | --- |
| Crítica máxima | UCI (31) | No admite interrupción; requiere redundancia de enlace y prioridad máxima de tráfico. |
| Crítica / infraestructura | Gestión (90), Servidores (91), Dispositivos médicos (94) | Gestión aislada solo para TI; servidores con IP fija; telemetría biomédica aislada. |
| Alta | Voz (92), Urgencias (13), Cuidados intermedios (23) | Tiempo real y alta disponibilidad. |
| Media | Recepción (11), Farmacia (12), Consultorios (14), Internamiento (22), Administración (32) | Acceso controlado al sistema de información hospitalario. |
| Baja | Wifi de pacientes (93) | Aislada; solo con salida a internet, sin acceso a las VLANs clínicas. |

*Nota. Elaboración propia a partir del plan de direccionamiento del proyecto.*

Conviene precisar el alcance de esta capa: la separación de los dispositivos en VLANs distintas proporciona el *aislamiento lógico*, pero el *filtrado* del tráfico que intenta pasar de una subred a otra —por ejemplo, restringir qué VLANs pueden alcanzar los servidores clínicos— se resuelve mediante listas de control de acceso en la capa de red (véase la sección 2.3). Ambas capas se complementan: la capa de enlace separa, la capa de red filtra.

#### 2.2.2 Enlaces troncales y propagación de VLANs con VTP

Para que varias VLANs viajen por un mismo enlace entre el conmutador principal (MDF) y los conmutadores de piso (IDF) se emplean enlaces troncales con etiquetado 802.1Q. Con el fin de evitar la configuración manual de las catorce VLANs en cada conmutador, el diseño adopta el Protocolo de Enlace Troncal de VLAN (VTP), que propaga automáticamente la base de datos de VLANs a todos los conmutadores de un mismo dominio (en este caso, el dominio "DATACHIPS") `[FALTA fuente Cisco/CCNA]`.

Esta comodidad conlleva un riesgo que, en un entorno hospitalario, debe gestionarse de forma explícita. VTP sincroniza la información tomando como válida la del conmutador con el número de revisión de configuración más alto; en consecuencia, un conmutador que se incorpore a la red con una revisión superior y una base de datos distinta o vacía puede sobrescribir y borrar las VLANs de todo el dominio, lo que dejaría sin servicio áreas críticas como la UCI `[FALTA fuente Cisco/CCNA]`. Para mitigar este riesgo se proponen tres medidas: emplear VTP versión 3, que restringe la modificación de VLANs a un único servidor primario designado y protege al resto frente a sobrescrituras accidentales; o bien operar en modo transparente, en el que cada conmutador mantiene su propia base de datos y no se sincroniza; y, como procedimiento obligatorio, reiniciar el número de revisión de cualquier conmutador antes de conectarlo a la red de producción.

#### 2.2.3 Alta disponibilidad

Dado que la red transporta servicios cuya interrupción tiene consecuencias clínicas —el monitoreo de signos vitales de la Unidad de Cuidados Intensivos o las comunicaciones de urgencias—, el diseño de la capa de enlace debe garantizar la continuidad del servicio en las áreas críticas. La disponibilidad se logra mediante redundancia: enlaces redundantes entre cada IDF crítico y el MDF, y, cuando el presupuesto lo permita, conmutadores redundantes en el núcleo.

Ahora bien, la redundancia introduce caminos alternativos que, en una red conmutada, generarían bucles de capa 2 y tormentas de difusión, pues la trama Ethernet no dispone de un mecanismo que limite su tiempo de vida. Para administrar estos caminos redundantes sin bucles se utiliza el Protocolo de Árbol de Expansión Rápido (RSTP, IEEE 802.1w), que mantiene activo un único camino hacia la raíz, bloquea los enlaces sobrantes y los habilita automáticamente —en menos de un segundo— cuando el camino principal falla (Forouzan, 2013). Se recomienda fijar como puente raíz al conmutador del MDF, que es el punto central del tráfico, y agregar enlaces físicos mediante EtherChannel (LACP) para sumar ancho de banda y tolerancia a fallos en un mismo enlace lógico. `[recortable: la frase de EtherChannel se puede omitir si falta espacio]`

#### 2.2.4 Seguridad en la capa de enlace

La protección de este nivel se orienta a controlar qué dispositivos pueden conectarse a la red cableada y a evitar los ataques característicos de la capa 2. Las medidas propuestas son las siguientes.

La seguridad por puertos (*port-security*) limita la cantidad de direcciones MAC admitidas en cada puerto de acceso cableado y define una acción ante una violación, como el bloqueo del puerto. Esta medida es especialmente pertinente en una clínica, donde existen tomas de red físicamente accesibles en salas de espera y pasillos, y evita que se conecten equipos no autorizados.

La inspección DHCP (*DHCP snooping*) impide que un servidor DHCP no autorizado entregue direcciones falsas a los equipos. Como en este diseño el servicio DHCP reside en el enrutador, el enlace troncal que conduce hacia él debe marcarse como de confianza para que las respuestas legítimas no sean descartadas.

La inspección dinámica de ARP (*Dynamic ARP Inspection*) protege frente a la suplantación de ARP, técnica con la que un atacante se interpone en la comunicación para interceptarla; este tipo de ataque corresponde, en esencia, a la captura no autorizada de información en tránsito (Stallings, 2004).

Frente al salto de VLAN (*VLAN hopping*) se deshabilita la negociación automática de enlaces troncales (DTP), se configuran de forma explícita los puertos como de acceso o troncales y se modifica la VLAN nativa por una sin uso. Por último, en los puertos de borde se activan BPDU Guard y Root Guard, que impiden que un conmutador no autorizado se incorpore al árbol de expansión o desplace al puente raíz. `[recortable]` Como medida adicional puede implementarse autenticación por puerto mediante 802.1X (control de acceso a la red), de modo que solo los dispositivos médicos y las estaciones autorizadas obtengan conexión.

En conjunto, estos controles refuerzan la confidencialidad e integridad del acceso a la red exigidas para el tratamiento de datos de salud conforme a la Ley n.º 8968 (Asamblea Legislativa de Costa Rica, 2011).

---

## D. CAPA 7 (APLICACIÓN) — Esquema

- **2.7 Introducción a la capa** — séptimo y último nivel; ofrece servicios de red directamente a las aplicaciones del usuario; define los protocolos por los que el software clínico y administrativo intercambia información. **Frase clave de coordinación:** HL7 y DICOM abarcan varios niveles superiores; esta sección trata su aspecto de *servicios de aplicación*, complementando lo visto en transporte (2.4) y sesión (2.5).
- **2.7.1 Protocolos de aplicación generales** — HTTP/HTTPS, DNS, DHCP, SMTP/IMAP, LDAP, SFTP, SNMP, mapeados a los servidores del diseño (VLAN 91).
- **2.7.2 Protocolos específicos del área de salud** — HL7 v2.x y FHIR; servicios de aplicación de DICOM (C-STORE, C-FIND, C-MOVE) y el PACS.
- **2.7.3 Seguridad en la capa de aplicación** — HTTPS/TLS, autenticación + control de acceso por roles (RBAC), DNSSEC, WAF/validación de entradas, bitácoras de auditoría. Cierre con Ley 8968.

---

## E. CAPA 7 (APLICACIÓN) — Borrador

### 2.7 Capa de Aplicación

La capa de aplicación es el séptimo y más alto nivel del modelo OSI, y es la que provee servicios de red directamente a las aplicaciones del usuario; define los protocolos mediante los cuales el software clínico y administrativo del centro médico intercambia información a través de la red (Kurose & Ross, 2021; Forouzan, 2013). Conviene advertir que ciertos estándares del ámbito de la salud, como HL7 y DICOM, abarcan funciones que se distribuyen entre varios de los niveles superiores del modelo; esta sección se concentra en su comportamiento como servicios de aplicación, en complemento de los aspectos de transporte y de sesión tratados en las secciones 2.4 y 2.5.

#### 2.7.1 Protocolos de aplicación generales

La infraestructura de la clínica se apoya en un conjunto de protocolos de aplicación de uso general, alojados principalmente en la VLAN de servidores. El protocolo HTTP, y su variante segura HTTPS, da soporte al acceso por navegador al sistema de información hospitalario y al expediente electrónico (Kurose & Ross, 2021). El Sistema de Nombres de Dominio (DNS) resuelve los nombres de los servicios internos a sus direcciones; el Protocolo de Configuración Dinámica de Host (DHCP), alojado en el enrutador, asigna el direccionamiento a las estaciones de las distintas VLANs. El correo institucional se sustenta en SMTP para el envío e IMAP para la consulta; el acceso a un directorio centralizado de usuarios se gestiona mediante LDAP, y la transferencia segura de archivos mediante SFTP. La supervisión de los equipos de red se realiza con SNMP.

#### 2.7.2 Protocolos específicos del área de salud

En el entorno clínico operan dos estándares de aplicación propios del sector salud. El estándar HL7 (Health Level Seven) define el formato y la semántica de los mensajes que intercambian los sistemas de información de salud para procesos como la admisión de pacientes, las órdenes médicas y los resultados de laboratorio (Health Level Seven International, s. f.). Su evolución más reciente, FHIR, expone estos recursos clínicos mediante interfaces web de tipo REST sobre HTTP, lo que facilita la interoperabilidad entre sistemas modernos.

El estándar DICOM rige el almacenamiento y el intercambio de imágenes médicas. A nivel de servicios de aplicación, define operaciones como el almacenamiento de estudios (C-STORE), la consulta del archivo (C-FIND) y la recuperación de imágenes (C-MOVE), que sustentan el flujo de trabajo del sistema de archivado y comunicación de imágenes (PACS) entre las estaciones de diagnóstico y el servidor de imágenes (National Electrical Manufacturers Association [NEMA], s. f.). Estos servicios se apoyan en los mecanismos de transporte y de sesión descritos previamente, de modo que la presente sección describe únicamente su dimensión de aplicación.

#### 2.7.3 Seguridad en la capa de aplicación

La seguridad en este nivel protege directamente los servicios con los que interactúa el personal y, por tanto, los datos de los pacientes. La primera medida es el uso obligatorio de HTTPS, que cifra mediante TLS todo acceso web a los sistemas clínicos (Kurose & Ross, 2021). En segundo lugar, el acceso a las aplicaciones debe regirse por autenticación robusta y control de acceso basado en roles (RBAC), de manera que cada perfil profesional acceda únicamente a la información que su función requiere; esta restricción es una aplicación directa del principio de confidencialidad exigido por la Ley n.º 8968 (Asamblea Legislativa de Costa Rica, 2011). A ello se suman la protección de la resolución de nombres mediante DNSSEC, frente a la suplantación de DNS; el uso de un cortafuegos de aplicaciones web (WAF) y la validación de entradas, frente a ataques de inyección; y el registro en bitácoras de auditoría de los accesos a los sistemas clínicos, que documenta qué usuario consultó qué información y cuándo, tanto para la trazabilidad interna como para el cumplimiento de las obligaciones de protección de datos personales.

---

## F. Notas para defenderlo en el oral

**Capa 2**
- *¿Por qué RSTP y no STP clásico?* Porque STP tarda 30–50 s en converger y RSTP menos de 1 s; en la UCI esos segundos son monitoreo perdido.
- *¿Dónde ponés el root bridge y por qué?* En el MDF, bajándole la prioridad a mano, porque es el centro del tráfico; con Root Guard evito que otro switch lo desplace.
- *¿Por qué VTP es un riesgo y cómo lo controlás?* Porque el switch con mayor número de revisión impone su base de VLANs y puede borrarlas en todo el dominio; lo controlo con VTPv3 (un solo servidor primario) o modo transparente, y reseteando la revisión de cada switch nuevo.
- *¿Las ACL entre VLANs son tuyas?* No: eso es capa 3. En capa 2 hago la segmentación; el filtrado lo hace la capa de red.

**Capa 7**
- *¿No repetís HL7/DICOM con tus compañeros?* No: transporte vio puertos y confiabilidad, sesión vio la asociación/MLLP; yo describo los servicios de aplicación (mensajería HL7/FHIR, operaciones C-STORE/C-FIND/C-MOVE de DICOM).
- *¿Cómo aterriza la Ley 8968 en capa 7?* En el control de acceso por roles y en las bitácoras de auditoría de acceso al expediente.

---

## G. Pendientes que tenés que cerrar con el grupo

1. **Topología redundante (lo más urgente):** ¿se mete doble uplink + RSTP al menos en pisos críticos (3 y urgencias), o se baja el tono de las promesas de "no puede caer"? Tu sección 2.2.3 depende de esta decisión.
2. **Daniel (Capa 3):** confirmar que las ACL entre VLANs las documenta él, no vos.
3. **Daniel (Capa 6) y Benjamín (Capas 4–5):** repartir HL7/DICOM para que presentación/aplicación/sesión no se contradigan.
4. **Fuente Cisco/CCNA** para VTP (sirve también para el anexo de la práctica).
5. **Números de página** en todas las citas, de tus ejemplares.
