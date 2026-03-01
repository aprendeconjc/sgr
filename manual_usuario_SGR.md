# MANUAL DE USUARIO
## Sistema de Gestión de Riesgos de Seguridad de la Información
### Basado en la norma ISO/IEC 27005

---

**Versión:** 1.0  
**Fecha:** 2026  
**Autor:** Juan Carlos Guzmán Contreras  
**Contacto:** jc.guzman@enttec.com.mx  

---

## CONTENIDO

1. Requisitos para usar el sistema
2. Acceso al sistema
3. Descripción general de la interfaz
4. Registro de procesos estratégicos
5. Registro de riesgos de seguridad
6. Consulta y filtrado de la tabla de riesgos
7. Uso del mapa de calor
8. Exportación a PDF
9. Edición y eliminación de registros
10. Almacenamiento y respaldo de datos
11. Criterios de valoración (referencia rápida)
12. Tratamientos de riesgo según ISO 27005 (referencia rápida)
13. Preguntas frecuentes

---

## 1. REQUISITOS PARA USAR EL SISTEMA

El sistema es una aplicación web contenida en un único archivo HTML. No requiere instalación, servidor, ni conexión a internet una vez descargado.

Requisitos mínimos:

- Navegador web moderno: Google Chrome (versión 90 o superior), Mozilla Firefox (versión 88 o superior), Microsoft Edge (versión 90 o superior) o Safari (versión 14 o superior).
- El archivo HTML debe abrirse directamente desde el navegador. No es necesario descomprimirlo ni instalarlo.
- Se requiere conexión a internet únicamente la primera vez que se abre el archivo, ya que el sistema carga las fuentes tipográficas y las bibliotecas de Vue.js y jsPDF desde servidores externos (CDN). En usos posteriores, el navegador puede utilizar la versión en caché.

---

## 2. ACCESO AL SISTEMA

Paso 1. Localice el archivo "gestion-riesgos.html" en su equipo.

Paso 2. Haga doble clic sobre el archivo o arrástrelo hacia una ventana abierta de su navegador preferido.

Paso 3. El sistema se cargará de inmediato en el navegador. No es necesario introducir usuario ni contraseña.

Paso 4. Los datos que registre se guardarán automáticamente en el almacenamiento local (localStorage) del navegador. Esto significa que sus datos persistirán aunque cierre el navegador o reinicie el equipo, siempre que acceda al sistema desde el mismo navegador y en el mismo equipo.

> IMPORTANTE: Si borra el historial, caché o datos del navegador, los registros almacenados se eliminarán permanentemente. Se recomienda exportar los reportes en PDF periódicamente como respaldo documental.

---

## 3. DESCRIPCIÓN GENERAL DE LA INTERFAZ

Al cargar el sistema, encontrará los siguientes elementos:

ENCABEZADO FIJO (barra superior oscura)
Siempre visible en la parte superior de la pantalla. Contiene el logotipo y nombre del sistema, el botón "Nuevo Proceso" y el botón "Nuevo Riesgo".

BARRA DE ESTADÍSTICAS
Cuatro tarjetas que muestran en tiempo real: el total de procesos registrados, el total de riesgos identificados, la cantidad de riesgos en categoría Crítico y el número de riesgos con tratamiento asignado.

PESTAÑAS DE NAVEGACIÓN
Permiten alternar entre dos vistas: "Tabla de Riesgos" y "Mapa de Calor".

PIE DE PÁGINA
Muestra los créditos del sistema, correo de contacto y año.

---

## 4. REGISTRO DE PROCESOS ESTRATÉGICOS

Los procesos deben registrarse antes de capturar cualquier riesgo, ya que cada riesgo debe estar asociado a un proceso.

Paso 1. Haga clic en el botón "Nuevo Proceso" ubicado en el encabezado superior.

