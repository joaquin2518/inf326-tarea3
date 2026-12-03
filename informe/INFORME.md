# Tarea 3 — INF326 Arquitectura de Software

## Evaluación de la arquitectura del sistema de alerta temprana de sismos

**Integrantes:** Joaquín Navarro (202173125-3) · Vicente Vizcarra (202173036-2) · Nombre C (rol)

**Fecha:** 6 de diciembre de 2026

<div style="page-break-after: always;"></div>

## 1. Introducción y alcance

Este informe evalúa la arquitectura actualmente implementada del sistema de alerta temprana de sismos (*early warning system*) presentada en la Figura 1. En ella, un componente publisher (Notificador de Sismos) publica la ocurrencia de un sismo a través de un Messaging System, y cinco subscribers ubicados en Arica, Coquimbo, Valparaíso, Concepción y Punta Arenas reciben la notificación. Cada subscriber que se encuentra a menos de 500 km del sismo solicita la información detallada al servicio HTTP Datos Sismos.

![Figura 1: Arquitectura actualmente implementada](img/despliegue-actual.png)

*Figura 1: Arquitectura actualmente implementada (diagrama de despliegue del enunciado).*

La evaluación sigue un enfoque inspirado en ATAM, en cinco pasos:

1. Derivar requisitos de calidad a partir de los concerns de los stakeholders (sección 2).
2. Levantar las decisiones arquitectónicas actuales como ADRs (sección 3).
3. Clasificar cada decisión como adecuada o riesgosa respecto de esos requisitos (sección 4).
4. Identificar puntos de sensibilidad y de trade-off (sección 5).
5. Proponer decisiones mejoradas (sección 6).

**Alcance y supuestos.** La evaluación se limita a lo representado en el diagrama de despliegue de la Figura 1 y a lo descrito en el enunciado. No se asumen componentes, réplicas ni mecanismos (por ejemplo, seguridad, monitoreo o persistencia de mensajes) que no aparezcan en él. Cuando un mecanismo no está representado, se indica que no es posible afirmar que exista.

## 2. Concerns y requisitos de calidad

Los stakeholders declaran cuatro concerns, además de que el sistema es *safety-critical*. La Tabla 1 los traduce a atributos de calidad y a requisitos que se usan como criterio en el resto del informe.

| ID | Concern del enunciado | Atributo de calidad | Requisito derivado |
| --- | --- | --- | --- |
| RQ-1 | El sistema es safety-critical y de alerta temprana | Safety / confiabilidad | Ningún sismo de interés para una región puede dejar de notificarse; no deben emitirse alertas falsas; la notificación debe llegar en el menor tiempo posible; ante una falla, el sistema debe quedar en un estado seguro. |
| RQ-2 | Uptime steady-state de 99,9997 % | Disponibilidad | El sistema no puede estar caído más de ~3–4 horas por cada millón de horas de funcionamiento (≈ 1,6 minutos al año), sin contar mantenimiento. |
| RQ-3 | Alta escalabilidad | Escalabilidad | Debe ser posible agregar nuevos subscribers (regiones) y soportar más eventos sin rediseñar la arquitectura ni degradar el servicio. |
| RQ-4 | Tolerancia a fallos | Tolerancia a fallos | El sistema debe seguir notificando aunque falle un componente o un nodo físico. |
| RQ-5 | Resistencia a ataques de personas externas e internas | Seguridad | Solo el publisher legítimo puede publicar sismos (integridad); los servicios deben resistir denegación de servicio; el acceso debe estar autenticado y autorizado, también para personas internas, y las acciones deben ser trazables. |

*Tabla 1: Concerns de los stakeholders y requisitos de calidad derivados.*

**Sobre la meta de disponibilidad (RQ-2).** Un uptime de 99,9997 % implica una indisponibilidad de 1 − 0,999997 = 0,000003. Por cada millón de horas de funcionamiento esto equivale a 3 horas (el enunciado indica "aproximadamente 4 horas"), y en un año de 8.760 horas equivale a unos 1,6 minutos. Es una meta más exigente que "cinco nueves" (99,999 %, ≈ 5,3 minutos al año), por lo que en la práctica exige que no existan puntos únicos de falla y que la recuperación ante fallas sea automática.

