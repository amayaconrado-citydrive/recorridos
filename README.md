# Recorré el auto · CityDrive

Página donde el cliente elige **marca → modelo**, gira el auto 360° en 8 ángulos y recorre cada parte por fotos, tocando puntos (capó, óptica, llantas, puertas, habitáculo, plazas traseras, baúl, etc.).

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
3. **Fotos**: 20 casilleros numerados (8 ángulos + 12 detalles), siempre en el mismo orden. Tocás cada uno y subís la foto.
   - Atajo: si sacaste las fotos en el orden de la lista, tocá **Subir varias en orden**, elegí todas, y se acomodan solas (por el nombre de archivo, como salen de la cámara).
   - Las fotos se achican solas antes de subir, no hace falta editarlas.
   - **Editar foto**: al subir una foto sola se abre el editor; con varias, tocá **Editar** en el casillero. Ahí podés **recortar** (arrastrando y con zoom), **enderezar** (con la cuadrícula de guía) y **girar 90°**. Siempre queda en vertical 3:4.
4. **Puntos**: en cada ángulo y en "Al volante", arrastrá cada punto rojo a su parte del auto. Las etiquetas se acomodan solas.
5. **Guardar y publicar**. En 1–2 minutos aparece en el sitio.

Para cambiar algo después: entrás, tocás el modelo, cambiás y volvés a guardar.

## Logos

En el panel, arriba de todo, está **Logo de CityDrive** → *Subir logo*. Y en cada marca, el botón *Subir logo*.
- Ideal: **PNG con fondo transparente** o **SVG**. También acepta JPG.
- El panel recorta solo el margen vacío alrededor del logo, así se ve grande.
- El de CityDrive va arriba sobre fondo blanco, como portada. Los de las marcas, en un recuadro blanco.
- Para cambiar uno, tocás *Cambiar logo* y subís el nuevo.

## Orden de las fotos (siempre el mismo)

Todas **verticales** (como salen del iPhone, 3:4). En el iPhone conviene dejar *Ajustes → Cámara → Formatos → Más compatible* para que salgan en JPG.

**Giro 360° — 8 ángulos, dando la vuelta al auto:**
Misma distancia y misma altura en todas (ideal: 8 marcas en el piso del salón).

| # | Foto | Desde dónde |
|---|---|---|
| 1 | Frente | De frente, centrado |
| 2 | Frente ¾ izquierdo | Esquina delantera izquierda |
| 3 | Lateral izquierdo | Costado izquierdo, de perfil |
| 4 | Cola ¾ izquierda | Esquina trasera izquierda |
| 5 | Cola | De atrás, centrado |
| 6 | Cola ¾ derecha | Esquina trasera derecha |
| 7 | Lateral derecho | Costado derecho, de perfil |
| 8 | Frente ¾ derecho | Esquina delantera derecha |

**Detalles:**

| # | Foto | Cómo sacarla |
|---|---|---|
| 9 | Frente de cerca | Parrilla y logo |
| 10 | Capó | Capó abierto, motor de frente |
| 11 | Óptica delantera | Faro delantero de cerca |
| 12 | Llanta | Llanta delantera, de frente |
| 13 | Puerta | Puerta del conductor abierta |
| 14 | Puerta trasera | Puerta trasera abierta (si tiene) |
| 15 | Al volante | Tablero desde el asiento de atrás, por el medio |
| 16 | Plazas traseras | Asientos traseros desde la puerta |
| 17 | Volante | Volante de frente |
| 18 | Pantalla | Pantalla multimedia encendida |
| 19 | Baúl | Baúl abierto |
| 20 | Óptica trasera | Faro trasero de cerca |

Si falta una foto (por ejemplo, un coupé sin puerta trasera), dejá el casillero vacío: los puntos que llevaban ahí no aparecen.
Ojo con **Subir varias en orden**: reparte las fotos 1, 2, 3… en orden. Si te salteaste una, revisá y corregí el casillero a mano.
