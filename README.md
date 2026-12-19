# Ecosistema JANOS — Laboratorio Personal de Gestión y Aprendizaje con IA

![Estado](https://img.shields.io/badge/Estado-En%20Aprendizaje%20y%20Evoluci%C3%B3n-995074?style=flat-square)
![Enfoque](https://img.shields.io/badge/Metodolog%C3%ADa-Reglas%20%7C%20Validaci%C3%B3n%20%7C%20Mejora%20Continua-3c3242?style=flat-square)

> **Resumen:** Este espacio documenta cómo estoy construyendo tres herramientas prácticas para mi día a día apoyándome en Inteligencia Artificial y otras tecnologías (Apps Script con Google Sheets). No busca mostrar conocimiento experto ni perfección técnica en desarrollo, sino cómo trabajo ante retos reales y necesidades: definiendo qué necesito, estableciendo objetivos, priorizando funcionalidades e investigando lo desconocido en temas tan variados como salud, finanzas personales y el reforzamiento de conceptos clave para mis roles de Product Owner, BA y QA, además del aprendizaje continuo al enfrentarme con bugs.
>
> A continuación podrás encontrar: ¿Qué me llevó a desarrollar estas aplicaciones? es decir: La Motivación / Necesidad, Mi metodología de trabajo, Demo de mis aplicaciones y Aprendizajes y Agradecimientos.
> 
---
<p align="center">
  <img src="assets/Motivacion.jpeg" width="50%" alt="Motivación y Necesidad - Ecosistema JANOS" />
</p>

Llevar el seguimiento de estudios clínicos perdidos en el correo, recordar fechas de vencimiento y controlar los gastos del hogar en el día a día era un caos difícil de sostener. En lugar de esperar a saberlo todo para empezar, decidí apoyarme en la IA para construir paso a paso —pero sin delegar mi criterio— herramientas prácticas que me permitieran dar un seguimiento puntual y tomar decisiones informadas para mi autocuidado y el bienestar de mi casa.

Al aplicar mis conocimientos de Análisis, Producto y QA en estos proyectos propios, el verdadero reto no ha sido solo que algo funcione, sino seguir poniendo en práctica cuatro principios:

1. **Entender qué necesito** primero antes de pedir cambios o pantallas.
2. **Definir reglas claras** para que la información se guarde bien y no se mezcle.
3. **Validar lo que me entrega la herramienta contra la realidad** si algo no cuadra, se revisa y se corrige.
4. **Saber qué investigar, qué preguntar y a quién pedir ayuda** cuando aparece un concepto o un error que todavía no domino.
---

<p align="center">
  <img src="assets/Met-trabajo.jpeg" width="50%" alt="Metodología de Trabajo - Ecosistema JANOS" />
</p>

Cada mejora que hago o cada nueva funcionalidad en alguno de estos tres módulos sigue un ciclo simple de co - creación con herramientas de IA:

1. **Partir de un problema real:** ¿Qué necesito resolver hoy y qué no me aporta valor por ahora?
2. **Aterrizar reglas antes de mover cosas:** Decidir qué datos entran, cuáles son obligatorios y qué no debería cambiar.
3. **Revisar factibilidad con la IA:** Es decir validar si la idea que tengo en mente se puede atender técnicamente como me la estoy imaginando o es necesario hacer ajustes que nos lleve a resolver el problema o eficientar algún proceso.
4. **Avanzar en pasos cortos:** Probar un cambio a la vez para saber exactamente qué funcionó y qué falló.
5. **Cuestionar y validar:** Revisar si el resultado coincide con lo que pasa en la vida real; si no, replantear la pregunta.
6. **Documentar para aprender:** Anotar qué salió mal y por qué, para entender el concepto cuando lo vuelva a ver.
---
<p align="center">
  <img src="assets/Mis-proyectos.jpeg" width="50%" alt="Mis proyectos - Ecosistema JANOS" />
</p>

## Eco-Janos — Bienestar y Gestión Basada en Datos

**Eco-Janos** integra dos áreas de la vida diaria que se retroalimentan entre sí para facilitar decisiones informadas con el médico tratante y evitar fricciones en la operación del hogar:

### <img src="assets/icons/salud-bienestar.svg" width="38" height="38" align="absmiddle" alt="Auto Cuidado" /> 1. Auto Cuidado
Centraliza el seguimiento clínico para convertir datos dispersos en información accionable: integra el **registro del ciclo menstrual, comidas, signos vitales y síntomas** junto con un módulo de **estadísticas** que grafica la evolución de estudios de *biometría hemática* y *ferritina*. Además, genera un análisis narrativo del ciclo previo para respaldar las decisiones médicas y ajustar el tratamiento de hierro, la alimentación y las vitaminas esenciales para la producción de glóbulos rojos.
AQUÍ SE MOSTRARÍA GIF DEMO

<p align="center">
  <img src="assets/demo-autocuidado.gif" width="240" alt="Demo Auto Cuidado" />
</p>

### <img src="assets/icons/finanzas-presupuesto.svg" width="38" height="38" align="absmiddle" alt="Administración del Hogar" /> 2. Administración del Hogar
Conecta la planeación de la salud con la estabilidad financiera diaria. Reúne la **gestión de menús mensuales** alineados a los requerimientos nutricionales, el **control de presupuestos** —asegurando previsión para estudios clínicos mensuales como la biometría hemática— y el **seguimiento de fechas de pago de servicios** para evitar recargos y olvidos.
AQUÍ SE MOSTRARÍA GIF DEMO

<p align="center">
  <img src="assets/demo-hogar.gif" width="240" alt="Demo Administración del Hogar" />
</p>

**Capacitación continua**. Aplicación modular de entrenamiento diseñada para mantener criterios actualizados en distintas disciplinas de producto y tecnología. Incluye bancos de práctica basados en estándares de referencia (BABOK v3 para Business Analysis e ISTQB® CTFL v4.0 para Testing), complementados con temas de Scrum, UX/UI y conceptos técnicos. Su objetivo de negocio es claro: integrar la visión de cada rol desde el inicio para redactar requerimientos más completos, realistas y orientados a la calidad.

### <img src="assets/icons/capacitacion.svg" width="38" height="38" align="absmiddle" alt="Auto Capacitación" /> **3. Auto Capacitación**
<img src="assets/demo-capacitacion.gif" width="240" alt="Demo Auto Capacitación" /> AQUÍ SE MOSTRARÍA GIF DEMO

### Diagrama funcional de Eco-Janos y AutoCapacitación

```mermaid
flowchart LR
    subgraph Frontend ["Capa de Presentacion (Valor para el Usuario)"]
        UI1["App Janos Responsiva<br/>Uso facil en celular y PC"]
        M1["1. Auto Cuidado<br/>Seguimiento clinico y analisis<br/>de hierro para decisiones medicas"]
        M2["2. Administracion del Hogar<br/>Menus, prevision de estudios<br/>y control de pagos sin recargos"]
        M3["3. Auto Capacitacion (PWA)<br/>Entrenamiento modular instalable<br/>(BABOK, ISTQB, Scrum, UX/UI)"]
        UI1 --> M1
        UI1 --> M2
    end

    subgraph Logic ["Capa de Logica e IA (Reglas y Calidad)"]
        VAL["Validaciones QA en Origen<br/>Evita errores y datos mezclados"]
        GAS["Google Apps Script<br/>Automatiza flujos y calculos"]
        IA["Asistencia con IA<br/>Analisis de patrones y sugerencias"]
        M1 --> VAL
        M2 --> VAL
        VAL --> GAS
        GAS <--> IA
    end

    subgraph Data ["Capa de Persistencia (Datos Ordenados)"]
        DB1[("DB 1: Expediente Clinico<br/>(Google Sheets)<br/>Ciclo, estudios, signos y sintomas")]
        DB2[("DB 2: Administracion del Hogar<br/>(Google Sheets)<br/>Menus, servicios y presupuestos")]
        DB3[("DB 3: Bancos de Estudio<br/>Archivos JS modulares + Cache local")]
        GAS <--> DB1
        GAS <--> DB2
        M3 <--> DB3
    end

    subgraph Legend ["Leyenda de siglas"]
        L1["<b>PWA:</b> Progressive Web App (web instalable que funciona sin conexion)<br/><b>QA:</b> Quality Assurance (aseguramiento de calidad y validacion de datos)<br/><b>IA:</b> Inteligencia Artificial &nbsp;|&nbsp; <b>DB:</b> Base de Datos &nbsp;|&nbsp; <b>JS:</b> JavaScript (logica interactiva)"]
    end

    %% Paleta de colores personalizada
    classDef uiStyle fill:#3c3242,stroke:#995074,stroke-width:2px,color:#FFFFFF
    classDef logicStyle fill:#995074,stroke:#3c3242,stroke-width:2px,color:#FFFFFF
    classDef dbStyle fill:#f5eef3,stroke:#995074,stroke-width:2px,color:#3c3242
    classDef legendStyle fill:#ffffff,stroke:#c9a7ba,stroke-width:1px,color:#3c3242

    class UI1,M1,M2,M3 uiStyle
    class GAS,VAL,IA logicStyle
    class DB1,DB2,DB3 dbStyle
    class L1 legendStyle

    style Frontend fill:#f5eef3,stroke:#3c3242,stroke-width:1px,color:#3c3242
    style Logic fill:#efe7ee,stroke:#995074,stroke-width:1px,color:#3c3242
    style Data fill:#ffffff,stroke:#3c3242,stroke-width:1px,color:#3c3242
    style Legend fill:#faf7f9,stroke:#c9a7ba,stroke-width:1px,stroke-dasharray: 4 4,color:#3c3242
```
---
> *Hay términos y herramientas en este proyecto que todavía estoy aprendiendo. Los incluyo solo cuando ya entiendo para qué sirven, y dejo el resto abierto para seguir descubriéndolos con la práctica.*
>
---
<p align="center">
  <img src="assets/Aprender-Agradecer.jpeg" width="50%" alt="Motivación y Necesidad - Ecosistema JANOS" />
</p>
Construir este ecosistema de inicio a fin me ha permitido enfrentar limitaciones reales de los entornos de desarrollo:
- **Contratos de datos antes de la UI:** Congelar la estructura de campos y rangos con nombre antes de modificar pantallas reduce retrabajos y errores en producción.
- **Gestión de caché y PWA:** Resolver problemas de actualización en navegadores móviles (Service Worker, `manifest.json` y versionado de caché) fortaleció mi criterio para definir pruebas de despliegue.
- **Modularización y criterios de aceptación:** Separar dominios funcionales y redactar checklists previos antes de codificar mejora la calidad y facilita el trabajo colaborativo con equipos de ingeniería.