## 3. Decisiones actuales (ADRs)

A partir de la Figura 1 y del enunciado se levantaron las siguientes decisiones arquitectónicas. Las secciones 4, 5 y 6 se refieren a ellas por su número.

| ADR | Decisión actual |
| --- | --- |
| ADR-01 | Estilo publish/subscribe con un Messaging System intermedio |
| ADR-02 | Evento con información mínima y detalle consultado por HTTP |
| ADR-03 | Cada subscriber recibe todos los eventos y filtra por distancia |
| ADR-04 | Una sola instancia del Messaging System |
| ADR-05 | Una sola instancia del publisher |
| ADR-06 | Un solo endpoint HTTP Datos Sismos para todos los subscribers |
| ADR-07 | Componentes centrales desplegados en un único lugar físico (Warning Center) |
| ADR-08 | Un subscriber de una sola instancia por nodo regional |
| ADR-09 | Ubicaciones fijas y radio de interés fijo de 500 km |
| ADR-10 | Mecanismos de seguridad no representados |
| ADR-11 | Mecanismos de monitoreo y detección de fallas no representados |

*Tabla 2: Resumen de las decisiones actuales.*

### ADR-01: Estilo publish/subscribe con un Messaging System intermedio

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Un sismo debe notificarse a varias regiones a la vez, y quien detecta el sismo no debería depender de cuántas ni cuáles regiones existen.
- **Decisión:** El Notificador de Sismos (publisher) publica el evento en un Messaging System, que lo entrega a los cinco subscribers regionales. El publisher no se comunica directamente con los subscribers.
- **Evidencia en la Figura 1:** Componente `<<publisher>>` Notificador Sismos conectado al Messaging System, y cinco componentes `<<subscriber>>`.
- **Consecuencias:** (+) Desacopla al publisher de los subscribers: agregar o quitar una región no requiere modificar el publisher; la entrega a muchos destinatarios la resuelve el Messaging System. (−) Toda la notificación depende del Messaging System, que pasa a ser un componente crítico.
- **Atributos afectados:** escalabilidad, disponibilidad, tolerancia a fallos.

### ADR-02: Evento con información mínima y detalle consultado por HTTP

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Los subscribers necesitan saber que ocurrió un sismo y, si les interesa, conocer su información detallada.
- **Decisión:** El evento se publica con mínima información. Según el enunciado, con esa notificación cada subscriber determina si el sismo es de su interés y, en ese caso, solicita la información detallada al servicio HTTP Datos Sismos.
- **Evidencia en la Figura 1:** Relaciones `<<use>>` desde los subscribers hacia el componente `<<http_endpoint>>` Datos Sismos; puntos 2, 3 y 6 del enunciado.
- **Consecuencias:** (+) Mensajes livianos, lo que reduce la carga del Messaging System; la información detallada se mantiene en un solo lugar. (−) Cada subscriber interesado necesita una segunda comunicación (una petición HTTP) para obtener el detalle, lo que agrega tiempo y una dependencia adicional entre la notificación y la alerta completa.
- **Atributos afectados:** safety (tiempo de respuesta), disponibilidad, escalabilidad, seguridad.

### ADR-03: Cada subscriber recibe todos los eventos y filtra por distancia

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Un sismo solo es de interés para las regiones a menos de 500 km.
- **Decisión:** Todos los subscribers son notificados de todos los sismos y cada uno decide localmente si el evento es de su interés (filtrado en el consumidor).
- **Evidencia en la Figura 1:** El Messaging System entrega a los cinco subscribers; puntos 3 y 4 del enunciado.
- **Consecuencias:** (+) El publisher y el Messaging System no necesitan conocer la ubicación de los subscribers; cada región es autónoma en su decisión. (−) El número de notificaciones por sismo crece con el número de subscribers, incluso si a la mayoría no les interesa el evento.
- **Atributos afectados:** escalabilidad, modificabilidad.

