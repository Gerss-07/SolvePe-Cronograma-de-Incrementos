# SolvePe · Cronograma de gestión (versión corregida)

**Proyecto:** SolvePe — «Cada reporte cuenta»  
**Formato:** sitio estático HTML, CSS y JavaScript (sin instalación ni backend).

## Cómo abrirlo

1. Descomprime el ZIP manteniendo **todos los archivos juntos**.
2. Abre `index.html` en Chrome o Edge, o publícalo como sitio estático en Vercel.
3. El logo oficial está en `logo_solvepe.png`. No lo renombres sin actualizar la referencia en `app.js`.
4. Si publicas en Vercel, sube los archivos a la raíz del proyecto. No necesita comando de compilación ni dependencias npm.

## Funciones que incluye

- **Cronograma general:** Gantt con 7 bloques, 8 semanas S09–S16, 29 tareas iniciales, colores por bloque, filtros de búsqueda, estado y responsable, y filas expandibles.
- **Hitos y criterios:** vista de las siete etapas, sus objetivos y una barra de avance calculada desde los estados editables.
- **Dashboard:** indicadores dinámicos, progreso por bloque y distribución de estados.
- **Equipo y tareas:** responsables y tareas por persona; «Por asignar» indica falta de confirmación.
- **Editar tareas:** haz clic en el título o en la barra del Gantt para cambiar nombre, semana inicial/final, bloque, responsable o estado.
- **Añadir / eliminar:** crea tareas con códigos automáticos y elimina las que ya no correspondan.
- **Guardado local:** cambios guardados automáticamente con `localStorage`, cuando el navegador permite almacenamiento.
- **Respaldo JSON / Importar JSON:** exporta tus cambios para compartirlos o pasarlos a otro navegador; la importación reemplaza los datos locales, previa confirmación.
- **Restablecer ejemplo:** recupera los datos de partida, previa confirmación.
- **Exportar PNG:** crea una imagen completa de las tareas visibles en el Gantt, sin necesitar internet ni bibliotecas externas.
- **Imprimir:** versión de impresión del cronograma completo, diseñada para orientación horizontal y papel A3.
- **Diseño adaptable:** sidebar animado con selección visible y menú lateral móvil.

## Importante: qué está confirmado y qué no

La estructura se ajusta al diagrama de gestión del informe del equipo:
**Requisitos generales → Planificación → Incremento 1 (usuarios y reportes) → Incremento 2 (validación y asignación) → Incremento 3 (atención y solución) → Incremento 4 (seguimiento y confirmación) → Sistema completo.**

**Las semanas S09–S16 y los estados de ejemplo son una propuesta editable, no una constancia del avance real.** Algunas tareas están sin responsable confirmado a propósito. Antes de entregar al profesor, el equipo debe validar duración, fechas, estados, responsable y evidencias de cada actividad. En la distribución compartida, Gersson está a cargo del cronograma de actividades por incremento y del diseño visual/prototipo IHC, no necesariamente de implementar individualmente cada módulo.

## Limitaciones

- No tiene base de datos ni colaboración simultánea en tiempo real.
- Los cambios de un navegador no aparecen automáticamente en otros equipos o celulares. Para pasarlos usa **Respaldo JSON → Importar JSON**.
- La opción **Imprimir** depende del diálogo del navegador; el resultado final puede variar según configuración de escala, márgenes y orientación.
- No hay autenticación ni permisos por rol: es una herramienta académica de planificación.

## Estructura de archivos

- `index.html` — entrada de la web.
- `styles.css` — estilos, animaciones, layout adaptativo e impresión.
- `app.js` — navegación, edición, filtros, exportaciones y persistencia.
- `datos.js` — 29 actividades de ejemplo cargadas al iniciar.
- `datos_iniciales.json` — respaldo legible de los datos de ejemplo.
- `logo_solvepe.png` — logotipo original proporcionado por el equipo.

## Pruebas realizadas

Se comprobó la visualización del logo, el estado activo en las cuatro opciones del menú, navegación, paneles, creación/edición/eliminación, filtros, colapsar/expandir, cambios en selectores, PNG, JSON, importación, validación de semanas, restauración, impresión (invocación y estructura) y apertura de menú en pantalla de 390 px. No se verificó en producción ni en todos los navegadores y dispositivos posibles.


## Actualización v3 — equipo y responsables

- El Gantt permite asignar responsables con un menú desplegable visible en cada actividad.
- Opciones: **Equipo**, **Kerry Espinoza**, **Gersson Garay**, **Andrea Gamboa**, **Rafael Malpartida** y **Por asignar**.
- La sección **Equipo y tareas** muestra el nombre y apellidos completos de los cuatro integrantes y la distribución de actividades, sin destacar a un integrante como responsable principal del proyecto.
- Se conserva el diseño, los siete bloques, cuatro incrementos, funciones de edición, filtros y exportación.
- Los respaldos JSON anteriores con nombres cortos se migran automáticamente al importar; las tareas previas guardadas en el navegador también se reconocen.
- **Los responsables preasignados en el cronograma son referenciales** y deben confirmarse con el grupo. Las tareas sin responsable permanecen como «Por asignar» para no adjudicar trabajo sin respaldo.
