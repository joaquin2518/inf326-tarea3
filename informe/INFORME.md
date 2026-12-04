# Tarea 3 — INF326 Arquitectura de Software

## Evaluación de la arquitectura del sistema de alerta temprana de sismos

**Integrantes:** Joaquín Navarro Mitchell (202173125-3) · Vicente Vizcarra Rubio (202173036-2) · Felipe Zagal Rojas (202121082-2)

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

El enunciado identifica cinco concerns. La escalabilidad y la tolerancia a fallos aparecen en un mismo punto. La Tabla 1 los traduce a atributos de calidad y a requisitos que se usan como criterio en el resto del informe.

| ID | Concern del enunciado | Atributo de calidad | Requisito derivado |
| --- | --- | --- | --- |
| RQ-1 | El sistema es safety-critical y de alerta temprana | Safety / confiabilidad | Ningún sismo de interés para una región puede dejar de notificarse; no deben emitirse alertas falsas; la notificación debe llegar en el menor tiempo posible; ante una falla, el sistema debe quedar en un estado seguro. |
| RQ-2 | Uptime steady-state de 99,9997 % | Disponibilidad | El 99,9997 % equivale a 3 h de indisponibilidad por cada millón de horas (≈ 1,6 min al año), sin contar mantenimiento. El enunciado lo aproxima a 4 h. |
| RQ-3 | Alta escalabilidad | Escalabilidad | Debe ser posible agregar nuevos subscribers (regiones) y soportar más eventos sin rediseñar la arquitectura ni degradar el servicio. |
| RQ-4 | Tolerancia a fallos | Tolerancia a fallos | El sistema debe seguir notificando aunque falle un componente o un nodo físico. |
| RQ-5 | Resistencia a ataques de personas externas e internas | Seguridad | Solo el publisher legítimo puede publicar sismos (integridad); los servicios deben resistir denegación de servicio; el acceso debe estar autenticado y autorizado, también para personas internas, y las acciones deben ser trazables. |

*Tabla 1: Concerns de los stakeholders y requisitos de calidad derivados.*

**Sobre la meta de disponibilidad (RQ-2).** Un uptime de 99,9997 % implica una indisponibilidad de 1 − 0,999997 = 0,000003. Por cada millón de horas de funcionamiento esto equivale a 3 horas (el enunciado indica "aproximadamente 4 horas"), y en un año de 8.760 horas equivale a unos 1,6 minutos. Es una meta más exigente que "cinco nueves" (99,999 %, ≈ 5,3 minutos al año). Conviene eliminar puntos únicos de falla en el recorrido de alerta y medir la recuperación.

## 3. Decisiones actuales (ADRs)

A partir de la Figura 1 y del enunciado se levantaron las siguientes decisiones arquitectónicas. Las secciones 4, 5 y 6 se refieren a ellas por su número. Un componente dibujado una vez indica una dependencia en esta vista. La figura no permite contar procesos ni confirmar redundancia interna.

| ADR | Decisión actual |
| --- | --- |
| ADR-01 | Estilo publish/subscribe con un Messaging System intermedio |
| ADR-02 | Evento con información mínima y detalle consultado por HTTP |
| ADR-03 | Cada subscriber recibe todos los eventos y filtra por distancia |
| ADR-04 | Un componente de mensajería representado |
| ADR-05 | Un publicador representado |
| ADR-06 | Un solo endpoint HTTP Datos Sismos para todos los subscribers |
| ADR-07 | Componentes centrales desplegados en un único lugar físico (Warning Center) |
| ADR-08 | Un suscriptor representado por nodo regional |
| ADR-09 | Ubicaciones fijas y radio de interés fijo de 500 km |
| ADR-10 | Mecanismos de seguridad no representados |
| ADR-11 | Mecanismos de monitoreo y detección de fallas no representados |

*Tabla 2: Resumen de las decisiones actuales.*

### ADR-01: Estilo publish/subscribe con un Messaging System intermedio

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Un sismo debe notificarse a varias regiones a la vez, y quien publica el evento no debería depender de cuántas ni cuáles regiones existen.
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

