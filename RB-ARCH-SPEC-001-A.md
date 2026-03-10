# Robotics Brain (RB) — Especificación de Arquitectura

**Documento:** RB-ARCH-SPEC-001-A  
**Versión:** A (Rev 0)  
**Fecha:** 2026-03-09  
**Estado:** Draft  
**Clasificación:** Internal / Restricted  
**Estándares aplicables:** DO-178C / ED-12C, S1000D, IEEE-RAS Ethically Aligned Design, ARP 4754A, ARINC 653  
**Sistema de referencia:** AMPEL360XWLRGA — GAIA AIR  

---

## 1. Introducción y Alcance

### 1.1 Propósito del documento

Este documento define la **especificación de arquitectura del Robotics Brain (RB)** como elemento cognitivo y de gobernanza operativa dentro del ecosistema **AMPEL360XWLRGA**. Su objetivo es extender la formalización matemática existente del RB hacia una descripción de sistema completa, trazable y verificable, apta para análisis de integración, assurance y descomposición posterior en artefactos de ingeniería y documentación técnica.

El RB se concibe aquí como una **arquitectura funcional compuesta** que transforma observaciones multimodales en decisiones y acciones admisibles bajo restricciones de seguridad, misión, recursos y tiempo, mediante los operadores formales $\Phi$, $\Pi$, $\Gamma$, $\Lambda$, $\Psi$ y $\Omega$. La presente especificación no sustituye la formalización de §3, sino que la eleva al plano arquitectónico, definiendo componentes, interfaces, flujos, mecanismos de seguridad, despliegue y criterios de trazabilidad normativa.

### 1.2 Alcance

El alcance de este documento comprende:

* la **arquitectura lógica** del RB;
* la asignación funcional de sus operadores internos;
* las interfaces internas y externas con sistemas del ecosistema;
* los flujos de datos operativos, de telemetría y de aprendizaje;
* la arquitectura de seguridad, gobernanza y restricciones;
* la arquitectura de despliegue y runtime;
* la trazabilidad preliminar frente a marcos normativos y documentales aplicables.

El documento cubre el RB como **baseline architecture specification** y como **fuente autoritativa única** para su definición de alto nivel dentro del programa. Su propósito principal es servir como referencia común para:

* arquitectura de sistemas;
* integración de software y control;
* AI assurance;
* safety engineering;
* certificación;
* mantenimiento y continuidad documental.

### 1.3 Fuera de alcance

Quedan explícitamente fuera del alcance de esta especificación:

* el código de implementación;
* los procedimientos detallados de verificación y test;
* la selección cerrada de hardware específico;
* la asignación definitiva de DAL, salvo propuesta preliminar;
* la definición exhaustiva de requisitos de sistema de nivel inferior;
* la redacción de data modules S1000D individuales por interfaz o componente.

Estos elementos podrán derivarse posteriormente a partir de este documento, una vez estabilizada la arquitectura base y completadas las actividades FHA/PSSA, budgeting temporal y asignación formal de requisitos.

### 1.4 Posicionamiento del Robotics Brain en el sistema

Dentro del ecosistema AMPEL360XWLRGA, el RB ocupa la función de **capa cognitiva operativa gobernada**, situada entre los dominios de sensado/estado y los dominios de actuación/control. No debe interpretarse como sustituto directo de los sistemas de control primario, ni como autoridad autónoma ilimitada, sino como una arquitectura de decisión y mediación que opera bajo restricciones explícitas de seguridad y admisibilidad.

A nivel lógico, el RB puede expresarse como:

$$
RB_{\mathrm{logical}} = \{\Phi, \Pi, \Gamma, \Lambda, \Psi, \Omega\}
$$

donde:

* $\Phi$ realiza percepción y fusión multimodal;
* $\Pi$ produce decisión restringida;
* $\Gamma$ traduce decisión a acción ejecutable;
* $\Lambda$ implementa aprendizaje y adaptación;
* $\Psi$ estima confianza, calidad e incertidumbre;
* $\Omega$ actúa como capa de gobernanza, admisibilidad y enforcement.

A nivel físico, estos operadores podrán desplegarse sobre particiones software, nodos de cómputo, buses y servicios distribuidos. Por tanto, este documento distingue de forma explícita entre:

$$
RB_{\mathrm{logical}} \neq RB_{\mathrm{physical}}
$$

Esta separación evita mezclar formalización funcional con implementación concreta y preserva la trazabilidad entre arquitectura abstracta y despliegue runtime.

### 1.5 Marcos y estándares aplicables

La especificación se alinea de forma preliminar con tres marcos principales:

