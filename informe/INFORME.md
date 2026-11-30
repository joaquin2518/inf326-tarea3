# Tarea 3 — INF326 Arquitectura de Software

## Evaluación de la arquitectura del sistema de alerta temprana de sismos

**Integrantes:** Joaquín Navarro (202173125-3) · Nombre B (rol) · Nombre C (rol)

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

<!-- Persona B -->

## 5. Puntos de sensibilidad y trade-off

<!-- Persona B -->

## 6. Decisiones propuestas

<!-- Persona C -->

## 7. Conclusiones

<!-- Persona C -->