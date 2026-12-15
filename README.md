# Recorré el auto · CityDrive

Página donde el cliente elige **marca → modelo** y recorre el auto por fotos, tocando puntos (capó, óptica, llantas, puertas, habitáculo, plazas traseras, baúl, etc.).

- Sitio público: `https://TU-USUARIO.github.io/recorridos/`
- Panel de admin: `https://TU-USUARIO.github.io/recorridos/admin.html`

## 1. Subirlo a GitHub (una sola vez, todo desde la web)

1. Entrá a github.com → **New repository**. Nombre: `recorridos`. Marcá **Public** y crealo.
2. En el repo vacío tocá **uploading an existing file**.
3. Descomprimí el zip y **arrastrá todo el contenido** (index.html, admin.html, catalogo.json, README.md y la carpeta `autos`). Tocá **Commit changes**.
4. **Settings → Pages** → *Branch*: `main` y `/ (root)` → **Save**.
5. En 1–2 minutos queda online.

## 2. Configurar el panel (una sola vez)

Entrá a `.../admin.html`. La primera vez te pide:

- **Usuario de GitHub y repositorio**: se completan solos.
- **Clave de GitHub (token)**: la pantalla te dice paso a paso cómo crearla. Tiene que ser solo para el repo `recorridos`, con permiso **Contents: Read and write**.
- **Usuario y clave del panel**: los que vas a usar para entrar de ahora en más.

Tocás **Guardar y entrar** y listo. Desde ahí, para entrar solo usás tu usuario y clave.

**Seguridad:** la clave de GitHub queda guardada en el repo **cifrada con tu usuario y clave del panel**. Sin ellos no sirve. Igual:
- Usá una clave del panel larga y que no uses en otro lado.
- El token solo puede tocar este repositorio, nada más de tu cuenta.
- Si sospechás que alguien la tiene: borrá el token en GitHub (*Settings → Developer settings → Personal access tokens*) y volvé a configurar entrando a `admin.html?configurar`.
- El token vence (1 año). Cuando venza, el panel te avisa: creás uno nuevo y volvés a configurar con `admin.html?configurar`.

## 3. Cargar un auto

1. **+ Nueva marca** (si no existe) → escribís el nombre.
2. En la marca, **+ Agregar modelo** → nombre y versión.
3. **Fotos**: 13 casilleros numerados, siempre en el mismo orden. Tocás cada uno y subís la foto.
   - Atajo: si sacaste las fotos en el orden de la lista, tocá **Subir varias en orden**, elegí todas, y se acomodan solas (por el nombre de archivo, como salen de la cámara).
   - Las fotos se achican solas antes de subir, no hace falta editarlas.
4. **Puntos**: en Frente, Atrás y Habitáculo, arrastrá cada punto a su parte y la etiqueta a donde se lea bien.
5. **Guardar y publicar**. En 1–2 minutos aparece en el sitio.

Para cambiar algo después: entrás, tocás el modelo, cambiás y volvés a guardar.

## Orden de las fotos (siempre el mismo)

| # | Foto | Cómo sacarla |
|---|---|---|
| 1 | Frente | 3/4 de frente, desde la esquina delantera izquierda |
| 2 | Atrás | 3/4 de atrás, desde la esquina trasera derecha |
| 3 | Capó | Capó abierto, motor de frente |
| 4 | Óptica | Faro delantero de cerca |
| 5 | Llanta | Llanta delantera, de frente |
| 6 | Puerta | Puerta del conductor abierta |
| 7 | Puerta trasera | Puerta trasera abierta |
| 8 | Habitáculo delantero | Tablero desde el asiento de atrás, por el medio |
| 9 | Plazas traseras | Asientos traseros desde la puerta |
| 10 | Baúl | Baúl abierto |
| 11 | Cola | Ópticas traseras de cerca |
| 12 | Volante | Volante de frente |
| 13 | Pantalla | Pantalla multimedia encendida |

**Todas en horizontal**, en el mismo lugar del salón y a la misma distancia: así los puntos quedan casi iguales en todos los autos y casi no hay que moverlos.
Si falta una foto, ese punto no aparece en el recorrido.