### ADR-04: Una sola instancia del Messaging System

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** El estilo publish/subscribe (ADR-01) requiere un intermediario que distribuya los eventos.
- **Decisión:** Existe un único Messaging System, desplegado en el Warning Center.
- **Evidencia en la Figura 1:** Un solo componente Messaging System; el diagrama no representa réplicas ni un clúster.
- **Consecuencias:** (+) Despliegue y operación simples. (−) Es un punto único de falla: si el Messaging System no está disponible, ninguna región recibe la notificación del sismo. Su capacidad también limita cuántos eventos y subscribers se pueden atender.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety, escalabilidad, seguridad.

### ADR-05: Una sola instancia del publisher

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Algún componente debe publicar la ocurrencia de cada sismo.
- **Decisión:** Un único componente Notificador de Sismos publica todos los eventos.
- **Evidencia en la Figura 1:** Un solo componente `<<publisher>>` Notificador Sismos; no se representan réplicas.
- **Consecuencias:** (+) Un solo origen de eventos, lo que evita publicaciones duplicadas. (−) Es un punto único de falla en el origen de todas las alertas.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety.

### ADR-06: Un solo endpoint HTTP Datos Sismos para todos los subscribers

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Los subscribers interesados necesitan la información detallada del sismo (ADR-02).
- **Decisión:** Un único servicio HTTP, Datos Sismos, atiende mediante petición-respuesta a todos los subscribers que solicitan detalle.
- **Evidencia en la Figura 1:** Un solo componente `<<http_endpoint>>` Datos Sismos, con relaciones `<<use>>` desde los cinco subscribers.
- **Consecuencias:** (+) Fuente única de la información detallada; interfaz simple. (−) Es un punto único de falla y un posible cuello de botella, porque tras un mismo sismo varios subscribers pueden consultarlo al mismo tiempo; además queda expuesto a peticiones de cualquier cliente que pueda alcanzarlo.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, escalabilidad, seguridad, safety.

### ADR-07: Componentes centrales desplegados en un único lugar físico (Warning Center)

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** El publisher, el Messaging System y Datos Sismos deben desplegarse en algún lugar.
- **Decisión:** Los tres componentes centrales están desplegados en un mismo lugar físico, el Warning Center.
- **Evidencia en la Figura 1:** El diagrama muestra el nodo Warning Center en dos cajas (una con el publisher y el Messaging System, otra con Datos Sismos), pero el punto 1 del enunciado indica que los tres componentes están en el mismo lugar. No se representa un segundo sitio.
- **Consecuencias:** (+) Comunicación local entre componentes centrales y administración concentrada. (−) Una falla del sitio completo (energía, red o el propio sismo afectando al Warning Center) deja fuera de servicio a los tres componentes a la vez (falla de modo común).
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety, seguridad.

### ADR-08: Un subscriber de una sola instancia por nodo regional

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Cada región debe recibir y procesar las notificaciones que le correspondan.
- **Decisión:** Cada una de las cinco regiones tiene su propio nodo físico con un único componente subscriber.
- **Evidencia en la Figura 1:** Cinco nodos regionales (Arica, Coquimbo, Valparaíso, Concepción, Punta Arenas), cada uno con un solo `<<subscriber>>`.
- **Consecuencias:** (+) Las regiones están aisladas entre sí: la falla de un nodo regional no afecta a las demás. (−) Dentro de cada región, el subscriber es un punto único de falla: si cae, esa región no recibe alertas.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, escalabilidad.

