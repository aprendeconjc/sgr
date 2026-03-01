# 🛡️ Sistema de Gestión de Riesgos de Seguridad de la Información

> Aplicación web para la identificación, valoración y tratamiento de riesgos de seguridad de la información, basada en la norma **ISO/IEC 27005**.

---

## 📋 Descripción

Sistema de Gestión de Riesgos (SGR) es una aplicación web de página única (SPA) contenida en un **único archivo HTML** que no requiere instalación, servidor ni base de datos. Permite a las organizaciones registrar sus procesos estratégicos, identificar y valorar los riesgos de seguridad de la información asociados, establecer tratamientos conforme al estándar ISO/IEC 27005 y generar reportes en PDF.

Desarrollada como herramienta de apoyo para equipos de seguridad de la información, gestión de riesgos y auditoría interna, especialmente en instituciones con recursos tecnológicos limitados.

---

## ✨ Características

- 📁 **Gestión de procesos estratégicos** — Registro con nombre, responsable, área y descripción.
- ⚠️ **Gestión de riesgos** — Asociados a procesos, con escenario, tipo de activo, responsable y notas.
- 📊 **Valoración automática** — Cálculo del score (Probabilidad × Impacto) y categorización en tiempo real.
- 🔧 **Tratamiento ISO 27005** — Selección entre Reducción, Aceptación, Transferencia y Evitación.
- 🌡️ **Mapa de calor interactivo** — Matriz 5×5 con tooltips, colores por nivel de riesgo y navegación cruzada.
- 🔍 **Filtros y búsqueda** — Por categoría, tratamiento, proceso y texto libre, combinables entre sí.
- 📄 **Exportación a PDF** — Reporte de tabla de riesgos y reporte del mapa de calor con estadísticas.
- 💾 **Persistencia automática** — Datos guardados en `localStorage` sin intervención del usuario.
- 📱 **Diseño responsivo** — Adaptable a diferentes tamaños de pantalla.

---

## 🚀 Inicio Rápido

No requiere instalación. Solo descarga y abre.

```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/gestion-riesgos-iso27005.git

# Navega al directorio
cd gestion-riesgos-iso27005

# Abre el archivo en tu navegador
open gestion-riesgos.html        # macOS
start gestion-riesgos.html       # Windows
xdg-open gestion-riesgos.html   # Linux
```

O simplemente descarga el archivo `gestion-riesgos.html` y ábrelo con doble clic.

> **⚠️ Nota:** Se requiere conexión a internet la primera vez para cargar las dependencias desde CDN (Vue.js, jsPDF). En usos posteriores el navegador utiliza la versión en caché.

---

## 📸 Capturas de Pantalla

| Tabla de Riesgos | Mapa de Calor |
|:---:|:---:|
| Vista agrupada por proceso con filtros | Matriz 5×5 interactiva con tooltips |