* **DO-178C** ([rtca.org](https://www.rtca.org/do-178/)), utilizado como referencia para software aeronáutico y para la lógica de assurance, objetivos de desarrollo y futuras asignaciones DAL preliminares. RTCA describe DO-178C como el documento central para el desarrollo y aseguramiento del software de sistemas y equipos aeronáuticos, y señala que su cumplimiento es el medio principal para obtener aprobación del software usado en productos de aviación civil.
* **IEEE Robotics and Automation Society (IEEE-RAS)** ([ieee-ras.org](https://www.ieee-ras.org/images/ras-resources/Welcome_to_RAS_2024.pdf)), como marco disciplinar para terminología, arquitectura de sistemas robóticos e integración entre percepción, decisión y automatización. La propia RAS define su campo de interés en problemas aplicados y teóricos de robotics and automation, incluyendo máquinas y sistemas inteligentes.
* **S1000D** ([s1000d.org](https://s1000d.org/)), como referencia para la futura descomposición documental y continuidad técnica del artefacto. S1000D se define oficialmente como la "international specification for technical publications using a common source database" y estructura la información en unidades autónomas reutilizables denominadas data modules.

Este documento no constituye por sí mismo evidencia de conformidad, pero sí establece la base arquitectónica necesaria para futuras actividades de compliance, verification planning y descomposición documental.

### 1.6 Audiencia objetivo

La audiencia prevista de esta especificación incluye:

* arquitectos de sistema;
* responsables de software y runtime;
* especialistas de safety y assurance;
* equipos de integración con PFCS/SFCS, QPS, AEHCS y sistemas asociados;
* ingeniería de mantenimiento y digital thread;
* autoridad de diseño y funciones de certificación.

Cada sección posterior debe leerse como parte de un mismo artefacto autoritativo, con un nivel de abstracción orientado a diseño arquitectónico, no a implementación detallada.

### 1.7 Autoridad documental

Este archivo se establece como **documento fuente autoritativo** para la arquitectura del RB en esta fase del programa. En caso de divergencia entre este documento y notas exploratorias, borradores auxiliares o diagramas no integrados, prevalecerá el contenido del presente spec hasta su revisión formal.

Su estado debe entenderse como:

* **arquitectura base en elaboración controlada**;
* **referencia primaria para integración**;
* **base de derivación para artefactos futuros**.

### 1.8 Supuestos de arquitectura

A efectos de esta especificación, se adoptan los siguientes supuestos:

1. El RB no reemplaza la autoridad última de seguridad de vuelo ni los mecanismos primarios de protección ya asignados a sistemas de control certificados.
2. Toda decisión generada por el RB está subordinada a restricciones de seguridad, misión y recursos, con precedencia estricta de seguridad.
3. El aprendizaje online, si existe, estará acotado por envelopes aprobados y mecanismos de gating gobernados.
4. La capa $\Omega$ se considera barrera obligatoria de admisibilidad antes de cualquier acción ejecutable de relevancia operativa.
5. Las integraciones con dominios avanzados, incluidos QPS/QSM y servicios heurísticos, se tratarán como interfaces contractuales explícitas y no como extensiones implícitas del núcleo RB.
6. La asignación de DAL por componente se considera preliminar hasta su confirmación por actividades formales de safety assessment.

### 1.9 Diagrama de contexto del sistema

```mermaid
flowchart LR
    Crew[Tripulación / Operador] --> RB[Robotics Brain]
    Maint[Mantenimiento / Telemetría] --> RB
    Cert[Autoridad certificadora / Design Authority] -. governance .-> RB

    Sensors[Sensores multimodales] --> RB
    Hist[History H / Context Memory M] --> RB

    RB --> PFCS[PFCS / SFCS]
    RB --> AEHCS[AEHCS]
    RB --> QPS[QPS]
    RB <--> HEU[Heuritmática]
    RB <--> IP4[IP4MLP / GPGM-MLP]

    PFCS --> Act[Actuadores / Superficies]
    AEHCS --> Plant[Entorno energético / térmico]
    QPS --> Prop[Propulsión / power services]
```

### 1.10 Estructura del documento

A partir de esta introducción, el documento se organiza como sigue:

* **§2** establece el contexto del sistema, interfaces externas y stakeholders;
* **§3** conserva y consolida la formalización matemática del RB;
* **§4–§8** desarrollan la arquitectura lógica, componentes, interfaces, flujos e integración;
* **§9–§11** cubren seguridad, despliegue/runtime y trazabilidad normativa;
* **§12** reservará el espacio para RTM placeholder, open items y descomposición futura.

---

## 2. Contexto del Sistema, Interfaces Externas y Stakeholders

### 2.1 Contexto del sistema

El **Robotics Brain (RB)** se inserta en el ecosistema **AMPEL360XWLRGA** como una capacidad de cognición operativa gobernada, orientada a transformar observaciones multimodales, contexto histórico y restricciones de misión en decisiones y acciones admisibles. Su función no es reemplazar los sistemas de control primario ni las funciones de protección certificadas, sino proporcionar una **capa de percepción, razonamiento, mediación y supervisión** capaz de coordinar información heterogénea y asistir o modular la actuación del sistema dentro de límites explícitos.

En términos de sistema, el RB ocupa una posición intermedia entre:

* el **dominio de observación**, compuesto por sensores, telemetría, estado físico, memoria contextual e historial operativo;
* el **dominio de decisión**, donde se evalúan objetivos, restricciones, riesgos y políticas adaptativas;
* el **dominio de ejecución**, donde las decisiones se traducen en comandos, recomendaciones o ajustes operativos sobre subsistemas externos;
* el **dominio de gobernanza**, donde se verifica la admisibilidad, la confianza, la trazabilidad y el cumplimiento de restricciones.

El RB debe entenderse como un sistema **cross-domain**: recibe información de múltiples subsistemas, integra perspectivas heterogéneas y genera salidas con distintos niveles de autoridad, desde recomendaciones y alertas hasta comandos condicionados por gating. Su valor arquitectónico reside en que permite unificar percepción, decisión y supervisión sin romper la segregación funcional exigida por entornos críticos.

### 2.2 Rol del RB dentro de AMPEL360XWLRGA

Dentro de AMPEL360XWLRGA, el RB actúa como un **núcleo cognitivo de coordinación operacional**. Su misión es:

* consolidar entradas procedentes de sensores, buses, modelos internos y servicios externos;
* inferir estados operativos relevantes para seguridad, misión y eficiencia;
* seleccionar cursos de acción admisibles;
* proporcionar mediación entre inteligencia computacional y sistemas actuadores/controlados;
* mantener trazabilidad de decisiones, confianza y contexto;
* soportar funciones de degradación controlada, diagnosis y aprendizaje restringido.

El RB no se define como un simple módulo software aislado, sino como una **arquitectura funcional distribuida**, capaz de interactuar con dominios de propulsión, control de vuelo, energía, mantenimiento, optimización heurística y servicios de datos. En consecuencia, su especificación debe contemplar no solo la lógica interna de sus operadores, sino también la naturaleza contractual de sus interfaces y la jerarquía de autoridad entre subsistemas.

### 2.3 Límites del sistema

A efectos de esta especificación, el límite del RB incluye:

* los operadores internos $\Phi$, $\Pi$, $\Gamma$, $\Lambda$, $\Psi$ y $\Omega$;
* la memoria contextual $M$ y el historial operativo $H$, cuando actúan como soporte directo del ciclo cognitivo;
* las estructuras de datos, contratos de interfaz y mecanismos de trazabilidad necesarios para su operación;
* los mecanismos de confidence estimation, governance gating y enforcement asociados a la toma de decisión.

Quedan fuera del límite directo del RB, aunque interactúan con él:

* sensores físicos primarios;
* actuadores físicos;
* sistemas de control primario de vuelo;
* sistemas de gestión energética/propulsiva externos;
* plataformas de mantenimiento o data backbones externos;
* hardware específico de despliegue, salvo en lo relativo a asignación funcional y runtime abstracto.

Esta delimitación permite mantener una separación clara entre:

$$
\text{RB core} \quad\text{y}\quad \text{external controlled or supervising systems}
$$

y evita atribuir al RB capacidades que pertenecen a otros dominios ya definidos en la arquitectura global.

### 2.4 Entorno operacional

El RB está concebido para operar en un entorno caracterizado por:

* alta heterogeneidad de fuentes de datos;
* restricciones estrictas de seguridad y tiempo;
* coexistencia de modos nominales y degradados;
* dependencia de trazabilidad y auditabilidad;
* necesidad de fusión entre observación física, contexto histórico y objetivos dinámicos;
* presencia de subsistemas con distintos niveles de criticidad y autoridad.

Por ello, el RB debe soportar al menos los siguientes contextos de operación:

* **startup / initialization**, donde se verifica disponibilidad, consistencia y estado inicial;
* **nominal operation**, donde ejecuta percepción, decisión y mediación en tiempo operativo;
* **degraded operation**, donde ciertas entradas, canales o funciones están limitados pero el sistema mantiene capacidad controlada;
* **emergency / safety-priority mode**, donde la prioridad absoluta recae en restricciones de seguridad y fallback;
* **maintenance / diagnostics mode**, donde predomina la telemetría, el análisis de eventos y la inspección de estado;
* **post-mission / offline analysis**, donde se explotan historiales, logs y aprendizaje no crítico.

Estos modos no implican todavía una máquina de estados detallada de runtime, que se desarrollará en §10, pero establecen el marco operacional dentro del cual deben entenderse las interfaces externas y los stakeholders.

---

### 2.5 Interfaces externas del sistema

El RB interactúa con un conjunto de sistemas externos que aportan información, consumen decisiones o establecen límites de operación. Estas interfaces no deben considerarse enlaces genéricos, sino **contratos funcionales** con semántica, criticidad y régimen temporal definidos.

#### 2.5.1 Principios generales de interfaz

Toda interfaz externa del RB debe definirse según los siguientes principios:

1. **Direccionalidad explícita** — Debe quedar claro si el flujo es de entrada, salida o bidireccional.
2. **Contrato semántico definido** — Cada interfaz debe identificar tipo de dato, unidad, granularidad, validez temporal y significado operacional.
3. **Criticidad declarada** — La interfaz debe asociarse a una función de safety, misión, mantenimiento o soporte.
4. **Régimen temporal conocido** — Debe especificarse si opera en hard real-time, soft real-time, supervisory mode o batch/offline.
5. **Comportamiento ante fallo** — Deben definirse pérdida de enlace, degradación, stale data, inconsistencia y fallback.
6. **Trazabilidad** — Las interacciones relevantes deben poder registrarse para auditoría, análisis y assurance.

#### 2.5.2 Catálogo de interfaces externas

##### A. FADEC / control propulsivo asociado

La interfaz con **FADEC** o sistemas equivalentes de control propulsivo representa un punto de interacción de alta criticidad. El RB no debe asumir autoridad plena sobre el control primario del motor, pero puede intercambiar:

* estado operativo de propulsión;
* limitaciones o envelopes;
* alertas o condiciones de degradación;
* recomendaciones o demandas de coordinación de misión/energía;
* confirmaciones de aceptabilidad de comandos mediadas por governance.

Naturaleza esperada de la interfaz:

* criticidad: alta;
* temporalidad: hard o bounded real-time según función;
* autoridad del RB: indirecta o mediada;
* fallback: retorno a control local/autónomo del sistema propulsivo ante pérdida o inconsistencia.

##### B. AEHCS

La interfaz con **AEHCS** vincula al RB con el dominio energético, térmico o de gestión ambiental/hidrógeno según la arquitectura global del programa. A través de esta interfaz, el RB puede:

* recibir estado energético, térmico y de disponibilidad;
* evaluar restricciones de recursos;
* emitir demandas o preferencias operativas compatibles con misión;
* coordinar respuestas ante eventos anómalos o escenarios degradados.

Naturaleza esperada:

* criticidad: alta;
* temporalidad: bounded real-time / supervisory real-time;
* papel del RB: coordinación y optimización restringida;
* dependencia clave: coherencia entre seguridad energética y objetivos de misión.

##### C. PFCS / SFCS

La interfaz con **PFCS/SFCS** conecta el RB con el dominio de control de vuelo o control de superficies. Esta es una interfaz especialmente sensible, ya que cualquier salida del RB hacia este dominio debe quedar subordinada a leyes de control certificadas, protecciones de envelope y barreras de admisibilidad.

Intercambios típicos:

* estado del sistema de control;
* disponibilidad funcional;
* constraints de maniobra;
* recomendaciones, referencias o ajustes admisibles;
* confirmación/rechazo de comandos o targets propuestos.

Naturaleza esperada:

* criticidad: muy alta;
* temporalidad: bounded real-time;
* autoridad del RB: nunca ilimitada; siempre gobernada;
* fallback: rechazo automático de comandos no admisibles y priorización de protección de vuelo.

##### D. QPS / QSM

La interfaz con **QPS/QSM** representa el vínculo del RB con servicios avanzados de optimización, estimación o procesamiento especializado. A nivel arquitectónico, deben tratarse como **servicios externos contractuales**, no como partes implícitas del núcleo RB.

Intercambios previstos:

* problemas de optimización parametrizados;
* estados resumidos o contextos de misión;
* propuestas de ajuste o política;
* métricas de calidad de solución;
* información de convergencia, confianza o coste computacional.

Naturaleza esperada:

* criticidad: variable según uso;
* temporalidad: normalmente soft real-time, supervisory o deferred;
* autoridad del RB: el RB consume resultados, pero los somete a $\Psi$ y $\Omega$ antes de cualquier efecto operativo;
* fallback: degradación a heurística local o política conservadora.

##### E. Heuritmática

La interfaz con **Heuritmática** es esencial para el intercambio de parámetros adaptativos, envelopes de optimización y propuestas de ajuste sobre la lógica decisional. Esta relación debe formalizarse como una interfaz entre motor cognitivo y servicio de soporte heurístico, evitando que Heuritmática disponga de autoridad directa sobre actuadores.

Intercambios previstos:

* parámetros $\Theta$;
* políticas candidatas;
* estrategias de búsqueda;
* resultados de optimización;
* explicación resumida de decisión heurística;
* métricas de robustez o sensibilidad.

Naturaleza esperada:

* criticidad: media a alta según función;
* temporalidad: soft real-time o supervisory;
* autoridad del RB: plena mediación sobre la aplicabilidad operativa;
* condición clave: no se permite bypass de $\Omega$.

##### F. IP4MLP / GPGM-MLP / backbone de datos y mantenimiento

La interfaz con **IP4MLP / GPGM-MLP** representa el dominio de datos históricos, mantenimiento, telemetría enriquecida y continuidad informacional. Su función principal es sostener:

* ingestión de historiales;
* envío de eventos, logs y trazas;
* soporte a diagnosis;
* actualización de contexto no crítico;
* preparación de datasets para análisis offline.

Naturaleza esperada:

* criticidad: baja a media en operación directa; alta en valor analítico;
* temporalidad: supervisory, asynchronous o batch;
* autoridad del RB: productor y consumidor de información contextual;
* fallback: almacenamiento local o degradación de capacidades analíticas no críticas.

---

### 2.6 Clasificación funcional de interfaces

A efectos arquitectónicos, las interfaces externas del RB pueden agruparse en cuatro clases:

#### a) Interfaces de sensado y estado

Aportan información sobre entorno, sistema o recursos. Ejemplos: sensores multimodales, estado energético, estado propulsivo, telemetría.

#### b) Interfaces de control y actuación mediada

Reciben salidas del RB o participan en la traducción de decisión a efecto operativo. Ejemplos: PFCS/SFCS, AEHCS, dominios propulsivos coordinados.

#### c) Interfaces de optimización y soporte cognitivo

Proporcionan capacidades de cálculo, heurística o búsqueda. Ejemplos: Heuritmática, QPS/QSM.

#### d) Interfaces de trazabilidad, mantenimiento y datos

Mantienen continuidad documental, telemetría, diagnosis y explotación offline. Ejemplos: IP4MLP, GPGM-MLP, sistemas de mantenimiento.

Esta clasificación facilita la posterior construcción de la matriz de integración en §8.

---

### 2.7 Stakeholders

El RB afecta a múltiples actores con intereses distintos sobre seguridad, operación, integración, mantenimiento y certificación. La arquitectura debe responder a estos stakeholders sin confundir sus roles ni sus niveles de autoridad.

#### 2.7.1 Tripulación / operador

La tripulación o el operador representa el stakeholder operacional primario en sistemas tripulados o supervisados. Sus intereses principales son:

* comprensibilidad del comportamiento del RB;
* predictibilidad de las recomendaciones o acciones mediadas;
* disponibilidad de información de estado y degradación;
* ausencia de comportamientos opacos o inesperados;
* preservación de autoridad humana cuando aplique.

Desde el punto de vista arquitectónico, esto implica que el RB debe ofrecer: estados observables, outputs interpretables, alertas y degradaciones trazables, y mecanismos de override o priorización humana cuando estén definidos por la arquitectura global.

#### 2.7.2 Mantenimiento e ingeniería de soporte

Este stakeholder necesita que el RB produzca evidencia útil para diagnosis, mantenimiento predictivo, investigación de fallos y continuidad operativa. Sus intereses son:

* acceso a telemetría contextualizada;
* logs coherentes con el ciclo cognitivo;
* eventos de fallo, inhibición y fallback;
* capacidad de correlación entre sensores, decisiones y outcomes.

Por tanto, el RB debe incorporar trazabilidad suficiente para soportar post-analysis y troubleshooting sin comprometer la operación en tiempo real.

#### 2.7.3 Autoridad de diseño / arquitectura del sistema

La autoridad de diseño necesita que el RB sea: coherente con la arquitectura global, modular y descomponible, verificable y gobernable, integrable con buses, particiones y contratos existentes, y defendible frente a revisiones técnicas y de safety.

Para este stakeholder, el documento debe ofrecer una definición rigurosa de límites, interfaces, asignaciones funcionales y dependencias.

#### 2.7.4 Safety / AI assurance / certification stakeholders

Estos actores requieren que el RB pueda analizarse en términos de: criticidad funcional, admisibilidad de decisiones, segregación de autoridad, tratamiento de incertidumbre, modos degradados, enforcement de restricciones, verificabilidad y trazabilidad.

La existencia de $\Psi$ y $\Omega$ tiene aquí una importancia central, ya que proporciona un marco explícito para confidence assessment y governance gating.

#### 2.7.5 Operaciones de misión

Las funciones de misión y coordinación operacional necesitan del RB: adaptación a contexto cambiante, optimización bajo restricciones, priorización entre objetivos operativos, y degradación ordenada cuando recursos o condiciones se deterioran.

Esto exige que la arquitectura soporte decisiones contextuales sin comprometer la jerarquía de seguridad.

#### 2.7.6 Entorno regulatorio / autoridad certificadora

Aunque no interactúe directamente con el RB en tiempo real, la autoridad certificadora constituye un stakeholder determinante. Sus intereses se centran en: claridad de límites funcionales, no ambigüedad de autoridad, trazabilidad de funciones críticas, control del aprendizaje y de la adaptabilidad, y evidencia de cumplimiento documental y de assurance.

La arquitectura aquí definida debe facilitar futuras actividades de compliance y argumentación certificable.

---

### 2.8 Vista contextual integrada

La relación entre RB, sistemas externos y stakeholders puede resumirse como una arquitectura de mediación entre observación, control y gobernanza. El RB no existe aislado; se sitúa en un tejido técnico-organizativo donde cada interfaz implica no solo intercambio de datos, sino también restricciones de autoridad y responsabilidad.

```mermaid
flowchart TB
    subgraph Stakeholders
        Crew[Tripulación / Operador]
        Maint[Mantenimiento]
        Design[Design Authority]
        Safety[Safety / AI Assurance]
        Cert[Autoridad certificadora]
        Mission[Operaciones de misión]
    end

    subgraph External_Systems
        Sensors[Sensores multimodales]
        FADEC[FADEC / Control propulsivo]
        AEHCS[AEHCS]
        PFCS[PFCS / SFCS]
        HEU[Heuritmática]
        QPS[QPS / QSM]
        DATA[IP4MLP / GPGM-MLP]
    end

    RB[Robotics Brain]

    Sensors --> RB
    FADEC <--> RB
    AEHCS <--> RB
    PFCS <--> RB
    HEU <--> RB
    QPS <--> RB
    DATA <--> RB

    Crew -. supervisión/uso .-> RB
    Maint -. diagnóstico/trazas .-> RB
    Design -. definición/gobernanza .-> RB
    Safety -. assurance/restricciones .-> RB
    Cert -. compliance/evidencia .-> RB
    Mission -. objetivos/prioridades .-> RB
```

---

### 2.9 Implicaciones arquitectónicas derivadas del contexto

Del contexto descrito se derivan las siguientes implicaciones para el resto del documento:

1. El RB debe modelarse como **arquitectura gobernada**, no como agente autónomo ilimitado.
2. Toda interfaz externa relevante debe definirse mediante contrato explícito de datos, tiempo y autoridad.
3. La seguridad no puede tratarse como atributo adicional, sino como principio estructural del diseño.
4. La integración con motores heurísticos, optimizadores o servicios avanzados debe quedar subordinada a confidence assessment y governance enforcement.
5. La trazabilidad hacia mantenimiento, assurance y certificación debe estar presente desde la arquitectura base.
6. La distinción entre funciones lógicas, contratos de interfaz y despliegue físico deberá mantenerse a lo largo de §4 a §10.

### 2.10 Transición a la formalización

Con este contexto establecido, la **§3 Formalización Matemática del Robotics Brain** define el modelo formal del sistema mediante los estados $S(t)$, $P(t)$, $D(t)$, $A(t)$, $L(t)$ y los operadores $\Phi$, $\Pi$, $\Gamma$, $\Lambda$, $\Psi$ y $\Omega$. Las secciones posteriores reinterpretarán esa formalización en términos de arquitectura, componentes, interfaces, seguridad y despliegue.

---

## 3. Formalización Matemática del Robotics Brain (RB)

En esta sección definimos formalmente la arquitectura funcional del *Robotics Brain* (RB) como un sistema cognitivo compuesto por operadores interconectados que transforman observaciones multimodales en acciones óptimas bajo restricciones operativas. La notación se apoya en espacios de estados bien definidos y operadores de mapeo, lo que permite un análisis riguroso y una implementación modular.

### 3.1 Estado Cognitivo Robótico

Sea el tiempo discreto $t \in \mathbb{N}$. El estado cognitivo completo del sistema robótico se representa mediante la tupla:

$$
\mathcal{B}(t) = \langle S(t), P(t), D(t), A(t), L(t) \rangle,
$$

donde cada componente pertenece a un espacio de estados específico:

- $S(t) \in \mathcal{S}$: estado de sensado multimodal,
- $P(t) \in \mathcal{P}$: estado perceptivo-fusional,
- $D(t) \in \mathcal{D}$: estado decisional,
- $A(t) \in \mathcal{A}$: estado de acción ejecutiva,
- $L(t) \in \mathcal{L}$: estado de aprendizaje/adaptación.

Esta tupla constituye la memoria de trabajo cognitiva del robot en cada instante.

### 3.2 Espacio de Sensado

El vector de observación multimodal se define sobre un producto cartesiano de subespacios sensoriales:

$$
\mathcal{S} = \mathcal{S}_{\text{temp}} \times \mathcal{S}_{\text{vib}} \times \mathcal{S}_{\text{vis}} \times \mathcal{S}_{\text{lidar}} \times \mathcal{S}_{\text{ac}} \times \mathcal{S}_{\text{tele}},
$$

de modo que $S(t) = (s_{\text{temp}}(t), s_{\text{vib}}(t), s_{\text{vis}}(t), s_{\text{lidar}}(t), s_{\text{ac}}(t), s_{\text{tele}}(t))$. Cada subespacio capta una modalidad específica (térmica, vibracional, visual, LiDAR, acústica, telemétrica), permitiendo un tratamiento algebraico de la información sensorial.

### 3.3 Percepción y Fusión Cognitiva

La percepción integra los datos sensoriales con la memoria contextual $M(t) \in \mathcal{M}$ y el historial operativo $H(t) \in \mathcal{H}$ mediante el operador de percepción $\Phi$:

$$
P(t) = \Phi\big(S(t), M(t), H(t)\big), \quad \Phi : \mathcal{S} \times \mathcal{M} \times \mathcal{H} \to \mathcal{P}.
$$

El resultado $P(t)$ es una representación latente estructurada del entorno y del estado interno, que incluye objetos, relaciones, incertidumbres y una primera estimación de la confianza. A efectos doctrinales, $P(t)$ debe interpretarse como un **esquema de evidencia perceptiva revalidada**: la evidencia observacional ya fusionada, contrastada entre modalidades y reconciliada con memoria e historial, pero todavía distinta de la estructuración contextual y de la formulación de hipótesis.

#### 3.3.1 Prioridad semántica entre evidencia perceptiva y estructura contextual

La formulación del espacio de hipótesis del Robotics Brain se mantiene como:

$$
Y_{\mathrm{cand}}(\mathbf{r}, t) = \Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big).
$$

Sin embargo, esta expresión no debe interpretarse como simétrica respecto de $P$ y $Z_c$. A efectos doctrinales y arquitectónicos, ambos términos cumplen funciones distintas:

* $P(\mathbf{r}, t)$ suministra la evidencia perceptiva derivada de la observación fusionada y revalidada del entorno y del sistema.
* $Z_c(\mathbf{r}, t)$ suministra la estructura contextual operativa que hace la hipótesis interpretable, situable y operable dentro del modo, misión, entorno y restricciones activas.

En consecuencia, el operador $\Xi$ debe entenderse como un operador de formulación de hipótesis **contextualmente estructurada** y **perceptivamente evidenciada**.

#### 3.3.2 Interpretación funcional de la hipótesis

Bajo esta semántica:

* la percepción no organiza por sí sola el espacio de hipótesis;
* el contexto no sustituye la evidencia;
* la hipótesis resulta de una composición en la que el contexto da forma operativa a la evidencia disponible.

Dicho con mayor precisión, la convención interpretativa del operador es:

$$
\Xi : \big(P, Z_c, K, R_h\big) \mapsto Y,
$$

donde:

* $P$: fuente de soporte observacional;
* $Z_c$: marco de estructuración, priorización y operabilidad;
* $K$: conocimiento de dominio;
* $R_h$: reglas de formulación y poda.

#### 3.3.3 Asimetría semántica y trazabilidad causal de hipótesis

La dependencia de $\Xi$ respecto de $P$ y $Z_c$ debe considerarse causalmente asimétrica. En particular, el Robotics Brain adopta la siguiente prioridad semántica:

* $P(\mathbf{r}, t)$ aporta qué ha sido observado o inferido perceptivamente;
* $Z_c(\mathbf{r}, t)$ determina cómo debe interpretarse esa evidencia dentro del contexto operativo;
* $Y_{\mathrm{cand}}(\mathbf{r}, t)$ expresa hipótesis formuladas sobre esa base evidencial ya estructurada;
* $D_{\mathrm{cand}}(\mathbf{r}, t)$ se construye a partir de hipótesis ya situadas y operables.

Por tanto, la ecuación anterior no equivale a una agregación indiferenciada de argumentos. Su lectura correcta es: la hipótesis se formula sobre evidencia perceptiva, pero solo se vuelve operacionalmente significativa cuando el *embedding* contextual la estructura y la hace tratable para decisión.

Toda hipótesis relevante deberá poder trazarse explícitamente hacia:

* la evidencia perceptiva que la soporta;
* el contexto operativo que la estructura;
* las reglas y conocimiento de dominio que permiten su formulación.

Se define por tanto una traza causal de hipótesis:

$$
τ_Y(y_i) = \big(E_P(y_i), E_{Z_c}(y_i), E_K(y_i), E_{R_h}(y_i)\big),
$$

donde:

* $E_P(y_i)$ identifica la evidencia perceptiva de soporte;
* $E_{Z_c}(y_i)$ identifica el *embedding* contextual que estructura la hipótesis;
* $E_K(y_i)$ identifica conocimiento o modelo de dominio aplicado;
* $E_{R_h}(y_i)$ identifica reglas de formulación o poda usadas.

Esta traza es obligatoria para toda hipótesis que participe en decisión operativa, *fallback*, degradación o justificación posterior.

### 3.4 Decisión con Restricciones

La decisión se obtiene a partir de la evidencia perceptiva revalidada, del *embedding* contextual operativo y del espacio de hipótesis admisibles. A nivel funcional, la secuencia previa a la decisión se expresa como:

$$
Z_c(\mathbf{r}, t) = E_c\big(P(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t), C_{\mathrm{ctx}}(\mathbf{r}, t)\big),
$$

$$
Y_{\mathrm{adm}}(\mathbf{r}, t) = \Upsilon\big(Y_{\mathrm{cand}}(\mathbf{r}, t), Q_Y(\mathbf{r}, t), C_h(\mathbf{r}, t)\big).
$$

La decisión candidata se obtiene entonces aplicando el operador $\Pi$ sobre el estado perceptivo, el contexto estructurado, las hipótesis admisibles, los parámetros adaptativos $\Theta(t) \in \Theta$, las reglas heurísticas $R \in \mathcal{R}$ y las restricciones operativas $C$:

$$
D_{\mathrm{cand}}(\mathbf{r}, t) = \Pi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), Y_{\mathrm{adm}}(\mathbf{r}, t), \Theta(t), R, C(\mathbf{r}, t)\big),
$$

$$
\Pi : \mathcal{P} \times \mathcal{Z}_c \times \mathcal{Y} \times \Theta \times \mathcal{R} \times \mathcal{C} \to \mathcal{D}.
$$

Para sistemas críticos, descomponemos $C$ en tres categorías:

- $C_{\text{safety}}$: límites inviolables de seguridad (envelope dinámico, distancias mínimas, límites térmicos),
- $C_{\text{mission}}$: objetivos y reglas de la misión (prioridades, zonas prohibidas, hitos),
- $C_{\text{resource}}$: restricciones de recursos (energía, capacidad computacional, latencia, ancho de banda).

Esta separación garantiza que la seguridad prevalezca sobre la optimización de recursos o el cumplimiento de la misión.

### 3.5 Acción Ejecutable

La decisión abstracta se traduce en comandos físicos mediante el operador $\Gamma$, que considera el estado interno $X(t) \in \mathcal{X}$ y los controles disponibles $U(t) \in \mathcal{U}$:

$$
A(t) = \Gamma\big(D(t), X(t), U(t)\big), \quad \Gamma : \mathcal{D} \times \mathcal{X} \times \mathcal{U} \to \mathcal{A}.
$$

Aquí $A(t)$ representa la señal de control real (velocidades, pares, posiciones de actuadores) que se envía a la planta.

### 3.6 Aprendizaje Continuo

El aprendizaje adaptativo actualiza el estado de aprendizaje $L(t)$ en función de la experiencia reciente y una señal de evaluación $R_t \in \mathbb{R}$ (recompensa, penalización, éxito/fallo):

$$
L(t+1) = \Lambda\big(L(t), S(t), P(t), D(t), A(t), R_t\big), \quad \Lambda : \mathcal{L} \times \mathcal{S} \times \mathcal{P} \times \mathcal{D} \times \mathcal{A} \times \mathbb{R} \to \mathcal{L}.
$$

Para garantizar la certificabilidad, el operador $\Lambda$ puede operar en dos modos:

- $\Lambda_{\text{online}}$: adaptación limitada durante la misión (p.ej., ajuste de parámetros dentro de cotas seguras),
- $\Lambda_{\text{offline}}$: reentrenamiento o recalibración fuera de línea, sujeto a validación formal.

### 3.7 Función Objetivo Operativa

En cada instante, la acción óptima $u_t^*$ se selecciona maximizando una función de utilidad $J(u,t)$ sujeta a restricciones:

$$u_t^* = \text{arg max}_{u \in U(t)} J(u,t)$$

con

$$
J(u,t) = \alpha \, \mathrm{Safe}(u,t) + \beta \, \mathrm{Eff}(u,t) + \gamma \, \mathrm{PredGain}(u,t) + \eta \, \mathrm{MissionValue}(u,t) - \delta \, \mathrm{Risk}(u,t) - \epsilon \, \mathrm{Energy}(u,t) - \zeta \, \mathrm{Latency}(u,t),
$$

sujeto a:

$$
g_i(u, X(t)) \le 0,\quad i = 1,\dots,m \quad \text{(restricciones de desigualdad: límites térmicos, consumo, distancia, etc.)},
$$

$$
h_j(u, X(t)) = 0,\quad j = 1,\dots,n \quad \text{(restricciones de igualdad: balance cinemático, sincronización, etc.)}.
$$

En aplicaciones donde la seguridad es crítica, se prefiere una formulación multiobjetivo con jerarquías explícitas:

1. **Factibilidad de seguridad**: $\mathrm{Safe}(u,t)$ debe satisfacer $C_{\text{safety}}$ como *hard constraint*.
2. **Admisibilidad de misión**: $\mathrm{MissionValue}(u,t)$ debe cumplir $C_{\text{mission}}$.
3. **Optimización de recursos**: minimización de energía y latencia.
4. **Actualización de aprendizaje**: solo si no compromete los niveles anteriores.

### 3.8 Capas de Confianza y Gobernanza

Para entornos de alta integridad, se introducen dos operadores adicionales:

- **Estimación de confianza**:

$$
Q(t) = \Psi(P(t), D(t)), \quad \Psi : \mathcal{P} \times \mathcal{D} \to \mathcal{Q},
$$

donde $Q(t)$ cuantifica la incertidumbre, la calidad de la inferencia y la detectabilidad de anomalías.

- **Gobernanza y autorización**:

$$
V(t) = \Omega(D(t), A_{\text{cand}}(t), C, N), \quad \Omega : \mathcal{D} \times \mathcal{A} \times \mathcal{C} \times \mathcal{N} \to \mathcal{V},
$$

con $N$ representando normas certificables. La acción final se obtiene como:

$$
A_{\text{cand}}(t) = \Gamma(D(t), X(t), U(t)), \quad A(t) = \Omega(A_{\text{cand}}(t), C, N, Q(t)).
$$

Esta capa de *gating* asegura que ninguna acción viole las reglas de seguridad o las normas operativas, incluso ante fallos en la decisión.

### 3.9 Resumen de la Arquitectura

La secuencia completa de operaciones se resume en:

$$
S(t) \xrightarrow{\Phi} P(t) \xrightarrow{E_c} Z_c(t) \xrightarrow{\Xi} Y_{\mathrm{cand}}(t) \xrightarrow{\Upsilon} Y_{\mathrm{adm}}(t) \xrightarrow{\Pi} D(t) \xrightarrow{\Gamma} A(t) \xrightarrow{\text{ejecución}} \text{planta},
$$

En esta cadena, $P(t)$ aporta la evidencia perceptiva revalidada, $Z_c(t)$ aporta estructura operativa contextual, $Y_{\mathrm{adm}}(t)$ aporta el soporte abductivo admisible de la decisión y $D(t)$ no debe interpretarse como derivado de percepción aislada. El lazo de aprendizaje $\Lambda$ actualiza $L(t)$ y realimenta los bloques de percepción, contexto e inferencia decisional. La integración de los operadores $\Psi$ y $\Omega$ añade las capas de confianza y gobernanza necesarias para aplicaciones certificables.

Esta formalización constituye una base matemática sólida para el diseño, verificación e implementación de sistemas robóticos autónomos en dominios de alta exigencia, como la aeronáutica, la automoción o la robótica industrial.

---

### Referencias de la Formalización

1. Albus, J. S. (1991). *Outline for a theory of intelligence*. IEEE Transactions on Systems, Man, and Cybernetics.
2. Brooks, R. A. (1986). *A robust layered control system for a mobile robot*. IEEE Journal on Robotics and Automation.
3. IEEE-RAS (2020). *Ethically Aligned Design for Autonomous Systems*.
4. DO-178C / ED-12C, *Software Considerations in Airborne Systems and Equipment Certification*.

---

## 4. TLA — Top Level Architecture

### 4.1 Propósito de la arquitectura de alto nivel

La **Top Level Architecture (TLA)** del Robotics Brain (RB) define la estructura lógica de referencia mediante la cual el sistema transforma observaciones multimodales en decisiones y acciones gobernadas. Su finalidad es proporcionar una vista arquitectónica unificada, comprensible y trazable que conecte:

* la formalización matemática de §3;
* la descomposición funcional de componentes de §5;
* la definición de interfaces de §6;
* los flujos operativos de §7;
* las restricciones de seguridad y runtime de §9–§10.

La TLA no representa todavía la asignación física a nodos de cómputo, buses o particiones runtime. Su función es capturar la **organización lógica del RB** y fijar los límites entre percepción, decisión, acción y gobernanza.

---

### 4.2 Principio estructural

La arquitectura del RB se organiza en **seis capas funcionales** con varios concerns transversales. Esta organización responde al principio de separación entre:

1. **captura de realidad**,
2. **construcción de evidencia perceptiva revalidada**,
3. **estructuración contextual y formulación de hipótesis**,
4. **selección de decisión**,
5. **traducción a efecto ejecutable**,
6. **admisibilidad, supervisión y enforcement**.

La secuencia funcional base puede expresarse como:

$$
S \rightarrow P \rightarrow Z_c \rightarrow Y \rightarrow D \rightarrow A
$$

pero dicha secuencia solo es válida en términos operativos si está atravesada por:

* memoria ($M$),
* historial ($H$),
* aprendizaje ($\Lambda$),
* estimación de confianza ($\Psi$),
* gobernanza ($\Omega$),
* restricciones ($C$).

En consecuencia, la TLA debe entenderse como una arquitectura **estratificada y gobernada**, no como una simple cadena lineal de procesamiento.

---

### 4.3 Capas arquitectónicas

#### 4.3.1 Layer 1 — Sensing

La primera capa agrupa todas las funciones de adquisición y normalización inicial de señales procedentes del entorno, del sistema físico y de los canales de telemetría. Su objeto es proporcionar una base observacional consistente para el resto del RB.

Entradas típicas: temperatura, vibración, visión, lidar, acústica, telemetría interna, estados de disponibilidad de subsistemas, flags de salud o degradación.

Responsabilidades principales:

* captura de señales;
* alineamiento temporal preliminar;
* validación básica de integridad;
* tagging de origen, timestamp y calidad;
* detección de pérdida, ruido o inconsistencia primaria.

Esta capa corresponde al dominio de $S(t)$ definido en §3. No genera decisiones ni interpreta semánticamente el entorno más allá de la estructuración inicial de las observaciones.

---

#### 4.3.2 Layer 2 — Perception & State Estimation

La segunda capa transforma señales en una representación perceptiva utilizable por las capas posteriores. Está asociada principalmente al operador $\Phi$, e incorpora memoria contextual ($M$) e historial operativo ($H$) para revalidar la evidencia observacional.

Responsabilidades principales:

* fusión multimodal;
* filtrado y reconciliación de observaciones;
* extracción de features;
* construcción de estado latente;
* revalidación de consistencia temporal e intermodal;
* detección de patrones y anomalías observacionales;
* enriquecimiento mediante memoria e historial.

Su salida es $P(t)$, entendido como estado perceptivo estructurado y revalidado del sistema y del entorno. Esta capa constituye la transición desde "datos sensoriales" a "base evidencial interpretable". No formula hipótesis ni organiza por sí sola el contexto operativo de decisión.

---

#### 4.3.3 Layer 3 — Hypothesis Formulation & Operational Context Embedding

La tercera capa transforma la evidencia perceptiva revalidada en un espacio de hipótesis operacionalmente tratable. Está asociada a los operadores $E_c$, $\Xi$ y $\Upsilon$, que convierten $P(t)$ en *embedding* contextual, generan hipótesis candidatas y podan dichas hipótesis hasta un conjunto admisible.

Responsabilidades principales:

* construir $Z_c(t)$ como representación contextual situada;
* integrar memoria, historial, modo, misión y restricciones activas en la estructuración contextual;
* formular hipótesis contextualmente estructuradas sobre evidencia perceptiva revalidada;
* evaluar compatibilidad, consistencia y operabilidad de hipótesis;
* podar el espacio de hipótesis hacia un conjunto admisible para decisión;
* emitir metadatos de soporte causal y trazabilidad para $\Psi$, $\Pi$ y $\Omega$.

Su salida no es todavía una decisión, sino un espacio de hipótesis admisibles $Y_{\mathrm{adm}}(t)$ soportadas por una traza causal explícita hacia $P(t)$ y $Z_c(t)$. Esta capa constituye el puente abductivo entre percepción situada y decisión gobernada.

---

#### 4.3.4 Layer 4 — Decision & Optimization

La cuarta capa implementa la selección de cursos de acción admisibles en función del estado perceptivo, del contexto estructurado, de las hipótesis admisibles, de los parámetros adaptativos y de las restricciones operativas. Está asociada principalmente al operador $\Pi$.

Responsabilidades principales:

* evaluación de opciones;
* optimización multiobjetivo;
* aplicación de políticas adaptativas;
* razonamiento heurístico;
* priorización por valor de misión;
* balance entre eficiencia, riesgo, energía y latencia;
* preparación de decisiones candidatas.

Esta capa produce $D(t)$, que representa una decisión lógica o conjunto de acciones candidatas, pero aún no una acción ejecutable autorizada. Su lectura correcta exige que $D(t)$ derive de hipótesis ya contextualizadas y no de evidencia perceptiva aislada.

La capa puede interactuar con servicios externos como Heuritmática o QPS/QSM, siempre bajo contrato explícito y sin bypass de governance.

---

#### 4.3.5 Layer 5 — Action & Control Mediation

La quinta capa traduce decisiones lógicas en acciones físicamente ejecutables o en referencias operativas para sistemas externos. Está asociada principalmente al operador $\Gamma$.

Responsabilidades principales:

* traducción decisión–comando;
* selección de controles disponibles;
* adaptación al estado físico actual ($X(t)$);
* verificación de ejecutabilidad;
* serialización de outputs hacia buses o subsistemas externos;
* generación de comandos, referencias o recomendaciones operativas.

Esta capa produce $A(t)$, entendido como acción ejecutable o formalmente transmisible. Su papel es fundamental porque separa la decisión abstracta de la acción implementable dentro del sistema real. Aquí se sitúa la mediación entre cognición y control.

---

#### 4.3.6 Layer 6 — Governance, Safety & Assurance

La sexta capa actúa como envolvente de admisibilidad, enforcement, confianza y trazabilidad. Está asociada principalmente al operador $\Omega$, apoyado por $\Psi$.

Responsabilidades principales:

* verificación de restricciones;
* confidence assessment;
* command gating;
* enforcement de precedencia de seguridad;
* rechazo de salidas no admisibles;
* gestión de degradación y fallback;
* registro para auditabilidad y assurance;
* control de envelopes aprobados para adaptación.

Esta capa no es opcional ni decorativa: constituye la **barrera arquitectónica obligatoria** entre capacidad cognitiva y efecto operacional.

Formalmente, la acción candidata no debe considerarse válida hasta atravesar esta capa. Por ello, una lectura más rigurosa del flujo es:

$$
A_{\mathrm{cand}}(t) = \Gamma(D(t), X(t), U(t))
$$

$$
A(t) = \Omega(A_{\mathrm{cand}}(t), C, N, Q(t))
$$

donde:

* $C$ son restricciones,
* $N$ representa normas, authority rules o policy envelopes,
* $Q(t)$ es la estimación de confianza/calidad.

---

#### 4.3.7 Prioridad causal entre contexto, hipótesis y decisión

Aunque la formulación matemática de la hipótesis se mantiene como:

$$
Y_{\mathrm{cand}}(\mathbf{r}, t) = \Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big),
$$

la arquitectura adopta la siguiente interpretación doctrinal:

* $P(\mathbf{r}, t)$ aporta la base evidencial revalidada;
* $Z_c(\mathbf{r}, t)$ organiza, soporta y hace operable esa base dentro del marco de misión, modo, entorno y restricciones;
* $Y_{\mathrm{cand}}(\mathbf{r}, t)$ constituye el espacio de hipótesis contextualmente estructuradas;
* $D_{\mathrm{cand}}(\mathbf{r}, t)$ debe derivarse de hipótesis ya contextualizadas, no de evidencia perceptiva aislada.

La cadena arquitectónica de alto nivel debe leerse así:

$$
P(\mathbf{r}, t) \rightarrow Z_c(\mathbf{r}, t) \rightsquigarrow Y_{\mathrm{cand}}(\mathbf{r}, t) \rightarrow D_{\mathrm{cand}}(\mathbf{r}, t).
$$

En esta lectura, $P$ aporta contenido observacional, $Z_c$ aporta estructuración y operabilidad, $Y$ actúa como puente abductivo y $D$ solo es doctrinalmente admisible cuando puede trazarse causalmente a esa secuencia.

Toda decisión operacionalmente relevante deberá ser trazable, como mínimo, a:

* la hipótesis o conjunto de hipótesis que la soportan;
* el *embedding* contextual que estructuró dichas hipótesis;
* la evidencia perceptiva sobre la que esas hipótesis fueron formuladas;
* las restricciones activas que condicionaron la transición a decisión.

Se define por tanto una traza causal de decisión:

$$
τ_D(d_j) = \big(E_Y(d_j), E_{Z_c}(d_j), E_P(d_j), E_C(d_j)\big),
$$

donde:

* $E_Y(d_j)$ identifica las hipótesis de soporte;
* $E_{Z_c}(d_j)$ identifica el contexto estructurante;
* $E_P(d_j)$ identifica la evidencia perceptiva subyacente;
* $E_C(d_j)$ identifica restricciones activas de decisión.

Esta trazabilidad es obligatoria para decisiones nominales, decisiones degradadas, activación de *fallback*, rechazo de candidatos y argumentación de *assurance* o análisis posterior.

---

### 4.4 Concerns transversales

La TLA no se agota en las seis capas. Existen elementos transversales que afectan múltiples niveles de la arquitectura y deben modelarse explícitamente.

#### 4.4.1 Learning ($\Lambda$)

El aprendizaje opera como concern transversal porque recibe información de varias capas y puede modificar parámetros, modelos o comportamientos futuros. No debe interpretarse como un sexto bloque secuencial, sino como un lazo adaptativo que observa el ciclo completo.

Interviene sobre: percepción, estructuración contextual, formulación de hipótesis, decisión, confidence calibration, tuning de políticas, actualización contextual.

Su operación debe distinguir entre:

* aprendizaje online acotado,
* aprendizaje offline sujeto a validación.

#### 4.4.2 Confidence ($\Psi$)

La estimación de confianza atraviesa la percepción, la hipótesis, la decisión y la gobernanza. Su función es cuantificar la calidad, robustez o incertidumbre de: observaciones, fusiones, *embeddings* contextuales, hipótesis candidatas o admisibles, propuestas externas y decisiones candidatas.

$\Psi$ no debe verse como una salida informativa secundaria; en sistemas críticos condiciona directamente el gating y la degradación.

#### 4.4.3 Memory ($M$)

La memoria contextual soporta a $\Phi$, $E_c$, $\Pi$ y $\Lambda$. Puede incluir: estados previos relevantes, configuraciones vigentes, mapas internos, perfiles de entorno, datos contextuales operativos.

Su función es evitar que el RB opere como procesador puramente instantáneo.

#### 4.4.4 History ($H$)

El historial operativo representa la dimensión temporal acumulada del comportamiento del sistema. Se utiliza para: correlación de eventos, diagnóstico, tendencias, evaluación post-misión, aprendizaje, recalibración y estructuración contextual de hipótesis.

Mientras $M$ actúa como memoria activa contextual, $H$ representa continuidad histórica estructurada.

#### 4.4.5 Constraints ($C$)

Las restricciones actúan sobre todas las capas decisionales y de ejecución. Su jerarquía se desarrollará formalmente en §9, pero la TLA ya asume que existe precedencia estricta:

$$
C_{\mathrm{safety}} \succ C_{\mathrm{mission}} \succ C_{\mathrm{resource}}
$$

Ninguna optimización, aprendizaje o ajuste puede violar esta relación de precedencia.

#### 4.4.6 Traceability, Telemetry and Audit

La trazabilidad no es una función posterior al hecho, sino una propiedad arquitectónica transversal. Deben quedar registrables: inputs relevantes, salidas perceptivas, decisiones candidatas, niveles de confianza, acciones rechazadas o aceptadas, transiciones de modo, activación de fallback o degradación.

Esto sirve a mantenimiento, safety, assurance y compliance.

#### 4.4.7 Time Synchronization

Dado que el RB integra múltiples dominios sensoriales y operativos, la sincronización temporal es una preocupación transversal crítica. Debe garantizarse: consistencia de timestamp, tratamiento de stale data, alineamiento entre señales heterogéneas, coherencia temporal en fusión y decisión.

Sin una base temporal fiable, la percepción multimodal y la validación de decisiones quedan comprometidas.

---

### 4.5 Vista lógica integrada

La siguiente vista resume la organización en capas y los concerns transversales del RB.

```mermaid
flowchart LR
    subgraph L1["Layer 1 — Sensing"]
        S1[Temp]
        S2[Vibration]
        S3[Vision]
        S4[Lidar]
        S5[Acoustic]
        S6[Telemetry]
    end

    subgraph L2["Layer 2 — Perception & State Estimation"]
        PHI["Φ — Multimodal Fusion"]
        P["P(t) — Revalidated Perceptual Evidence"]
    end

    subgraph L3["Layer 3 — Hypothesis Formulation & Operational Context Embedding"]
        EC["E_c — Context Embedding"]
        ZC["Z_c(t) — Operational Context"]
        XI["Ξ — Hypothesis Formulation"]
        YC["Y_cand(t) — Candidate Hypotheses"]
        UPS["Υ — Hypothesis Pruning"]
        YA["Y_adm(t) — Admissible Hypotheses"]
    end

    subgraph L4["Layer 4 — Decision & Optimization"]
        PI["Π — Decision Engine"]
        D["D(t) — Candidate Decision"]
    end

    subgraph L5["Layer 5 — Action & Control Mediation"]
        GAMMA["Γ — Decision-to-Action Translator"]
        AC["A_cand(t) — Candidate Action"]
    end

    subgraph L6["Layer 6 — Governance, Safety & Assurance"]
        PSI["Ψ — Confidence / Uncertainty"]
        OMEGA["Ω — Governance / Gating / Enforcement"]
        A["A(t) — Admissible Action"]
    end

    S1 --> PHI
    S2 --> PHI
    S3 --> PHI
    S4 --> PHI
    S5 --> PHI
    S6 --> PHI

    PHI --> P
    P --> EC
    EC --> ZC
    P --> XI
    ZC --> XI
    XI --> YC
    YC --> UPS
    UPS --> YA
    YA --> PI
    PI --> D
    D --> GAMMA
    GAMMA --> AC
    P --> PSI
    ZC --> PSI
    YA --> PSI
    D --> PSI
    AC --> OMEGA
    PSI --> OMEGA
    OMEGA --> A

    M["Memory M"] -. contextual support .-> PHI
    M -. contextual support .-> EC
    H["History H"] -. operational history .-> PHI
    H -. operational history .-> EC
    L["Λ — Learning"] -. adaptation loop .-> PHI
    L -. adaptation loop .-> EC
    L -. adaptation loop .-> XI
    L -. adaptation loop .-> PI
    L -. adaptation loop .-> PSI
    C["Constraints C"] -. limits/rules .-> PI
    C -. limits/rules .-> UPS
    C -. limits/rules .-> OMEGA
```

---

### 4.6 Relación entre arquitectura lógica y formalización matemática

La TLA constituye la proyección arquitectónica de la formalización de §3. La correspondencia principal es la siguiente:

| Formalización §3 | Elemento TLA | Función arquitectónica |
|---|---|---|
| $S(t)$ | Layer 1 — Sensing | Observación multimodal |
| $\Phi(S,M,H)$ | Layer 2 — Perception & State Estimation | Fusión y revalidación de evidencia |
| $P(t)$ | Salida Layer 2 | Evidencia perceptiva revalidada |
| $E_c(P,M,H,C_{\mathrm{ctx}})$ | Layer 3 — Hypothesis Formulation & Operational Context Embedding | Construcción de contexto operativo |
| $Z_c(t)$ | Salida intermedia Layer 3 | Embedding contextual operativo |
| $\Xi(P,Z_c,K,R_h)$ | Layer 3 — Hypothesis Formulation & Operational Context Embedding | Formulación de hipótesis |
| $Y_{\mathrm{adm}}(t)$ | Salida Layer 3 | Hipótesis admisibles |
| $\Pi(P,Z_c,Y_{\mathrm{adm}},\Theta,R,C)$ | Layer 4 — Decision & Optimization | Decisión restringida y contextualizada |
| $D(t)$ | Salida Layer 4 | Decisión candidata |
| $\Gamma(D,X,U)$ | Layer 5 — Action & Control Mediation | Traducción a acción ejecutable |
| $A_{\mathrm{cand}}(t)$ | Salida intermedia Layer 5 | Acción candidata |
| $\Psi$ | Concern transversal / Layer 6 support | Confianza e incertidumbre |
| $\Omega$ | Layer 6 — Governance | Gating y admisibilidad |
| $A(t)$ | Salida final Layer 6 | Acción admisible |
| $\Lambda$ | Concern transversal | Aprendizaje y adaptación |

Esta tabla fija la continuidad entre modelo formal y arquitectura de sistema.

---

### 4.7 Principios de diseño derivados de la TLA

De la arquitectura de alto nivel se derivan los siguientes principios:

1. **Segregación funcional** — Percepción, decisión, traducción y gobernanza deben mantenerse distinguibles.
2. **Asimetría semántica explícita** — $P(t)$ aporta evidencia perceptiva revalidada y $Z_c(t)$ aporta estructura operativa; ambos no son intercambiables dentro de $\Xi$.
3. **No bypass de governance** — Ninguna decisión o propuesta externa alcanza efecto operacional sin pasar por $\Omega$.
4. **Separación entre decisión y acción** — $D(t)$ no equivale a $A(t)$; la ejecutabilidad y admisibilidad son pasos distintos.
5. **Aprendizaje subordinado** — $\Lambda$ nunca posee autoridad operativa directa.
6. **Confianza como variable de control** — $\Psi$ afecta admisibilidad, degradación, validación de hipótesis y fallback.
7. **Interfaces externas contractuales** — Los servicios externos enriquecen o condicionan, pero no sustituyen el núcleo gobernado del RB.
8. **Trazabilidad por diseño** — El RB debe ser auditable desde su propia estructura lógica, incluyendo las trazas $\tau_Y$ y $\tau_D$.

---

### 4.8 Implicaciones para las secciones siguientes

La TLA establece la base sobre la que se desarrollan las secciones posteriores:

* **§5** descompondrá cada operador y concern transversal en componentes arquitectónicos concretos;
* **§6** formalizará interfaces internas y externas;
* **§7** describirá los flujos de datos y control entre capas;
* **§9** impondrá la arquitectura de seguridad y enforcement sobre esta estructura;
* **§10** proyectará la TLA sobre runtime y despliegue físico.

### 4.9 Conclusión

La Top Level Architecture del RB define una arquitectura cognitiva estratificada, gobernada y trazable, donde la inteligencia operativa no se implementa como un bloque monolítico, sino como una secuencia de capacidades diferenciadas sometidas a control de confianza, restricciones y enforcement.

En consecuencia, el RB debe entenderse como una arquitectura cuyo valor no reside únicamente en decidir, sino en decidir **de forma admisible, explicable y operacionalmente segura**.

---

### 4.10 Multi-Objective Functions and Synthesis

#### 4.10.1 Purpose

The Robotics Brain does not optimize a single scalar objective. It operates under a **multi-objective decision regime** in which several partially competing criteria must be evaluated simultaneously, including: safety, mission accomplishment, efficiency, predictive gain, energy expenditure, latency, and residual risk.

The purpose of this section is to define how these objectives are represented, prioritized, and synthesized into an admissible decision or action.

---

#### 4.10.2 Multi-objective decision space

Let $u \in U(t)$ denote a candidate control, command, or decision variable admissible at time $t$. Define the objective vector:

$$
\mathbf{J}(u,t) = \Big[
J_{\mathrm{safety}}(u,t),\;
J_{\mathrm{mission}}(u,t),\;
J_{\mathrm{eff}}(u,t),\;
J_{\mathrm{pred}}(u,t),\;
-J_{\mathrm{risk}}(u,t),\;
-J_{\mathrm{energy}}(u,t),\;
-J_{\mathrm{latency}}(u,t)
\Big]
$$

where:

* $J_{\mathrm{safety}}$ measures preservation of safe operation;
* $J_{\mathrm{mission}}$ measures mission contribution or utility;
* $J_{\mathrm{eff}}$ measures operational efficiency;
* $J_{\mathrm{pred}}$ measures predictive or informational gain;
* $J_{\mathrm{risk}}$ measures residual operational or functional risk;
* $J_{\mathrm{energy}}$ measures energy/resource cost;
* $J_{\mathrm{latency}}$ measures time-to-effect or computational/actuation delay.

The minus signs indicate minimization objectives expressed in maximization form.

---

#### 4.10.3 Constrained formulation

The decision problem is first defined as a constrained admissibility problem:

$$
u_t^* \in \arg\max_{u \in U(t)} \mathbf{J}(u,t)
$$

subject to:

$$
g_i(u, X(t), C) \le 0, \quad i = 1, \dots, m
$$

$$
h_j(u, X(t), C) = 0, \quad j = 1, \dots, n
$$

where:

* $X(t)$ is the physical/system state;
* $C$ is the set of active constraints;
* $g_i$ are inequality constraints;
* $h_j$ are equality constraints.

These constraints encode non-negotiable bounds such as: structural or kinematic envelopes, thermal limits, actuator saturation, certification envelopes, resource ceilings, mission corridor limits.

---

#### 4.10.4 Hierarchical priority structure

In RB, the optimization is not purely compensatory. It is governed by a **strict hierarchical precedence**:

$$
C_{\mathrm{safety}} \succ C_{\mathrm{mission}} \succ C_{\mathrm{resource}}
$$

Accordingly, the multi-objective problem is solved in three successive layers:

**Layer 1 — Safety feasibility.** Find the feasible set:

$$
U_{\mathrm{safe}}(t) = \{u \in U(t) \mid C_{\mathrm{safety}}(u,t) \text{ is satisfied}\}
$$

If $U_{\mathrm{safe}}(t) = \varnothing$, the system must transition to fallback, degraded mode, or safe hold logic.

**Layer 2 — Mission admissibility.** Within the safe set, determine the mission-admissible subset:

$$
U_{\mathrm{adm}}(t) = \{u \in U_{\mathrm{safe}}(t) \mid C_{\mathrm{mission}}(u,t) \text{ is satisfied}\}
$$

**Layer 3 — Resource optimization.** Within the admissible set, optimize efficiency, energy, latency, and predictive gain:

$$
u_t^* \in \arg\max_{u \in U_{\mathrm{adm}}(t)} J_{\mathrm{resource\text{-}aware}}(u,t)
$$

This structure is preferable to naive weighted sums because it prevents unsafe or non-admissible actions from being selected due to favorable secondary metrics.

---

## 4.10.5 Scalarized operational form

For implementation purposes, the admissible optimization may be expressed through a scalarized objective:

$$
\begin{aligned}
J_{\mathrm{op}}(u,t) ={}&
\alpha,\mathrm{Safe}(u,t)

* \beta,\mathrm{MissionValue}(u,t)
* \gamma,\mathrm{Eff}(u,t)
* \eta,\mathrm{PredGain}(u,t) \
  &- \delta,\mathrm{Risk}(u,t)

- \epsilon,\mathrm{Energy}(u,t)
- \zeta,\mathrm{Latency}(u,t)
  \end{aligned}
  $$

with

$$
u_t^* = \underset{u \in U_{\mathrm{adm}}(t)}{\mathrm{arg,max}}, J_{\mathrm{op}}(u,t)
$$

where $\alpha,\beta,\gamma,\eta,\delta,\epsilon,\zeta \ge 0$ are tuning coefficients.

However, this scalarization is only valid after safety and mission admissibility have already been enforced. In other words, the optimization operates only on the admissible decision domain $U_{\mathrm{adm}}(t)$ and must not be interpreted as a substitute for prior constraint enforcement.

## 4.10.6 Pareto interpretation

From an architectural standpoint, candidate decisions can also be interpreted as elements of a Pareto set:

$$
\mathcal{P}^*(t)=
\{\,u \in U_{\mathrm{adm}}(t)\mid
\nexists\, v \in U_{\mathrm{adm}}(t)
\text{ such that }
\mathbf{J}(v,t) \succ \mathbf{J}(u,t)\,\}
$$

where $\succ$ denotes Pareto dominance.

This interpretation is useful when:

* multiple actions are similarly admissible,
* operator choice or supervisory arbitration is required,
* external optimizers provide several candidate solutions,
* confidence-aware selection must discriminate among near-equivalent options.

In this view, the scalarized criterion $J_{\mathrm{op}}(u,t)$ may be regarded as one practical selection rule over an already admissible and potentially Pareto-efficient candidate set, rather than as the sole architectural definition of decision optimality.

---

#### 4.10.7 Confidence-aware objective synthesis

The final operational objective must incorporate confidence and uncertainty. Let:

$$
Q(t) = \Psi(P(t), D(t), A_{\mathrm{cand}}(t))
$$

be the confidence or quality estimate. Then the effective utility may be modified as:

$$
J_{\mathrm{eff}}^{*}(u,t) = Q(u,t) \cdot J_{\mathrm{op}}(u,t)
$$

or, more conservatively:

$$
J_{\mathrm{eff}}^{*}(u,t) = J_{\mathrm{op}}(u,t) - \kappa \, \mathrm{Uncertainty}(u,t)
$$

where $\kappa \ge 0$ is a penalty factor.

This ensures that high nominal utility does not override low confidence or high uncertainty.

---

#### 4.10.8 Synthesis function

The synthesis step is the transformation of the admissible multi-objective evaluation into a single operationally valid output. Formally, define the synthesis operator:

$$
\Sigma : \mathcal{D}_{\mathrm{cand}} \times \mathcal{Q} \times \mathcal{C} \times \mathcal{N} \rightarrow \mathcal{D}_{\mathrm{adm}}
$$

such that:

$$
D_{\mathrm{adm}}(t) = \Sigma\big(D_{\mathrm{cand}}(t), Q(t), C, N\big)
$$

where:

* $D_{\mathrm{cand}}(t)$ is the set of candidate decisions generated by $\Pi$,
* $Q(t)$ is the confidence estimate from $\Psi$,
* $C$ is the active constraint set,
* $N$ is the set of governance or authority rules.

The synthesis operator performs: pruning of inadmissible candidates, confidence-based rejection or penalization, tie-breaking between Pareto-equivalent candidates, selection of a commandable decision, preparation for translation through $\Gamma$.

In this sense, synthesis is not equivalent to optimization alone. It is the **architectural closure** of optimization under governance.

---

#### 4.10.9 Decision-to-action synthesis chain

The full chain can therefore be written as:

$$
P(t) = \Phi(S(t), M(t), H(t))
$$

$$
D_{\mathrm{cand}}(t) = \Pi(P(t), \Theta(t), R, C)
$$

$$
Q(t) = \Psi(P(t), D_{\mathrm{cand}}(t))
$$

$$
D_{\mathrm{adm}}(t) = \Sigma(D_{\mathrm{cand}}(t), Q(t), C, N)
$$

$$
A_{\mathrm{cand}}(t) = \Gamma(D_{\mathrm{adm}}(t), X(t), U(t))
$$

$$
A(t) = \Omega(A_{\mathrm{cand}}(t), C, N, Q(t))
$$

This representation makes explicit that:

* optimization occurs in $\Pi$,
* confidence assessment occurs in $\Psi$,
* synthesis closes decision selection in $\Sigma$,
* governance enforcement remains active in $\Omega$.

---

#### 4.10.10 Architectural interpretation

Within the Top Level Architecture, **multi-objective functions** provide the evaluative structure of decision-making, while **synthesis** provides the mechanism by which those evaluations are transformed into one admissible operational outcome.

Accordingly:

* $\Pi$ generates and evaluates alternatives;
* $\Psi$ quantifies trustworthiness;
* $\Sigma$ selects the admissible decision form;
* $\Gamma$ translates it into executable form;
* $\Omega$ enforces final authority and safety gating.

This separation is important because it prevents conflation of: scoring, selecting, commanding, and authorizing.

> **Compact doctrinal statement:** The Robotics Brain does not maximize a single objective. It synthesizes a governed decision from a constrained multi-objective space, under explicit precedence of safety over mission and mission over resource efficiency.

---

## 5. Descripción de Componentes

### 5.1 Operador Φ — Percepción y Fusión Cognitiva

| Atributo | Valor |
| ---------- | ------- |
| **Responsabilidad** | Integrar datos multimodales con memoria contextual e historial para producir evidencia perceptiva revalidada del entorno |
| **Dominio** | $\Phi : \mathcal{S} \times \mathcal{M} \times \mathcal{H} \to \mathcal{P}_{\mathrm{rev}}$ |
| **Entradas** | $S(t)$ (6 subespacios sensoriales), $M(t)$ (memoria contextual), $H(t)$ (historial operativo) |
| **Salidas** | $P(\mathbf{r}, t)$ (evidencia perceptiva revalidada: objetos, relaciones, incertidumbres, conflicto e integridad) |
| **Estructura interna** | Pre-procesamiento por modalidad → fusión multi-sensor (filtro de Kalman extendido / redes de atención) → integración con memoria |
| **Requisitos computacionales** | ≤ 5 ms latencia por ciclo; GPU/FPGA para inferencia visual y LiDAR |
| **Nivel DAL** | DAL B (función que alimenta decisiones de seguridad) |
| **Modo degradado** | Fusión con subespacios disponibles; flag de confianza reducida a Ψ |

#### §5.1.1 Propósito y rol arquitectónico

$\Phi$ no posee autoridad de actuación ni capacidad de emisión directa de comandos. Su función es producir $P(\mathbf{r}, t)$ como **esquema de evidencia perceptiva revalidada**, que servirá como base evidencial del bloque $(E_c / \Xi / \Upsilon)$.

#### §5.1.4 Salidas

$$
P(\mathbf{r}, t) \in \mathcal{P}_{\mathrm{rev}}
$$

donde $\mathcal{P}_{\mathrm{rev}}$ denota el espacio de estados perceptivos revalidados.

La salida de $\Phi$ no debe interpretarse únicamente como estado perceptivo fusionado, sino como **evidencia perceptiva revalidada**, preparada para su estructuración contextual y uso hipótesis-dependiente.

#### §5.1.14 Interfaces internas y externas afectadas

* $(E_c / \Xi / \Upsilon)$: evidencia perceptiva revalidada $P(\mathbf{r}, t)$;
* $\Psi$: metadatos de calidad, conflicto e integridad;
* telemetría/traza: eventos de degradación perceptiva y salud del pipeline.

#### §5.1.16 Transición al siguiente componente

Una vez generado $P(\mathbf{r}, t)$, el Robotics Brain transfiere la responsabilidad al bloque **$(E_c / \Xi / \Upsilon)$**, encargado de construir el embedding contextual, formular hipótesis y determinar el subconjunto de hipótesis admisibles que servirá de base causal a la decisión.

### 5.2 Operador Π — Decision Engine

#### §5.2.1 Propósito y rol arquitectónico

El operador $\Pi$ constituye el componente responsable de transformar la base causal del Robotics Brain en un **conjunto de decisiones candidatas**, priorizadas y evaluadas bajo restricciones de seguridad, misión y recursos. Dentro de la TLA definida en §4, $\Pi$ implementa el núcleo funcional de la **Layer 4 — Decision & Optimization**.

Su misión es resolver, de forma controlada, explicable y trazable, la transición entre:

* una evidencia perceptiva revalidada $P(\mathbf{r}, t)$;
* un context embedding operacional $Z_c(\mathbf{r}, t)$;
* un conjunto de hipótesis admisibles $Y_{\mathrm{adm}}(\mathbf{r}, t)$;
* parámetros adaptativos $\Theta(t)$;
* reglas, heurísticas y políticas $R$;
* restricciones activas $C(\mathbf{r}, t)$;

y una salida de decisión candidata:

$$
D_{\mathrm{cand}}(\mathbf{r}, t)=\Pi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), Y_{\mathrm{adm}}(\mathbf{r}, t), \Theta(t), R, C(\mathbf{r}, t)\big)
$$