### ADR-09: Ubicaciones fijas y radio de interés fijo de 500 km

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Cada subscriber necesita un criterio para decidir si un sismo le interesa.
- **Decisión:** Cada subscriber tiene coordenadas fijas y considera de interés un sismo solo si está a menos de 500 km.
- **Evidencia en la Figura 1:** Puntos 4 y 5 del enunciado (coordenadas de las cinco ciudades y umbral de 500 km).
- **Consecuencias:** (+) Regla simple, determinista y fácil de verificar. (−) Un mismo sismo puede ser de interés para varias regiones cercanas a la vez, lo que genera consultas simultáneas a Datos Sismos; el radio no depende de las características del sismo.
- **Atributos afectados:** safety, escalabilidad, desempeño.

### ADR-10: Mecanismos de seguridad no representados

- **Estado:** Decisión no documentada (implícita en el diagrama).
- **Contexto:** Los stakeholders se preocupan por ataques de personas externas e internas (RQ-5).
- **Decisión:** El diagrama no representa mecanismos de autenticación, autorización, cifrado, firma de eventos ni componentes como gateways o firewalls. Por lo tanto, no es posible afirmar que existan.
- **Evidencia en la Figura 1:** Ausencia de estos elementos en el diagrama de despliegue.
- **Consecuencias:** (+) Ninguna atribuible a la arquitectura evaluada. (−) No hay evidencia de que solo el publisher legítimo pueda publicar sismos, de que los eventos no puedan alterarse ni de que Datos Sismos esté protegido frente a denegación de servicio.
- **Atributos afectados:** seguridad, safety, disponibilidad.

### ADR-11: Mecanismos de monitoreo y detección de fallas no representados

- **Estado:** Decisión no documentada (implícita en el diagrama).
- **Contexto:** Para cumplir RQ-2 y RQ-4, las fallas deben detectarse y corregirse rápidamente.
- **Decisión:** El diagrama no representa health checks, heartbeats ni componentes de monitoreo. Por lo tanto, no es posible afirmar que existan.
- **Evidencia en la Figura 1:** Ausencia de estos elementos en el diagrama de despliegue.
- **Consecuencias:** (+) Ninguna atribuible a la arquitectura evaluada. (−) No hay evidencia de que una falla del publisher, del Messaging System o de un subscriber se detecte antes de que ocurra un sismo que no se notifique.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety.

<div style="page-break-after: always;"></div>

## 4. Decisiones adecuadas y riesgosas

Para evaluar el impacto de las decisiones levantadas en la sección 3 sobre los requisitos de calidad de la Tabla 1, la Tabla 3 presenta la matriz de evaluación. En cada celda se indica si la decisión apoya el requisito (`+`), lo pone en riesgo (`-`) o no influye directamente en él (`o`).

| ADR | Decisión | Safety (RQ-1) | Disponibilidad (RQ-2) | Escalabilidad (RQ-3) | Tolerancia a fallos (RQ-4) | Seguridad (RQ-5) | Clasificación |
| --- | --- | :---: | :---: | :---: | :---: | :---: | --- |
| ADR-01 | Estilo publish/subscribe | o | o | + | + | o | Adecuada |
| ADR-02 | Evento mínimo + detalle por HTTP | - | - | + | - | + | Mixta |
| ADR-03 | Filtrado por distancia en subscriber | o | o | - | + | o | Mixta |
| ADR-04 | Instancia única de Messaging System | - | - | - | - | - | Riesgo |
| ADR-05 | Instancia única del publisher | - | - | o | - | o | Riesgo |
| ADR-06 | Endpoint HTTP único (Datos Sismos) | - | - | - | - | - | Riesgo |
| ADR-07 | Despliegue único en Warning Center | - | - | o | - | - | Riesgo |
| ADR-08 | Un subscriber único por región | - | - | + | - | o | Mixta |
| ADR-09 | Ubicaciones y radio fijo de 500 km | + | o | - | o | o | Adecuada (con matiz) |
| ADR-10 | Seguridad no representada | - | - | o | o | - | Riesgo |
| ADR-11 | Monitoreo no representado | - | - | o | - | o | Riesgo |

*Tabla 3: Matriz de impacto de las decisiones actuales sobre los requisitos de calidad.*

A continuación se detalla la clasificación y justificación de cada decisión:

- **ADR-01 — Estilo publish/subscribe con Messaging System intermedio (Adecuada):** Desacopla al Notificador de Sismos de los subscribers regionales, permitiendo incorporar nuevas regiones sin modificar el publisher (apoya **RQ-3**) y aislando la comunicación entre emisor y receptores (apoya **RQ-4**). Sin embargo, su beneficio real en operación queda condicionado a que el intermediario no sea un punto único de falla, problema que se origina en ADR-04.
- **ADR-02 — Evento con información mínima y detalle por HTTP (Mixta):** Enviar notificaciones livianas reduce el ancho de banda y la carga sobre el Messaging System (apoya **RQ-3**) y acota los datos expuestos en el bus de eventos (apoya **RQ-5**). Como contraparte, obliga a realizar una petición HTTP síncrona adicional antes de completar la alerta, sumando latencia en un sistema de alerta temprana (**RQ-1**) e introduciendo una dependencia directa con la disponibilidad de Datos Sismos (**RQ-2** y **RQ-4**).
- **ADR-03 — Filtrado por distancia en cada subscriber (Mixta):** Mantiene al publisher y al Messaging System agnósticos a la geografía, otorgando autonomía a cada región frente a cambios locales (apoya **RQ-4**). No obstante, con un mayor número de regiones todos los subscribers reciben todos los eventos aunque no les correspondan, haciendo que el tráfico de red y el procesamiento crezcan linealmente con la cantidad de suscriptores (compromete **RQ-3**).
- **ADR-04 — Una sola instancia del Messaging System (Riesgo):** El diagrama no representa réplicas ni clúster para el intermediario, por lo que constituye un punto único de falla crítico. Si el Messaging System cae o se satura, ninguna región recibe notificaciones de sismos, violando directamente la entrega garantizada (**RQ-1**), la meta de 99,9997 % (**RQ-2**) y la continuidad ante fallas (**RQ-4**); además concentra el impacto de un eventual ataque de denegación de servicio (**RQ-5**) y limita el crecimiento (**RQ-3**).
- **ADR-05 — Una sola instancia del publisher (Riesgo):** Al existir un único componente Notificador de Sismos sin redundancia representada, cualquier falla de software, hardware o red en este componente detiene la emisión de alertas desde el origen. Esto impide cumplir con la tolerancia a fallos (**RQ-4**), compromete la disponibilidad objetivo (**RQ-2**) y genera un escenario inseguro donde un sismo real nunca es notificado (**RQ-1**).
- **ADR-06 — Un solo endpoint HTTP Datos Sismos (Riesgo):** Concentrar todas las consultas de detalle en una única instancia crea tanto un punto único de falla (**RQ-2** y **RQ-4**) como un cuello de botella cuando múltiples regiones consultan simultáneamente tras un mismo sismo (**RQ-3**). Si el endpoint no responde a tiempo o sufre un ataque de denegación de servicio (**RQ-5**), los subscribers interesados quedan sin el detalle necesario para emitir la alerta oportuna (**RQ-1**).
- **ADR-07 — Componentes centrales en un único lugar físico (Riesgo):** Desplegar el publisher, el Messaging System y Datos Sismos en el mismo Warning Center introduce una falla de modo común severa. Un corte de energía, pérdida de conectividad o el propio sismo afectando esa ubicación física dejaría fuera de servicio a los tres componentes centrales simultáneamente, invalidando **RQ-1**, **RQ-2** y **RQ-4**, además de exponer el núcleo completo del sistema ante un incidente físico o interno en un solo sitio (**RQ-5**).
- **ADR-08 — Un subscriber de una sola instancia por nodo regional (Mixta):** Distribuir los subscribers en cinco nodos regionales independientes aísla las fallas entre zonas —la caída de una región no impide alertar a las demás— y facilita desplegar nuevas regiones (apoya **RQ-3**). Sin embargo, al no representarse réplicas dentro de cada nodo regional, la caída de un subscriber deja completamente desprotegida a su región, afectando **RQ-1**, **RQ-2** y **RQ-4**.
- **ADR-09 — Ubicaciones fijas y radio de interés fijo de 500 km (Adecuada con matiz):** Establecer una regla determinista y simple facilita verificar qué regiones deben recibir alerta sin ambigüedad lógica (apoya **RQ-1**). El matiz reside en que, dada la cercanía geográfica de algunas ciudades chilenas, un único sismo puede activar varios subscribers dentro del mismo radio, provocando ráfagas concurrentes contra Datos Sismos que tensionan **RQ-3** (analizado en detalle en SP4).
- **ADR-10 — Mecanismos de seguridad no representados (Riesgo):** El diagrama no representa autenticación, autorización, cifrado, firma de mensajes ni firewalls o gateways, por lo que no es posible afirmar que existan. Sin estos controles, un atacante externo o interno podría suplantar al publisher para inyectar un sismo falso —generando pánico masivo y violando **RQ-1** y **RQ-5**— o saturar los servicios centrales mediante denegación de servicio, degradando **RQ-2**.
- **ADR-11 — Mecanismos de monitoreo y detección de fallas no representados (Riesgo):** El diagrama no representa *health checks*, *heartbeats* ni sistemas de monitoreo, por lo que no se puede afirmar que existan. En un sistema de eventos infrecuentes como sismos, una falla silenciosa en el publisher, el Messaging System o un subscriber podría pasar inadvertida durante horas o días hasta el momento de una emergencia real, haciendo inviable cumplir **RQ-1**, **RQ-2** y **RQ-4**.