Paso 2. Se abrirá un formulario modal con los siguientes campos:

   - NOMBRE DEL PROCESO (obligatorio): Escriba el nombre completo del proceso estratégico. Ejemplo: "Gestión de Sistemas de Información Académica".

   - RESPONSABLE: Nombre completo de la persona titular o dueña del proceso. Esta es la persona que responde ante la dirección por el desempeño general del proceso.

   - ÁREA / DEPARTAMENTO: Unidad organizacional a la que pertenece el proceso. Ejemplo: "Dirección de Tecnologías de la Información".

   - DESCRIPCIÓN: Texto libre que explica el alcance, objetivo y actividades principales del proceso. Se recomienda incluir los sistemas, recursos o activos más relevantes que soportan el proceso.

Paso 3. Una vez completados los campos deseados, haga clic en el botón "Guardar Proceso".

Paso 4. El sistema mostrará una notificación de confirmación en la esquina inferior derecha y el proceso aparecerá disponible para asociar riesgos.

> NOTA: El único campo obligatorio es el Nombre del Proceso. Sin embargo, se recomienda completar todos los campos para mantener un registro formal y trazable.

---

## 5. REGISTRO DE RIESGOS DE SEGURIDAD

Paso 1. Asegúrese de tener al menos un proceso registrado. Si no hay procesos, el botón "Nuevo Riesgo" aparecerá deshabilitado.

Paso 2. Haga clic en el botón "Nuevo Riesgo" en el encabezado superior.

Paso 3. Se abrirá el formulario de riesgo. Complete los campos en el siguiente orden recomendado:

   PROCESO ESTRATÉGICO (obligatorio)
   Seleccione del menú desplegable el proceso al que pertenece el riesgo. Si el riesgo puede afectar a más de un proceso, elija el proceso principal o el más directamente impactado.

   NOMBRE DEL RIESGO (obligatorio)
   Redacte el nombre del riesgo de forma clara y concisa. Se recomienda utilizar la estructura: [Causa] + [Evento] + [Consecuencia]. Ejemplo: "Acceso no autorizado al sistema de control escolar mediante credenciales comprometidas".

   RESPONSABLE
   Nombre de la persona encargada de gestionar y dar seguimiento a este riesgo específico. Puede ser distinta al responsable del proceso.

   TIPO DE ACTIVO
   Seleccione la categoría del activo de información principal que se vería afectado. Las opciones disponibles son: Información, Software, Hardware, Personas, Servicios e Instalaciones.

   DESCRIPCIÓN / ESCENARIO
   Describa el escenario de amenaza con suficiente detalle para que sea comprensible para cualquier integrante del equipo. Incluya el vector de ataque probable, las condiciones que lo facilitan y las consecuencias esperadas si el riesgo se materializa.

   PROBABILIDAD (escala 1 a 5)
   Utilice el control deslizante para indicar qué tan probable es que el riesgo se materialice. La escala es la siguiente:
      1 = Muy Baja  — El evento es poco plausible o casi no tiene precedentes.
      2 = Baja      — Podría ocurrir en circunstancias poco comunes.
      3 = Media     — Existe una posibilidad razonable de ocurrencia.
      4 = Alta      — Es probable que ocurra en algún momento.
      5 = Muy Alta  — Se espera que ocurra con frecuencia o ya ha ocurrido antes.

   IMPACTO (escala 1 a 5)
   Utilice el control deslizante para indicar la severidad de las consecuencias si el riesgo se materializa. La escala es la siguiente:
      1 = Muy Bajo  — Consecuencias despreciables o fácilmente reversibles.
      2 = Bajo      — Afectación menor, sin interrupciones significativas.
      3 = Medio     — Afectación moderada con impacto en la operación normal.
      4 = Alto      — Daño considerable a la institución, usuarios o activos.
      5 = Muy Alto  — Daño severo, irreversible o con implicaciones legales graves.

   VISTA PREVIA DEL RIESGO
   Mientras ajusta los controles de probabilidad e impacto, el sistema calculará automáticamente el score (Probabilidad × Impacto) y mostrará la categoría resultante con su color correspondiente:
      Verde   = Bajo     (score 1 a 4)
      Amarillo = Medio   (score 5 a 9)
      Naranja  = Alto    (score 10 a 16)
      Rojo     = Crítico (score 17 a 25)

   TRATAMIENTO DEL RIESGO (ISO 27005)
   Seleccione una de las cuatro opciones de tratamiento haciendo clic sobre la tarjeta correspondiente:
      Reducción     — Implementar controles para disminuir la probabilidad o el impacto.
      Aceptación    — Asumir el riesgo dentro del apetito de riesgo institucional definido.
      Transferencia — Compartir el riesgo con un tercero mediante seguros o contratos.
      Evitación     — Eliminar la actividad o el activo que genera el riesgo.

   NOTAS ADICIONALES
   Campo libre para registrar controles existentes, observaciones, fechas de revisión pendientes o cualquier información complementaria relevante para el seguimiento del riesgo.