donde $D_{\mathrm{cand}}(\mathbf{r}, t)$ no representa todavía una acción autorizada ni directamente ejecutable, sino un **espacio de decisiones evaluadas** del que posteriormente deberán derivarse una decisión admisible, una acción candidata y, finalmente, una acción gobernada.

En esta formulación, $\Pi$ ya no razona únicamente sobre percepción, sino sobre una base causal compuesta por evidencia perceptiva revalidada, contexto operacional embebido e hipótesis admisibles.

$\Pi$ no debe confundirse con $\Gamma$ ni con $\Omega$. Su responsabilidad es **evaluar y seleccionar alternativas**; no traducirlas a comandos físicos ni autorizar su efecto operacional final.

---

#### §5.2.2 Definición funcional

Formalmente, $\Pi$ se define como un operador:

$$
\Pi:\mathcal{P}_{\mathrm{rev}}\times\mathcal{Z}_c\times\mathcal{Y}_{\mathrm{adm}}\times\Theta\times\mathcal{R}\times\mathcal{C}\rightarrow\mathcal{D}_{\mathrm{cand}}
$$

donde:

* $\mathcal{P}_{\mathrm{rev}}$ es el espacio de estados perceptivos revalidados;
* $\mathcal{Z}_c$ es el espacio de embeddings contextuales operativos;
* $\mathcal{Y}_{\mathrm{adm}}$ es el espacio de hipótesis admisibles;
* $\Theta$ es el espacio de parámetros adaptativos;
* $\mathcal{R}$ es el espacio de reglas, políticas y heurísticas;
* $\mathcal{C}$ es el espacio de restricciones activas;
* $\mathcal{D}_{\mathrm{cand}}$ es el espacio de decisiones candidatas.