### ADR-04: Un componente de mensajería representado

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** El estilo publish/subscribe (ADR-01) requiere un intermediario que distribuya los eventos.
- **Decisión:** El Warning Center concentra el componente de mensajería al que se conectan las cinco regiones. La vista no muestra un camino alternativo.
- **Evidencia en la Figura 1:** Un solo componente Messaging System; el diagrama no representa réplicas ni un clúster.
- **Consecuencias:** (+) Despliegue y operación simples. (−) Es un punto único de falla: si el Messaging System no está disponible, la vista no muestra otra ruta hacia las regiones. Su capacidad también limita cuántos eventos y subscribers se pueden atender.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety, escalabilidad, seguridad.

### ADR-05: Un publicador representado

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Algún componente debe publicar la ocurrencia de cada sismo.
- **Decisión:** El Notificador de Sismos es el único origen de publicación que aparece en la vista.
- **Evidencia en la Figura 1:** Un solo componente `<<publisher>>` Notificador Sismos; no se representan réplicas.
- **Consecuencias:** (+) Un origen de publicación simplifica la coordinación. La vista no permite inferir cómo se manejan duplicados. (−) Es un punto único de falla en el origen de todas las alertas.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety.

### ADR-06: Un solo endpoint HTTP Datos Sismos para todos los subscribers

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Los subscribers interesados necesitan la información detallada del sismo (ADR-02).
- **Decisión:** Un único servicio HTTP, Datos Sismos, atiende mediante petición-respuesta a todos los subscribers que solicitan detalle.
- **Evidencia en la Figura 1:** Un solo componente `<<http_endpoint>>` Datos Sismos, con relaciones `<<use>>` desde los cinco subscribers.
- **Consecuencias:** (+) Fuente única de la información detallada; interfaz simple. (−) Es un punto único de falla y un posible cuello de botella, porque tras un mismo sismo varios subscribers pueden consultarlo al mismo tiempo. Su protección frente a solicitudes indebidas no se puede evaluar con el diagrama.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, escalabilidad, seguridad, safety.

### ADR-07: Componentes centrales desplegados en un único lugar físico (Warning Center)

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** El publisher, el Messaging System y Datos Sismos deben desplegarse en algún lugar.
- **Decisión:** Los tres componentes centrales están desplegados en un mismo lugar físico, el Warning Center.
- **Evidencia en la Figura 1:** El diagrama muestra el nodo Warning Center en dos cajas (una con el publisher y el Messaging System, otra con Datos Sismos), pero el punto 1 del enunciado indica que los tres componentes están en el mismo lugar. No se representa un segundo sitio.
- **Consecuencias:** (+) Proximidad física entre componentes centrales y administración concentrada. (−) Una falla del sitio completo (energía, red o el propio sismo afectando al Warning Center) deja fuera de servicio a los tres componentes a la vez (falla de modo común).
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety, seguridad.

### ADR-08: Un suscriptor representado por nodo regional

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Cada región debe recibir y procesar las notificaciones que le correspondan.
- **Decisión:** Cada una de las cinco regiones tiene su propio nodo físico y muestra un componente subscriber, sin respaldo representado.
- **Evidencia en la Figura 1:** Cinco nodos regionales (Arica, Coquimbo, Valparaíso, Concepción, Punta Arenas), cada uno con un solo `<<subscriber>>`.
- **Consecuencias:** (+) Las regiones están aisladas entre sí: la falla de un nodo regional no afecta a las demás. (−) En el recorrido mostrado, cada región depende de su subscriber. Si ese recorrido queda interrumpido, no se ve otro para la misma zona.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, escalabilidad.

### ADR-09: Ubicaciones fijas y radio de interés fijo de 500 km

- **Estado:** Aceptada (implementada actualmente).
- **Contexto:** Cada subscriber necesita un criterio para decidir si un sismo le interesa.
- **Decisión:** Cada subscriber tiene coordenadas fijas y considera de interés un sismo solo si está a menos de 500 km.
- **Evidencia en la Figura 1:** Puntos 4 y 5 del enunciado (coordenadas de las cinco ciudades y umbral de 500 km).
- **Consecuencias:** (+) Regla simple, determinista y fácil de verificar. (−) Un mismo sismo puede ser de interés para varias regiones cercanas a la vez, lo que genera consultas simultáneas a Datos Sismos; el radio no depende de las características del sismo.
- **Atributos afectados:** safety, escalabilidad, desempeño.

### ADR-10: Mecanismos de seguridad no representados