Paso 4. Haga clic en "Guardar Riesgo". El sistema confirmará el registro y el riesgo aparecerá en la tabla agrupado bajo su proceso correspondiente.

---

## 6. CONSULTA Y FILTRADO DE LA TABLA DE RIESGOS

La tabla de riesgos se encuentra en la pestaña "Tabla de Riesgos" y muestra todos los riesgos registrados, agrupados por proceso estratégico.

BUSCADOR
Escriba cualquier texto en el campo de búsqueda para filtrar resultados en tiempo real. La búsqueda aplica sobre el nombre del riesgo, su descripción y el nombre del proceso asociado.

FILTRO POR CATEGORÍA
Permite mostrar únicamente los riesgos de una categoría específica: Bajo, Medio, Alto o Crítico.

FILTRO POR TRATAMIENTO
Permite mostrar únicamente los riesgos que tienen asignado un tipo de tratamiento específico.

FILTRO POR PROCESO
Permite mostrar únicamente los riesgos asociados a un proceso estratégico en particular.

Los filtros pueden combinarse entre sí. Para limpiar un filtro, seleccione la opción "Todos" en el menú desplegable correspondiente o borre el texto del buscador.

ORDENAMIENTO
Haga clic sobre cualquier encabezado de columna para ordenar la tabla por ese campo. Un segundo clic invierte el orden (ascendente / descendente).

---

## 7. USO DEL MAPA DE CALOR

Haga clic en la pestaña "Mapa de Calor" para acceder a esta vista.

El mapa de calor es una matriz de 5 × 5 donde el eje vertical representa la Probabilidad (de abajo hacia arriba, de Muy Baja a Muy Alta) y el eje horizontal representa el Impacto (de izquierda a derecha, de Muy Bajo a Muy Alto).

Cada celda muestra el número de riesgos registrados en esa combinación exacta de probabilidad e impacto. El color de la celda indica el nivel de riesgo:
   Verde   — Nivel Bajo
   Amarillo — Nivel Medio
   Naranja  — Nivel Alto
   Rojo    — Nivel Crítico

Las celdas vacías (sin riesgos) aparecen con opacidad reducida.

TOOLTIPS INTERACTIVOS
Al colocar el cursor sobre cualquier celda, aparecerá una ventana emergente que muestra el score de esa combinación, el número de riesgos y los nombres de los primeros cuatro riesgos ubicados en esa celda.

NAVEGACIÓN DESDE EL MAPA
Al hacer clic sobre una celda con riesgos, el sistema lo llevará automáticamente a la pestaña "Tabla de Riesgos" para que pueda consultar el detalle de los riesgos contenidos en esa celda.

El panel lateral derecho del mapa muestra la leyenda de colores y un resumen estadístico con el conteo de riesgos por categoría.

---

## 8. EXPORTACIÓN A PDF

El sistema permite generar dos tipos de reportes en formato PDF.

EXPORTAR TABLA DE RIESGOS A PDF