A nivel arquitectónico, $\Pi$ debe cumplir simultáneamente seis funciones:

1. **integrar la base causal perceptivo-contextual-hipotética**;
2. **generar alternativas de decisión** compatibles con el estado actual;
3. **evaluar dichas alternativas** mediante funciones multiobjetivo;
4. **aplicar restricciones y precedencias** sobre el espacio decisional;
5. **priorizar o sintetizar candidatos** para consumo por $\Psi$, $\Sigma$ y $\Gamma$;
6. **emitir resultados trazables y justificables**.

---

#### §5.2.3 Entradas

Las entradas del operador $\Pi$ se agrupan en cinco clases.

##### A. Evidencia perceptiva revalidada $P(\mathbf{r}, t)$

Corresponde a la salida de $\Phi$ y constituye la base observacional del proceso decisional.

Puede incluir:

* estimaciones de estado físico;
* situación del entorno;
* objetos o eventos detectados;
* indicadores de observabilidad;
* inconsistencias sensoriales detectadas;
* metadatos de calidad perceptiva.

$P(\mathbf{r}, t)$ constituye la base factual sobre la que $\Pi$ razona.

##### B. Context embedding $Z_c(\mathbf{r}, t)$

Corresponde a la salida de $(E_c / \Xi / \Upsilon)$ y constituye el marco operacional que estructura la interpretación de la evidencia y la relevancia de hipótesis.