| Registro de Riesgo | Exportación PDF |
|:---:|:---:|
| Formulario con valoración en tiempo real | Reporte con encabezado institucional |

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| [Vue.js 3](https://vuejs.org/) | 3.x | Framework reactivo (CDN) |
| [jsPDF](https://github.com/parallax/jsPDF) | 2.5.1 | Generación de archivos PDF (CDN) |
| [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) | 3.8.2 | Tablas en PDF (CDN) |
| [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) | — | Tipografía (Google Fonts) |
| HTML5 / CSS3 | — | Estructura y estilos (sin frameworks CSS) |
| localStorage API | — | Persistencia de datos en el navegador |

---

## 📐 Arquitectura

```
gestion-riesgos.html
├── <head>
│   ├── Dependencias CDN (Vue.js, jsPDF, jsPDF-AutoTable, IBM Plex Sans)
│   └── Estilos CSS embebidos (variables, componentes, responsivo)
├── <body>
│   ├── Encabezado fijo
│   ├── Aplicación Vue (#app)
│   │   ├── Barra de estadísticas
│   │   ├── Pestañas (Tabla / Mapa de calor)
│   │   ├── Tabla de riesgos con filtros
│   │   ├── Mapa de calor 5×5
│   │   ├── Modal de procesos
│   │   ├── Modal de riesgos
│   │   └── Notificaciones toast
│   └── Pie de página
└── <script>
    └── Lógica Vue 3 Composition API
        ├── Estado reactivo (procesos, riesgos, filtros)
        ├── CRUD de procesos y riesgos
        ├── Cálculo de valoración ISO 27005
        ├── Persistencia localStorage
        └── Exportación PDF (tabla y mapa de calor)
```

---

## 📊 Modelo de Datos

### Proceso Estratégico

```json
{
  "id": "string (uid)",
  "name": "string",
  "owner": "string",
  "area": "string",
  "description": "string",
  "createdAt": "ISO 8601 datetime"
}
```

### Riesgo de Seguridad

```json
{
  "id": "string (uid)",
  "processId": "string (referencia al proceso)",
  "name": "string",
  "description": "string",
  "owner": "string",
  "assetType": "Información | Software | Hardware | Personas | Servicios | Instalaciones",
  "probability": "integer (1–5)",
  "impact": "integer (1–5)",
  "category": "Bajo | Medio | Alto | Crítico",
  "treatment": "Reducción | Aceptación | Transferencia | Evitación",
  "notes": "string",
  "createdAt": "ISO 8601 datetime"
}
```

---

## 🎯 Criterios de Valoración ISO 27005

### Escala de Probabilidad e Impacto

| Valor | Probabilidad | Impacto |
|:---:|---|---|
| 1 | Muy Baja — Menos de una vez en 5 años | Muy Bajo — Sin interrupción de servicios |
| 2 | Baja — Al menos una vez cada 3–5 años | Bajo — Interrupción menor, recuperación en horas |
| 3 | Media — Al menos una vez al año | Medio — Interrupción de uno o más días |
| 4 | Alta — Varias veces al año | Alto — Daño reputacional o legal significativo |
| 5 | Muy Alta — Mensualmente o ya ha ocurrido | Muy Alto — Pérdida masiva de datos o sanciones graves |

### Categorías de Riesgo (Score = P × I)

| Score | Categoría | Color | Acción recomendada |
|:---:|---|:---:|---|
| 1 – 4 | Bajo | 🟢 Verde | Aceptar y monitorear |
| 5 – 9 | Medio | 🟡 Amarillo | Reducir o transferir |
| 10 – 16 | Alto | 🟠 Naranja | Reducir con urgencia |
| 17 – 25 | Crítico | 🔴 Rojo | Evitar / Acción inmediata |

### Tratamientos ISO 27005

| Tratamiento | Descripción |
|---|---|
| **Reducción** | Implementar controles que disminuyan la probabilidad o el impacto |
| **Aceptación** | Asumir el riesgo de forma documentada y aprobada por la dirección |
| **Transferencia** | Compartir el riesgo con un tercero (seguros, contratos, SLA) |
| **Evitación** | Eliminar la actividad o el activo que genera el riesgo |

---

## 💾 Almacenamiento de Datos

Los datos se persisten en el `localStorage` del navegador bajo las claves:

| Clave | Contenido |
|---|---|
| `sgr_processes` | Array JSON con los procesos registrados |
| `sgr_risks` | Array JSON con los riesgos registrados |

> **⚠️ Consideración importante:** Los datos son locales al navegador y al equipo. Borrar el caché o los datos del sitio eliminará los registros de forma permanente. Se recomienda exportar reportes PDF periódicamente como respaldo documental.

---

## 🖨️ Exportación a PDF

El sistema genera dos tipos de reportes:

**Reporte de Tabla de Riesgos** (`riesgos_YYYY-MM-DD.pdf`)
- Orientación horizontal (landscape), formato A4
- Riesgos agrupados por proceso estratégico
- Columnas: Riesgo, Probabilidad, Impacto, Score, Categoría, Tratamiento, Responsable, Notas
- Respeta los filtros activos al momento de exportar
- Paginación automática con pie de página

**Reporte de Mapa de Calor** (`mapa_calor_riesgos_YYYY-MM-DD.pdf`)
- Orientación vertical (portrait), formato A4
- Matriz de calor 5×5 con colores y conteos por celda
- Leyenda de niveles con recomendaciones de tratamiento
- Tabla de resumen estadístico
- Tabla de detalle de riesgos por celda

---

## 🔒 Privacidad y Seguridad

- La aplicación **no envía ningún dato a servidores externos**.
- Toda la información permanece exclusivamente en el dispositivo del usuario.
- Las únicas conexiones a internet son para cargar las dependencias desde CDN al iniciar por primera vez.
- No se utilizan cookies, tracking ni telemetría de ningún tipo.

---

## 🌐 Compatibilidad de Navegadores

| Navegador | Versión mínima | Estado |
|---|:---:|:---:|
| Google Chrome | 90+ | ✅ Soportado |
| Mozilla Firefox | 88+ | ✅ Soportado |
| Microsoft Edge | 90+ | ✅ Soportado |
| Safari | 14+ | ✅ Soportado |
| Opera | 76+ | ✅ Soportado |
| Internet Explorer | Cualquiera | ❌ No soportado |

---

## 📁 Estructura del Repositorio

```
gestion-riesgos-iso27005/
├── gestion-riesgos.html          # Aplicación completa (único archivo)
├── manual_usuario_SGR.md         # Manual de usuario paso a paso
└── README.md                     # Este archivo
```

---

## 🗺️ Roadmap

Funcionalidades planificadas para versiones futuras:

- [ ] Exportación a Excel (XLSX) de la tabla de riesgos
- [ ] Importación de datos desde JSON para portabilidad entre equipos
- [ ] Módulo de seguimiento y fechas de revisión por riesgo
- [ ] Generación de Plan de Tratamiento de Riesgos (PTR) en PDF
- [ ] Soporte para múltiples matrices de valoración configurables
- [ ] Modo de solo lectura para presentaciones
- [ ] Gráficas estadísticas adicionales (por proceso, por tipo de activo, por tratamiento)

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas reportar un error, sugerir una mejora o contribuir con código:

1. Haz un fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add: descripción del cambio'`)
4. Haz push a tu rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request describiendo los cambios realizados

Por favor, asegúrate de que cualquier contribución mantenga el principio de **un único archivo HTML autocontenido**.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo `LICENSE` para más detalles.

```
MIT License — Puedes usar, copiar, modificar y distribuir este software
libremente, siempre que se incluya el aviso de copyright original.
```

---

## 👤 Autor

**Juan Carlos Guzmán Contreras**

- 📧 Email: [jc.guzman@enttec.com.mx](mailto:jc.guzman@enttec.com.mx)
- 🏢 Organización: [ENTTEC](https://enttec.com.mx)

---

## 📚 Referencias

- ISO/IEC 27005:2022 — *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*
- ISO/IEC 27001:2022 — *Information security management systems — Requirements*
- NIST SP 800-30 Rev. 1 — *Guide for Conducting Risk Assessments*

---

<div align="center">

Desarrollado con ❤️ por **Juan Carlos Guzmán Contreras**  
© 2026 · Sistema de Gestión de Riesgos de Seguridad de la Información

</div>