- **Estado:** Decisión no documentada en la vista.
- **Contexto:** Los stakeholders se preocupan por ataques de personas externas e internas (RQ-5).
- **Decisión:** El diagrama no representa mecanismos de autenticación, autorización, cifrado, firma de eventos ni componentes como gateways o firewalls. Por lo tanto, no es posible afirmar que existan.
- **Evidencia en la Figura 1:** Ausencia de estos elementos en el diagrama de despliegue.
- **Consecuencias:** (+) Ninguna atribuible a la arquitectura evaluada. (−) No hay evidencia de que solo el publisher legítimo pueda publicar sismos, de que los eventos no puedan alterarse ni de que Datos Sismos esté protegido frente a denegación de servicio.
- **Atributos afectados:** seguridad, safety, disponibilidad.

### ADR-11: Mecanismos de monitoreo y detección de fallas no representados

- **Estado:** Decisión no documentada en la vista.
- **Contexto:** Para cumplir RQ-2 y RQ-4, las fallas deben detectarse y corregirse rápidamente.
- **Decisión:** El diagrama no representa health checks, heartbeats ni componentes de monitoreo. Por lo tanto, no es posible afirmar que existan.
- **Evidencia en la Figura 1:** Ausencia de estos elementos en el diagrama de despliegue.
- **Consecuencias:** (+) Ninguna atribuible a la arquitectura evaluada. (−) No hay evidencia de que una falla del publisher, del Messaging System o de un subscriber se detecte antes de que ocurra un sismo que no se notifique.
- **Atributos afectados:** disponibilidad, tolerancia a fallos, safety.

<div style="page-break-after: always;"></div>

## 4. Decisiones adecuadas y riesgosas

Para evaluar el impacto de las decisiones levantadas en la sección 3 sobre los requisitos de calidad de la Tabla 1, la Tabla 3 presenta la matriz de evaluación. En cada celda se indica si la decisión apoya el requisito (`+`), lo pone en riesgo (`-`) o no influye directamente en él (`0`).

| ADR | Decisión | Safety (RQ-1) | Disponibilidad (RQ-2) | Escalabilidad (RQ-3) | Tolerancia a fallos (RQ-4) | Seguridad (RQ-5) | Clasificación |
| --- | --- | :---: | :---: | :---: | :---: | :---: | --- |
| ADR-01 | Estilo publish/subscribe | 0 | 0 | + | + | 0 | Adecuada |
| ADR-02 | Evento mínimo + detalle por HTTP | - | - | + | - | + | Mixta |
| ADR-03 | Filtrado por distancia en subscriber | 0 | 0 | - | + | 0 | Mixta |
| ADR-04 | Un componente de mensajería | - | - | - | - | - | Riesgo |
| ADR-05 | Un publicador representado | - | - | 0 | - | 0 | Riesgo |
| ADR-06 | Endpoint HTTP único (Datos Sismos) | - | - | - | - | - | Riesgo |
| ADR-07 | Despliegue único en Warning Center | - | - | 0 | - | - | Riesgo |
| ADR-08 | Un suscriptor por región | - | - | + | - | 0 | Mixta |
| ADR-09 | Ubicaciones y radio fijo de 500 km | + | 0 | - | 0 | 0 | Adecuada con matiz |
| ADR-10 | Seguridad no representada | - | - | 0 | 0 | - | Riesgo |
| ADR-11 | Monitoreo no representado | - | - | 0 | - | 0 | Riesgo |

*Tabla 3: Matriz de impacto de las decisiones actuales sobre los requisitos de calidad.*

A continuación se detalla la clasificación y justificación de cada decisión:

- **ADR-01 — Estilo publish/subscribe con Messaging System intermedio (Adecuada):** Desacopla al Notificador de Sismos de los subscribers regionales, permitiendo incorporar nuevas regiones sin modificar el publisher (apoya **RQ-3**) y aislando la comunicación entre emisor y receptores (apoya **RQ-4**). Sin embargo, su beneficio real en operación queda condicionado a que el intermediario no sea un punto único de falla, problema que se origina en ADR-04.
- **ADR-02 — Evento con información mínima y detalle por HTTP (Mixta):** Enviar notificaciones livianas reduce el ancho de banda y la carga sobre el Messaging System (apoya **RQ-3**) y acota los datos expuestos en el bus de eventos (apoya **RQ-5**). La petición HTTP añade latencia para obtener el detalle (**RQ-1**) y lo hace depender de Datos Sismos (**RQ-2** y **RQ-4**). Si el suscriptor espera el detalle para difundir una alerta, esa misma demora alcanza la alerta. El enunciado no especifica si la emisión puede adelantarse.
- **ADR-03 — Filtrado por distancia en cada subscriber (Mixta):** Mantiene al publisher y al Messaging System agnósticos a la geografía, otorgando autonomía a cada región frente a cambios locales (apoya **RQ-4**). No obstante, con un mayor número de regiones todos los subscribers reciben todos los eventos aunque no les correspondan, haciendo que el tráfico de red y el procesamiento crezcan linealmente con la cantidad de suscriptores (compromete **RQ-3**).
- **ADR-04 — Un componente de mensajería representado (Riesgo):** El intermediario es un punto único de falla en el recorrido mostrado. Si deja de distribuir eventos, ninguna región tiene una ruta alternativa representada. Esto compromete la entrega (**RQ-1**), la disponibilidad (**RQ-2**) y la continuidad (**RQ-4**). Su capacidad y su exposición a tráfico indebido también afectan **RQ-3** y **RQ-5**.
- **ADR-05 — Un publicador representado (Riesgo):** El Notificador de Sismos es el único origen visible. Si deja de publicar, la vista no muestra un origen de respaldo. Esa falla pone en riesgo la tolerancia a fallos (**RQ-4**), la disponibilidad (**RQ-2**) y la notificación de un sismo de interés (**RQ-1**).
- **ADR-06 — Un solo endpoint HTTP Datos Sismos (Riesgo):** Las cinco regiones dependen del mismo endpoint representado para obtener el detalle (**RQ-2** y **RQ-4**). Las consultas simultáneas pueden convertirlo en un cuello de botella (**RQ-3**). Su indisponibilidad o saturación deja a las regiones sin detalle oportuno (**RQ-1** y **RQ-5**). La Figura 1 no muestra si el endpoint tiene réplicas internas.
- **ADR-07 — Componentes centrales en un único lugar físico (Riesgo):** Desplegar el publisher, el Messaging System y Datos Sismos en el mismo Warning Center introduce una falla de modo común severa. Un corte de energía, pérdida de conectividad o el propio sismo afectando esa ubicación física dejaría fuera de servicio a los tres componentes centrales simultáneamente, invalidando **RQ-1**, **RQ-2** y **RQ-4**, además de exponer el núcleo completo del sistema ante un incidente físico o interno en un solo sitio (**RQ-5**).
- **ADR-08 — Un suscriptor representado por nodo regional (Mixta):** Distribuir los subscribers en cinco nodos regionales independientes aísla las fallas entre zonas —la caída de una región no impide alertar a las demás— y facilita desplegar nuevas regiones (apoya **RQ-3**). Si se interrumpe el recorrido de una región, la vista no muestra un suscriptor alternativo para esa zona. La cobertura regional queda en riesgo (**RQ-1**, **RQ-2** y **RQ-4**).
- **ADR-09 — Ubicaciones fijas y radio de interés fijo de 500 km (Adecuada con matiz):** Establecer una regla determinista y simple facilita verificar qué regiones deben recibir alerta sin ambigüedad lógica (apoya **RQ-1**). El matiz reside en que, dada la cercanía geográfica de algunas ciudades chilenas, un único sismo puede activar varios subscribers dentro del mismo radio, provocando ráfagas concurrentes contra Datos Sismos que tensionan **RQ-3** (analizado en detalle en SP4).
- **ADR-10 — Mecanismos de seguridad no representados (Riesgo):** El diagrama no representa autenticación, autorización, cifrado, firma de mensajes ni firewalls o gateways, por lo que no es posible afirmar que existan. Si esos controles faltaran, un evento falso podría llegar a las regiones (**RQ-1** y **RQ-5**) o una saturación del detalle podría afectar su disponibilidad (**RQ-2**). Son riesgos a confirmar.
- **ADR-11 — Mecanismos de monitoreo y detección de fallas no representados (Riesgo):** El diagrama no representa *health checks*, *heartbeats* ni sistemas de monitoreo, por lo que no se puede afirmar que existan. En un período sin notificaciones, una falla silenciosa del publisher, del Messaging System o de un subscriber podría pasar inadvertida. Esto afecta la entrega de alertas y demora la recuperación (**RQ-1**, **RQ-2** y **RQ-4**).

