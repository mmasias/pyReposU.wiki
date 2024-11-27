# Documentación de la Asignatura: Programación 1 (2022-2023)

## Introducción

Esta página detalla las metodologías y estrategias empleadas en la asignatura **Programación 1** ([mmasias/prg1-22-23](https://github.com/mmasias/prg1-22-23)) del curso académico 2022-2023, impartida por el profesor Manuel Masías. Este análisis se centra en cómo se gestionan tres aspectos fundamentales de la asignatura: la enseñanza teórica, el manejo de entregas y la evaluación de los estudiantes.

---

## 1. Enseñanza Teórica

### **Gestión Centralizada del Contenido**
- **Estructura del Repositorio**:
  - Todo el material del curso está organizado en un único repositorio, dividido en carpetas específicas:
    - **`docs`**: Documentación sobre el manejo de la consola y enunciados de retos.
    - **`retos`**: Ejercicios prácticos con soluciones añadidas por el profesor.
    - **`temario`**: Material teórico, ejemplos de código y notas.
    - **`images`**: Recursos visuales como diagramas y gráficos.

- **Estrategia**:
  - Se fomenta la autogestión del aprendizaje al proporcionar un acceso centralizado al material del curso.
  - Los estudiantes pueden revisar el contenido en cualquier momento, reforzando los conceptos aprendidos en clase.

### **Documentación y Recursos Adicionales**
- **`README.md`**:
  - Proporciona una visión general del curso, incluyendo:
    - Objetivos de aprendizaje.
    - Herramientas recomendadas (Git, GitHub, Visual Studio Code, PlantUML, etc.).
    - Instrucciones claras para interactuar con el repositorio.

- **Uso de Diagramas**:
  - PlantUML se utiliza para representar gráficamente conceptos clave, facilitando la comprensión.

- **Impacto**:
  - La combinación de teoría, ejemplos prácticos y recursos visuales ayuda a los estudiantes a consolidar sus conocimientos de programación.

---

## 2. Manejo de Entregas

### **Metodología de Entrega**
- **Forks y Pull Requests**:
  - Los estudiantes crean un fork del repositorio original para trabajar en los retos asignados.
  - Una vez completados, envían un **Pull Request (PR)** a la rama `2Review` del repositorio principal.

- **Uso de PRs**:
  - Los PRs permiten al profesor revisar cada entrega de manera individual.
  - Sirven como registro transparente y organizado del progreso de cada estudiante.

### **Retroalimentación en PRs**
- **Comentarios y Revisión**:
  - El profesor revisa los PRs y utiliza los comentarios para proporcionar feedback detallado.
  - Los estudiantes tienen la oportunidad de mejorar sus entregas actualizando el PR con los cambios solicitados.
  - También se emplearon (aunque poco) issues.

- **Beneficio**:
  - Este enfoque fomenta la mejora iterativa, permitiendo a los estudiantes aprender y corregir sus errores en tiempo real.

---

## 3. Evaluación

### **Proceso de Evaluación**
- **Comentarios en PRs**:
  - Aunque los PRs se utilizan principalmente para feedback cualitativo, los estudiantes reciben comentarios sobre aspectos específicos del código.

- **Notas Finales en Excel**:
  - La evaluación cuantitativa (notas) se gestiona mediante un archivo Excel privado, donde se reúne toda la información del curso.
  - Los estudiantes pueden consultar sus notas finales y parciales a través de un sistema controlado.

### **Metodología de Evaluación**
- **Componentes Evaluados**:
  - **Entregas**: Basadas en la calidad del código, cumplimiento de requisitos y puntualidad.
  - **Asistencia y Participación**: Evaluada a través de los commits realizados en fechas clave o tomada en clase.
  - **Exámenes y Proyectos Finales**: Se califica con base en los criterios establecidos por el profesor.

- **Sugerencias de Mejora**:
  - Implementar herramientas de automatización como **GitHub Actions** para ejecutar pruebas automáticas en los PRs.
  - Proporcionar retroalimentación inicial automática basada en estándares predefinidos (por ejemplo, linters o tests).

---

## Observaciones Clave

1. **Enseñanza Completa y Accesible**:
   - La estructura del repositorio y la documentación proporcionan un marco sólido para el aprendizaje autónomo.

2. **Eficiencia en la Gestión de Entregas**:
   - El uso de PRs garantiza un proceso claro y organizado para el seguimiento de las entregas.

3. **Evaluación Centralizada pero Mejorable**:
   - La gestión de notas en Excel funciona bien, pero podría complementarse con herramientas integradas para mayor automatización.

---

## Conclusión

El enfoque usado en **Programación 1** (2022-2023) es efectivo para enseñar los fundamentos de programación y gestionar entregas en un entorno colaborativo. Sin embargo, existen oportunidades para integrar herramientas modernas y mejorar la automatización, especialmente en las áreas de evaluación y automatización.