##### C. Hipótesis admisibles $Y_{\mathrm{adm}}(\mathbf{r}, t)$

Corresponde al subconjunto de hipótesis contextualmente estructuradas y operables sobre las que se soporta la decisión.

##### D. Parámetros adaptativos $\Theta(t)$

Incluyen parámetros que modulan la política decisional, por ejemplo:

* ponderaciones de objetivos;
* thresholds de sensibilidad;
* envelopes de decisión;
* perfiles de misión;
* tuning proveniente de aprendizaje validado;
* parámetros recibidos de servicios heurísticos externos.

$\Theta(t)$ no debe alterar la precedencia estructural de seguridad definida en la arquitectura.

##### E. Reglas y restricciones $(R, C(\mathbf{r}, t))$

Incluyen:

* reglas de operación;
* políticas de priorización;
* heurísticas de búsqueda;
* tablas de decisión;
* restricciones doctrinales;
* patrones de fallback decisional;
* envelopes lógicos aprobados por autoridad de diseño.

Además, incorporan restricciones operativas vigentes, tales como:

* $C_{\mathrm{safety}}$: límites de seguridad;
* $C_{\mathrm{mission}}$: objetivos y prioridades de misión;
* $C_{\mathrm{resource}}$: energía, latencia, cómputo, disponibilidad;
* límites estructurales o dinámicos;
* restricciones de autoridad o modo.

Estas reglas pueden ser internas al RB o provenir de configuraciones externas, pero deben entrar siempre como datos o contratos explícitos, no como dependencias opacas.

Las reglas y restricciones condicionan el espacio de decisión admisible y deben preservarse durante todo el proceso de evaluación.

---

#### §5.2.4 Salidas

La salida principal de $\Pi$ es un conjunto estructurado de decisiones candidatas:

$$
D_{\mathrm{cand}}(\mathbf{r}, t)=\{d_1(\mathbf{r}, t), d_2(\mathbf{r}, t), \dots, d_n(\mathbf{r}, t)\}\in\mathcal{D}_{\mathrm{cand}}
$$

Cada candidato $d_i(t)$ puede incluir, según implementación:

* tipo de decisión;
* prioridad;
* score multiobjetivo;
* racional sintético;
* precondiciones;
* coste estimado;
* impacto esperado;
* dependencia de contexto;
* flags de riesgo o sensibilidad.

Además de $D_{\mathrm{cand}}(t)$, $\Pi$ debe producir metadatos de soporte para $\Psi$, $\Sigma$ y $\Omega$, incluyendo:

* valoraciones parciales por objetivo;
* razones de descarte de alternativas;
* restricciones activadas;
* evidencia de pruning;
* huella del proceso de selección;
* indicadores de convergencia o estabilidad;
* señal de degradación decisional.

Estas salidas son esenciales para mantener la explicabilidad y la trazabilidad del motor de decisión.

---

#### §5.2.5 Responsabilidades internas

Las responsabilidades internas de $\Pi$ pueden descomponerse en las siguientes subfunciones.

##### a) Integración causal perceptivo-contextual-hipotética

* lectura conjunta de $P$, $Z_c$ y $Y_{\mathrm{adm}}$;
* evaluación de consistencia entre evidencia, contexto e hipótesis;
* preparación de base causal para decisión.

##### b) Interpretación operacional del estado perceptivo

* lectura de $P(t)$;
* contextualización frente a modo actual;
* derivación de variables de decisión;
* identificación de situaciones relevantes.

##### c) Generación de espacio de alternativas

* construcción de decisiones candidatas;
* recuperación de plantillas de respuesta;
* expansión heurística de opciones;
* filtrado preliminar por modo.

##### d) Evaluación multiobjetivo

* cálculo de seguridad esperada;
* estimación de valor de misión;
* evaluación de eficiencia;
* cálculo de riesgo residual;
* coste energético;
* coste temporal o latencia.

##### e) Aplicación de restricciones

* descarte de alternativas inviables;
* enforcement de precedencia $C_{\mathrm{safety}} \succ C_{\mathrm{mission}} \succ C_{\mathrm{resource}}$;
* verificación de compatibilidad con envelopes activos;
* verificación de autoridad y modo.

##### f) Priorización y síntesis preliminar

* ranking de decisiones;
* selección de candidatos dominantes;
* gestión de empates;
* generación de shortlist para evaluación posterior.

##### g) Preparación de salida decisional

* serialización de $D_{\mathrm{cand}}(\mathbf{r}, t)$;
* generación de racional resumido;
* publicación hacia $\Psi$ y cadena decisional posterior.

---

#### §5.2.6 Estructura interna de referencia

A nivel lógico, $\Pi$ puede descomponerse en el siguiente pipeline interno:

```mermaid
flowchart LR
    INP["P(r,t), Z_c(r,t), Y_adm(r,t), Θ(t), R, C(r,t)"] --> BASE["Causal Base Integration"]
    BASE --> INT["Operational Interpretation"]
    INT --> GEN["Candidate Generation"]
    GEN --> EVAL["Multi-Objective Evaluation"]
    EVAL --> CONS["Constraint Filtering"]
    CONS --> RANK["Ranking / Prioritization"]
    RANK --> SYN["Preliminary Synthesis"]
    SYN --> OUT["D_cand(r,t)"]
    SYN --> META["Decision Metadata / Rationale / Scores"]
```

Esta descomposición es arquitectónica. Una implementación concreta puede agrupar o distribuir bloques, pero debe preservar la separación lógica entre:

* integración causal;
* interpretación;
* generación;
* evaluación;
* aplicación de restricciones;
* priorización;
* salida decisional trazable.

---

#### §5.2.7 Comportamiento operacional

$\Pi$ debe soportar al menos los siguientes comportamientos operacionales.

##### Modo nominal

El estado perceptivo es suficiente y las restricciones son consistentes.
Resultado esperado: generación de un conjunto de decisiones candidatas coherente, estable y priorizado.

##### Modo degradado por incertidumbre perceptiva

$P(t)$ presenta cobertura reducida, inconsistencia o conflicto.
Resultado esperado: reducción del espacio de decisión, penalización de alternativas agresivas y preferencia por políticas conservadoras.

##### Modo degradado por conflicto de objetivos

Existen tensiones fuertes entre seguridad, misión y recursos.
Resultado esperado: la precedencia de seguridad domina, se restringe el espacio de decisión y se emiten racionales explícitos del conflicto.

##### Modo degradado por indisponibilidad de soporte heurístico externo

Falta Heuritmática, QPS/QSM u otro servicio auxiliar.
Resultado esperado: degradación a políticas internas conservadoras o heurísticas locales validadas.

##### Modo de fallback decisional

No existe candidato admisible o la estabilidad del proceso decisional es insuficiente.
Resultado esperado: salida de decisión de fallback, safe hold o solicitud de transición de modo.

---

#### §5.2.8 Restricciones de diseño

El diseño de $\Pi$ debe satisfacer las siguientes restricciones arquitectónicas:

1. **No compensatoriedad de seguridad**
   La seguridad no puede ser anulada por una mejor puntuación en eficiencia, misión o rendimiento.

2. **Separación entre evaluación y autorización**
   $\Pi$ puede evaluar y priorizar, pero no autoriza efectos operacionales finales.

3. **Explicabilidad mínima obligatoria**
   Toda decisión candidata relevante debe ir acompañada de un racional trazable.

4. **Determinismo bajo misma configuración**
   A igualdad de entradas, reglas y parámetros, el comportamiento debe ser reproducible dentro de tolerancias definidas.

5. **Compatibilidad con degradación**
   El motor de decisión debe poder operar con información parcial sin producir outputs arbitrarios.

6. **No bypass de constraints**
   Ningún parámetro adaptativo o heurístico externo puede eludir la precedencia de restricciones definida por la arquitectura.

7. **Separación entre política y transporte**
   $\Pi$ no debe codificar lógica de bus, serialización física o detalles propios de $\Gamma$.

8. **No bypass del espacio de hipótesis**
    $\Pi$ no debe reconstruir implícitamente hipótesis no trazadas ni ignorar el subconjunto $Y_{\mathrm{adm}}$ cuando la arquitectura lo declare obligatorio.

9. **Trazabilidad causal de decisión**
    Toda decisión relevante deberá poder vincularse explícitamente con $Y_{\mathrm{adm}}$, con el contexto $Z_c$ y con la evidencia $P$.

---

#### §5.2.9 Fallos plausibles y respuesta esperada

Los modos de fallo plausibles de $\Pi$ incluyen:

| Failure Mode              | Descripción                                   | Efecto potencial                  | Respuesta esperada                                   |
| ------------------------- | --------------------------------------------- | --------------------------------- | ---------------------------------------------------- |
| Unsafe optimization bias  | ponderación excesiva de objetivos secundarios | selección de candidatos inseguros | bloqueo por constraints y elevación a $\Psi/\Omega$  |
| Constraint omission       | no aplicación de una restricción activa       | decisión no admisible             | detección por governance y fail-safe                 |
| Heuristic divergence      | exploración o búsqueda no convergente         | inestabilidad decisional          | timeout, fallback y degradación                      |
| Over-pruning              | descarte excesivo de alternativas             | pérdida de opciones válidas       | revisión de thresholds y estrategia conservadora     |
| Under-pruning             | mantenimiento de candidatos inviables         | sobrecarga posterior o riesgo     | filtrado adicional y penalización                    |
| Non-deterministic ranking | ranking inconsistente bajo mismas entradas    | impredecibilidad operacional      | fijación de tie-breakers y control de seeds/policies |
| Opaque rationale          | salida sin justificación interpretable        | pérdida de assurance/trazabilidad | obligación de metadata mínima y rechazo si falta     |

En ningún caso un fallo interno de $\Pi$ debe traducirse directamente en actuación sin atravesar $\Psi$, $\Sigma$, $\Gamma$ y $\Omega$.

---

#### §5.2.10 Requisitos computacionales y temporales

A nivel de arquitectura, $\Pi$ impone requisitos relevantes en cuatro dimensiones:

##### a) Complejidad de evaluación

Debe poder valorar múltiples candidatos y objetivos sin comprometer la ventana temporal operacional.

##### b) Latencia acotada

La latencia de $\Pi$ debe ser compatible con el presupuesto total sensor→acción y con el margen reservado a $\Psi$, $\Gamma$ y $\Omega$.

##### c) Escalabilidad del espacio de búsqueda

El número de alternativas no debe crecer hasta hacer inviable el comportamiento en tiempo operativo. Deben existir mecanismos de pruning, heurística y limitación de horizonte.

##### d) Estabilidad de runtime

El uso de optimización, heurísticas o búsqueda externa no debe comprometer la predictibilidad temporal del sistema.

En esta fase del documento, los valores numéricos se consideran **TBD** hasta cierre del budget temporal y de asignación de runtime. No obstante, $\Pi$ debe clasificarse como componente con **restricción temporal y computacional crítica**.

---

#### §5.2.11 Relevancia de seguridad

$\Pi$ es un componente **highly safety-relevant** porque determina el espacio de decisiones que será posteriormente sintetizado y traducido a acción. Un error sistemático en $\Pi$ puede inducir:

* priorización incorrecta de alternativas;
* selección de decisiones incompatibles con el contexto;
* exposición excesiva a riesgo;
* pérdida de capacidad de degradación ordenada;
* conflicto con límites de seguridad o modo.

Aunque $\Pi$ no actúa directamente sobre actuadores, su papel es más crítico que el de un mero clasificador auxiliar, ya que estructura el contenido decisional del que parte el resto de la cadena.

Su criticidad final depende de:

* el grado de autoridad operacional del RB;
* la cobertura real de $\Psi$ para detectar decisiones frágiles;
* la independencia efectiva de $\Omega$ para bloquear salidas no admisibles;
* la posibilidad de degradación a políticas conservadoras.

---

#### §5.2.12 DAL preliminar propuesto

**Proposed DAL candidate: B (preliminary), with possible A/B boundary depending on authority allocation and independence of downstream enforcement.**

Racional preliminar:

* $\Pi$ estructura decisiones con impacto potencialmente directo en comportamiento operacional;
* aunque no emite por sí solo comandos físicos, condiciona de forma central la cadena de acción;
* su riesgo se mitiga parcialmente mediante $\Psi$, $\Gamma$ y $\Omega$, pero no queda neutralizado por completo;
* si el RB tuviera autoridad elevada sobre funciones críticas, la frontera B/A debería reevaluarse formalmente.

La asignación definitiva de DAL no debe cerrarse en esta fase sin:

* Functional Hazard Assessment;
* Preliminary System Safety Assessment;
* análisis de independencia funcional entre $\Pi$, $\Psi$ y $\Omega$;
* definición precisa de authority allocation y mode logic.

---

#### §5.2.13 Aseguramiento y verificabilidad

$\Pi$ debe diseñarse para ser verificable en términos de:

* corrección de aplicación de restricciones;
* estabilidad de ranking;
* comportamiento bajo conflicto multiobjetivo;
* robustez ante incertidumbre perceptiva;
* comportamiento degradado;
* reproducibilidad bajo misma configuración;
* justificabilidad de salidas;
* bounded behavior bajo carga y time budget.

Las futuras actividades de assurance deberán contemplar, como mínimo:

* tests de priorización nominal;
* tests de conflicto safety vs mission;
* tests de indisponibilidad de soporte heurístico;
* tests de búsqueda acotada y timeout;
* tests de candidatos equivalentes y tie-breaking;
* tests de fallback decisional;
* evaluación de trazabilidad del racional.