**Argumento numérico ilustrativo sobre disponibilidad (RQ-2).** Para dimensionar por qué la arquitectura actual no puede alcanzar un uptime de 99,9997 %, considérese un ejemplo con valores meramente ilustrativos (no provenientes del enunciado). En el flujo actual, el publisher (ADR-05), el Messaging System (ADR-04) y Datos Sismos (ADR-06) operan en serie: los tres deben estar disponibles para completar una alerta detallada. Si cada componente tuviera una disponibilidad individual de 99,99 %, la disponibilidad combinada en serie sería:

- **En serie (sin redundancia):** `A_serie = 0,9999³ ≈ 0,9997 (99,97 %)`

Ese valor equivale a más de 2,6 horas de caída al año, muy lejos del máximo de ≈ 1,6 minutos anuales exigido por RQ-2. En contraste, si se introducen dos réplicas independientes en paralelo con una disponibilidad individual incluso menor (99,9 % cada una), la disponibilidad conjunta del componente sube a:

- **En paralelo (2 réplicas independientes de 99,9 %):** `A_paralelo = 1 − (1 − 0,999)² = 1 − 0,001² = 0,999999 (99,9999 %)`

Este cálculo muestra que, sin redundancia ni eliminación de puntos únicos de falla y fallas de modo común, la meta de RQ-2 resulta inalcanzable independientemente de cuán estable sea cada nodo por separado.

## 5. Puntos de sensibilidad y trade-off

Siguiendo la terminología de ATAM, un **punto de sensibilidad** (*sensitivity point*) es una propiedad de uno o más componentes o relaciones cuya variación resulta crítica para alcanzar la respuesta esperada de un atributo de calidad. Un **punto de trade-off** (*trade-off point*) es un punto de sensibilidad que afecta a dos o más atributos de calidad en sentidos opuestos, de modo que mejorar uno degrada necesariamente al otro.

La Tabla 4 resume los puntos de sensibilidad identificados en la arquitectura actual y señala explícitamente cuáles corresponden a puntos de trade-off.

