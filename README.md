# 🏥🏠 Ecosistema JANOS — Gestión Integral Asistida con IA

![Estado](https://shields.io)
![Enfoque](https://shields.io)
![Stack](https://shields.io)

> **Proyecto Personal / Laboratorio Técnico** creado para resolver el monitoreo oportuno de indicadores clínicos (hemoglobina y ferritina) y optimizar la administración financiera y nutricional del hogar, aplicando metodologías de **Product Ownership, Business Analysis y Data QA** sobre un entorno Low-Code.

---

## 🎯 1. El Problema y la Motivación (Visión PO)

La gestión cotidiana de diagnósticos médicos y finanzas domésticas suele estar dispersa en múltiples notas o hojas de cálculo manuales difíciles de operar desde el celular:
* **En Salud:** El seguimiento aislado de estudios clínicos (anemia/ferritina), síntomas por hora y alimentación dificulta detectar patrones y tomar decisiones informadas.
* **En el Hogar:** El control manual de fechas de corte de servicios, prorrateo de gastos y planeación de menús acordes a restricciones médicas genera fricción operativa y riesgo de recargos.

**Objetivo del MVP:** Centralizar ambos dominios en una sola interfaz móvil intuitiva, rápida y libre de errores de captura, utilizando la Inteligencia Artificial como asistente de análisis y recomendación.

---

## 🏗️ 2. Arquitectura y Flujo de Datos (Enfoque BA & Técnico)

Para mantener la integridad de la información y evitar que el usuario interactúe directamente con las celdas, diseñé una estructura desacoplada en tres capas dentro del ecosistema de Google:

```mermaid
flowchart TD
    subgraph Frontend ["📱 Capa de Presentación (Web App)"]
        UI[AppJanos - HTML5/CSS3 Dark Mode]
        M1[Módulo Autocuidado]
        M2[Módulo Admón. Hogar]
        UI --> M1 & M2
    end

    subgraph Logic ["⚙️ Capa de Lógica e IA (Middleware)"]
        GAS[Google Apps Script]
        VAL[Validaciones QA en Origen]
        IA[Prompts / Integración IA]
        M1 & M2 --> VAL --> GAS
        GAS <--> IA
    end

    subgraph Data ["🗄️ Capa de Persistencia (Bases de Datos)"]
        DB1[(DB 1: Expediente Clínico\nCiclo, Comidas, Signos Vitales)]
        DB2[(DB 2: Admón. Hogar\nServicios, División Ingresos, Menú)]
        GAS <--> DB1
        GAS <--> DB2
    end
```

---

## 🔍 3. Ejecución por Disciplina

### 📋 Business Analysis (BA)
* **Modelado de Reglas de Negocio:** Definición de lógica para el prorrateo automático de ingresos/rentas y cálculo de estados de vencimiento de servicios.
* **Normalización de Datos:** Estructuración de tablas relacionales en Google Sheets separando catálogos, registros transaccionales (por fecha/hora) y vistas de análisis.
* **Integración Funcional de IA:** Diseño de reglas para cruzar inventario de ingredientes disponibles, preferencias y restricciones clínicas para sugerir menús semanales.

### 🛡️ Quality Assurance (Data QA)
* **Prevención de Errores en Origen:** Implementación de listas desplegables, formatos estandarizados y campos obligatorios en la Web App para evitar registros nulos o inconsistentes en las hojas de cálculo.
* **Pruebas End-to-End (E2E):** Validación de lectura y escritura bidireccional entre los formularios móviles y ambos libros de Google Sheets, asegurando trazabilidad sin pérdida de datos.

---

## 🖼️ 4. Capturas de la Interfaz (Mockups / Datos Ficticios)

> *Nota: Todos los datos mostrados en las capturas son ficticios para fines de demostración y privacidad.*

| Pantalla Principal (Módulo Autocuidado) | Gestión del Hogar y Servicios |
| :---: | :---: |
| ![Autocuidado](assets/appjanos-autocuidado.png) | ![Hogar](assets/appjanos-hogar.png) |
| *Acceso rápido a bitácora clínica, signos vitales y registro de comidas.* | *Control de pagos de servicios, división de gastos y menús sugeridos.* |

---

## 💡 5. Aprendizajes Clave (Empatía Técnica)
Construir este prototipo de inicio a fin me permitió experimentar de primera mano las limitaciones reales de los entornos de desarrollo (gestión de caché en navegadores móviles, tiempos de respuesta en scripts y manejo de estados), fortaleciendo mi capacidad para redactar **historias de usuario, contratos de datos y criterios de aceptación** mucho más realistas y accionables para los equipos de ingeniería.
