# Buscador de Diagnósticos – HEAS

PWA (sin servidor) para consultar qué **diagnósticos** y **procedimientos** tiene habilitados cada servicio del
Hospital El Alto Sur (HEAS), por ámbito: Consulta externa, Hospitalización, Emergencias, Terapia intensiva y Servicios de apoyo.

Desarrollado por: Marcelo Oviedo Lazcano

## Archivos
- `index.html`, `styles.css`, `script.js` – la aplicación
- `datos_heas.json` – los datos (se genera desde el Excel)
- `sw.js`, `manifest.json`, `icon-*.png` – funcionamiento sin conexión e instalación en el celular
- `datos/fuente.csv` – fuente de los datos · `tools/generar_datos.py` – genera `datos_heas.json`

## Actualizar los datos (1 minuto, sin instalar nada)
Los cambios del día a día se escriben en el archivo pequeño **`datos/cambios.csv`** (no se toca `fuente.csv`, que es grande).
1. En GitHub abre `datos/cambios.csv` y pulsa el lápiz (editar). Funciona también desde el celular.
2. Agrega una línea por cambio. Formato: `Accion,Descripción,Sigla,Grupo,Fecha`
   - Agregar un servicio a un código: `AGREGAR,,C81,CE - HEMATOLOGIA - SUS`
   - Quitar un servicio de un código: `QUITAR,,C81,CE - RADIOTERAPIA - SUS`
   - Quitar el código de TODOS los servicios: `QUITAR,,J45,` (grupo vacío)
   - Código nuevo (hay que dar la descripción): `AGREGAR,Nombre del diagnóstico,Z99.9,CE - NEUROLOGÍA - SUS`
   - **Fecha** (opcional, `AAAA-MM-DD`): si la pones, el cambio aparece en la **campanita 🔔 Novedades** de la app
     (ej.: `AGREGAR,,T81.3,CE - GINECO - OBSTETRICIA - SUS,2026-11-19`). Sin fecha el cambio se aplica pero no se anuncia.
   - **Aviso general** en la campanita (no cambia datos): `AVISO,"Texto del aviso",,,2026-11-23`
     (el texto entre comillas si lleva comas; la fecha es obligatoria).
3. **Commit changes**. En 1 o 2 minutos una acción automática genera `datos_heas.json` y lo publica.
   Si ves una ❌ en la pestaña **Actions**, abre el detalle: dice qué línea está mal (grupo mal escrito, acción
   desconocida, descripción faltante) y no se publica nada hasta corregirlo.
4. La app muestra los datos nuevos pocos minutos después.

### CIE-10 no habilitados
`datos/cie10_catalogo.csv` (`Descripción,Sigla`) tiene todos los CIE-10 cargados en el sistema del hospital.
Los que no tienen ningún servicio salen en la app, al buscar diagnósticos por texto, en un bloque aparte
"CIE-10 no habilitados" (cerrado; se abre solo si no hay ningún habilitado), con un ámbito **sugerido** calculado
por el script a partir de los códigos habilitados de la misma categoría o del mismo bloque. No aparecen con filtros
de ámbito o especialidad, en "Por especialidad" ni en Procedimientos.

Los cambios se aplican en orden, de arriba hacia abajo, sobre `fuente.csv`. Se quedan escritos en el archivo
(sirve de historial). Uso local: `python3 tools/generar_datos.py datos/fuente.csv datos_heas.json`.

## Publicar en GitHub Pages
Settings → Pages → Branch `main` / carpeta `/ (root)`.

## Convivencia con otras PWA del mismo usuario
Todas comparten el dominio `usuario.github.io`, por eso esta app usa nombres propios:
caché `heas-dx-v2`, claves `heasDxRecientes` y `heasDxTema`, y su `manifest` con `id` propio.

## © Derechos de autor

© 2026 **Marcelo Oviedo Lazcano**. Todos los derechos reservados.
Este código, su estructura y sus datos son obra del autor. **Prohibida su copia, modificación, distribución o presentación como obra propia sin autorización escrita.** Ver [LICENSE](LICENSE).