**Argumento numérico ilustrativo sobre disponibilidad (RQ-2).** El cálculo siguiente usa valores hipotéticos. Para completar el recorrido hasta obtener el detalle se necesita el publicador (ADR-05), mensajería (ADR-04) y Datos Sismos (ADR-06). Si estos tres componentes fueran independientes, cada uno con disponibilidad de 99,99 %, su disponibilidad combinada en serie sería:

- **En serie (sin redundancia):** `A_serie = 0,9999³ ≈ 0,9997 (99,97 %)`

Ese valor equivale a más de 2,6 horas de caída al año, muy lejos del máximo de ≈ 1,6 minutos anuales exigido por RQ-2. En contraste, si se introducen dos réplicas independientes en paralelo con una disponibilidad individual incluso menor (99,9 % cada una), la disponibilidad conjunta del componente sube a:

- **En paralelo (2 réplicas independientes de 99,9 %):** `A_paralelo = 1 − (1 − 0,999)² = 1 − 0,001² = 0,999999 (99,9999 %)`

El ejemplo en paralelo corresponde a un componente aislado con conmutación ideal. El despliegue actual comparte un sitio y el cálculo en serie omite enlaces y suscriptores. La disponibilidad real requiere datos operacionales, fallas correlacionadas y tiempos de recuperación.

## 5. Puntos de sensibilidad y trade-off

En ATAM, un **punto de sensibilidad** es una propiedad del diseño cuya variación influye de forma crítica en la respuesta de un atributo de calidad. Un **punto de trade-off** afecta de forma sensible a dos o más atributos. La tabla destaca los casos en que ganar en uno supone un costo en otro. [Kazman, Klein y Clements, ATAM, sección 7.2](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/).

La Tabla 4 resume los puntos de sensibilidad identificados en la arquitectura actual y señala explícitamente cuáles corresponden a puntos de trade-off.

| ID | Propiedad | ADR relacionado | Atributo(s) afectado(s) | Por qué es sensible | ¿Es trade-off? |
| --- | --- | --- | --- | --- | --- |
| SP1 | Réplicas de mensajería y su ubicación | ADR-04 | Disponibilidad, tolerancia a fallos, safety | La continuidad depende del número de réplicas que una falla puede dejar fuera y de la mayoría requerida. | No |
| SP2 | Contenido del evento | ADR-02 | Safety / latencia, disponibilidad, escalabilidad, seguridad | Si el evento basta para alertar, se puede consultar el detalle después. Un evento mayor ocupa más ancho de banda y expone más datos. | **Sí.** Menos latencia a cambio de más datos en tránsito. |
| SP3 | Capacidad y tiempos de espera del detalle | ADR-06 | Disponibilidad, latencia, escalabilidad, seguridad | Las consultas simultáneas pueden retrasar el detalle o saturar el servicio. | No |
| SP4 | Radio de interés de 500 km | ADR-09 | Escalabilidad, safety / latencia | Un epicentro hipotético en −33,5°, −72,0° queda a 399 km de Coquimbo, 62 km de Valparaíso y 382 km de Concepción, según Haversine. Las tres regiones consultan. | No |
| SP5 | Ubicación del núcleo central | ADR-07 | Disponibilidad, tolerancia a fallos, seguridad | Concentrar los servicios expone a fallas de sitio comunes y simplifica el control de un solo perímetro. | **Sí.** Separación geográfica frente a control físico central. |
| SP6 | Lugar del filtrado geográfico | ADR-03 | Escalabilidad, modificabilidad | El filtrado local desacopla al broker de las coordenadas. El filtrado en mensajería reduce entregas y requiere conocer las zonas. | **Sí.** Menos tráfico a cambio de mayor acoplamiento. |
| SP7 | Persistencia y confirmaciones | ADR-01, ADR-04 | Safety, tolerancia a fallos, desempeño | Si faltan, un corte puede perder mensajes. Persistir antes de confirmar reduce pérdidas y añade tiempo de escritura. | **Sí.** Mayor confiabilidad a cambio de latencia. |
| SP8 | Suscriptores disponibles por región | ADR-08 | Disponibilidad, tolerancia a fallos, safety | Un respaldo en otra sede cubre la falla de una sede. Debe retomar entregas sin duplicar su efecto. | No |
| SP9 | Frecuencia de las comprobaciones de salud | ADR-11 | Disponibilidad, tolerancia a fallos, safety | La demora en detectar una falla se suma al tiempo de recuperación. | No |

