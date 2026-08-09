# Agenda Interactiva · Clima y Calendario Chile

App web instalable (PWA) que permite consultar el clima por región/comuna de Chile y gestionar un calendario con agenda personal, feriados chilenos y copias de seguridad.

**Autor:** Alexander Wolfgang Ochsenius Geis · con asistencia de IA
**Versión:** 1.0 · Agosto 2026

---

## 📂 Estructura de archivos

```
agenda-interactiva/
├── main.html          ← Pantalla de inicio (menú principal)
├── index.html          ← Módulo: Clima en Chile
├── calendario.html      ← Módulo: Calendario y Agenda
├── style.css            ← Estilos del módulo de clima
├── calendario.css        ← Estilos del módulo de calendario
├── script.js              ← Lógica del módulo de clima
├── calendario.js          ← Lógica del calendario, agenda y backups
├── manifest.json          ← Configuración de instalación (PWA)
├── sw.js                    ← Service Worker (funcionamiento offline)
├── icon-192.png              ← Ícono de la app (192×192 px)
├── icon-512.png                ← Ícono de la app (512×512 px)
└── README.md                    ← Este archivo
```

---

## 📄 Descripción de cada archivo

### `main.html`
Página de inicio. Muestra el título "Agenda Interactiva" y dos botones de acceso: **Clima Chile** y **Calendario y Agenda**. Es el `start_url` configurado en `manifest.json`, es decir, la pantalla que se abre al instalar la app en el teléfono. Registra el Service Worker y enlaza el manifest para que la instalación funcione desde aquí.

### `index.html`
Formulario de consulta de clima. Permite elegir región, comuna y periodo (hoy / próximos 5 días), y muestra el resultado de la consulta. Incluye enlace de vuelta al menú principal y un banner de publicidad de ejemplo.

### `calendario.html`
Calendario mensual navegable (◀ ▶) con feriados de Chile marcados en rojo y días con actividades marcados en verde. Incluye panel para agregar/eliminar actividades del día seleccionado, y el nuevo panel de **copia de seguridad** (exportar/importar).

### `style.css`
Hoja de estilos exclusiva del módulo de clima (`index.html`): formulario, selects, botón de consulta y resultado.

### `calendario.css`
Hoja de estilos del módulo de calendario: tabla del calendario, leyenda de colores, panel de actividades y panel de copia de seguridad.

### `script.js`
Lógica del módulo de clima: llenado de regiones/comunas, llamada a la consulta de clima y despliegue del resultado (temperatura, condición, enlace al mapa).

### `calendario.js`
Lógica completa del calendario:
- Renderizado del mes y navegación entre meses.
- Feriados de Chile (lista fija de ejemplo para 2026).
- **Agenda personal guardada con `localStorage`**: las actividades quedan guardadas en el propio navegador/teléfono y persisten aunque cierres la app.
- Agregar y eliminar actividades por día.
- **Copia de seguridad real en archivo**: botón para exportar toda la agenda a un archivo `.json` descargable, y botón para importar un archivo `.json` previamente exportado (con opción de reemplazar o combinar con los datos actuales).

### `manifest.json`
Configuración de instalación de la PWA: nombre de la app, ícono, color de tema, y `start_url` apuntando a `main.html`. Es lo que permite que el navegador ofrezca la opción **"Instalar app"**.

### `sw.js`
Service Worker. Guarda en caché todos los archivos de la app la primera vez que se abre, para que funcione **sin conexión a internet** después de instalada. Se actualiza automáticamente si subes una nueva versión de los archivos (versión de caché `v2`).

### `icon-192.png` / `icon-512.png`
Íconos de la app en dos tamaños, usados para el ícono en la pantalla de inicio del teléfono y en la lista de apps instaladas.

---

## 💾 Cómo funciona el guardado de actividades

1. **Automático:** cada actividad que agregas en el calendario se guarda sola en el almacenamiento del navegador (`localStorage`). No necesitas hacer nada para que persista entre sesiones.
2. **Respaldo manual:** en `calendario.html`, usa el botón **⬇️ Exportar agenda (.json)** para descargar un archivo con todas tus actividades. Guárdalo donde quieras (Google Drive, carpeta local, etc.).
3. **Restaurar:** usa **⬆️ Importar agenda (.json)** y selecciona un archivo exportado anteriormente para recuperar tus actividades, ya sea reemplazando todo o combinando con lo que ya tienes.

---

## 📲 Cómo instalar la app en el teléfono

1. Sube esta carpeta completa a un hosting con HTTPS (Netlify, GitHub Pages o Vercel).
2. Abre `main.html` desde Chrome en tu Android.
3. Toca el menú (⋮) → **Instalar app** (o "Añadir a pantalla de inicio").
4. La app quedará instalada con su propio ícono, funcionando incluso sin conexión.

> **Importante:** todos los archivos deben subirse juntos, en la misma carpeta, manteniendo estos nombres exactos — las rutas entre ellos son relativas.