Paso 1. Asegúrese de estar en la pestaña "Tabla de Riesgos".
Paso 2. Aplique los filtros que desee. El PDF exportará únicamente los riesgos visibles en pantalla.
Paso 3. Haga clic en el botón "Exportar PDF" ubicado en la parte superior derecha de la tabla.
Paso 4. Aparecerá una pantalla de carga mientras se genera el documento.
Paso 5. El archivo se descargará automáticamente con el nombre "riesgos_YYYY-MM-DD.pdf".

El reporte incluye: encabezado institucional con fecha de generación, todos los riesgos filtrados agrupados por proceso, columnas de probabilidad, impacto, score, categoría, tratamiento, responsable y notas, así como pie de página con número de página y datos del autor.

EXPORTAR MAPA DE CALOR A PDF

Paso 1. Asegúrese de estar en la pestaña "Mapa de Calor".
Paso 2. Haga clic en el botón "Exportar PDF" ubicado en la parte superior derecha del mapa.
Paso 3. El archivo se descargará automáticamente con el nombre "mapa_calor_riesgos_YYYY-MM-DD.pdf".

El reporte incluye: encabezado institucional con fecha de generación, la matriz de calor 5×5 dibujada con colores y conteos, leyenda de niveles de riesgo con recomendaciones de tratamiento, tabla de resumen estadístico y tabla de detalle de riesgos ordenada por celda.

> NOTA: El botón de exportación aparece deshabilitado si no hay riesgos registrados o visibles con los filtros activos.

---

## 9. EDICIÓN Y ELIMINACIÓN DE REGISTROS

EDITAR UN PROCESO
Actualmente la edición de procesos se realiza a través de las acciones disponibles en la tabla. Haga clic en el ícono de lápiz (✏️) junto al proceso que desea modificar, realice los cambios necesarios en el formulario y haga clic en "Actualizar".

EDITAR UN RIESGO
Haga clic en el ícono de lápiz (✏️) en la fila del riesgo que desea modificar. El formulario se abrirá con todos los datos previamente registrados. Realice los cambios y haga clic en "Actualizar".

ELIMINAR UN RIESGO
Haga clic en el ícono de papelera (🗑️) en la fila del riesgo. El sistema solicitará confirmación antes de proceder. Esta acción es irreversible.

ELIMINAR UN PROCESO
Al eliminar un proceso se eliminarán también todos los riesgos asociados a él. El sistema mostrará una advertencia de confirmación. Esta acción es irreversible.

---

## 10. ALMACENAMIENTO Y RESPALDO DE DATOS

El sistema utiliza el almacenamiento local del navegador (localStorage) para guardar los datos de forma automática. No se requiere ninguna acción manual para guardar.

Los datos se almacenan bajo las claves "sgr_processes" y "sgr_risks" en el localStorage del navegador.

Consideraciones importantes:

- Los datos son exclusivos del navegador y equipo donde se capturaron. No se sincronizan automáticamente con otros equipos.
- Si se borra el caché o los datos de sitios del navegador, los registros se perderán.
- El sistema no tiene función de importación de datos en esta versión. Una vez eliminados del navegador, los registros no pueden recuperarse salvo que exista un respaldo en PDF previamente generado.
- Se recomienda exportar el reporte PDF de la tabla completa (sin filtros activos) al menos una vez por semana o después de cada sesión de captura significativa.

---

## 11. CRITERIOS DE VALORACIÓN — REFERENCIA RÁPIDA

Escala de Probabilidad:
   1 = Muy Baja  — Menos de una vez en 5 años
   2 = Baja      — Al menos una vez cada 3 a 5 años
   3 = Media     — Al menos una vez al año
   4 = Alta      — Varias veces al año
   5 = Muy Alta  — Mensualmente o con mayor frecuencia / ya ha ocurrido