| ID | Propiedad | ADR relacionado | Atributo(s) afectado(s) | Por qué es sensible | ¿Es trade-off? |
| --- | --- | --- | --- | --- | --- |
| SP1 | Número de instancias del Messaging System | ADR-04 | Disponibilidad (RQ-2), Tolerancia a fallos (RQ-4), Safety (RQ-1) | Pasar de 1 instancia a un clúster replicado determina si una falla del broker detiene todas las notificaciones del país o si el servicio continúa operando. | No |
| SP2 | Cantidad de información incluida en el evento | ADR-02 | Safety / latencia (RQ-1), Disponibilidad (RQ-2), Escalabilidad (RQ-3), Seguridad (RQ-5) | Incluir más datos en el evento reduce la latencia y elimina la dependencia síncrona con Datos Sismos, pero aumenta el tamaño de cada mensaje en el broker y expone más información en el canal de mensajería. | **Sí** (latencia y disponibilidad vs. tamaño de mensajes y exposición de datos) |
| SP3 | Capacidad, concurrencia y timeouts de Datos Sismos | ADR-06 | Disponibilidad (RQ-2), Safety / latencia (RQ-1), Escalabilidad (RQ-3), Seguridad (RQ-5) | Define cuántas solicitudes simultáneas soporta el servicio sin degradarse ni quedar bloqueado ante ráfagas tras un sismo o ante ataques de denegación de servicio. | No |
| SP4 | Radio de interés de 500 km frente a la distancia entre subscribers | ADR-09 | Escalabilidad (RQ-3), Safety / latencia (RQ-1) | Determina cuántos subscribers consultan Datos Sismos a la vez. Según distancias Haversine entre ciudades, Coquimbo–Valparaíso distan 344 km y Valparaíso–Concepción 441 km (mientras Coquimbo–Concepción 781 km, Arica–Coquimbo 1.281 km y Concepción–Punta Arenas 1.824 km), por lo que un sismo en la zona central puede activar 3 subscribers simultáneamente. | No |
| SP5 | Ubicación física única del núcleo central | ADR-07 | Disponibilidad (RQ-2), Tolerancia a fallos (RQ-4), Seguridad (RQ-5) | Concentrar publisher, broker y Datos Sismos en un solo Warning Center expone todo el sistema a una falla de modo común (energía, red o sismo local), aunque simplifica el control de un único perímetro físico. | **Sí** (disponibilidad geográfica vs. simplicidad de un perímetro físico único) |
| SP6 | Ubicación del filtrado geográfico (subscriber vs. broker) | ADR-03 | Escalabilidad (RQ-3), Modificabilidad / desacoplamiento | Filtrar en cada subscriber mantiene el broker simple y desacoplado de las coordenadas regionales, pero multiplica el tráfico al crecer el número de regiones; filtrar en el broker mejora la escalabilidad a costa de acoplarlo a la geografía. | **Sí** (desacoplamiento vs. escalabilidad del tráfico) |
| SP7 | Garantías de entrega del Messaging System (persistencia y confirmaciones) | ADR-01, ADR-04 | Safety (RQ-1), Tolerancia a fallos (RQ-4), Desempeño | El diagrama no define si los mensajes se persisten ni si existen confirmaciones de entrega (*acks*). Sin garantías *at-least-once*, un reinicio o microcorte puede provocar la pérdida silenciosa de una alerta sísmica. | No |
| SP8 | Número de instancias de subscriber por nodo regional | ADR-08 | Disponibilidad (RQ-2), Tolerancia a fallos (RQ-4), Safety (RQ-1) | Con una única instancia por región, una falla local deja sin cobertura a toda esa zona; replicar el subscriber eleva la disponibilidad regional a costa de gestionar duplicados o coordinación activo-pasivo. | No |
| SP9 | Existencia y frecuencia de detección de fallas (*health checks* / *heartbeats*) | ADR-11 | Disponibilidad (RQ-2), Tolerancia a fallos (RQ-4), Safety (RQ-1) | El tiempo que transcurre entre una falla y su detección define directamente el tiempo de recuperación (MTTR) y evita que el sistema opere "caído en silencio" hasta el próximo sismo. | No |

*Tabla 4: Puntos de sensibilidad y de trade-off de la arquitectura actual.*

## 6. Decisiones propuestas

<!-- Persona C -->

## 7. Conclusiones

<!-- Persona C -->