---

#### §5.2.14 Interfaces internas y externas afectadas

$\Pi$ mantiene relación arquitectónica directa con las siguientes interfaces:

##### Interfaces de entrada

* $(E_c / \Xi / \Upsilon)$: $Z_c(\mathbf{r}, t)$ y $Y_{\mathrm{adm}}(\mathbf{r}, t)$;
* $\Phi$: evidencia perceptiva revalidada $P(\mathbf{r}, t)$;
* $\Theta(t)$: parámetros adaptativos;
* $R$, $C(\mathbf{r}, t)$: reglas, políticas, heurísticas y restricciones activas;
* servicios heurísticos/optimizadores externos cuando aplique.

##### Interfaces de salida

* $\Psi$: decisiones candidatas y metadata de evaluación;
* $\Sigma$: shortlist o conjunto de decisiones priorizadas;
* telemetría/traza: scores, descartes, conflictos y fallback;
* soporte de auditoría para assurance y análisis post-misión.

$\Pi$ no debe exponer interfaces de control directo a actuadores, buses de mando o superficies. Esa responsabilidad pertenece a $\Gamma$ y queda sujeta a $\Omega$.

---

#### §5.2.15 Declaración doctrinal del componente

> **$\Pi$** es el operador que convierte una base causal formada por evidencia perceptiva revalidada, contexto operacional embebido e hipótesis admisibles en un espacio decisional gobernable. Su función no es ejecutar ni autorizar, sino seleccionar alternativas bajo objetivos múltiples y restricciones jerárquicas preservando la precedencia absoluta de seguridad.

---

#### §5.2.16 Transición al siguiente componente

Una vez generado $D_{\mathrm{cand}}(\mathbf{r}, t)$, el Robotics Brain transfiere la responsabilidad a los mecanismos de **confidence assessment** y **decision synthesis**, y posteriormente a $\Gamma$, operador de traducción decisión–acción, que convertirá una decisión admisible en una acción formalmente ejecutable.

### 5.3 Operador Γ — Acción Ejecutable

| Atributo | Valor |
| ---------- | ------- |
| **Responsabilidad** | Traducir la decisión abstracta $D(t)$ en comandos físicos viables para los actuadores |
| **Dominio** | $\Gamma : \mathcal{D} \times \mathcal{X} \times \mathcal{U} \to \mathcal{A}$ |
| **Entradas** | $D(t)$, estado interno $X(t)$ (posición, velocidad, temperatura), controles disponibles $U(t)$ |
| **Salidas** | $A(t)$ o $A_{\text{cand}}(t)$ (velocidades, pares, posiciones de actuadores) |
| **Estructura interna** | Cinemática inversa → limitador de tasa → generador de perfil (trapezoidal / S-curve) → interfaz de bus |
| **Requisitos computacionales** | ≤ 2 ms latencia; ejecución determinista en CPU de tiempo real |
| **Nivel DAL** | DAL A (comando directo a superficies de vuelo / empuje) |
| **Modo degradado** | Comandos pre-programados de safe-state; bypass de cinemática inversa con posiciones fijas |

### 5.4 Operador $(E_c / \Xi / \Upsilon)$ — Operational Context Embedding, Hypothesis Formulation and Hypothesis Admissibility

#### §5.4.1 Propósito y rol arquitectónico

El componente agrupado **$(E_c / \Xi / \Upsilon)$** constituye el bloque responsable de transformar la **evidencia perceptiva revalidada** del Robotics Brain en un **espacio de hipótesis contextualmente estructurado y operacionalmente tratable**, listo para soportar el proceso decisional. Dentro de la TLA actualizada, este componente implementa la nueva capa intermedia entre percepción y decisión.

Su misión es resolver, de forma trazable y disciplinada, la transición entre:

* una evidencia perceptiva revalidada $P(\mathbf{r}, t)$;
* una estructura contextual operativa $Z_c(\mathbf{r}, t)$;
* un conjunto de hipótesis candidatas $Y_{\mathrm{cand}}(\mathbf{r}, t)$;
* y un subconjunto de hipótesis admisibles $Y_{\mathrm{adm}}(\mathbf{r}, t)$,

de modo que la decisión posterior no se apoye directamente en percepción aislada, sino en **hipótesis contextualmente estructuradas**.

El componente agrupado se descompone en tres funciones coordinadas:

* **$E_c$**: construye el *operational context embedding*;
* **$\Xi$**: formula hipótesis sobre evidencia perceptiva ya situada;
* **$\Upsilon$**: poda, ordena y hace admisible el espacio de hipótesis.

La ecuación base de formulación se mantiene:

$$
Y_{\mathrm{cand}}(\mathbf{r}, t)=\Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big)
$$

pero su interpretación arquitectónica queda fijada así:

* $P(\mathbf{r}, t)$ suministra la **base evidencial perceptiva**;
* $Z_c(\mathbf{r}, t)$ **estructura, soporta y hace operable** la hipótesis;
* $\Xi$ formula hipótesis sobre evidencia perceptiva ya contextualizada;
* $\Upsilon$ determina qué hipótesis pueden entrar en decisión.

#### §5.4.2 Definición funcional

Formalmente, el componente agrupado puede expresarse como la composición:

$$
\mathcal{G}_H = \Upsilon \circ \Xi \circ E_c
$$

donde:

$$
Z_c(\mathbf{r}, t)=E_c\big(P(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t), C_{\mathrm{ctx}}(\mathbf{r}, t)\big)
$$

$$
Y_{\mathrm{cand}}(\mathbf{r}, t)=\Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big)
$$

$$
Y_{\mathrm{adm}}(\mathbf{r}, t)=\Upsilon\big(Y_{\mathrm{cand}}(\mathbf{r}, t), Q_Y(\mathbf{r}, t), C_h(\mathbf{r}, t)\big)
$$

con:

* $P(\mathbf{r}, t) \in \mathcal{P}_{\mathrm{rev}}$: evidencia perceptiva revalidada;
* $Z_c(\mathbf{r}, t) \in \mathcal{Z}_c$: embedding contextual operacional;
* $Y_{\mathrm{cand}}(\mathbf{r}, t) \in \mathcal{Y}$: conjunto finito de hipótesis candidatas;
* $Y_{\mathrm{adm}}(\mathbf{r}, t) \in \mathcal{Y}_{\mathrm{adm}} \subseteq \mathcal{Y}$: hipótesis admisibles para decisión.

A nivel arquitectónico, el bloque debe cumplir seis funciones:

1. condensar memoria, historial, modo y restricciones en una estructura contextual tratable;
2. situar la evidencia perceptiva dentro de un marco operativo explícito;
3. formular hipótesis sobre estado oculto, causalidad, anomalía o evolución probable;
4. exigir soporte evidencial explícito para cada hipótesis relevante;
5. reducir el espacio hipotético a un subconjunto operacionalmente admisible;
6. asegurar trazabilidad causal desde contexto y evidencia hasta decisión.

#### §5.4.3 Entradas

Las entradas del bloque se agrupan en seis clases.

##### A. Evidencia perceptiva revalidada de entrada $P(\mathbf{r}, t)$

Proviene de $\Phi$ y debe interpretarse como **esquema de evidencia perceptiva revalidada**, no como percepción cruda. Puede incluir:

* estimaciones perceptivas fusionadas;
* cobertura sensorial efectiva;
* consistencia inter-modal;
* calidad de observación;
* detección de conflicto o degradación;
* metadatos de procedencia y sincronización.

##### B. Memoria contextual $M(\mathbf{r}, t)$

Incluye contexto activo relevante para interpretar la evidencia:

* configuración de misión;
* envelopes activos;
* parámetros de contexto;
* persistencias de corto plazo;
* mapas y estados internos de apoyo.

##### C. Historial operativo $H(\mathbf{r}, t)$

Incluye continuidad temporal estructurada:

* secuencias recientes;
* tendencias;
* eventos previos;
* patrones de degradación;
* evolución local de estado.

##### D. Contexto operativo activo $C_{\mathrm{ctx}}(\mathbf{r}, t)$

Incluye:

* modo activo;
* fase de misión;
* entorno operativo;
* restricciones vigentes;
* disponibilidad funcional;
* autoridad operativa aplicable.

##### E. Conocimiento de dominio $K$

Incluye modelos, relaciones estructurales, consistencia física y conocimiento operacional necesarios para formular hipótesis plausibles.

##### F. Reglas de hipótesis $R_h$ y restricciones de hipótesis $C_h$

Incluyen:

* reglas de formulación;
* reglas de poda;
* límites de cardinalidad;
* compatibilidad física y temporal;
* utilidad mínima operacional;
* criterios de relevancia.

#### §5.4.4 Salidas

El componente agrupado produce tres salidas principales.

##### A. Context embedding

$$
Z_c(\mathbf{r}, t)=E_c(\cdots)
$$

Representa la codificación latente acotada del contexto operativo, utilizada para estructurar hipótesis y modular decisión.

##### B. Hipótesis candidatas

$$
Y_{\mathrm{cand}}(\mathbf{r}, t)=\{y_1(\mathbf{r}, t), \dots, y_n(\mathbf{r}, t)\}
$$

Cada hipótesis candidata puede modelarse como:

$$
y_i(\mathbf{r}, t)=\langle \chi_i, \rho_i, \nu_i, \sigma_i, \mu_i \rangle
$$

donde:

* $\chi_i$: contenido de la hipótesis;
* $\rho_i$: plausibilidad;
* $\nu_i$: incertidumbre;
* $\sigma_i$: soporte observacional;
* $\mu_i$: relevancia contextual o de misión.

##### C. Hipótesis admisibles

$$
Y_{\mathrm{adm}}(\mathbf{r}, t) \subseteq Y_{\mathrm{cand}}(\mathbf{r}, t)
$$

Conjunto reducido y trazable de hipótesis que puede ser consumido por $\Pi$.

Además, el bloque debe emitir metadatos de soporte:

* score de embedding contextual;
* soporte evidencial por hipótesis;
* reglas aplicadas;
* razones de poda;
* conflictos de compatibilidad;
* indicadores de cobertura contextual;
* señales de fallback del espacio hipotético.

#### §5.4.5 Responsabilidades internas

##### a) Construcción del embedding contextual $E_c$

* condensación de memoria, historial y modo;
* incorporación de restricciones activas;
* estructuración del contexto local $(\mathbf{r}, t)$;
* representación latente operacional acotada.

##### b) Formulación de hipótesis $\Xi$

* generación de hipótesis sobre estados ocultos;
* explicación causal de observaciones;
* formulación de escenarios plausibles;
* generación de hipótesis de fallo, anomalía o evolución inmediata.

##### c) Evaluación de soporte evidencial

* vinculación explícita de cada hipótesis con evidencia perceptiva;
* verificación de suficiencia observacional;
* señalización de hipótesis frágiles o infra-soportadas.

##### d) Poda y admisibilidad $\Upsilon$

* descarte de hipótesis incompatibles;
* reducción por relevancia operacional;
* imposición de cardinalidad máxima;
* selección de hipótesis aptas para decisión.

##### e) Trazabilidad causal

* registro de relaciones $P \rightarrow Y$;
* registro de relaciones $Z_c \rightarrow Y$;
* preparación de traza $Y \rightarrow D$.

#### §5.4.6 Estructura interna de referencia

```mermaid
flowchart LR
     P["P(r,t) — Revalidated Perceptual Evidence"] --> EC["E_c — Context Embedding"]
     M["M(r,t)"] --> EC
     H["H(r,t)"] --> EC
     CCTX["C_ctx(r,t)"] --> EC

     EC --> ZC["Z_c(r,t)"]

     P --> XI["Ξ — Hypothesis Formulation"]
     ZC --> XI
     K["K"] --> XI
     RH["R_h"] --> XI

     XI --> YC["Y_cand(r,t)"]

     YC --> YP["Υ — Hypothesis Pruning / Admissibility"]
     QY["Q_Y(r,t)"] --> YP
     CH["C_h(r,t)"] --> YP

     YP --> YA["Y_adm(r,t)"]
     YC --> META["Hypothesis Metadata / Causal Trace"]
     YA --> META
```

#### §5.4.7 Comportamiento operacional

##### Modo nominal del bloque hipotético

La evidencia perceptiva es suficiente y el contexto operativo está bien definido.
Resultado esperado: $Z_c$ estable, $Y_{\mathrm{cand}}$ acotado y $Y_{\mathrm{adm}}$ consistente.

##### Modo degradado por ambigüedad perceptiva del bloque

La evidencia es parcial o conflictiva.
Resultado esperado: hipótesis más conservadoras, menor cardinalidad admisible y mayor penalización por incertidumbre.

##### Modo degradado por contexto incompleto del bloque

Faltan elementos contextuales de modo, misión o disponibilidad.
Resultado esperado: reducción de operabilidad de hipótesis, preferencia por hipótesis robustas y fallback a interpretación mínima.

##### Modo degradado por explosión combinatoria del bloque

La generación de hipótesis produce demasiados candidatos.
Resultado esperado: activación de poda dura, truncado controlado y limitación por $N_{\max}$.

##### Modo de fallback del espacio de hipótesis

No se obtiene un conjunto admisible estable.
Resultado esperado: $\Pi$ debe operar con política conservadora sobre evidencia perceptiva y restricciones, o activar degradación de modo.

#### §5.4.8 Restricciones de diseño

1. **No simetría semántica entre $P$ y $Z_c$**
    $P$ aporta evidencia; $Z_c$ aporta estructura operativa. No son intercambiables.

2. **Trazabilidad causal obligatoria**
    Toda hipótesis relevante debe poder trazarse a evidencia perceptiva y a embedding contextual.

3. **Cardinalidad acotada**

    $$
    \lvert Y_{\mathrm{adm}}(\mathbf{r}, t) \rvert \le N_{\max}
    $$

4. **No autoridad operativa directa**
    El bloque no puede emitir acciones ni recomendaciones ejecutivas sin pasar por $\Pi$, $\Gamma$ y $\Omega$.

5. **Compatibilidad con degradación**
    Debe soportar operación con contexto o evidencia parciales sin generar hipótesis arbitrarias.

6. **Consistencia físico-temporal**
    Ninguna hipótesis admisible puede violar compatibilidad física, temporal o modal.

#### §5.4.9 Fallos plausibles y respuesta esperada

| Failure Mode | Descripción | Efecto potencial | Respuesta esperada |
| -------------- | ------------- | ------------------ | -------------------- |
| Context under-structuring | $Z_c$ insuficiente o pobremente formado | hipótesis no operables | degradación y uso conservador de $\Pi$ |
| Context over-bias | el contexto fuerza lectura excesiva | hipótesis sesgadas | control de peso contextual y trazabilidad |
| Unsupported hypothesis | hipótesis con soporte perceptivo insuficiente | decisión frágil | poda por $\Upsilon$ |
| Combinatorial explosion | demasiadas hipótesis | latencia o inestabilidad | truncado y cardinalidad máxima |
| Hypothesis lock-in | anclaje prematuro en una hipótesis | mala decisión ulterior | reevaluación y penalización de rigidez |
| Opaque pruning | descarte no justificable | pérdida de assurance | obligatoriedad de razones de poda |
| Context-evidence mismatch | evidencia y contexto incompatibles | hipótesis inválidas | conflicto explícito y fallback |

#### §5.4.10 Requisitos computacionales y temporales

El bloque impone requisitos relevantes en cuatro dimensiones.

##### a) Complejidad controlada

La generación de hipótesis debe permanecer acotada y compatible con el budget del ciclo decisional.

##### b) Latencia predecible

La construcción de $Z_c$, la formulación de hipótesis y la poda no deben desbordar la ventana temporal previa a $\Pi$.

##### c) Memoria y persistencia

Deben mantenerse representaciones contextuales y soporte causal sin romper predictibilidad runtime.

##### d) Estabilidad bajo degradación

La pérdida de contexto o de evidencia no debe generar oscilaciones no controladas del espacio de hipótesis.

Los valores numéricos quedan **TBD**, pero el componente debe clasificarse como bloque con **restricción temporal y de complejidad significativa**.

#### §5.4.11 Relevancia de seguridad

Este componente es **safety-relevant** porque estructura el puente entre percepción y decisión. Un error sistemático en $(E_c / \Xi / \Upsilon)$ puede inducir:

* hipótesis no operables o irrelevantes;
* hipótesis mal soportadas;
* sesgo contextual indebido;
* poda incorrecta de hipótesis válidas;
* transferencia de base causal defectuosa hacia $\Pi$.

Su criticidad final depende de:

* el peso efectivo de $Y_{\mathrm{adm}}$ en el motor decisional;
* la cobertura de $\Psi$ sobre incertidumbre hipotética;
* la independencia de $\Omega$ frente a decisiones mal soportadas;
* la existencia de degradación conservadora si el bloque falla.

#### §5.4.12 DAL preliminar propuesto

**Proposed DAL candidate: B/C (preliminary), with reevaluation required if hypothesis-derived outputs materially condition safety-critical decisions.**

Racional preliminar:

* no actúa directamente sobre actuadores;
* sí condiciona de forma estructural el contenido causal de la decisión;
* su fallo puede inducir decisiones frágiles aunque existan barreras posteriores;
* la criticidad aumenta si $\Pi$ depende fuertemente de $Y_{\mathrm{adm}}$.

#### §5.4.13 Aseguramiento y verificabilidad

El bloque debe ser verificable en términos de:

* correcta construcción del embedding contextual;
* consistencia entre contexto y evidencia;
* calidad del soporte observacional de hipótesis;
* estabilidad de la poda;
* trazabilidad causal explícita;
* bounded behavior bajo carga;
* comportamiento degradado y de fallback.

Las actividades futuras de assurance deberán contemplar:

* tests de embedding contextual nominal;
* tests de hipótesis con evidencia parcial;
* tests de conflicto entre contexto y percepción;
* tests de poda y cardinalidad máxima;
* tests de trazabilidad causal contexto → hipótesis → decisión;
* evaluación de latencia y estabilidad del espacio de hipótesis.

#### §5.4.14 Interfaces internas y externas afectadas