Escala de Impacto:
   1 = Muy Bajo  — Sin interrupción de servicios, daño económico nulo
   2 = Bajo      — Interrupción menor, recuperación en horas
   3 = Medio     — Interrupción de uno o más días, daño económico moderado
   4 = Alto      — Interrupción prolongada, daño reputacional o legal significativo
   5 = Muy Alto  — Interrupción crítica, pérdida masiva de datos, sanciones graves

Categorías de Riesgo (Score = Probabilidad × Impacto):
   Bajo     = 1 a 4    (color verde)
   Medio    = 5 a 9    (color amarillo)
   Alto     = 10 a 16  (color naranja)
   Crítico  = 17 a 25  (color rojo)

---

## 12. TRATAMIENTOS DE RIESGO SEGÚN ISO 27005 — REFERENCIA RÁPIDA

REDUCCIÓN
Consiste en implementar controles de seguridad (técnicos, administrativos u organizacionales) que disminuyan la probabilidad de ocurrencia del riesgo, la severidad de su impacto, o ambos. Es el tratamiento más común. Ejemplos: implementar autenticación multifactor, cifrado de datos, capacitación al personal, segmentación de redes.

ACEPTACIÓN
La organización decide asumir el riesgo de forma consciente y documentada, porque el costo de tratarlo supera el beneficio, o porque el riesgo se encuentra dentro del apetito de riesgo institucional definido. Requiere aprobación formal por parte de la dirección o autoridad competente y debe revisarse periódicamente.

TRANSFERENCIA
El riesgo se comparte con un tercero que tiene mayor capacidad para gestionarlo. Ejemplos: contratación de seguros de ciberseguridad, cláusulas de responsabilidad en contratos con proveedores de servicios en la nube, acuerdos de nivel de servicio (SLA) con garantías económicas. La transferencia no elimina el riesgo, solo distribuye su impacto financiero.

EVITACIÓN
La organización decide eliminar la actividad, el proceso o el activo que genera el riesgo, cuando el nivel de riesgo es inaceptable y no existe una forma viable de reducirlo suficientemente. Es el tratamiento más drástico. Ejemplo: discontinuar un sistema legado que no puede ser asegurado, o no implementar una tecnología cuyo riesgo supera su valor estratégico.

---

## 13. PREGUNTAS FRECUENTES

¿Puedo usar el sistema en varios equipos simultáneamente?
No en esta versión. Los datos se almacenan localmente en cada navegador de forma independiente. Para compartir la información, exporte el PDF y distribúyalo por los canales institucionales habituales.

¿Qué ocurre si cierro el navegador sin guardar?
No se pierde ningún dato. El sistema guarda automáticamente cada cambio en el momento en que se confirma con los botones "Guardar Proceso" o "Guardar Riesgo".

¿Puedo registrar un riesgo sin asignarle tratamiento?
Sí. El campo de tratamiento no es obligatorio. El riesgo quedará registrado con el estado "Sin asignar" en la tabla, lo cual es útil durante las fases iniciales de identificación de riesgos.

¿Cuántos riesgos y procesos puedo registrar?
No hay un límite definido por el sistema. El límite práctico está determinado por la capacidad del localStorage del navegador, que típicamente es de 5 a 10 MB. Esto es suficiente para almacenar varios cientos de procesos y miles de riesgos.

¿El PDF exportado incluye los filtros activos?
En el caso de la tabla de riesgos, sí. Solo se exportan los riesgos visibles con los filtros aplicados en ese momento. El mapa de calor siempre exporta la totalidad de los riesgos registrados, independientemente de los filtros de la tabla.

¿Puedo imprimir el reporte directamente desde el navegador?
Se recomienda utilizar la función de exportación a PDF en lugar de la impresión directa del navegador, ya que el PDF garantiza el formato, la paginación y el encabezado institucional correctos.

---

*Manual elaborado por Juan Carlos Guzmán Contreras*  
*jc.guzman@enttec.com.mx*  
*© 2026 — Sistema de Gestión de Riesgos de Seguridad de la Información*