*Tabla 4: Puntos de sensibilidad y de trade-off de la arquitectura actual.*

## 6. Decisiones propuestas

La Figura 2 separa dos recorridos. La alerta viaja desde el Notificador por el sistema de mensajería hasta la región de interés. El detalle ampliado se consulta por HTTPS después de emitir la alerta. A y B alojan los servicios principales. El sitio C aloja el tercer votante de mensajería. Cada región tiene un suscriptor titular y otro de respaldo en sedes distintas. Se conserva la regla de distancia estrictamente menor que 500 km, medida desde el punto de referencia de cada ciudad.

![Despliegue propuesto: dos centros de alerta, tres votantes de mensajería y dos sedes por región](img/despliegue-propuesto.drawio.png)

*Figura 2. Despliegue propuesto. Las líneas compartidas resumen relaciones lógicas. El canal de alertas y la entrada HTTPS de detalle se sostienen en las réplicas mostradas.*

### ADR-101. Mensajería con quórum entre tres sitios

- **Estado** Propuesta. **Reemplaza a** ADR-04. **Sensibilidad** SP1, SP5 y SP7.
- **Contexto:** La Figura 1 muestra un solo componente de mensajería en el Warning Center. El flujo de notificaciones depende de que esté disponible.
- **Decisión:** Usar tres réplicas con datos persistidos, una por sitio. El publicador obtiene confirmación tras persistir el evento en una mayoría de dos. Cada región tiene una cola lógica replicada. El suscriptor confirma el consumo después de registrar el resultado de forma durable. Si se pierde el quórum, no se confirma la escritura y el publicador conserva el envío pendiente. [Referencia sobre confirmaciones por quórum](https://www.rabbitmq.com/docs/quorum-queues#use-cases).
- **Consecuencias:** La caída de un sitio deja dos votantes operativos si pueden comunicarse. Una distribución 2+1 en dos sitios perdería la mayoría al caer la sede con dos votos.
- **Costos y trade-offs** La replicación añade latencia de red y escrituras. Si quedan menos de dos votantes comunicados, se prioriza la consistencia y se informa el estado degradado.

### ADR-102. Dos centros de alerta con conmutación automática

- **Estado** Propuesta. **Reemplaza a** ADR-07. **Sensibilidad** SP5.
- **Contexto:** Un incidente en el Warning Center puede afectar al publicador, la mensajería y el detalle.
- **Decisión:** Separar el titular y el respaldo entre los centros A y B, con alimentación y conectividad de dominios distintos. Supervisar ambos y conmutar la publicación y el acceso al detalle ante una caída. Los clientes deben poder usar las direcciones alternativas. El sitio C mantiene el tercer voto requerido por ADR-101.
- **Consecuencias:** Una falla de sitio deja de afectar a todas las réplicas al mismo tiempo. Se debe medir el tiempo de conmutación y comprobar que el centro superviviente puede sostener la carga.
- **Costos y trade-offs** Aumentan la infraestructura y el trabajo de mantener el respaldo operativo.

### ADR-103. Publicadores redundantes e ID estable

- **Estado** Propuesta. **Reemplaza a** ADR-05. **Sensibilidad** SP5 y SP7.
- **Contexto:** El único Notificador representado es el origen del flujo. Si falla, la mensajería puede seguir disponible y aun así no recibir eventos.
- **Decisión:** Ejecutar un publicador titular y otro de respaldo. Ambos recuperan el trabajo pendiente de un registro de salida durable y replicado. El evento recibe su ID al ingresarlo a ese registro y conserva el mismo ID en todos los reintentos. La elección coordinada y el control de vigencia del liderazgo impiden que el titular anterior siga publicando tras una partición.
- **Consecuencias:** El respaldo puede terminar envíos pendientes. ADR-106 controla el efecto de las repeticiones, por ejemplo cuando se pierde una confirmación.
- **Costos y trade-offs** Mantener el registro y coordinar el liderazgo agrega dependencia del quórum y tiempo de recuperación.

### ADR-104. Evento suficiente para emitir la alerta

- **Estado** Propuesta. **Reemplaza a** ADR-02 en el flujo de alerta. **Sensibilidad** SP2, SP3 y SP4.
- **Contexto:** El detalle HTTP agrega una dependencia justo cuando varias regiones pueden consultar al mismo tiempo.
- **Decisión:** Incluir en el evento un ID, coordenadas del epicentro, magnitud, hora y versión del esquema. El suscriptor valida el mensaje y calcula la distancia. Si el evento es válido y cumple d &lt; 500 km, puede emitir la alerta con ese contenido. Los campos adicionales se solicitan después a Datos Sismos.
- **Consecuencias:** La alerta de una región puede emitirse con el servicio de detalle caído.
- **Costos y trade-offs** El evento ocupa más ancho de banda y su esquema debe evolucionar sin romper los consumidores. Se debe medir el tamaño del mensaje y la latencia hasta emitir la alerta.

### ADR-105. Réplicas y límites para la consulta de detalle

- **Estado** Propuesta. **Reemplaza a** ADR-06. **Sensibilidad** SP3 y SP4.
- **Contexto:** Datos Sismos es el destino HTTP representado para las cinco regiones. Varios suscriptores interesados pueden consultarlo en el mismo intervalo.
- **Decisión:** Desplegar Datos Sismos y un gateway en cada centro, A y B. Distribuir las consultas entre entradas disponibles y aplicar caché por ID y versión. Usar tiempo de espera acotado, reintentos limitados con backoff y un cortacircuitos para pausar consultas repetidas cuando falle un destino. El camino de alerta de ADR-104 sigue operando.
- **Consecuencias:** Aumenta la capacidad del detalle y se limita la carga durante las fallas.
- **Costos y trade-offs** Dos copias pueden divergir. Los datos en caché necesitan vigencia explícita y los reintentos deben tener un límite para evitar picos de carga.

### ADR-106. Respaldo por región y emisión idempotente

- **Estado** Propuesta. **Reemplaza a** ADR-08. **Sensibilidad** SP7 y SP8.
- **Contexto:** Cada región depende del suscriptor que aparece en su nodo. Duplicar procesos en la misma sede solo cubre fallas de proceso.
- **Decisión:** Asignar un titular y un respaldo en sedes distintas a la misma cola de la región. Ambos usan las coordenadas de referencia de esa ciudad. Ante la pérdida del titular, el respaldo toma las entregas pendientes. El destino de la alerta usa la clave (región, ID) para reconocer una emisión repetida. El registro del resultado se replica y es accesible para ambos. El consumidor confirma la entrega después de registrar el resultado.
- **Consecuencias:** La región mantiene cobertura ante la pérdida de una sede si la otra conserva conectividad. Se reduce el impacto de las entregas repetidas.
- **Costos y trade-offs** Aumenta el costo de operar y coordinar cada par. Quedan como riesgos la desconexión de ambas sedes y la indisponibilidad del estado compartido.

### ADR-107. Autenticación, integridad y límites de acceso

- **Estado** Propuesta. **Complementa a** ADR-10. **Sensibilidad** SP3, SP5 y SP7.
- **Contexto:** El diagrama actual no permite verificar cómo se protege el origen de la alerta ni el acceso al detalle.
- **Decisión:** Autenticar servicios con mTLS y dar permiso de publicación solo a las identidades del publicador. Firmar los campos operativos del evento y comprobar firma, versión, vigencia e ID antes de alertar. Aplicar autorización de mínimo privilegio, separación de funciones y auditoría. Los gateways A y B limitan solicitudes al detalle por identidad y aplican cuotas acordes al tráfico esperado.
- **Consecuencias:** Se dificulta la suplantación y se obtiene trazabilidad de cambios y fallas.
- **Costos y trade-offs** Hay que rotar y revocar claves a tiempo y supervisar certificados y permisos. Las verificaciones y cuotas pueden rechazar tráfico legítimo si se configuran mal.

### ADR-108. Observación del recorrido y detección de fallas

- **Estado** Propuesta. **Complementa a** ADR-11. **Sensibilidad** SP1, SP5, SP7, SP8 y SP9.
- **Contexto:** Un componente puede seguir en ejecución y dejar de publicar o de entregar alertas. La Figura 1 no permite evaluar el tiempo en que se detectaría.
- **Decisión:** Configurar supervisión desde ambos centros, comprobaciones de salud, un latido del publicador y una señal de prueba que recorra el flujo hasta las regiones sin activar alertas públicas. Ante pérdida de latidos, cola creciente o latencia fuera de objetivo, informar a operadores y registrar qué región y componente quedaron afectados.
- **Consecuencias:** Se pueden detectar fallas silenciosas y medir la demora hasta detectarlas.
- **Costos y trade-offs** Mantener las sondas, ajustar sus umbrales y atender avisos tiene un costo operativo.

### ADR-109. Ruteo por región si aumenta el tráfico

- **Estado** Propuesta. **Evoluciona a partir de** ADR-03. **Sensibilidad** SP4 y SP6.
- **Contexto:** Difundir cada evento a todos los suscriptores aumenta el tráfico a medida que crece el número de regiones.
- **Decisión:** Mantener el filtrado regional en la primera etapa. Si las pruebas de carga lo justifican, enrutar cada evento a las colas de todas las regiones potencialmente afectadas. El suscriptor conserva la comprobación exacta de d &lt; 500 km. Con información de ruteo incompleta, usar la difusión como respaldo.
- **Consecuencias:** El ruteo selectivo reduce las entregas innecesarias.
- **Costos y trade-offs** Introduce reglas geográficas en la mensajería. Un error podría omitir una región. Antes de activarlo, se deben probar el límite del radio y los casos que cubren varias ciudades.

### Trazabilidad y validación

| Riesgo de la arquitectura actual | Propuestas | Evidencia que se debe obtener |
| --- | --- | --- |
| Pérdida del Warning Center o del componente de mensajería | ADR-101, ADR-102 | Caída aislada de A, B y C. Verificar recuperación con mayoría y conservación de alertas confirmadas. |
| Caída del Notificador o del suscriptor regional | ADR-103, ADR-106 | Detener al titular durante entregas pendientes. Medir la recuperación y verificar una emisión efectiva por región e ID. |
| Detalle HTTP caído o saturado | ADR-104, ADR-105 | Detener el detalle y evaluar la carga esperada en pruebas separadas. Comprobar que las regiones interesadas siguen emitiendo la alerta. |
| Suplantación, eventos repetidos o abuso del detalle | ADR-106, ADR-107 | Probar con mensajes de prueba autorizados, inválidos y repetidos. Comprobar rechazo, idempotencia y registro de auditoría. |
| Incidente sin detectar | ADR-108 | Interrumpir el recorrido de prueba y medir cuánto tarda el aviso al operador. |
| Difusión a medida que crece el número de regiones | ADR-109 | Medir tráfico y latencia. Incluir los casos dentro y fuera del radio, a 500 km y con interés en varias regiones. |

La meta se debe verificar para el recorrido completo hasta las regiones interesadas, excluyendo el mantenimiento según el enunciado. Las pruebas anteriores sirven para medir pérdida, duplicación y latencia en operación normal y durante una falla. Falta acordar con los stakeholders el plazo máximo de una alerta para distinguir una llegada útil de una llegada tardía.

## 7. Conclusiones

El estilo *publish/subscribe* es adecuado porque separa al Notificador de las regiones y conserva una regla de interés local. La Figura 1 concentra el origen de las alertas, la mensajería y el detalle en el Warning Center. La evidencia disponible no permite demostrar la meta de 99,9997 % ni verificar los controles de seguridad y las garantías de entrega. En un sistema de alerta temprana, esa incertidumbre afecta tanto a la pérdida de alertas como al riesgo de emitir una alerta falsa.

La prioridad es mantener el camino de alerta durante una falla de sitio y verificar el origen de cada evento. Los tres votantes distribuidos entre A, B y C permiten conservar una mayoría ante la pérdida de un sitio. El mensaje suficiente para alertar evita que una interrupción del detalle HTTP frene una notificación. Los respaldos regionales y el tratamiento idempotente de las entregas completan ese recorrido.

La propuesta añade enlaces, infraestructura y operación. Antes de afirmar que cumple el objetivo de disponibilidad, se debe medir la latencia extremo a extremo, la duración de las conmutaciones y los eventos perdidos, tardíos o duplicados. También hay que verificar qué dependencias de energía, conectividad e identidades podrían fallar juntas. Estos resultados permiten priorizar qué mejoras desplegar primero y decidir si se justifica activar el ruteo por región.