##### Interfaces de entrada del bloque

* $\Phi$: evidencia perceptiva revalidada $P(\mathbf{r}, t)$;
* memoria $M(\mathbf{r}, t)$;
* historial $H(\mathbf{r}, t)$;
* contexto activo $C_{\mathrm{ctx}}(\mathbf{r}, t)$;
* conocimiento $K$;
* reglas $R_h$ y restricciones $C_h$.

##### Interfaces de salida del bloque

* $\Pi$: $Z_c(\mathbf{r}, t)$ y $Y_{\mathrm{adm}}(\mathbf{r}, t)$;
* $\Psi$: metadatos de incertidumbre, soporte y compatibilidad;
* telemetría/traza: soporte evidencial, reglas aplicadas y razones de poda.

#### §5.4.15 Declaración doctrinal del componente

> **$(E_c / \Xi / \Upsilon)$** convierte evidencia perceptiva revalidada en hipótesis contextualmente estructuradas y operacionalmente admisibles. Su función no es decidir ni actuar, sino hacer causalmente tratable el paso entre percepción situada y decisión gobernada.

### 5.5 Operador Λ — Aprendizaje Continuo

| Atributo | Valor |
| ---------- | ------- |
| **Responsabilidad** | Actualizar el estado de aprendizaje $L(t)$ para mejorar percepción y decisión a lo largo del tiempo |
| **Dominio** | $\Lambda : \mathcal{L} \times \mathcal{S} \times \mathcal{P} \times \mathcal{D} \times \mathcal{A} \times \mathbb{R} \to \mathcal{L}$ |
| **Entradas** | Todo el pipeline del ciclo actual + señal de evaluación $R_t$ |
| **Salidas** | $L(t+1)$ (pesos actualizados, parámetros recalibrados) |
| **Estructura interna** | $\Lambda_{\text{online}}$: ajuste incremental acotado (bounded parameter update) / $\Lambda_{\text{offline}}$: reentrenamiento completo con validación formal |
| **Requisitos computacionales** | Online: ≤ 1 ms por ciclo (actualización incremental); Offline: sin restricción de tiempo (GPU cluster en tierra) |
| **Nivel DAL** | DAL C (online, acotado); DAL B (offline, requiere re-verificación antes de carga) |
| **Modo degradado** | Online deshabilitado; se mantienen los últimos parámetros verificados |

### 5.6 Operador Ψ — Estimación de Confianza

| Atributo | Valor |
| ---------- | ------- |
| **Responsabilidad** | Cuantificar la incertidumbre, calidad de inferencia y detectar anomalías |
| **Dominio** | $\Psi : \mathcal{P} \times \mathcal{D} \to \mathcal{Q}$ |
| **Entradas** | $P(t)$ (estado perceptivo), $D(t)$ (decisión actual) |
| **Salidas** | $Q(t)$ (vector de confianza: incertidumbre, calidad, anomalía flag) |
| **Estructura interna** | Estimador bayesiano de incertidumbre → detector de anomalías (out-of-distribution) → agregador de confianza |
| **Requisitos computacionales** | ≤ 3 ms latencia; co-procesador dedicado o partición IMA |
| **Nivel DAL** | DAL B (alimenta la capa de gobernanza que es DAL A) |
| **Modo degradado** | Confianza fijada en valor conservador (baja) → Ω aplica restricciones máximas |

### 5.7 Operador Ω — Gobernanza y Autorización

| Atributo | Valor |
| ---------- | ------- |
| **Responsabilidad** | Validar que toda acción candidata cumpla normas certificables $N$ y restricciones $C$ antes de su ejecución |
| **Dominio** | $\Omega : \mathcal{D} \times \mathcal{A} \times \mathcal{C} \times \mathcal{N} \to \mathcal{V}$ |
| **Entradas** | $D(t)$, $A_{\text{cand}}(t)$, restricciones $C$, normas $N$, confianza $Q(t)$ |
| **Salidas** | $A(t)$ (acción autorizada) o señal de veto + acción de safe-state |
| **Estructura interna** | Checklist de seguridad (C_safety hard limits) → verificador de normas (N) → gate condicional basado en Q(t) → log de auditoría |
| **Requisitos computacionales** | ≤ 1 ms latencia; ejecución determinista, sin dependencias externas en runtime |
| **Nivel DAL** | DAL A (última barrera antes de la actuación física) |
| **Modo degradado** | Modo fail-safe: solo permite acciones del safe-state predefinido |

### 5.8 Cadena funcional local del Robotics Brain

La cadena funcional local de §5 debe leerse así:

$$
P(\mathbf{r}, t)=\Phi\big(S(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t)\big)
$$

$$
Z_c(\mathbf{r}, t)=E_c\big(P(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t), C_{\mathrm{ctx}}(\mathbf{r}, t)\big)
$$

$$
Y_{\mathrm{cand}}(\mathbf{r}, t)=\Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big)
$$

$$
Y_{\mathrm{adm}}(\mathbf{r}, t)=\Upsilon\big(Y_{\mathrm{cand}}(\mathbf{r}, t), Q_Y(\mathbf{r}, t), C_h(\mathbf{r}, t)\big)
$$

$$
D_{\mathrm{cand}}(\mathbf{r}, t)=\Pi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), Y_{\mathrm{adm}}(\mathbf{r}, t), \Theta(t), R, C(\mathbf{r}, t)\big)
$$

$$
A_{\mathrm{cand}}(\mathbf{r}, t)=\Gamma\big(D_{\mathrm{adm}}(\mathbf{r}, t), X(t), U(t)\big)
$$

$$
A(\mathbf{r}, t)=\Omega\big(A_{\mathrm{cand}}(\mathbf{r}, t), C(\mathbf{r}, t), N, Q(\mathbf{r}, t)\big)
$$

Este bloque deja alineada la secuencia percepción → contexto → hipótesis → decisión → acción y permite continuar el desarrollo de $\Psi$, $\Omega$ y $\Lambda$ sin ambigüedad estructural.

---

## 6. Especificación de Interfaces

### 6.1 Interfaces Inter-Operador

The internal operator chain of the Robotics Brain is defined as:

$$
P(\mathbf{r}, t)=\Phi\big(S(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t)\big)
$$

$$
Z_c(\mathbf{r}, t)=E_c\big(P(\mathbf{r}, t), M(\mathbf{r}, t), H(\mathbf{r}, t), C_{\mathrm{ctx}}(\mathbf{r}, t)\big)
$$

$$
Y_{\mathrm{cand}}(\mathbf{r}, t)=\Xi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), K, R_h\big)
$$

$$
Y_{\mathrm{adm}}(\mathbf{r}, t)=\Upsilon\big(Y_{\mathrm{cand}}(\mathbf{r}, t), Q_Y(\mathbf{r}, t), C_h(\mathbf{r}, t)\big)
$$

$$
D_{\mathrm{cand}}(\mathbf{r}, t)=\Pi\big(P(\mathbf{r}, t), Z_c(\mathbf{r}, t), Y_{\mathrm{adm}}(\mathbf{r}, t), \Theta(t), R, C(\mathbf{r}, t)\big)
$$

$$
A_{\mathrm{cand}}(\mathbf{r}, t)=\Gamma\big(D_{\mathrm{adm}}(\mathbf{r}, t), X(t), U(t)\big)
$$

$$
A(\mathbf{r}, t)=\Omega\big(A_{\mathrm{cand}}(\mathbf{r}, t), C(\mathbf{r}, t), N, Q(\mathbf{r}, t)\big)
$$

This chain is causally asymmetric:

* $P$ provides revalidated perceptual evidence;
* $Z_c$ provides operational structure and hypothesis operability;
* $Y_{\mathrm{adm}}$ provides the admissible causal basis for decision;
* $\Pi$ shall not bypass $Y_{\mathrm{adm}}$ when hypothesis-mediated reasoning is active.

The RB decision chain no longer consumes perceptual output directly. Revalidated perceptual evidence $P(\mathbf{r}, t)$ is first transformed into an operational context embedding $Z_c(\mathbf{r}, t)$, then into a bounded set of candidate hypotheses $Y_{\mathrm{cand}}(\mathbf{r}, t)$, and finally into an admissible hypothesis subset $Y_{\mathrm{adm}}(\mathbf{r}, t)$ before decision synthesis in $\Pi$.

| Interface ID | Source | Target | Payload | Traceability Output |
| ----------- | ------ | ------ | ------- | ------------------- |
| IF-RB-INT-01 | $\Phi$ | $E_c$ | $P(\mathbf{r}, t)$ revalidated perceptual evidence | perceptual provenance and integrity metadata |
| IF-RB-INT-02 | $E_c$ | $\Xi$ | $Z_c(\mathbf{r}, t)$ operational context embedding | contextual structuring footprint |
| IF-RB-INT-03 | $\Xi$ | $\Upsilon$ | $Y_{\mathrm{cand}}(\mathbf{r}, t)$ candidate hypotheses | hypothesis support and formulation rules |
| IF-RB-INT-04 | $\Upsilon$ | $\Pi$ | $Y_{\mathrm{adm}}(\mathbf{r}, t)$ admissible hypotheses | pruning rationale and admissibility evidence |
| IF-RB-INT-05 | $\Phi$ | $\Pi$ | $P(\mathbf{r}, t)$ evidential support | observation quality and conflict markers |
| IF-RB-INT-06 | $E_c$ | $\Pi$ | $Z_c(\mathbf{r}, t)$ contextual structure | active mode / mission / context footprint |
| IF-RB-INT-07 | $\Pi$ | $\Gamma$ | $D_{\mathrm{adm}}(\mathbf{r}, t)$ admissible decision | decision rationale and causal links |
| IF-RB-INT-08 | $\Gamma$ | $\Omega$ | $A_{\mathrm{cand}}(\mathbf{r}, t)$ candidate action | action translation and executability evidence |
| IF-RB-INT-09 | $\Psi$ | $\Omega$ | $Q(\mathbf{r}, t)$ confidence / uncertainty vector | confidence decomposition |
| IF-RB-INT-10 | $\Lambda$ | $\Phi, E_c, \Xi, \Pi$ | updated bounded parameters | adaptation provenance |

### 6.2 Interfaces Externas

| Sistema | Bus / Protocolo | Velocidad | Formato de mensaje | Redundancia | Doc. de referencia |
| ------- | -------------- | --------- | ----------------- | ---------- | ------------------ |
| PFCS (FCC) | ARINC 429 (dual) | 100 kbps (high speed) | BNR/BCD, labels estándar ATA 27 | Dual bus (A+B) | GPAM-AMPEL-0201-27-001-A |
| SFCS | ARINC 429 (dual) | 100 kbps | BNR/BCD | Dual bus | GPAM-AMPEL-0201-27-002-A |
| AEHCS (ECM) | CAN bus (SAE J1939) | 250 kbps | PGN (Parameter Group Number) | Dual ECM (hot standby) | GPAM-AMPEL-0201-28-Q1-001-A |
| QPS (CMS) | CAN bus + Ethernet | CAN: 1 Mbps / Eth: 1 Gbps | CAN frames + TCP/IP | Simple (QPS internamente redundante) | FTC-71-00 QPS |
| FADEC | ARINC 429 (dual) | 100 kbps | BNR/BCD, labels motor | Dual channel | — |
| Heuritmática | Shared memory (IPC) | Latencia < 1 ms | Structured buffer (Θ vector, reward) | N/A (software) | Heuritmatica.md §5.1 |
| IP4MLP | Message queue (IPC) | Latencia < 5 ms | Serialized model updates | N/A (software) | — |
| CMC | CAN bus | 250 kbps | Diagnostic frames (SAE J1939-73) | Simple | — |
| FDDS | ARINC 429 | 100 kbps | Display labels (status, alerts) | Dual bus | — |

### 6.3 Diagrama de Interfaces

```mermaid
flowchart LR
    subgraph RB["Robotics Brain"]
        PHI["Φ"]
        EC["E_c"]
        XI["Ξ"]
        YP["Υ"]
        PI["Π"]
        GAM["Γ"]
        PSI["Ψ"]
        OMG["Ω"]
        LAM["Λ"]
    end

    SENS["Sensores"] -->|raw data| PHI
    PHI -->|P&#40;r,t&#41;| EC
    PHI -->|P&#40;t&#41;| PSI
    EC -->|Z_c&#40;r,t&#41;| XI
    XI -->|Y_cand&#40;r,t&#41;| YP
    YP -->|Y_adm&#40;r,t&#41;| PI
    PHI -->|P&#40;r,t&#41;| PI
    EC -->|Z_c&#40;r,t&#41;| PI
    PI -->|D_adm&#40;r,t&#41;| GAM
    PI -->|D&#40;t&#41;| PSI
    GAM -->|A_cand| OMG
    PSI -->|Q&#40;t&#41;| OMG
    OMG -->|A&#40;t&#41;| ACTS["Actuadores"]

    LAM -.->|params| PHI
    LAM -.->|params| EC
    LAM -.->|params| XI
    LAM -.->|params| PI

    PFCS["PFCS<br/>ARINC 429"] <-->|dual| OMG
    AEHCS_E["AEHCS<br/>CAN bus"] <-->|energy context| EC
    QPS_E["QPS<br/>CAN+Eth"] <-->|scenario support| XI
    FADEC_E["FADEC<br/>ARINC 429"] <-->|engine| OMG
    HEUR["Heuritmática<br/>IPC"] <-->|Θ / R_h / C_h| XI
    HEUR <-->|Θ| PI
    IP4["IP4MLP<br/>MQ"] <-->|models| LAM
    CMC_E["CMC<br/>CAN"] <---|diag| OMG
    FDDS_E["FDDS<br/>ARINC 429"] <---|status| OMG

    classDef rb fill:#2b6cb0,stroke:#1a365d,stroke-width:2px,color:white
    classDef ext fill:#4299e1,stroke:#2c5282,stroke-width:1px,color:white
    classDef hw fill:#e53e3e,stroke:#822727,stroke-width:1px,color:white

    class PHI,EC,XI,YP,PI,GAM,PSI,OMG,LAM rb
    class PFCS,AEHCS_E,QPS_E,FADEC_E,HEUR,IP4,CMC_E,FDDS_E ext
    class SENS,ACTS hw
```

---

## 7. Arquitectura de Flujo de Datos

### 7.1 Flujo Nominal Sensor-a-Actuador

```mermaid
sequenceDiagram
    participant S as Sensors / Telemetry
    participant PHI as Φ
    participant EC as E_c
    participant XI as Ξ
    participant YP as Υ
    participant PI as Π
    participant GAMMA as Γ
    participant OMEGA as Ω
    participant EXT as External Controlled Systems

    Note over S,EXT: Ciclo t (periodo nominal: 20 ms)

    S->>PHI: Multimodal sensing S(r,t)
    PHI->>EC: P(r,t) revalidated perceptual evidence
    EC->>XI: Z_c(r,t) operational context embedding
    XI->>YP: Y_cand(r,t)
    YP->>PI: Y_adm(r,t)
    PHI->>PI: P(r,t)
    EC->>PI: Z_c(r,t)
    PI->>GAMMA: D_adm(r,t)
    GAMMA->>OMEGA: A_cand(r,t)
    OMEGA->>EXT: A(r,t) admissible action
```

The internal flow is no longer perception-to-decision direct. Decision now depends on a causal support chain in which:

1. $\Phi$ provides revalidated perceptual evidence;
2. $E_c$ structures that evidence within operational context;
3. $\Xi$ formulates bounded candidate hypotheses;
4. $\Upsilon$ reduces them to an admissible hypothesis set;
5. $\Pi$ reasons over evidence, context, and admissible hypotheses jointly.


Datos registrados por ciclo en este flujo deben incluir, como mínimo: $P(\mathbf{r}, t)$, $Z_c(\mathbf{r}, t)$, $Y_{\mathrm{adm}}(\mathbf{r}, t)$, $D_{\mathrm{adm}}(\mathbf{r}, t)$, $A_{\mathrm{cand}}(\mathbf{r}, t)$, $A(\mathbf{r}, t)$ y el resultado de gobernanza.

### 7.2 Flujo de Aprendizaje

| Modo | Trigger | Datos | Destino | Validación |
|------|---------|-------|---------|-----------|
| $\Lambda_{\text{online}}$ | Cada N ciclos (configurable) | Últimos N tuplas $(S, P, D, A, R)$ | Φ, Π (parámetros acotados) | Bounds check automático; rollback si viola $C_{\text{safety}}$ |
| $\Lambda_{\text{offline}}$ | Evento de mantenimiento | Dataset completo de vuelo(s) | Modelo reconstruido en tierra | Verificación formal (DO-178C §6.3); test de regresión; aprobación de ingeniería |

### 7.3 Flujo de Telemetría y Diagnóstico

```
[Todos los operadores] → Buffer de telemetría → CMC (CAN bus, SAE J1939-73)
                                               → FDDS (ARINC 429, labels de estado)
                                               → Registro de vuelo (almacenamiento local)
```

Datos registrados por ciclo: timestamp, $P(\mathbf{r}, t)$, $Z_c(\mathbf{r}, t)$, $Y_{\mathrm{adm}}(\mathbf{r}, t)$, $Q(t)$, decisión $D_{\mathrm{adm}}(\mathbf{r}, t)$, acción $A(t)$, flags de Ω (pass/veto), uso de recursos y eventos de fallback causal.

---

## 8. Matriz de Integración

Integration of RB with external systems shall distinguish between:

* perceptual evidence ingestion;
* contextual structuring;
* hypothesis-mediated decision support;
* action mediation and governance.

Where external services influence decision quality, their effect shall be represented through $Z_c$, $Y_{\mathrm{cand}}$, or $Y_{\mathrm{adm}}$, and not as opaque direct inputs to $\Pi$.

### 8.1 RB ↔ Heuritmática

