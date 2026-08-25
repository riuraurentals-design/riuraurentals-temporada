# Dossier temporada · Riu Rau Rentals

Documento vivo de disponibilidad. El HTML se aloja una vez; los datos (casas, precios, estados) viven en `propiedades.json`. Cambiando el JSON, la web se actualiza para todos los que abran el enlace, sin volver a enviar nada.

## Archivos

- **`index.html`** — el documento. Se aloja una vez y no hace falta tocar.
- **`propiedades.json`** — los datos. Es el archivo que se edita cuando algo cambia.
- **`README.md`** — este archivo.

## Cómo publicarlo (una sola vez)

1. En GitHub, crear un repo nuevo (público). Ej: `riuraurentals-temporada`.
2. Subir los tres archivos con "Add file → Upload files" desde la web.
3. Ir a **Settings → Pages**. En "Branch" seleccionar `main` (raíz `/`). Guardar.
4. En menos de 1 minuto aparece la URL, tipo `https://TU-USUARIO.github.io/riuraurentals-temporada/`.
5. Enviar esa URL a Fran y a los inquilinos.

Con eso ya funciona. Para dominio propio (`temporada.riuraurentals.com`) hace falta añadir un CNAME al DNS. Se explica más abajo.

## Cómo cambiar algo (día a día)

Todos los cambios se hacen editando `propiedades.json` desde la web de GitHub:

1. Abrir el repo → clic en `propiedades.json`.
2. Icono del lápiz arriba a la derecha ("Edit this file").
3. Cambiar lo que sea (ver casos comunes abajo).
4. Abajo, "Commit changes" → botón verde.
5. En 30-60 segundos, la web ya lo refleja. Quien abra el enlace ve la última versión.

### Casos comunes

**Marcar una casa como alquilada** (sello negro "ALQUILADA", foto atenuada, no clicable):

```json
"estado": "alquilada"
```

**Marcar una casa como reservada** (sello mostaza "RESERVADA", foto ligeramente atenuada, aún clicable):

```json
"estado": "reservada"
```

**Ocultar una casa temporalmente** (no aparece en el grid, no cuenta):

```json
"estado": "oculta"
```

**Volver a poner disponible:**

```json
"estado": "disponible"
```

**Cambiar precio:** buscar la línea `"precioMes": "1.100 €"` y editar el número.

**Cambiar estancia mínima:** editar el objeto `"minimo"`:

```json
"minimo": { "es": "6 meses", "en": "6 months", "fr": "6 mois" }
```

**Cambiar fecha "actualizado":** al principio del JSON:

```json
"actualizado": "25-08-2026"
```

Formato: día-mes-año con guiones.

## Añadir una casa nueva

Duplicar cualquier objeto del array `propiedades` y cambiar los datos. Los campos mínimos:

```json
{
  "ref": "RR-09",
  "nombre": "Nombre de la Casa",
  "zona": { "es": "Jávea · Zona", "en": "Jávea · Zona", "fr": "Jávea · Zona" },
  "zonaFiltro": "Zona",
  "mapa": { "lat": 38.7734, "lon": 0.1894 },
  "dorm": 2, "banos": 1, "capacidad": 4, "m2": "90 m²",
  "precioMes": "1.200 €",
  "meses": ["sep","oct","nov","dic","ene","feb","mar","abr","may","jun"],
  "minimo": { "es": "6 meses", "en": "6 months", "fr": "6 mois" },
  "fotos": ["ID_DE_GOOGLE_DRIVE_1", "ID_DE_GOOGLE_DRIVE_2"],
  "alt": { "es": "Alt de la primera foto", "en": "First photo alt", "fr": "Alt première photo" },
  "desc": {
    "es": "Descripción larga en español…",
    "en": "Long description in English…",
    "fr": "Description longue en français…"
  },
  "estado": "disponible"
}
```

Copiar el resto de campos (calefacción, aire, mascotas, servicios, entrada, salida, etc.) desde una casa parecida.

**Los IDs de fotos** son los que aparecen en el link de Google Drive de la foto (`https://drive.google.com/file/d/**ESTE-TROZO**/view`). La carpeta debe estar en modo "Cualquiera con el enlace puede ver".

## Dominio propio (opcional)

Para servir esto como `temporada.riuraurentals.com` en lugar de `TU-USUARIO.github.io/...`:

1. En el DNS del dominio (donde compraste `riuraurentals.com`), añadir un registro `CNAME`:
   - Nombre: `temporada`
   - Valor: `TU-USUARIO.github.io`
2. En el repo, crear un archivo llamado `CNAME` (sin extensión) con este contenido:
   ```
   temporada.riuraurentals.com
   ```
3. En Settings → Pages, escribir `temporada.riuraurentals.com` en "Custom domain" y guardar.
4. Esperar unos minutos para que GitHub verifique y active HTTPS.

## Notas

- El archivo funciona bien en móvil, escritorio y tablet.
- Los tres idiomas (ES/EN/FR) se detectan automáticamente por el navegador, o se pueden forzar añadiendo `?lang=es`, `?lang=en` o `?lang=fr` al final del enlace.
- El PDF de las fichas se genera desde el navegador (Ctrl/Cmd+P) y sigue funcionando.
- Cuando el sistema no encuentra el JSON, muestra un mensaje claro para no romper la experiencia.
- El HTML fuerza recarga del JSON en cada apertura (cache-busting), así los cambios se ven al instante.
