# Documentación de la Asignatura: Programación 1 (2023-2024)

## Introducción

Esta página detalla las metodologías y estrategias empleadas en la asignatura **Programación 1** ([mmasias/23-24-prg1](https://github.com/mmasias/23-24-prg1)) del curso académico 2023-2024. Este análisis abarca los tres pilares principales de la gestión del curso: la enseñanza teórica, el manejo de entregas y la evaluación de los estudiantes, destacando las mejoras y adaptaciones realizadas respecto a años anteriores.

---

## 1. Enseñanza Teórica

### **Gestión Centralizada del Contenido**
- **Estructura del Repositorio**:
  - El repositorio está bien organizado con una estructura clara que incluye:
    - **`temario`**: Documentación del contenido teórico del curso, incluyendo ejemplos de código y explicaciones detalladas.
    - **`documentos`**: Guías y documentación técnica adicional que complementa el temario.
    - **`retos`**: Actividades prácticas con instrucciones claras para los estudiantes. Se encuentran en la carpeta evaluaciones junto con los exámenes.
    - **`images`**: Recursos gráficos y diagramas que ayudan a ilustrar conceptos importantes.

- **Estrategia**:
  - Todo el contenido necesario para el curso se encuentra centralizado en el repositorio, permitiendo a los estudiantes un acceso constante y actualizado a los materiales.
  - La organización por carpetas facilita que los estudiantes encuentren rápidamente los recursos necesarios para avanzar en su aprendizaje.

### **Uso de Recursos Visuales**
- **Diagramas y Ejemplos Visuales**:
  - Se emplean imágenes y diagramas que explican flujos lógicos y estructuras de código.
  - Ejemplo: Diagramas para explicar la lógica de bucles y estructuras condicionales.

- **Impacto**:
  - Refuerza los conceptos teóricos mediante representaciones visuales que facilitan la comprensión.

---

## 2. Manejo de Entregas

### **Metodología de Entrega**
- **Flujo de Trabajo**:
  - Los estudiantes trabajan en un **fork** del repositorio principal.
  - Cada entrega se realiza mediante un **Pull Request (PR)** hacia una rama específica de revisión para cada tarea. Cada alumno en dicha rama crea una carpeta nombreApellido y sube ahí su solición.
  - Los retos se encuentran organizados en la carpeta `entregas`, donde cada estudiante sube su solución en la subcarpeta correspondiente a su nombre.

- **Gestión de las Entregas**:
  - Los estudiantes actualizan sus soluciones en sus forks y envían los PRs para ser revisados.
  - Cada PR contiene la solución al reto asignado.

### **Retroalimentación y Revisión**
- **Revisión en PRs**:
  - El profesor revisa los PRs y proporciona feedback detallado sobre errores, buenas prácticas y mejoras.
  - La retroalimentación se realiza mediante comentarios al aceptar o rechazar los PR.

- **Beneficio**:
  - El sistema de PRs fomenta la mejora iterativa, permitiendo que los estudiantes refinen su código con base en las observaciones del profesor.

---

## 3. Evaluación

### **Proceso de Evaluación**
- **Entregas y Participación**:
  - Las entregas son evaluadas en función de la calidad del código, la puntualidad y el cumplimiento de los requisitos del reto.
  - La participación activa se mide a través de los commits realizados por los estudiantes.

- **Notas Finales**:
  - Las calificaciones finales se consolidan en un archivo Excel privado, donde se registran los resultados de las entregas, la asistencia y la participación.

### **Metodología de Evaluación**
- **Componentes Evaluados**:
  - **Entregas**: Calidad técnica, claridad en el código y puntualidad.
  - **Participación**: Número y frecuencia de los commits en las fechas clave del curso.
  - **Mejora Continua**: Se valora la capacidad del estudiante para iterar y mejorar su código con base en el feedback.

- **Sugerencias de Mejora**:
  - Automatizar pruebas iniciales con GitHub Actions para ofrecer retroalimentación automática básica antes de la revisión manual.
  - Implementar un sistema de métricas que evalúe aspectos como el estilo del código y la frecuencia de commits.

---

## Observaciones Clave

1. **Estructura del Curso Mejorada**:
   - La organización del repositorio es clara y accesible, lo que facilita el aprendizaje y la navegación de los estudiantes, aunque es cierto que se podría organizar mejor los contenidos dentro del repo para ser más accesibles.

2. **Eficiencia en el Manejo de Entregas**:
   - El uso de PRs y ramas específicas garantiza un proceso de entrega transparente y ordenado.

3. **Falta de Automatización**:
   - Aunque el sistema funciona bien, podría beneficiarse de la integración de herramientas automáticas para la validación de código y pruebas.

---

## Conclusión

El enfoque usado en **Programación 1** (2023-2024) muestra una evolución significativa respecto a años anteriores, con mejoras en la organización del contenido y en la gestión de las entregas. Sin embargo, la incorporación de herramientas de automatización y métricas avanzadas podría optimizar aún más el proceso de evaluación y retroalimentación, maximizando el aprendizaje de los estudiantes.