| Aspecto | Detalle |
|---------|---------|
| **Interfaz** | Shared memory (IPC), latencia < 1 ms |
| **RB → Heuritmática** | Señal de recompensa $R_t$, estado actual $(P(t), D(t), A(t))$ para actualizar priors bayesianos |
| **Heuritmática → RB** | Parámetros heurísticos $\Theta(t)$, reglas $R_h$, restricciones $C_h$ o criterios de poda con trazabilidad explícita; no puede escribir directamente $Y_{\mathrm{adm}}$ |
| **Feedback loop** | Si la trayectoria del UAV se desvía, Heuritmática actualiza Θ para priorizar acciones correctivas (ref: Heuritmatica.md §5.1) |
| **Frecuencia** | Cada ciclo de decisión (50 Hz nominal) |

### 8.2 RB ↔ QPS / QSM

| Aspecto | Detalle |
|---------|---------|
| **Interfaz** | CAN bus (comandos) + Quantum Ethernet (telemetría de alta resolución) |
| **RB → QPS** | Comandos de empuje (target thrust N), modo de operación (idle/cruise/max), parámetros QSM |
| **QPS → RB** | Estado cuántico (fidelidad de entrelazamiento), temperatura criogénica, empuje actual, alertas, enriquecimiento de $K$ o escenarios para $\Xi/\Upsilon$ |
| **Restricción** | QPS opera a 20 mK; RB debe respetar ramp-up/ramp-down rates del sistema criogénico |
| **Referencia** | FTC-71-00 QPS; qsm-system-diagram.mermaid |

### 8.3 RB ↔ AEHCS

| Aspecto | Detalle |
|---------|---------|
| **Interfaz** | CAN bus (SAE J1939), dual ECM hot-standby |
| **RB → AEHCS** | Solicitud de presupuesto energético, priorización de cargas |
| **AEHCS → RB** | Estado de cosecha (TENG, piezo, solar), nivel de ESS/BMS, potencia disponible |
| **Impacto en RB** | $C_{\text{resource}}$ y $C_{\mathrm{ctx}}$ se actualizan dinámicamente; la influencia entra por estructuración contextual y no como bypass directo del espacio hipotético |
| **Referencia** | GPAM-AMPEL-0201-28-Q1-001-A |

### 8.4 RB ↔ PFCS / SFCS

| Aspecto | Detalle |
|---------|---------|
| **Interfaz** | ARINC 429 dual-redundante; FCC dual (primary + hot-standby) |
| **RB → PFCS** | Comandos de superficies de control (ailerones, elevadores, timón) vía Γ → Ω |
| **PFCS → RB** | Feedback de posición de actuadores (LVDT), estado de FCC, datos de ADS (airspeed, altitude), IRS (attitude, rates) |
| **Restricción** | El PFCS tiene su propia capa de protección de envelope; permanece fuera del espacio hipotético y en el lado control/action de la arquitectura |
| **Referencia** | GPAM-AMPEL-0201-27-001-A, GPAM-AMPEL-0201-27-002-A |

### 8.5 RB ↔ GPGM-MLP (Mantenimiento Predictivo)

| Aspecto | Detalle |
|---------|---------|
| **Interfaz** | API interna (batch); no en tiempo real |
| **RB → MLP** | Datos de sensores $(S(t))$, logs operativos, parámetros de aprendizaje |
| **MLP → RB** | Predicciones de RUL (Remaining Useful Life), alertas de anomalía, recomendaciones de mantenimiento |
| **Impacto en RB** | Alertas de MLP enriquecen $Z_c$, $K$ o el espacio de hipótesis; no deben alimentar $\Pi$ como entrada opaca |
| **Referencia** | GPGM-MLP-0502-DATA-001-A |

---

## 9. Arquitectura de Seguridad

### 9.1 Jerarquía de Restricciones

La jerarquía de restricciones definida en §3.4 se implementa como un sistema de prioridades estrictas:

```
Prioridad 1 (inviolable): C_safety  — Envelope de vuelo, distancias mínimas, límites térmicos
Prioridad 2 (obligatoria):  C_mission — Objetivos de misión, zonas restringidas, hitos
Prioridad 3 (optimizable): C_resource — Energía, cómputo, latencia, ancho de banda
Prioridad 4 (condicional):  Learning  — Solo si P1-P3 satisfechas
```

Ω implementa esta jerarquía en forma de checklist secuencial: si $C_{\text{safety}}$ no se satisface, la acción es vetada y se ejecuta el safe-state, sin evaluar los niveles inferiores.

Safety analysis shall treat $Z_c$ and $Y_{\mathrm{adm}}$ as safety-relevant intermediate artefacts. A decision hazard may arise not only from perceptual error or decision logic failure, but also from:

* incorrect contextual structuring,
* unsupported hypothesis admission,
* unsafe hypothesis pruning,
* or loss of causal traceability between context, hypothesis, and decision.

### 9.1.1 Hazards de integridad causal

| Hazard ID | Hazard |
| --------- | ------------------------------------------------------------ |
| HYP-01 | Unsupported hypothesis admitted into $Y_{\mathrm{adm}}$ |
| HYP-02 | Context under-structuring produces non-operable hypotheses |
| HYP-03 | Context over-bias distorts hypothesis selection |
| HYP-04 | Hypothesis pruning removes safety-relevant explanation |
| HYP-05 | Decision not traceable to $Y_{\mathrm{adm}}$, $Z_c$, and $P$ |
| HYP-06 | Hypothesis combinatorial explosion causes timing overrun |
| HYP-07 | Fallback to direct $P \rightarrow \Pi$ not properly governed |

### 9.2 Asignación de Niveles DAL

| Componente | Nivel DAL | Justificación (DO-178C) | Condición de fallo |
|------------|-----------|------------------------|-------------------|
| Ω Gobernanza | **A** | Última barrera; fallo → acción no validada alcanza actuadores | Catastrófico |
| Π Decisión | **A** | Decisión errónea sin detección → maniobra peligrosa | Catastrófico |
| $(E_c / \Xi / \Upsilon)$ | **B/C** | Hipótesis erróneas o no trazables degradan la base causal de decisión | Peligroso / Mayor |
| Γ Acción | **A** | Comando erróneo directo a superficies/empuje | Catastrófico |
| Φ Percepción | **B** | Dato erróneo detectable por Ψ antes de Π | Peligroso |
| Ψ Confianza | **B** | Fallo → Ω opera sin estimación de confianza (conservador) | Peligroso |
| Λ Online | **C** | Adaptación acotada; fallo → parámetros congelados | Mayor |
| Λ Offline | **B** | Modelo incorrecto cargado → requiere re-verificación | Peligroso |

### 9.3 Redundancia y FDIR

| Estrategia | Aplicación | Detalle |
|-----------|-----------|--------|
| **DMR (Dual Modular Redundancy)** | Φ, Π | Dos instancias en particiones IMA separadas; comparador detecta discrepancias |
| **TMR (Triple Modular Redundancy)** | Ω, Γ | Tres instancias con votación mayoritaria; tolerancia a 1 fallo |
| **Watchdog timer** | Todos los operadores | Timeout configurable; si un operador no responde → fallback a safe-state |
| **Heartbeat monitoring** | Inter-operador | Cada operador emite heartbeat cada ciclo; ausencia → aislamiento y reconfiguración |
| **BITE (Built-In Test)** | Power-on y continuo | Self-test al arranque; checks de integridad periódicos en runtime |

### 9.4 Safe States

| Trigger | Safe State | Acción |
|---------|-----------|--------|
| Ω veta la acción (C_safety violada) | **Hold** | Mantener última acción válida; alertar a tripulación |
| Fallo de Φ (pérdida de percepción) | **Revert** | Usar última $P(t-1)$ válida; activar modo degradado |
| Fallo de $(E_c / \Xi / \Upsilon)$ | **Hypothesis fallback** | Degradación gobernada a política conservadora sobre $P$ y constraints activos; evento explícito y trazado |
| Fallo de Π (timeout de decisión) | **Lookup** | Tabla de decisión pre-computada; reducir autoridad del RB |
| Fallo de Ω (pérdida de gobernanza) | **Freeze** | Congelar actuadores; transferir control a piloto / PFCS autónomo |
| Pérdida de múltiples operadores | **Shutdown** | Desconectar RB del loop de control; PFCS asume autoridad total |

---

## 10. Arquitectura de Despliegue y Runtime

### 10.1 Mapeo Hardware

```mermaid
graph TB
    subgraph IMA["Plataforma IMA (ARINC 653)"]
        P1["Partición 1<br/>Φ Percepción<br/>(GPU + CPU)"]
        P2["Partición 2<br/>E_c / Ξ / Υ<br/>(CPU/GPU bounded)"]
        P3["Partición 3<br/>Π Decisión<br/>(CPU RT)"]
        P4["Partición 4<br/>Γ Acción<br/>(CPU RT)"]
        P5["Partición 5<br/>Ψ Confianza<br/>(CPU/FPGA)"]
        P6["Partición 6<br/>Ω Gobernanza<br/>(CPU RT, TMR)"]
        P7["Partición 7<br/>Λ Online<br/>(CPU)"]
        OS["RTOS ARINC 653<br/>(e.g., INTEGRITY-178)"]
    end

    subgraph HW["Hardware"]
        SEN["Sensores<br/>(6 modalidades)"]
        ACT["Actuadores<br/>(EHA/EMA)"]
        BUS["Buses<br/>ARINC 429 / CAN"]
        PWR["Alimentación<br/>(AEHCS + EPS)"]
    end

    subgraph GND["Infraestructura en Tierra"]
        GPU_C["GPU Cluster<br/>Λ Offline"]
        CMMS["CMMS / DataHub<br/>GPGM-MLP"]
    end

    SEN --> P1
    P1 --> P2
    P2 --> P3
    P1 --> P5
    P2 --> P5
    P3 --> P4
    P4 --> P6
    P5 --> P6
    P6 --> BUS
    BUS --> ACT
    P7 -.- P1
    P7 -.- P2
    P7 -.- P3
    PWR --> IMA

    GND -.->|carga de modelos<br/>post-verificación| P7

    classDef ima fill:#2b6cb0,stroke:#1a365d,stroke-width:2px,color:white
    classDef hw fill:#e53e3e,stroke:#822727,stroke-width:1px,color:white
    classDef gnd fill:#38a169,stroke:#22543d,stroke-width:1px,color:white
    class P1,P2,P3,P4,P5,P6,P7,OS ima
    class SEN,ACT,BUS,PWR hw
    class GPU_C,CMMS gnd
```

### 10.2 Particionado ARINC 653

| Partición | Operador | Periodo (ms) | WCET (ms) | Prioridad | Aislamiento |
|-----------|----------|-------------|-----------|-----------|------------|
| P1 | Φ Percepción | 20 | 5 | Media | Temporal + espacial |
| P2 | $E_c / \Xi / \Upsilon$ | 20 | 4 | Alta | Temporal + espacial |
| P3 | Π Decisión | 20 | 6 | Crítica | Temporal + espacial |
| P4 | Γ Acción | 20 | 2 | Crítica | Temporal + espacial |
| P5 | Ψ Confianza | 20 | 3 | Media | Temporal + espacial |
| P6 | Ω Gobernanza | 20 | 1 | Crítica (máx.) | Temporal + espacial + TMR |
| P7 | Λ Online | 100 | 1 | Baja | Temporal + espacial |

### 10.3 Presupuesto de Latencia End-to-End

$$
T_{RB}=T_{\Phi}+T_{E_c}+T_{\Xi}+T_{\Upsilon}+T_{\Pi}+T_{\Gamma}+T_{\Omega}
$$

$$
T_{\Phi}+T_{E_c}+T_{\Xi}+T_{\Upsilon}+T_{\Pi}+T_{\Gamma}+T_{\Omega} \le T_{\max}
$$

```text
Sensor → Φ:         1 ms (adquisición + DMA)
Φ:                  4 ms (percepción + fusión + revalidación)
E_c / Ξ / Υ:        4 ms (context embedding + hypothesis path)
Π:                  6 ms (decisión + optimización)
Γ:                  2 ms (generación de comando)
Ω:                  1 ms (validación + transmisión)
────────────────────────────────────────────
Total:             ≤ 18 ms (dentro del ciclo de 20 ms)
Margen:              2 ms para jitter, trazabilidad y overhead del RTOS
```

Runtime budgeting shall explicitly account for the hypothesis-mediated path. The RB timing chain is no longer limited to perception, decision, translation, and governance. It shall include:

* context embedding latency,
* candidate hypothesis generation latency,
* hypothesis admissibility / pruning latency,
* and any traceability overhead required for causal support preservation.

If the $(E_c / \Xi / \Upsilon)$ path exceeds its bounded temporal budget, the RB may transition to a governed degraded mode in which $\Pi$ operates on $P$ and active constraints only, using a conservative policy envelope. This fallback shall be explicit, logged, and safety-governed.

### 10.4 Transiciones de Modo

```mermaid
stateDiagram-v2
    [*] --> Startup
    Startup --> BITE: power-on
    BITE --> Nominal: all checks pass
    BITE --> Mantenimiento: check failed (en tierra)
    Nominal --> Degradado: sensor/compute fault
    Nominal --> Emergencia: critical fault
    Degradado --> Nominal: fault recovered
    Degradado --> Emergencia: additional fault
    Emergencia --> Shutdown: pilot command / unrecoverable
    Nominal --> Shutdown: mission complete
    Mantenimiento --> Startup: repair + retest
    Shutdown --> [*]
```

---

## 11. Trazabilidad Normativa

### 11.1 Matriz de Cumplimiento DO-178C

| Objetivo DO-178C | Sección del RB | Evidencia |
|-----------------|---------------|-----------|
| §4.1 Software planning | §1, §4 | Este documento (arquitectura + plan de desarrollo) |
| §5.1 Software requirements | §3 (formalización), §5 (componentes) | Operadores con dominio/codominio definido formalmente |
| §5.2 Software design | §4, §5, §6 | Capas, componentes, interfaces |
| §5.3 Software coding | — | Ref: código fuente (fuera de alcance de este doc) |
| §6.1 Software verification | §9.2 (DAL), §9.3 (FDIR) | Niveles DAL asignados; estrategia de verificación por nivel |
| §6.3 Software testing | — | Ref: plan de test (futuro documento) |
| §7 Software configuration management | §10 | Particionado, versionado, carga de modelos |
| §11.1 Traceability | §12 (RTM placeholder) | Trazabilidad requisitos ↔ diseño ↔ test |

### 11.1.1 Reconstrucción causal obligatoria

Any safety-relevant decision shall be reconstructible through the chain:

$$
(P, Z_c, Y_{\mathrm{adm}}) \rightarrow D_{\mathrm{adm}} \rightarrow A_{\mathrm{cand}} \rightarrow A
$$

with explicit evidence of:

* perceptual support,
* contextual structuring,
* hypothesis admissibility,
* decision rationale,
* and governance outcome.

### 11.2 Cumplimiento S1000D

| Requisito S1000D | Implementación |
|-----------------|----------------|
| Data module coding | Documento identificado como RB-ARCH-SPEC-001-A |
| Applicability | AMPEL360XWLRGA, todos los MSN |
| Issue/Inwork tracking | Controlado en CSDB (GAIA-AIR-CSDB repo) |
| Cross-references | Links a data modules ATA 27, 28, 71 |

### 11.3 Cumplimiento IEEE-RAS Ethically Aligned Design

| Principio | Implementación en el RB |
|-----------|----------------------|
| Transparencia | Ω registra log de auditoría de cada decisión; Q(t) accesible vía FDDS |
| Responsabilidad | Jerarquía C_safety; override de tripulación siempre disponible |
| Protección de privacidad | Datos sensoriales procesados localmente; no transmisión externa sin consentimiento |
| Beneficencia | Función objetivo J(u,t) incluye Safety como término dominante |
| Supervisión humana | Modos degradado/emergencia transfieren control a tripulación |

---

## 12. Matriz de Trazabilidad de Requisitos (Placeholder)

> **Nota:** Esta sección se poblará completamente cuando se disponga de `docs/requisitos_sistema.md`. La estructura prevista es:

| Req. ID | Descripción | Sección de diseño | Test ID | Estado |
|---------|-------------|-------------------|---------|--------|
| RB-REQ-001 | El RB debe procesar un ciclo completo en ≤ 20 ms | §10.3 | — | Pendiente |
| RB-REQ-002 | Ω debe vetar toda acción que viole C_safety | §9.1, §5.7 | — | Pendiente |
| RB-REQ-003 | El RB debe operar en modo degradado ante pérdida de 1 modalidad sensorial | §4.3, §5.1 | — | Pendiente |
| RB-REQ-004 | Λ_online no debe modificar parámetros fuera de cotas certificadas | §5.5, §9.2 | — | Pendiente |
| RB-REQ-005 | Toda interfaz externa debe usar protocolos redundantes (dual bus mínimo) | §6.2 | — | Pendiente |
| RB-REQ-006 | Toda decisión safety-relevant debe ser reconstruible a través de $(P, Z_c, Y_{\mathrm{adm}})$ | §11.1.1, §9.1.1 | — | Pendiente |
| ... | ... | ... | ... | ... |

---

### Referencias Generales

1. Albus, J. S. (1991). *Outline for a theory of intelligence*. IEEE Transactions on Systems, Man, and Cybernetics.
2. Brooks, R. A. (1986). *A robust layered control system for a mobile robot*. IEEE Journal on Robotics and Automation.
3. IEEE-RAS (2020). *Ethically Aligned Design for Autonomous Systems*.
4. DO-178C / ED-12C, *Software Considerations in Airborne Systems and Equipment Certification*.
5. ARP 4754A, *Guidelines for Development of Civil Aircraft and Systems*.
6. ARINC 653, *Avionics Application Software Standard Interface*.
7. SAE J1939, *Serial Control and Communications Heavy Duty Vehicle Network*.
8. GPAM-AMPEL-0201-27-001-A, *Primary Flight Control System Description*.
9. GPAM-AMPEL-0201-28-Q1-001-A, *AEHCS System Overview and Architecture*.
10. FTC-71-00, *Quantum Propulsion System Component Breakdown*.
11. GPGM-MLP-0502-DATA-001-A, *Data Strategy for Predictive Maintenance*.
