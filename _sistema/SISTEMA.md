# Sistema "Herramientas de Lucciano's" — guía para trabajar en él

> **Pegá este documento entero al principio de cualquier chat** en el que vayas a cambiar algo de las Herramientas (arreglar, mejorar o sumar una app). Si el chat puede leer links, también alcanza con pasarle:
> `https://raw.githubusercontent.com/Juanluccianos/herramientasluccianos/main/_sistema/SISTEMA.md`

## 0. Cómo usar este documento (para Claude)
- Esto describe cómo está armado TODO el sistema y cómo se trabaja. **Leelo entero antes de proponer o tocar nada.** Lo que dice acá es obligatorio.
- Antes de cambiar una app, **leé lo publicado en su repo** (GitHub `Juanluccianos`) y, si tocás un Worker, pedí su código actual como .txt.
- **Este documento se mantiene al día solo con cada entrega:** si tu cambio modifica algo de lo que dice acá (una app nueva, un rol, un Worker, una integración, una regla), actualizalo y mandalo **en el mismo zip** como `herramientasluccianos/_sistema/SISTEMA.md`, sumando una línea al **Registro de cambios** (punto 12). Si no cambia nada de esto, no lo mandes.
- La versión vigente es la del repo (`_sistema/SISTEMA.md`). Si la que te pegaron es más vieja, avisá.
- Ojo: el repo es público. `_sistema` no se ve en la página web, pero se puede leer en GitHub: **nunca** pongas claves, contraseñas ni datos personales en este documento.

---

## 1. Quién soy y cómo trabajamos
- Soy Juan, de Administración y Finanzas de Lucciano's. **No soy programador**: explicame en criollo, sin jerga, paso a paso y de a una cosa por vez. Tratame de vos.
- **Antes de tocar nada, leé lo publicado** en GitHub (usuario `Juanluccianos`). Nunca trabajes sobre versiones viejas ni de memoria.
- **Entregas: SIEMPRE un solo `.zip` con el formato del robot** (punto 7). Yo lo subo tal cual a `herramientasluccianos` y el robot publica todo solo. Nada de "un zip por repo" ni de pegar Workers a mano.
- **Una sola entrega completa y probada**, no pedacitos que me hagan subir todo diez veces.
- Si necesitás el código actual de un Worker, pedímelo como archivo **.txt** (lo copio desde Cloudflare → Edit code: es lo que está andando). Trabajá siempre sobre ese.
- Antes de pedirme que corra SQL, decime **en qué base de D1** va. Una instrucción por vez y decime qué tiene que responder.
- Al final de cada entrega: **qué subir, dónde, en qué orden y qué probar**.

---

---

## 2. Mapa del sistema
Repos en **https://github.com/Juanluccianos/** · Workers en `https://<worker>.lucciano-viaticos.workers.dev` · Cuenta de Cloudflare "Contabilidad@luccianos.com.ar's Account" (plan **Workers Paid**). El dominio luccianos.com.ar está en **otra** cuenta de Cloudflare (ahí se cargan los DNS).

| Herramienta | Repo | Dirección | Worker | Base D1 | id en el portal |
|---|---|---|---|---|---|
| Portal (login único) | [herramientasluccianos](https://github.com/Juanluccianos/herramientasluccianos) | herramientas.luccianos.com.ar | acceso-api | acceso | — |
| Facturas de proveedores | [facturasluccianos](https://github.com/Juanluccianos/facturasluccianos) | facturas.luccianos.com.ar | facturas-api | facturas | facturas |
| Gastos con tarjeta y efectivo | [facturasefectivoluccianos](https://github.com/Juanluccianos/facturasefectivoluccianos) | gastos.luccianos.com.ar | facturasefectivo-api | facturasefectivo | efectivo |
| Viáticos | [viaticosluccianos](https://github.com/Juanluccianos/viaticosluccianos) | viaticos.luccianos.com.ar | viaticos-api | viaticos-db | viaticos |
| Relevamientos | [relevamientosluccianos](https://github.com/Juanluccianos/relevamientosluccianos) | relevamientos.luccianos.com.ar | relevamientos-api | relevamientos | relevamientos |
| Liquidaciones Payway | [payway](https://github.com/Juanluccianos/payway) | payway.luccianos.com.ar | payway-api | payway | payway |
| Costos de insumos | [costosluccianos](https://github.com/Juanluccianos/costosluccianos) | costos.luccianos.com.ar | costos-api | costos | costos |
| Asientos contables | [asientosluccianos](https://github.com/Juanluccianos/asientosluccianos) | asientos.luccianos.com.ar | asientos-api | asientos | asientos |
| Calidad | [calidadluccianos](https://github.com/Juanluccianos/calidadluccianos) | calidad.luccianos.com.ar | calidad-api | calidad | calidad |
| Monitoreo BPM / POES | [bpmluccianos](https://github.com/Juanluccianos/bpmluccianos) | bpm.luccianos.com.ar | bpm-api | bpm | bpm |
| Ventas | [ventasluccianos](https://github.com/Juanluccianos/ventasluccianos) | ventas.luccianos.com.ar | ventas-api | ventas | ventas |
| Ruleta de sorteos (sin login) | [sorteoluccianos](https://github.com/Juanluccianos/sorteoluccianos) | ruletadesorteos.luccianos.com.ar | ruleta-ocr | — | — |
| Lectura con IA (compartida, paga) | — | — | gemini-luccianos | gemini-luccianos | — |

- Además: los robots de los reportes de ventas por mail, [luccianos-reporte](https://github.com/Juanluccianos/luccianos-reporte) (USA) y [luccianos-reporte-europa](https://github.com/Juanluccianos/luccianos-reporte-europa) (Europa), que también le mandan los números a Ventas (repos privados, pasados de la cuenta de Blas).
- Además: [facturas-lector](https://github.com/Juanluccianos/facturas-lector) (parte de Facturas: el que lee las facturas que llegan).
- El código de los Workers **no** está en los repos de las apps. La versión publicada está en Cloudflare (Edit code) y una copia **cerrada con candado** queda en `herramientasluccianos/_sistema/workers/` (la carpeta `_sistema` no se publica en la web porque empieza con guion bajo).
- **El robot** (`herramientasluccianos/.github/workflows/robot.yml`) publica las entregas: ver punto 7.
- Las apps se hablan entre sí con el encabezado `X-Integracion` (Viáticos → Efectivo, Facturas ↔ Costos). No tocar esas rutas sin avisar.
- **Lectura con IA: un solo servicio para todas.** El Worker `gemini-luccianos` lee comprobantes con este orden: **Claude → Gemini pago → Gemini gratis de respaldo**, y lleva el gasto del mes por app. Lo usan **Facturas** (facturas que llegan por mail), **Efectivo** (tickets), **Viáticos** (comprobantes de los supervisores) y **Costos** (renglones de cada factura: descripción, cantidad, unidad, precio).
- Si la app nueva necesita **leer con IA**, usa `gemini-luccianos` igual que esas cuatro: **nunca** otra conexión ni otra clave propia de Gemini o Claude.
- **Cómo se le pide una lectura a `gemini-luccianos`** (ejemplo real y público en `facturas-lector/lector.py`, función que llama a `/leer`): `POST <GEMINI_GATEWAY_URL>/leer` con encabezado `X-Gemini-Secret: <GEMINI_GATEWAY_SECRET>` y JSON `{ app: '<id de la app>', tarea: 'preciso', prompt, esquema (JSON schema de la respuesta), max_tokens, archivo: { mime, b64 }, presupuesto_ms, timeout_ms, ref }`. Responde `{ ok: true, datos, modelo, avisos }` o, si falla, `{ ok: false, categoria, definitivo, reintentar_en_s, mensaje }`. Desde un Worker se puede usar un service binding a `gemini-luccianos` en lugar de la URL. Los repos son todos **públicos**: leelos directo, no hace falta pedirlos.
- **Configuración → IA** (en las apps que leen con IA: Facturas, Gastos, Viáticos y Costos): bloque común `iaHtml(g)` con lo que gasta esa app y todas, mes a mes (historial que manda `gemini-luccianos` desde 1.4.0 en `pago.historial`), el tope y los modelos en uso. Facturas suma la tabla por sociedad. **Copiar el bloque común tal cual** (ver punto 6).
- Cuando sumes una app, agregá su renglón a esta tabla y su párrafo en el punto 3 (ver punto 0).

---

---

## 3. Qué hace cada herramienta
- **Portal** (`herramientasluccianos`): login único, tablero con "Para hoy" (lo pendiente de cada app), buscador Ctrl+K en todas las apps, "Administrar usuarios" (altas, permisos por app y rol, links de activación, "Mandar bienvenida"), Mi cuenta. Los mails (bienvenida, contraseña, link para entrar) salen por un Apps Script de contabilidad@ (`MAIL_URL` + `MAIL_CLAVE` en acceso-api). La guía PDF está en `guia-herramientas.pdf`.
- **Facturas de proveedores**: recibe las facturas que llegan por mail (con `facturas-lector`), las lee (reglas por proveedor o IA), las constata en ARCA y las carga en Shares; propuestas de pago que aprueba el **Director** (Daniel), agenda y análisis de pagos. Roles: carga, aprobador, admin, extra `director`, consulta.
- **Gastos con tarjeta y efectivo** (`facturasefectivoluccianos`): tickets de tarjeta corporativa y efectivo, escaneo desde el celular (cuenta compartida **Escaneo**, rol `solo_escaneo`), lectura por QR de ARCA o IA, carga en Shares, conciliación con el resumen. Recibe los gastos de Viáticos. Roles: carga, aprobador, admin, solo_escaneo, consulta.
- **Viáticos**: los supervisores escanean sus comprobantes desde el celular (fotos en Google Drive); administración ve Inicio, Comprobantes y Cierre por supervisor, exporta a Excel y pasa los gastos a Gastos/Shares. En "Supervisores" solo se define qué rinde cada uno (locales, fondo fijo, tarjeta). Roles: supervisor, admin, consulta.
- **Relevamientos**: relevamiento de locales con checklist, fotos, firma y puntaje, también sin señal (se envía después); planes de acción (tareas); bandeja de **Informes** para jefes; locales asignados por supervisor. Trae a las personas del portal (binding `ACCESO_DB`). Roles: supervisor, jefe, admin, consulta.
- **Liquidaciones Payway**: lee los PDF mensuales de Payway de todos los locales y los carga en Shares por local (un lote por mes). Roles: carga, aprobador, admin, consulta.
- **Costos de insumos**: toma de Facturas las facturas de materia prima ya cargadas en Shares, lee sus renglones con IA, arma el precio histórico de cada insumo, alertas de suba y comparación con el costo de las recetas de Shares. Roles: consulta, editor, admin.
- **Asientos contables**: carga de asientos en Shares, de a uno o por lotes desde Excel, con control de cuentas y balanceo. Roles: carga, aprobador, admin, consulta.
- **Calidad**: tareas de calidad por puesto (las personas de cada puesto se identifican por mail). Roles: ver su repo y su Worker.
- **Monitoreo BPM / POES** (`bpmluccianos`): registro digital de BPM y POES **por sector**, elegido arriba a la derecha con el mismo selector verde de sociedades de Facturas (hoy solo **Planta Helados**, registro **CAL-MN-05-REG-01.01**; cada sector tiene su checklist en `SECTORES` de bpm-api y las inspecciones guardan `sector`). Para sumar un sector: se agrega en `SECTORES` (Worker) con sus categorías e ítems. Cada inspección marca √ o X en 42 ítems de 5 categorías (Personal, Equipos, Elementos laborales, Instalaciones, Orden general); cada X lleva defecto, acción correctiva y fotos. Análisis (Pareto, por categoría, X por inspección por semana), historial, detalle con "Copiar para WhatsApp" y Excel. El borrador queda en el celular hasta guardarlo. **Fotos en Google Drive** por un Apps Script propio (`_sistema/apps-script-fotos-bpm.txt`, secretos `DRIVE_URL` + `DRIVE_CLAVE` en bpm-api): el Worker las sube, las sirve con la sesión de la persona y las manda a la papelera al borrar. Roles: equipo (carga y ve todo), admin (además verifica y borra; Configuración → Salud), consulta. Reemplaza la app que Calidad había armado en un artefacto de Claude (sus 2 inspecciones se pasaron solas).
- **Ventas** (`ventasluccianos`): ventas diarias por local de **Lucciano's USA y Europa** contra las mismas fechas del año anterior (fecha calendario, como el mail). Inicio (mes en curso, último día, año, 12 meses, ticket promedio; tabla por local con subtotales propios/franquicias; día a día del mes y mes a mes), ficha de cada local (tocando el local), Comparar períodos (cualquier rango, Excel con detalle por día y local) y Mes a mes por local. **No se carga nada en la app:** los robots de los reportes (`luccianos-reporte`, `luccianos-reporte-europa`) corren `enviar_app.py` después de mandar el mail y le pasan todo (historial por día, año anterior del master, meses de `mensual_master.json`, orden y grupo de los locales) a `POST /api/ingesta` con el encabezado `X-Ventas-Secret` (secreto `VENTAS_SECRET` en el Worker y en cada repo); el Worker guarda solo lo que cambió. Regiones `USA` (USD) y `EUR` (Europa, EUR), con el mismo selector verde de Facturas: **quien tiene acceso a Ventas ve las dos** (no depende de las sociedades del portal; el acceso se da en Administrar usuarios). La variación del total es "manzanas con manzanas" como el mail: solo los locales que ya vendían en esas fechas del año anterior (Madrid y Alicante suman venta pero no comparación). Roles: admin (además Configuración → Salud: último envío de cada robot y días faltantes) y consulta. "Para hoy" del portal: a los admin, si un robot lleva más de 2 días sin mandar ventas.
- **Ruleta de sorteos**: sorteo en las visitas a la fábrica; sin login (Worker `ruleta-ocr`).
- **gemini-luccianos**: servicio compartido de lectura con IA (Claude → Gemini pago → respaldo), con el gasto del mes por app.

**Quién es quién:** superadmins (entran a todo como admin): Juan (contabilidad@), Ximena y Fran. Socios con **consulta** en todas: Daniel, Franco y Chris Otero (Daniel además **Director** en Facturas). Jefes de supervisores: Marina Herber y Fabricio Mirabelli. Los permisos de cada persona se ven y se cambian en el portal → Administrar usuarios.

---

## 4. Cómo es el acceso (login único) — obligatorio

### Cómo lo vive la persona
1. Entra a **herramientas.luccianos.com.ar** con su mail y su contraseña (la misma para todo). La sesión **no vence**: no se la vuelve a pedir en ese dispositivo.
2. En el portal ve solo las herramientas a las que tiene acceso. Toca una y se abre **en la misma pestaña**, ya adentro.
3. En la app hay un botón negro **"‹ Herramientas"** (barra lateral, debajo del logo) y la ruta arriba "Herramientas / App / Pantalla" para volver.
4. **No hay "Cerrar sesión" ni "Cambiar contraseña" en las apps**: todo eso está en el portal (su nombre arriba a la derecha → Mi cuenta / Cerrar sesión). En la app, "Mi cuenta" solo muestra su mail, su rol y un botón "Ir al portal".
5. **Operativos** (quien tiene una sola app y rol supervisor o solo_escaneo): entran directo a su app y **no** ven el botón "Herramientas" (`herr_portal = 0`).
6. Si alguien abre la app directo sin sesión: pantalla con un solo botón **"Ir al portal"**. La app no tiene formulario de usuario y contraseña.

### Cómo funciona por dentro (frontend)
- Llegada desde el portal:
  - `#acceso=<código>` → `POST https://acceso-api.lucciano-viaticos.workers.dev/canjear` con `{codigo, app: '<id>'}` → devuelve `{token, usuario:{id,nombre,email}, rol, extras, ve_portal}`. Guardar el token, y en localStorage `herr_uid` = usuario.id y `herr_portal` = '1'/'0' (ve_portal).
  - `#portal!<uid>` o `#portal!<uid>=<ruta>`: si la sesión guardada es de **otra persona** (herr_uid distinto) o no es del portal, se borra y se pide de nuevo (`controlarCuenta`). Si hay `=<ruta>`, abrir esa pantalla (lo usan "Para hoy" y el buscador del portal).
  - Sin sesión → `https://herramientas.luccianos.com.ar/#ir=<id>` (el portal la consigue y vuelve).
- Todos los pedidos al Worker van con `Authorization: Bearer <token>`. Si responde 401, se borra la sesión y se muestra "Ir al portal".

### Cómo funciona por dentro (Worker)
- Service binding **`ACCESO` → `acceso-api`**.
- Para cada pedido: `POST /verificar` a acceso-api por el binding, con el mismo `Authorization` y `{ app: '<id>' }`. Devuelve `usuario {id, email, nombre}`, `rol` y `extras`. Guardar el resultado **60 segundos** en memoria (no consultar en cada pedido).
- **La persona se ata a su número del portal** (`usuario.id` → columna `portal_id` en la tabla de usuarios de la app): se busca primero por ese número y, si todavía no lo tiene, por mail (y se le guarda el número). Si el mail del portal cambió, se actualiza en la misma ficha: **nunca** se crea una ficha nueva por un cambio de mail. Si no existe, se crea sola con su `portal_id`. Copiar las funciones `asegurarPortalId` y `vincularPersona` de cualquier Worker (las 8 apps las tienen). Si la app guarda el mail en otras tablas (como Calidad en puestos y tareas), reemplazarlo ahí también (`cambioDeMail`).
- **Superadmins** (Juan, Ximena, Fran) llegan con rol `admin` en todas las apps: la app **tiene que tener** el rol `admin`.
- Rol **`consulta`** (socios: Daniel, Franco y Chris Otero) = ve todo como admin pero **no puede modificar nada**: todo pedido que no sea GET responde 403 "Tenés acceso de solo consulta: podés ver todo, pero no modificar nada."
- **Sin login propio**: nada de `/api/login`, claves, usuarios ni doble factor en la app.
- **CORS**: además de su propio dominio, aceptar `https://herramientas.luccianos.com.ar` (el portal le pide los pendientes y búsquedas). Se hace envolviendo el `export default` como en los otros Workers.

---

---

## 5. Diseño — igual en todas
- **Colores:** fondo `#f6f5f2`, tarjetas `#ffffff`, barra lateral `#eeede9`, líneas `#e5e3de`, texto `#15140f`/`#1c1b16`, gris `#6c6a62`, verde de acción `#4f7a28`, **pistacho `#A8C686`** (lo destacado), OK `#1f7a45`, aviso `#a35a07`, error `#b42318`. Modo oscuro incluido (el de styles.css).
- **Tipografías:** títulos y números **Manrope**; texto **Instrument Sans**; códigos IBM Plex Mono (solo para CUIT, números de comprobante, etc. — **los montos van en Manrope**, no en mono).
- **Barra lateral** (compu): logo + nombre de la app en mayúsculas chicas, botón negro "‹ Herramientas", menú agrupado (Trabajo / Datos / Configuración…), tarjeta del usuario abajo (iniciales, nombre, rol, modo oscuro, cuadritos al portal).
- **Barra de arriba:** ruta "Herramientas / App / Pantalla", buscador con **Ctrl+K** y botón de actualizar.
- **Inicio:** saludo ("Buen día, Juan"), una línea de contexto, tarjetas de resumen (**la principal en pistacho**) y lo pendiente. Cada pantalla con encabezado (título grande + bajada).
- **Filtros** como botones redondeados (chips) o selects compactos de 38 px. **Estados** con los colores de arriba (verde OK, naranja revisar, rojo error). Íconos de línea, trazo 2.
- **Celular:** si la usan en la calle, pensada primero para celular (botones grandes, barra de abajo); si es de oficina, que igual se vea bien.
- Antes de algo visual grande, mostrame una **vista previa**.
- **Nada se sale de su recuadro, en ninguna pantalla de ninguna app (regla de Juan, 07/12):** montos, tablas, filtros y la barra de arriba tienen que entrar en notebooks. Cada pantalla se prueba a **1536, 1350 y 1280 px** de ancho y en el celular (390 px) antes de entregar: ningún elemento con contenido más ancho que su recuadro y sin desplazamiento lateral de la página. Bloque común al final de `styles.css` ("Pantallas de notebook"): montos de las tarjetas que se achican solos (`container-type: inline-size` + `clamp(17px, 12cqi, 26px)`), entre 861 y 1500 px celdas más compactas y números de comprobante que pueden bajar de renglón, y en la barra de arriba la ruta no se corta (el buscador se achica primero). Los textos largos dentro de una celda (avisos, observaciones) nunca van con `white-space: nowrap`.
- **Celular — igual en todas las apps (regla de Juan, 09/12):** sin zoom con doble toque, sin zoom al tocar un campo y sin scroll de costado. Bloque común "Celular" al final de `styles.css` (o en un `<style>` en Viáticos, Relevamientos y el portal) + el mismo script al final de `app.js` (o en un `<script>`): `touch-action: manipulation` en `html, body` (el pellizco para agrandar sigue andando), campos con letra de 16 px en el celu (si es menor, el iPhone agranda la pantalla al tocarlos), `overflow-x: clip` en la página, pestañas (`.tabs`) en varios renglones y **las tablas que no entran pasan a tarjetas** (cada fila una tarjeta y cada columna un renglón "Columna … valor"; el script le pone a cada celda el nombre de su columna en `data-l` y la clase `tcelu` a la tabla). Una tabla angosta que ya entra queda como tabla; una que nunca tiene que pasar a tarjetas lleva `class="no-tarjeta"`. Se prueba cada pantalla a 390 px con los datos reales (en el navegador: un `iframe` de 390 px dentro de la misma app).

---

---

## 6. Comportamientos comunes — obligatorios
- **Aviso de versión nueva:** píldora negra abajo "Hay una versión nueva de <App>" + botón pistacho "Actualizar" (bloque `avisoVersionNueva`; modo `app.js?v=` como Facturas, o `sw.js` + `BUILD` como Relevamientos).
- **Todo instantáneo, sin pantallazos (regla de Juan, 03/12):** **todas** las pantallas (no solo Inicio y Salud: listas, análisis, detalle) abren al instante con lo último guardado por persona y se actualizan **de fondo**. Nunca una pantalla en blanco ni un "Cargando…" si ya se vio antes. Cómo: `RAPIDAS` cubre todos los GET de la app (salvo archivos/fotos); al entrar al Inicio se **precargan** de fondo las pantallas que se abren después; el detalle de un registro abre con lo que ya vino en la lista; el **marco** (barra lateral y barra de arriba) se dibuja una sola vez y al navegar solo cambia el contenido; **sin fundido** al cambiar de pantalla (`main.entra` no se usa); `/api/yo` también va guardado, así un F5 abre al instante. Referencia: Monitoreo BPM / POES 1.1 (medido con el servidor demorando 0,8 s: cambiar de pantalla 15-50 ms, F5 ~100 ms). Las apps que todavía no lo cumplen se van pasando de a una.
- **Pantallas rápidas (cómo funciona):** lo guardado se muestra al instante (por persona) y se actualiza de fondo. **Después de cualquier cambio (POST/PUT/DELETE) se borra lo guardado**, así los contadores y tableros se actualizan en el acto. Si el Worker guarda el tablero en su base (como Facturas y Efectivo, `kv.tablero_cache`), también se borra al haber un cambio. Cuando llegan datos nuevos de fondo, la pantalla se redibuja **suave** (`redibujoSuave`: sin animaciones, en el mismo lugar del scroll) y **espera** si la persona está escribiendo o tiene una ventana abierta (solo cuenta una ventana visible). Lo que cambia la persona (filtros, botones) se dibuja en el acto, nunca por `redibujoSuave`.
- **Ventanas:** un clic afuera solo cierra si empezó afuera (no al soltar el mouse después de seleccionar texto); Escape en un buscador primero borra lo escrito.
- **Tablas largas:** con alto máximo se desplazan adentro de su recuadro, encabezado fijo.
- **Sin usuarios propios:** ninguna pestaña "Usuarios", "Cambiar clave" ni "Cerrar sesión".
- **Configuración → Salud** (si la app usa servicios externos: Shares, Drive, IA): bloque común `saludHtml(bloques)`, igual en todas: dos bloques cortos, **Conexiones** y **Datos**, una línea por cosa (OK / Falta, qué es en pocas palabras, botón Probar a la derecha, error en rojo debajo). Lo de IA va en su pestaña, no en Salud. El bloque común (`cfgEstilos`, `saludHtml`, `iaHtml`) está igual en todas las apps: si se cambia, se cambia en todas. **Quién ve Configuración:** solo admin en todas (Juan, Ximena, Fran); en Relevamientos los jefes ven Administración (locales y checklist) pero no Salud; Calidad no tiene. La pestaña recordada y las pantallas rápidas hacen que abra al instante.
- **Instalable** (PWA) con la tarjeta "Instalar en el celular" en Mi cuenta.
- Mensajes cortos y en criollo; confirmación antes de borrar; estados vacíos con texto claro ("Todavía no hay…").

---

---

## 7. Cómo se entrega: un solo zip para el robot (obligatorio)
Juan sube **un solo archivo `.zip`**, sin descomprimir, a la raíz de **herramientasluccianos** (Add file → Upload files → Commit). El robot de GitHub lo abre y en uno o dos minutos publica todo: copia cada app a su repo (GitHub Pages las actualiza), publica los Workers en Cloudflare y deja un resumen ✅/❌ en la pestaña **Actions**. Después borra el zip.

**Formato del zip** (nombre sugerido: `entrega-AAAA-MM-DD-tema.zip`):
```
entrega.zip
├── facturasluccianos/            ← una carpeta por repo, con el NOMBRE EXACTO del repo
│   ├── app.js                    ← los archivos que cambian, con su ruta dentro del repo
│   └── index.html                   (si hay subcarpetas, van igual: icons/icon-192.png)
├── viaticosluccianos/
│   └── …
├── herramientasluccianos/        ← el portal; lo que va en _sistema/ queda oculto
│   └── index.html
└── workers/                      ← los Workers, CERRADOS con candado
    ├── facturas-api.js.cerrado   ← <nombre exacto del Worker en Cloudflare>.js.cerrado
    └── acceso-api.js.cerrado
```
- Solo los archivos que cambian. El robot **pisa** archivos, **no borra** nada: si hay que borrar un archivo, avisale a Juan.
- Repos válidos: los de la tabla del punto 2, `facturas-lector`, `sorteoluccianos`, `luccianos-reporte` y `luccianos-reporte-europa` (estos dos tienen workflows: el token del robot necesita además **Workflows: Read and write**). Un repo **nuevo** tiene que agregarse a mano al token del robot (`GH_REPOS_TOKEN`, Contents: Read and write): pedíselo a Juan con los pasos.
- **Workers:** el robot solo actualiza el **código** de un Worker que ya existe; los bindings y los secretos quedan como están. Un Worker **nuevo** se crea una vez a mano en Cloudflare (con sus bindings y secretos) y desde ahí se actualiza por el robot.
- **Regla de oro:** los Workers se cambian solo por el robot. Si alguien editó uno a mano en Cloudflare, pedí el .txt actual antes de tocarlo.

**Cómo cerrar un Worker con candado** (cifrado híbrido RSA-OAEP-SHA256 + AES-256-GCM; el robot lo abre con el secreto `LLAVE_ABRIR`). Llave para cerrar (pública, no abre nada):
```
-----BEGIN PUBLIC KEY-----
MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEA1RQeYTnXiC52hcKLtIFb
ur95RC7h3vGF+p/8Yg6W5O/4vOg8naxdwcqQp6YlD6iZhvJs9OnQZUwjVfxoDhN+
dtKfnP39VoHl7+r7p/vNzwp8KDXiC5bvsBE8tEWv8kmyQAFZbEF3DC0v2ZXIyZT0
UWxO6MpOxEJIieNiQM3tUOGCqs24gPqnkjGHLN5LHwrpHypWeKYvDgJj7kiEqs+w
1hlxQ51I9zb9IJC+QqyBc4+LgoRPc0pQiYdMPoY2KL+vcsuJJjDoATt73nB36qhz
kTfjdsf8FUpSY8hexYj0Nbzh3cUbGV/GaK/qoERsiATHCOWvJlt1FMUYGnAhR83N
ptXIFN1S1lybh4CEnPJeyzzue/asczp0HsEvwurjuZ3jOhDvXkI5PRaWx2rKbxOY
ipOjhvD78o6GOGQNcXMlM64sQBnw+A/AfsRZ9vsU6xmSmx1F0CT1J6s6Gufye8hb
a6tZbS01So6PxxX5NimX8fPhTeXL0IWbkGgLeB0IkG6n47Be+nGYB59/dYSYO9Pe
lmPaa6gbFz9Xa8ZloZjplc8G89EWCuk/bZJUsevc184xNij0I7IbgcWlHmWYpcbL
5JsIb15ssznnUFUOMpEMu2mAFvGjK0KF+MjkQFaGC5BreUeXT69YLb37R8t64R0i
246DO1gkqMegjBfH2qkrU0UCAwEAAQ==
-----END PUBLIC KEY-----
```
Script (Node 18+), se corre como `node cerrar.mjs facturas-api.js` y genera `facturas-api.js.cerrado` (poner la llave de arriba en `llave_cerrar.pem` al lado del script):
```js
// Cierra con candado un Worker para la entrega: node cerrar.mjs archivo.js  →  archivo.js.cerrado
import fs from 'node:fs'; import crypto from 'node:crypto';
const pub = fs.readFileSync(new URL('./llave_cerrar.pem', import.meta.url));
for (const f of process.argv.slice(2)) {
  const llave = crypto.randomBytes(32), iv = crypto.randomBytes(12);
  const c = crypto.createCipheriv('aes-256-gcm', llave, iv);
  const data = Buffer.concat([c.update(fs.readFileSync(f)), c.final()]);
  const k = crypto.publicEncrypt({ key: pub, padding: crypto.constants.RSA_PKCS1_OAEP_PADDING, oaepHash: 'sha256' }, llave);
  fs.writeFileSync(f + '.cerrado', JSON.stringify({ v: 1, k: k.toString('base64'), iv: iv.toString('base64'), tag: c.getAuthTag().toString('base64'), data: data.toString('base64') }));
  console.log('cerrado', f);
}
```
**Nunca** pongas un Worker sin cerrar en el zip: el repo es público.

**Versiones:** en cada entrega subí el número en `index.html` (`app.js?v=` y `styles.css?v=`) y, en las apps con service worker, el `CACHE` de `sw.js` **y el mismo valor en `BUILD`** (Relevamientos y Viáticos). Sin eso, los navegadores no toman el cambio y no aparece el aviso de versión nueva.

**Orden:** si hace falta SQL o crear algo en Cloudflare, eso va **antes** de subir el zip; decíselo a Juan paso a paso. Después: subir el zip → mirar el resumen en Actions → probar con Ctrl+F5.

**Al final de cada entrega**, decile a Juan: qué trae el zip, si hay algo para hacer antes (SQL, binding, secreto) y qué probar. Y revisá en GitHub que los archivos hayan quedado publicados.

---

---

## 8. Cuidados
- **Base de datos:** índices en lo que se filtra seguido; nada que recorra tablas enteras en cada pantalla; nada que consulte cada pocos segundos (mínimo 15 s, y solo con la pantalla abierta). Aunque el plan es pago, leer de más hace todo más lento y se cobra.
- Secretos (claves de APIs) **solo** como Secrets del Worker, nunca en el repo.
- Probar antes de entregar: sintaxis, una prueba simulada del Worker (acceso, rol consulta, CORS del portal) y capturas de las pantallas.

---

---

## 9. Si es una app nueva

**No se arranca de cero.** La app nueva se arma copiando la estructura de **Calidad** (la más nueva) o de **Asientos**, y se adapta. Así hereda todo lo que ya funciona:

- Archivos del repo: `index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest`, `icons/` (icon-192, icon-512, apple-touch-icon), `logo-negro.png`, `logo-blanco.png`, `CNAME` (con su subdominio).
- `styles.css` se copia **tal cual** (colores, tipografías, modo oscuro, tablas, botones, chips, barra lateral). Solo se agrega lo propio de la app al final, sin cambiar lo común.
- De `app.js` se copian tal cual estos bloques: `api()` + "Pantallas rápidas", acceso desde el portal (`#portal`, `#acceso=`, `controlarCuenta`), `marcoHerramientas`, `avisoVersionNueva`, ojito de contraseña, tarjeta "Instalar en el celular", `toast`, `confirmar`, `modal`, el router por `#/ruta` y la barra lateral.

---

**a) Cloudflare**
- Base D1 nueva con el nombre de la app; Worker `<app>-api` con bindings `DB` (su base) y `ACCESO` (acceso-api).
- Repo nuevo en GitHub con GitHub Pages y `CNAME` = `<app>.luccianos.com.ar`; DNS (CNAME a `juanluccianos.github.io`) en la **otra** cuenta de Cloudflare. Explicame cada paso.

**b) Base `acceso`** (SQL, de a una instrucción):
- Tabla `apps` (columnas: `id, nombre, url, color, roles, orden, activa`). `roles` es un JSON con los roles de la app (siempre incluye `admin` y `consulta`; si hay permisos especiales, como el Director de Facturas, van como extras).
- Tabla `permisos` (`usuario_id, app_id, rol, extras`): los permisos de cada persona. Después se administran desde el portal (Administrar usuarios).
- Los socios llevan `consulta` en la app nueva salvo que yo diga otra cosa.

**c) Portal** (`herramientasluccianos/index.html`):
- `APPS_TODAS`: nombre, repo, url, área (`compras`, `contable`, `costos` o `gestion`), icono, color, resumen, 3 puntos, usuarios, dispositivos.
- `ICONOS` (ícono de línea, trazo 2) y `PREVIAS` (la mini vista de la tarjeta, como las otras).
- `ID_ACCESO` (repo → id), `CON_LOGIN_UNICO` y `API_APP` (dirección del Worker).
- Si suma: su entrada en `PENDIENTES` ("Para hoy") y en `BUSCADORES` (buscador Ctrl+K del portal), con su ruta para abrir directo.

**d) Mails** (`acceso-api`): agregar la app en `QUE_HACE` (qué hace y qué puede hacer cada rol, en criollo); si tiene roles operativos (celular), también en `PARA_QUE_OPERATIVO`.

**e) Guía**: sumar la app a la guía PDF de Herramientas (qué hace, para qué sirve, beneficio para la empresa, quién la usa).

---

**Lo que Juan completa para la app nueva:**
(Completá:)
- **Nombre** y dirección que querés (ej. `calidad.luccianos.com.ar`):
- **Para qué sirve** (qué problema resuelve):
- **Quién la usa y con qué rol** (y qué puede hacer cada rol):
- **Qué se carga** (datos, fotos, archivos…):
- **Qué se ve** (listados, tableros, informes, exportaciones):
- **Dónde se usa** (celular, compu o los dos):
- **Conexiones** (¿Shares? ¿Drive? ¿lectura con IA? ¿otra app de Herramientas?):
- **Qué tiene que aparecer en "Para hoy"** del portal:

---

## 10. Checklist de entrega
- [ ] Copia de la base (Calidad o Asientos) con styles.css tal cual
- [ ] Acceso por portal, sin login propio, sin "Cerrar sesión"
- [ ] Worker con ACCESO, verificación cacheada, persona atada a `portal_id`, roles `admin` y `consulta`, CORS del portal
- [ ] Botón "‹ Herramientas", ruta arriba, Ctrl+K, Inicio con saludo y tarjetas
- [ ] Aviso de versión nueva y pantallas rápidas
- [ ] Alta en base `acceso`, portal (APPS_TODAS, ICONOS, PREVIAS, ID_ACCESO, CON_LOGIN_UNICO, API_APP, pendientes/buscador) y mails (QUE_HACE)
- [ ] DNS y GitHub Pages explicados paso a paso
- [ ] Guía PDF actualizada (si cambió algo visible) y **este documento actualizado en el zip** si cambió algo de lo que describe
- [ ] Un solo zip con el formato del robot (repos con su nombre exacto, Workers `.js.cerrado`), versiones subidas, e instrucciones de qué hacer antes, qué subir y qué probar

---

---

## 11. Multi-país (definido, en construcción)
Shares habilitó sus APIs para otras sociedades (manual "sociedades-multi-pais.md"): mismo usuario y clave, campo `pais` con la **sigla** de la sociedad; sin `pais` = Argentina (con `cuit_empresa`); afuera de Argentina no se manda CUIT. Siglas: `U`, `U2` (Uruguay) · `ESP`, `ESP2`, `ESP3`, `ESP4` (España) · `ITA`, `ITA2` (Italia) · `USA`, `USA2`, `USA3`, `USA4` · `CL`, `PY`, `MAR`. En Italia y España los impuestos de facturas van como `ritenuta` y `sconto`. Recetas: `/recipes?pais=…`.

**Decisiones:**
- **Para la gente de Argentina no cambia nada:** solo ven Argentina, sin selector.
- **Sociedades por persona** (nuevo en el portal → Administrar usuarios). Sin tildar = solo Argentina.
  - **Blas:** Europa y Uruguay (ESP, ESP2, ESP3, ESP4, ITA, ITA2, U, U2). **No ve nada de Argentina.**
  - **Belu:** USA (USA, USA2, USA3, USA4). **No ve nada de Argentina.**
  - **Juan, Ximena, Fran y los socios:** todas.
- Quien tiene más de una sociedad ve en cada app **"Sociedad: … ▾"**; todo lo que ve y carga es de esa sociedad (listas, tableros, "Para hoy", buscador). Cada dato queda marcado con su sociedad; lo existente queda como Argentina.
- **Apps multi-país:** Facturas, Asientos y (quizás) Costos. Gastos con tarjeta, Payway, Viáticos, Relevamientos y Calidad: solo Argentina por ahora.
- **Hecho (30/11) — Costos multi-país** (costos-api 1.9.0, app 1.10.0, facturas-api 2.17.0):
  - **Facturas** pasa a Costos también las facturas de afuera (`/api/integracion/costos/*`): con `pais`, estado traducido (`ext_cargada`→`cargada`, `ext_rechazada`→`rechazada`, resto→`lista`/`excepcion`), tipo 3 si es nota de crédito, `cuit` = identificador fiscal del proveedor como lo tiene Shares, neto de `importes`, moneda de la sociedad con cotización 1, `es_mp` y `cuenta_den` según `cuentas_ext`.
  - **Costos**: columna `pais` en `facturas` e `insumos` (lo existente = `ARGENTINA`); `_sociedades` desde `/verificar`; todas las rutas usan `?soc=` (sin dato = Argentina) y controlan que la persona tenga la sociedad. Insumos, vincular (sugerencias y elección solo de la misma sociedad), unir (no entre sociedades), alertas, tablero, facturas y Salud filtrados por sociedad; precios en su moneda. Si la base no deja repetir el nombre de un insumo entre sociedades, el de afuera lleva la sigla entre paréntesis. `RE_CUENTA_COSTOS` reconoce cuentas en italiano/inglés; prompt de renglones propio para facturas de afuera (idioma, formato de números, lb/oz) y alícuotas del país al corregir precios con IVA.
  - **Recetas por país, listas aunque todavía no se sepa si están en Shares**: cada sociedad de afuera tiene sus tablas (`recetas__ITA`, `mp_shares__ITA`, `hist_recetas__ITA`, `hist_mp_shares__ITA`, se crean solas) y se traen con `/recipes?type=…&pais=…`. El cron las prueba una vez por día para las sociedades que ya tienen algo en Costos; si Shares no tiene recetas, avisa "Shares no tiene recetas cargadas para esta sociedad" y vuelve a probar al día siguiente.
  - **App**: el mismo selector de sociedad que Facturas, `api()` agrega `soc=`, montos con el símbolo de la moneda; al cambiar de sociedad se vacían las recetas en memoria.
  - Blas y Belu no tienen acceso a Costos: lo usan Juan y los superadmins; después se decide si se les da.
- **Pendiente chico (portal):** sacar las siglas (USA, USA2…) que se muestran debajo de cada sociedad en Administrar usuarios.
- **Facturas de otros países llegan a otro mail** (configurar más adelante); mientras tanto se cargan subiendo el PDF.
- Orden: 1) portal (sociedades por persona + selector común) → 2) Asientos → 3) Facturas → 4) Costos.
- **Hecho (27/11):** portal → Administrar usuarios → **Sociedades** (tabla `usuario_sociedades` en la base `acceso`; sin filas = solo Argentina; superadmins = todas). `acceso-api` devuelve `sociedades` (lista de siglas) en `/verificar`, `/canjear` y `/yo`, y el catálogo en `/yo` (`sociedades_catalogo`) y `/admin/usuarios`. Las apps lo usan para mostrar solo lo de cada persona.
- **Hecho (27/11) — Asientos:** las sociedades de otros países se cargan en Configuración → Empresas con **"Agregar sociedad de otro país"**: su clave es la **sigla** (columna `cuit` = sigla, columna nueva `pais`; lo existente quedó `ARGENTINA`). Cada persona ve y toca solo las empresas de sus sociedades (listas, tablero, lotes, asientos, plan de cuentas, envío). A Shares: afuera de Argentina va `pais` y sin `cuit_empresa`; el plan de cuentas se trae con `/supplier-invoices/concepts?pais=`. Quien no tiene Argentina no ve "Traer de la app de facturas" ni "Nueva empresa a mano". En Asientos no hace falta un selector aparte: el desplegable de Empresa ya separa por sociedad.
- **Facturas — lo que se sabe de Shares para otros países** (probado con ITA el 27/11, desde Facturas → Configuración → Salud → "Sociedades de otros países (prueba)"):
  - `GET /supplier-invoices/concepts?pais=ITA` funciona igual que en Argentina (codigo_concepto + denominacion). ESP y USA también.
  - **Proveedores de afuera se identifican por su número interno de Shares (`id`)**. Shares valida "CUIT de 11 dígitos" con el control argentino, así que NO acepta buscar por partita IVA/NIF/EIN.
  - **Confirmado: `GET /supplier-invoices/provider?pais=ITA&id=16`** (con parámetros, no en la ruta) devuelve `{ id, razon_social, cuit (= partita IVA), condicion_iva, saldo }`, y los números son correlativos (16, 17, 18…). → **La app arma sola el padrón de cada sociedad** recorriendo los números (una vez, en segundo plano, con pausa; se corta tras varios números vacíos seguidos) y lo completa con las impagas (`/pending` también trae `proveedor { id, cuit, razon_social }`). Así reconoce al proveedor por la partita IVA leída en la factura, sin que nadie cargue números.
  - `POST /supplier-invoices/recent` con `{ pais, id_proveedor, estado, limit }` funciona (sirve para duplicados). `POST /supplier-invoices/pending` con `{ pais, pagina, limit }` funciona.
  - Formato de una factura de Italia en Shares: tipo `F`, punto de venta y número como en Argentina, `cuit_empresa` vacío, `proveedor { id, cuit: partita IVA, razon_social }`, items `{ id_concepto_fc, codigo_concepto, importe, alicuota: 22, iva }`, y **el IVA del 22% va en `neto_21` / `iva_21`** (el casillero de la alícuota general). `ritenuta` y `sconto` existen en totales.
  - **Dudas para Shares (se juntan y se manda UN solo mail completo más adelante; no mandar sueltas):**
    1. En qué campos de `totales` van las otras alícuotas de IVA de afuera (Italia 10% / 5% / 4%, España 10% / 4%): ¿`neto_10_5`/`iva_10_5`, `neto_otros`/`iva_otros` u otro criterio?
    2. Retenciones y descuentos de afuera (`ritenuta` d'acconto en Italia, retención IRPF en España, `sconto`): en qué campo va cada uno, con qué signo, y si `importe_total` es el total del documento o el neto a pagar (total − retención). ¿Llevan un ítem con su propio `id_concepto_fc`?
    3. Plan de cuentas contable por API: ¿qué endpoint devuelve el plan de cada sociedad con el **legajo** de la cuenta (el código de hasta 3 dígitos que usa `/accounting/direct-entries`)? El de conceptos trae el código de 6 dígitos de facturas.
    (Sumar acá las que vayan apareciendo.)
  - Plan para Facturas de afuera: subir PDF eligiendo la sociedad → lectura con IA para facturas extranjeras → sin ARCA → proveedor reconocido solo por la partita IVA con el padrón de la sociedad → duplicados por `id_proveedor` → envío con `metadata.pais` y ritenuta/sconto en ITA/ESP → cada persona ve solo sus sociedades (listas, tablero, "Para hoy", buscador).
- **Hecho (30/11) — Facturas, parte A** (facturas-api 2.11.0, app 2.12.0):
  - Quien tiene más de una sociedad ve arriba **"Sociedad: … ▾"** (se recuerda la última). Con Argentina, la app es la de siempre. Con otra sociedad se usan pantallas propias (`#/x/inicio`, `#/x/facturas`, `#/x/factura/ID`, `#/x/proveedores`): Inicio, Facturas (con "Enviar todas a Shares") y Proveedores.
  - **Quien no tiene Argentina (Blas, Belu)** solo puede usar `/api/yo` y `/api/ext/*`: todo lo de Argentina le da 403 (y el portal no le muestra nada de Facturas en "Para hoy"/buscador). Cada ruta `/api/ext` controla que la persona tenga esa sociedad.
  - **Datos:** misma tabla `facturas` con columna nueva `pais` (lo existente = `ARGENTINA`) y **estados propios `ext_*`** (`ext_recibida`, `ext_leyendo`, `ext_revisar`, `ext_lista`, `ext_enviando`, `ext_cargada`, `ext_error`, `ext_rechazada`): ninguna consulta de Argentina (lector, cola, pagos, tablero, listas, Costos) las ve. Tablas nuevas: `proveedores_ext` (padrón por sociedad), `padron_ext` (avance del recorrido), `cuentas_ext` (plan de cuentas por sociedad, se renueva cada 24 h). Se crean solas (`migraciones_ext` en `kv`).
  - **Circuito:** subir PDF (se guarda en Drive con el prefijo `[SIGLA]`, el ordenador de Drive no lo toca; el mismo PDF no se duplica) → **lectura con IA por el cron** (cada 5 min; la primera de la fila apenas arranca) por el binding `GEMINI` (`POST /leer`, mismo pedido que el lector, prompt para facturas extranjeras; si no hay IA, se reintenta). **Nunca con el navegador esperando:** si la pestaña se cerraba a mitad de la lectura, Cloudflare la cortaba y `gemini-luccianos` lo tomaba como "no respondió a tiempo" y pausaba 3 min la IA de todas las apps (pasó el 30/11, arreglado en 2.11.1). La pantalla de la factura se actualiza sola cada 15 s mientras se lee → proveedor por identificador fiscal con el padrón (sin prefijo IT/ES; si no, por nombre exacto con aviso; o a mano por N.º de Shares) → cuenta: la que más usa el proveedor en Shares, si no la sugerida por la IA → controles sin ARCA (faltan datos, no cuadra, duplicada en la app y en Shares por `id_proveedor`) → un aprobador la envía (en el momento, con control en vivo de duplicado).
  - **A Shares:** `cuit_empresa` vacío, `metadata.pais` = sigla, `proveedor { id, cuit: identificador fiscal, razon_social, condicion_iva }`, tipo `F` / `R` (nota de crédito), serie/año como punto de venta y correlativo como número. IVA de la alícuota general (ITA 22, ESP 21, U 22) en `neto_21`/`iva_21`; no gravado, exento y otros impuestos (bollo) en `concepto_no_gravado`. **USA:** sin IVA, todo (incluido el sales tax) a `concepto_no_gravado`, como costo.
  - **Frenadas hasta que responda Shares** (avisan "pendiente de Shares"): otras alícuotas de IVA (duda 1) y facturas con retención o descuento (duda 2).
  - **Padrón:** se empieza a armar solo la primera vez que alguien entra a la sociedad; el cron lo sigue cada 5 min (pausa de 350 ms entre consultas, corta tras 30 números vacíos seguidos) y lo completa con las impagas. En Proveedores: "Buscar proveedores nuevos" (aprobador, desde el último número) y "Rehacer completo" (admin).
- **Hecho (30/11) — Facturas: pagos y análisis para las sociedades de afuera** (facturas-api 2.12.0, app 2.13.0). Funcionan igual que en Argentina: **Agenda de pagos, Propuestas de pago, Análisis de pagos y Análisis de compras**, cada una con los datos y la **moneda de la sociedad elegida** (EUR, USD, UYU…; nunca se mezclan monedas).
  - **Una propuesta por sociedad.** En `lotes_pago.cuit_empresa` y `shares_impagas.cuit_empresa` va la **sigla** para las de afuera (las de Argentina siguen con CUIT de 11 dígitos: así se separan). **Blas** arma las de Europa y Uruguay, **Belu** las de USA, **Daniel** (Director) las aprueba todas: en "Aprobar pagos" ve en una sola lista las de todas sus sociedades, cada una con su nombre y su moneda, y le llega el mismo mail.
  - Impagas de afuera: `/supplier-invoices/pending` con `{ pais }` (sin `cuit_empresa`); el cron las renueva junto con las de Argentina (las sociedades que ya tienen padrón). Las facturas de la app se reconocen por el número de proveedor de Shares; cuando dejan de figurar impagas, quedan pagadas solas (afuera no se consulta el detalle de la orden de pago).
  - **IBAN** en vez de CBU: lo lee la IA de la factura y se puede cargar a mano en Proveedores (`proveedores_ext.iban`); si no coinciden, la propuesta lo marca. Categorías de pago por cuenta también por sociedad (`cuentas_ext.categoria`, con palabras en italiano e inglés para sugerirlas).
  - Las pantallas son las mismas de Argentina: la app le agrega `soc=` a las rutas de pagos, análisis y empresas, y el Worker filtra por esa sociedad y controla que la persona la tenga.
  - **Siglas:** no se muestran en ningún lado (solo el nombre y el país); la sigla queda por dentro para Shares. Selector nuevo: botón verde con la lista agrupada por país (Argentina, Europa, Uruguay, Estados Unidos).
  - Se sacó la prueba "Sociedades de otros países" de Salud (ya cumplió).
- **Hecho (30/11) — Facturas 2.13.0 / app 2.14.0: las sociedades de afuera se ven y se usan igual que Argentina.** Mismo menú y mismo orden (Inicio · Para revisar · Enviar a Shares · Todas las facturas · Agenda de pagos · Propuestas de pago · Análisis de pagos · Proveedores · Análisis de compras · Configuración · Guía), mismo Inicio (Recibidas hoy, Leyendo, Para revisar, Listas, Cargadas, "Qué está trabando", últimas), buscador arriba y Anterior/Siguiente en cada factura.
  - **Configuración de cada sociedad** (admin): Salud (Shares, lectura con IA, padrón, plan de cuentas, impagas, datos de la sociedad), Cuentas (plan de cuentas de Shares con su categoría de pago, botón para actualizarlo), Gasto en IA y Auditoría.
  - **Gasto en IA por sociedad** (Configuración → "Gasto en IA", también en Argentina): tabla de los últimos 6 meses en dólares. Cada lectura de afuera anota su costo (`costo_usd` que devuelve `gemini-luccianos`) en la tabla `gasto_ia (mes, soc)`; el cron guarda cada 30 min el total del mes de la app (`soc = '_TOTAL'`); **Argentina = total − lo de afuera**, porque el lector de Python no informa el costo factura por factura. Ruta `/api/admin/gasto-ia` (solo admin).
  - **Hecho (30/11) — parte B:** "Para hoy" y buscador del portal con todas las sociedades de cada persona (Facturas `/api/portal/pendientes` y `/api/portal/buscar`; Blas y Belu ven lo suyo, Daniel ve las propuestas que esperan su firma). Los links del portal llevan la sociedad: `#/soc/<SIGLA>/<ruta>` (la app la elige sola). Guía de uso propia para las sociedades de afuera (sin ARCA ni CUIT).
  - **Falta:** mail propio para las facturas de afuera (cuando lo pidan) y las dudas 1 y 2 a Shares.
- Shares preguntó desde dónde llegan las conexiones: los Workers no tienen IP fija (red de Cloudflare); proponer identificar por usuario de API o encabezado secreto.

---

## 12. Registro de cambios
(Una línea por cambio que afecte a este documento, la más nueva arriba.)
- 2026-12-09 · **Celular en todas las apps** (Facturas, Gastos, Viáticos, Asientos, Payway, Costos, Calidad, Relevamientos, Monitoreo BPM, Ventas y el portal): bloque común "Celular" (ver §5). Revisado a 390 px con los datos reales: había scroll de costado en las tablas de todas las apps con listas (Gastos, Facturas, Costos, Asientos, Viáticos), en Viáticos la pantalla de administración medía el doble de ancho que el celu, en Facturas → Agenda de pagos la tabla se salía 500 px y el filtro "Propuesta" se cortaba, y en Configuración y el portal las pestañas se cortaban. **Portal:** ícono para instalarlo en el celu (pistacho `#A8C686` con el logo negro, `icons/`, `manifest.webmanifest`, `apple-touch-icon`), en el celu "Para hoy" en dos columnas compactas y las herramientas en lista de una columna por defecto. Payway y Monitoreo BPM llevan el mismo bloque pero no se pudieron revisar en vivo (sin permiso del navegador para esos sitios).
- 2026-12-09 · **Viáticos (viaticos-api)**: el escaneo del supervisor le da 40 s a la lectura (antes 22 s: con la reserva del respaldo, Claude tenía ~7 s y fallaba 1 de cada 3; la mitad de lo que leía el respaldo llegaba sin CUIT ni fecha). Claude tarda 5–7 s en promedio: el supervisor no espera más que antes, solo deja de fallar. Datos de las últimas 2 semanas: Costos 139/139 bien (5,7 s), Facturas 95 % (7,4 s), Gastos 66 % y Viáticos 70 % por falta de tiempo.
- 2026-12-09 · **gemini-luccianos 1.5.0 + Gastos 1.9.1**: en modo pago una falla suelta (demora, saturación, error) ya no saca a Claude ni a Gemini de la cadena para todas las apps: recién a la 3.ª falla seguida se pausa ese modelo 1 minuto (antes 2–5 min a la primera); la cuota por minuto, como mucho 30 s. Reparto del tiempo: la reserva para el respaldo baja de 12 s/45 % a 8 s/30 % y Claude usa el 75 % de lo que queda (antes 60 %): con 24 s de presupuesto Claude tenía ~7 s, por eso los tickets del 7/12 terminaron en el respaldo. Gastos: la lectura corta en segundo plano (24 s) va sin respaldo (Claude ~17 s); si no llega, se relee al minuto con 45 s y respaldo como último recurso.
- 2026-12-09 · **Sin pausas de la IA por demoras (plan pago)**: Facturas 2.24.4 ya no pausa la IA por cuota por minuto, saturación, demora o "sin cupo" (la de 30 min era del plan gratis): la factura vuelve a la fila y se reintenta; solo pausa por problemas de cuenta (sin crédito, tope del mes, clave, cuota del día). Costos 1.10.1: una demora o saturación ya no frena la tanda 3 minutos; esa factura vuelve a la cola y se sigue con la próxima (solo frena el tope del mes). Gastos ya reintentaba sin pausar (1.8.2). Criterio: con el plan pago, ninguna app pausa la IA por una falla puntual.
- 2026-12-09 · **Gastos 1.9.0** (facturasefectivo-api 1.9.0): **segunda lectura automática**. Si la IA leyó con el respaldo (Workers AI) o le faltan datos clave (CUIT válido, fecha, total o número), el comprobante no va a revisión: vuelve a la cola y se relee solo con el modelo preciso y más tiempo (hasta 3 veces si fue el respaldo, 1 si faltaban datos). Ilegibles o "no es comprobante" no se releen. En viáticos, lo que la IA no pudo leer y el supervisor sí cargó (fecha, total, CUIT) se completa con lo del supervisor, con aviso. Lo que ya estaba en revisión por eso y nadie tocó entra solo a la segunda lectura (columna nueva `relecturas`, se crea sola). "Volver a leer" de una persona no se reencola.
- 2026-12-09 · **Ventas / reporte Europa**: nueva clasificación de locales de Europa: **franquicias solo Alicante y Granada**; el resto (Barcelona 1 y 2, Madrid, Roma, Málaga 1 y 3, Valencia) son **propios**. Se cambia en un solo lugar: `PROPIAS` y `FRANQUICIAS` de `report.py` (luccianos-reporte-europa); de ahí salen los mails diario, semanal y de cierre, y la app Ventas lo toma en el próximo envío. USA sin cambios.
- 2026-12-07 · **Gastos 1.8.2** (facturasefectivo-api 1.8.2): los tickets ya no quedan horas en "Lectura en cola". El cron leía de a 2 cada 5 minutos (límite del plan free, que ya no usamos): ahora vacía toda la cola, de a 3 a la vez. Además la pantalla **Para revisar** empuja la cola (si hay algo esperando se lee en ese momento) y se actualiza sola cada 8 s mientras haya algo leyéndose. Los primeros reintentos van seguidos (1, 1, 2, 5 min) y lo que sugiere gemini-luccianos se limita a 5 min en los primeros 3 intentos. Criterio: una cola de lectura nunca se procesa "de a poco" por cron; se vacía entera.
- 2026-12-07 · **Gastos 1.8.1** (facturasefectivo-api 1.8.1): un local dado de alta en **Viáticos → Locales** aparece al instante al escanear (antes tardaba hasta 10 minutos): la pantalla de escaneo pide la lista fresca (`/api/locales?fresco=1`) y el resto la guarda 1 minuto. Los locales se cargan siempre en Viáticos (una sola lista para las dos apps).
- 2026-12-07 · **Revisión de anchos en todas las apps** (con los datos reales, a 1350 y 1280 px): se encontró y arregló **Costos → Para vincular** (los avisos de la IA iban en un renglón sin cortar y estiraban la tabla 200 px fuera del recuadro, también en pantallas grandes), **Gastos → Todos los comprobantes** (columna Cuenta cortada), **Facturas → Proveedores y Enviar a Shares** (última columna cortada) y **Asientos** (la ruta de arriba se cortaba: "Archivos subid…"). Bloque común "Pantallas de notebook" sumado a Facturas, Gastos, Asientos, Payway, Costos, Calidad, Monitoreo BPM y Ventas. Relevamientos, Viáticos y el portal estaban bien. Payway y Monitoreo BPM no se pudieron revisar en vivo (sin permiso del navegador para esos sitios): llevan el mismo bloque.
- 2026-12-07 · **Ventas 1.1.2**: en pantallas de notebook (~1350 px) los montos de las tarjetas se salían del recuadro: ahora se achican solos según el ancho de la tarjeta (`container-type: inline-size` + `font-size: clamp(17px, 12cqi, 26px)`). La flechita del local agrandaba la fila y dejaba el nombre más arriba que los números: va en la misma línea. Criterio para todas las apps: probar cada pantalla también a 1350 px de ancho.
- 2026-12-07 · **Ventas 1.1.1**: la ficha de un local abre al instante. Mientras se mira el Inicio se traen de fondo, de a una, las fichas de todos los locales de la región (`precargarLocales`); si alguna todavía no está, se muestra en el acto el nombre del local y se completa al llegar (nunca la pantalla anterior congelada). En el Worker, el tablero de cada región se arma una vez por envío del robot y queda en memoria (clave = último `envios.id`). Medido con el servidor demorando 0,8 s: tocar un local → ficha completa en ~75 ms.
- 2026-12-07 · **Ventas 1.1.0** (ventas-api 1.1.0, app 1.1.0): **ficha de cada local** (`#/local/<nombre>`, ruta `GET /api/local`): se abre tocando el local en cualquier tabla. Mes en curso, último día, año, ticket promedio y puesto entre los locales de la región (y % de la venta); últimos 30 días contra la misma fecha del año anterior; promedio por día de la semana (últimas 8 semanas, con el mejor día); mes a mes (13 meses); tabla de los últimos 14 días; récords (mejor día, mejor mes, ticket promedio y tickets del año).
- 2026-12-07 · **Arreglo en todas las apps (redibujo suave):** `ocupadoParaRedibujar` daba siempre "ocupado" porque la caja de la ventana (`.modal-box`, con `aria-modal="true"`) existe siempre adentro de `#modal` oculto. Resultado: lo que llegaba de fondo nunca se redibujaba y, en Ventas, los filtros Último día / Mes / Año recién se veían al cambiar de pantalla. Ahora solo cuenta una ventana visible (`!e.closest('[hidden]') && e.getClientRects().length`). Arreglado en Facturas, Gastos, Asientos, Payway, Costos, Relevamientos, Calidad, Monitoreo BPM y Ventas. **Criterio:** un cambio que hace la persona (tocar un filtro o un botón) se dibuja en el acto; `redibujoSuave` es solo para lo que llega de fondo.
- 2026-12-07 · **acceso-api**: `QUE_HACE` (texto del mail de bienvenida) suma **Monitoreo BPM** y **Ventas**, que faltaban. Ojo: "Mandar bienvenida" en tanda saltea a quien tiene algún rol `consulta` (se pensó para los socios); a una persona nueva con solo consulta se le manda el link desde su ficha.
- 2026-12-07 · **Ventas 1.0.1** (ventas-api 1.0.1, app 1.0.1): quien tiene acceso a Ventas ve Estados Unidos y Europa, sin mirar las sociedades del portal (así Blas y Belu ven las dos sin sumarles sociedades en Facturas). El selector muestra el signo de la moneda (US$ / €). Pedida a Shares (Mariano) una API con toda la información del panel de locales (sharessoftware.com/luccianos/local, incluye Europa, Uruguay, Chile, Paraguay y Marruecos; USA no está en Shares) y la venta en el momento por local: cuando llegue se rehace Ventas sobre esa fuente.
- 2026-12-07 · **App nueva: Ventas** (`ventasluccianos`, `ventas.luccianos.com.ar`, Worker `ventas-api` 1.0.0, base D1 `ventas`, id `ventas`, roles admin / consulta). Copia de Monitoreo BPM (todo instantáneo, marco común). Color del ícono **arándano `#4B4E9C`** con logo blanco (también la tarjeta del portal). Los repos de los reportes de ventas pasan de la cuenta de Blas a `Juanluccianos` y suman `enviar_app.py`, el paso "Mandar las ventas a la app de Herramientas" en el diario y el cierre (no corta el job si la app no responde) y el botón manual `enviar-app.yml` (manda todo sin mail). Portal: tarjeta, ícono, vista previa y "Para hoy". Gráficos: este período en verde (barras) y año anterior en azul `#3f6fc4` (línea), validados para daltonismo. Pendiente: sumarla a la guía PDF.
- 2026-12-03 · **Monitoreo BPM / POES 1.1** (app 1.1.0, bpm-api 1.1.0): nombre nuevo; **sectores** (columna `inspecciones.sector`, selector verde arriba como Facturas, checklist por sector; las existentes quedan en Planta Helados); **todo instantáneo** (nueva regla del punto 6, ver ahí); calendario propio de Asientos en las fechas (compu). En la base `acceso`, `apps.nombre` = 'Monitoreo BPM / POES'. Las chicas de Calidad con los mismos permisos que en Calidad.
- 2026-12-03 · **App nueva: Monitoreo BPM** (`bpmluccianos`, `bpm.luccianos.com.ar`, Worker `bpm-api` 1.0.0, base D1 `bpm`, id `bpm`, roles admin / equipo / consulta). Color del ícono **dulce de leche `#C68B52`** (logo negro); color de la tarjeta del portal `#A86A33`. Fotos en Google Drive con el Apps Script `_sistema/apps-script-fotos-bpm.txt` (acciones guardar / leer / borrar / probar; carpeta "Monitoreo BPM - Fotos" con subcarpeta por mes). Portal: tarjeta, ícono, vista previa, "Para hoy" (a la Líder: inspecciones sin verificar de los últimos 30 días) y buscador. Pendiente: sumarla a la guía PDF.
- 2026-12-03 · **Regla general: cada comprobante se lee UNA vez**, en la app por donde entra; las demás piden los datos por integración y nunca vuelven a leer el PDF. **Facturas 2.24.0 (afuera)**: después de los totales, la cola (`LECTURA_EXT`, mensaje `{id, tipo:'renglones'}`; respaldo en el cron) lee los **renglones** con el mismo esquema y reglas que usaba Costos (`ESQUEMA_RENGLONES_EXT`, `promptRenglonesExt`, 16384 tokens) y los guarda en `datos_json.renglones_ia` (`renglones_estado`: pendiente/leyendo/ok/error/fallo). **Reparto por renglones** (pocos proveedores, ej. materia prima por local: "Materia prima Barcelona" / "Madrid"): `datos_json.reparto = {activo, cuentas[], manual|propuesto}`; pantalla "Renglones" con tildes, Shift para rango y Asignar; a Shares va una línea por cuenta y alícuota, **en proporción** a sus renglones (así siempre cierra con los totales). Aprende por proveedor + producto (`renglon_cuentas`, clave = código del proveedor o descripción normalizada) y lo **propone** la próxima vez (aviso REPARTO_PROPUESTO), siempre editable. **Costos 1.10.0**: las facturas de afuera toman los renglones de Facturas (`/api/integracion/costos/renglones/:id`, normalizados con `normalizarRenglones`); si todavía no están, esperan (sin gastar intento); si Facturas no responde la ruta, lee el PDF como antes. Argentina sigue igual (Costos lee los renglones). **Asientos 1.9.0**: plan de cuentas desde `/accounting/chart-of-accounts?pais=` (primera ruta; ahí `codigo` es el legajo), se renueva solo una vez por día; valida cuenta inexistente o que no recibe asientos antes de mandar. Pendiente: facturas de ejemplo de Blas (70 hojas, sin local: hoy el local sale de los pedidos por mail) para ver si se puede proponer la cuenta por local.
- 2026-12-03 · **Facturas 2.23.0 — respuestas de Shares (Mariano, 03/12) aplicadas a las sociedades de afuera.** IVA: el ítem lleva la alícuota real y `CAMPO_IVA` dice el campo de totales (ITA 22→21, 10→10_5, 4→27, 5→otros; ESP 21/10/4 → 21/10_5/27; U 22/10 → 21/10_5; CL 19, PY 10, MAR 20 → 21); se sacó el freno ALICUOTA_PENDIENTE. **Ritenuta/IRPF y sconto** (solo ITA y ESP): ítem `id_concepto_fc` 5 (ritenuta) y 6 (sconto), en positivo; `totales.ritenuta` / `totales.sconto`; `importe_total` = neto + IVA − ritenuta − sconto (el total leído ya trae restado el sconto, no la ritenuta). Las cuentas de cada sociedad se eligen en Configuración → Cuentas (`config.cuentas_ret_ext`, sugiere por nombre); sin cuenta, la factura frena con CUENTA_RETENCION. USA: todo al concepto no gravado (3), confirmado. NC = `R`, confirmado. **Proveedor por identificador fiscal**: si no está en el padrón local, `proveedorExtPorNif` pregunta a Shares `/supplier-invoices/provider?pais=&cuit=` (y `&tax_id=`, primero en USA); 400 = más de uno. Siglas oficiales: ARGENTINA, CL, PY, MAR, U, U2, ESP…ESP4 (ESP4 = Golden Coast MDP), ITA, ITA2, USA…USA4. Pendiente: asientos-api y costos-api (`/accounting/chart-of-accounts?pais=`, `/recipes?pais=`) y reunión con Shares por el circuito de pagos.
- 2026-12-02 · **Gastos 1.10 / facturasefectivo-api 1.8.0 — varios tickets por consumo y descuentos** (respuestas de Dani, opción A): tabla `movimiento_extras` (tickets adicionales; el primero sigue en `resumen_movimientos.comprobante_id`) y columna `resumen_movimientos.diferencia` (= tickets − pagado; en cuotas, pagado = cuota × cantidad). `vincular` acepta `comprobante_ids` (hasta 6) y anota la diferencia en la nota. `propuestasResumen`: propone (no vincula sola) varios tickets del mismo CUIT y mismo día que suman el consumo, o descuento de hasta 10% (`TOPE_DESCUENTO`) si el nombre coincide. El detalle del resumen trae `diferencias` (descuentos, pagado de más, neto) y la pantalla muestra "Diferencias para Cata" con Copiar y Excel: pagó menos → descuentos; pagó más → fletes. Cata hace el asiento (la opción B, que lo mande la app, queda para después).
- 2026-12-02 · **Calidad 1.1 / calidad-api 1.2.0 — tareas compartidas** (pedido de Mai): columna `tareas.participantes` (JSON con ids de puestos, se crea sola; `ESQUEMA_VER` 2026-12-02). La tarea aparece en tablero, "Mi día", buscador, historial y pendientes del portal de responsable **y** participantes (`condPuestos` con `json_each`). El participante solo puede `check_toggle` / `check_agregar` (tildar lo pone en ejecución); editar, derivar y cerrar: responsable o Líder. Cada tilde guarda `por` (nombre) y `at`. La carga del semáforo cuenta solo como responsable. En el modal: "También participan" (chips, sin el responsable).
- 2026-12-02 · Facturas: `short_name` del manifiesto pasa de "Lucciano's" a **"Facturas"** (al instalarla se confundía con el portal). Criterio: el `short_name` de cada app es su nombre corto (Facturas, Gastos, Costos…), nunca "Lucciano's" solo.
- 2026-12-02 · **Actualizaciones que llegan solas** (todas las apps). Problema: en Relevamientos (y en menor medida Viáticos) se seguía viendo la versión vieja aunque se apretara F5 o el botón: su service worker mostraba primero lo guardado, `app.js` no tenía número de versión (GitHub Pages deja copiar 10 min) y el aviso comparaba contra un nombre escrito a mano que había quedado viejo (`BUILD`). Arreglo: Relevamientos 3.1.2 con **red primero** (lo guardado solo sin señal o si la red tarda >4 s; fuentes desde lo guardado), `app.js?v=3.1.2` y aviso por versión (`MODO 'v'`); Viáticos trae el HTML con `cache: 'no-cache'` y el aviso compara la página (`MODO 'html'`). En **todas**: el botón de actualizar de arriba (`#b-actualizar` / `#v-refrescar`) además de recargar datos busca versión nueva y, si hay, la instala sola. Probado simulando la publicación con caché de 10 min: desde la versión vieja alcanza con 2 F5 o con el cartel; de acá en adelante, con 1 F5 o abriendo de nuevo ya aparece la nueva. Criterio: **todas las apps con red primero y `app.js?v=` subiendo en cada entrega**; nunca un nombre de versión escrito a mano.
- 2026-12-02 · **Íconos con nombre versionado** (`icon-192-v2.png`, etc.) en Facturas, Gastos y Viáticos, y `manifest…?v=3`: las PC que ya tenían la app instalada seguían mostrando el ícono viejo (verde) porque el navegador y el service worker lo tenían guardado con el mismo nombre. Criterio: **cada vez que cambia un ícono, se cambia el nombre del archivo** (v3, v4…), no solo el contenido.
- 2026-12-02 · Íconos del menú: el engranaje de Relevamientos estaba mal dibujado (trazo cortado y corrido); ahora usa el `gear` de Facturas. Viáticos usaba una casita para Locales, igual a la de Inicio: ahora usa `store`, como las demás. Criterio: todos los íconos salen del set `ICO` de Facturas (feather, trazo 2px); una app nueva copia de ahí.
- 2026-12-02 · Relevamientos 3.1.1: "Administración" pasa a llamarse **Configuración** (mismo ícono de engranaje y mismo nombre que en todas las apps: lo que solo toca quien administra). Pestañas: Alta de locales · Checklist · Salud. Criterio: los usuarios y permisos se manejan en el portal, nunca adentro de una app.
- 2026-12-02 · **Unificación de marco** (criterio para todas las apps: título grande con bajada en cada pantalla; buscador escrito arriba a la derecha con Ctrl K, que en las listas filtra mientras escribís y en el resto lleva a la lista; tu nombre abajo a la izquierda abre *Mi cuenta* (no hay "Mi cuenta" en el menú); al lado, claro/oscuro y volver al portal; Mi cuenta = "mail · rol" + recuadro "Usuario y contraseña" con botón negro "Ir al portal"; íconos de trazo 2px estilo feather, Guía = libro). **Relevamientos 3.1.0**: encabezado y bajada en la compu, ancho completo, buscador arriba (`montarMarco`), Informes en un solo recuadro con filtros como Facturas, modo oscuro (`relevamientos_tema`), Mi cuenta como las demás en la compu (en el celu sigue el menú de siempre). **Viáticos**: Mi cuenta sale del menú y se abre tocando tu nombre (antes mostraba el título de Comprobantes), buscador de arriba escribible que filtra Comprobantes, botón claro/oscuro (`viaticos_tema`, solo si se elige).
- 2026-12-02 · **Íconos: un color por app** (sabores de helado, logo negro salvo los oscuros): Herramientas pistacho `#A8C686`, Facturas manteca `#F2D58A` (antes pistacho), Gastos frutilla `#EDB3C6` (antes pistacho), Costos bordó `#7A1F2E`, Asientos lavanda `#B39DDB`, Payway azul `#7AA2D6`, Calidad menta `#9FD4C3`, Relevamientos durazno `#F2B38B`, Viáticos chocolate `#5B3A2E` con logo blanco (antes negro, con barra celeste). Manifiestos con el mismo color; Facturas y Gastos usan `icons/favicon-32.png` en la pestaña; Viáticos suma ícono de pestaña y de inicio. Una app nueva tiene que elegir un color que no esté en esta lista.
- 2026-12-02 · Facturas 2.22.0 — **"Para revisar" solo con lo que necesita una persona**. Se archivan solas (estado `rechazada`, motivo "Rechazada automáticamente: …", auditoría `rechazo_automatico`; se recuperan con Reabrir, que deja `datos_json.reabierta_por` y ya no se vuelven a archivar): ya en Shares (como antes), **duplicadas** con mismo proveedor, tipo, PV, número **y total** que una anterior (`DUPLICADO.archivar`), y **emitidas a otro CUIT** cuando ARCA las validó con ese receptor (`DESTINATARIO.otro_cuit`). **Receptor sin leer**: `constatarConReceptor` prueba con el CUIT de la empresa (hasta 3 activas) y lo deja solo si ARCA aprueba (`d.receptor_supuesto`). **CUIT del proveedor mal leído**: `corregirCuitEmisor` cambia un dígito o da vuelta dos seguidos y, si sale UN proveedor del maestro, usa ese (`d.cuit_corregido_maestro`, aviso). `REPROCESO_VER` 2.22.0: la bandeja actual se reprocesa sola en el cron. Bandeja agrupada por tarea: Reclamar al proveedor · Corregir datos · Proveedor nuevo · Dar de alta en Shares · Elegir la cuenta (la cuenta se sigue preguntando siempre, decisión de Juan). Diagnóstico (Configuración → Para revisar): 30 días por defecto, no cuenta lo resuelto solo, KPI "Hoy en la bandeja", columna Hoy y ejemplo más reciente.
- 2026-12-02 · **Encabezados fijos en listas largas** (Facturas, Gastos, Costos, Asientos, Payway, Calidad, Viáticos): en la compu el encabezado de la tabla queda pegado debajo de la barra de arriba (`.tabla-wrap > table > thead th { position: sticky; top: var(--top-h) }`; `.tarea`, `.cat-panel`, `.nf-lista` pasan a `overflow: clip` para no cortarlo); en el celu, las tablas de más de 12 filas se desplazan dentro de su recuadro (`max-height: 72dvh`) con el encabezado arriba. Viáticos: lo mismo en `.panel`/`.cfg-tw` en todas las pantallas. Portal y Relevamientos no tienen listas en tabla.
- 2026-12-02 · **Apps Script de Facturas**: el que usa el Worker (`APPS_SCRIPT_URL`) está en la **cuenta de Pili** (ya tenía `notificar` con GmailApp y `organizar`). Se le agregó: `adjuntosDe_` (los avisos llevan adjuntos los comprobantes desde Drive, máx. 15) y `guardar` con `carpeta` y `nombre_exacto` (comprobantes en "Comprobantes de pago" con su nombre). Código vigente: `apps-script-facturas-pili.txt`. El proyecto "Facturas → Worker" de la cuenta de Juan es una copia vieja que no se usa.
- 2026-12-02 · Facturas 2.21.0: **último IBAN de cada proveedor** (Shares no lo tiene): al marcar un pago de afuera, el IBAN con que se pagó (el leído del comprobante si se subió; si no, el de la propuesta) queda en `proveedores_ext.iban` con `iban_at` e `iban_origen` (comprobante / pago / manual) y en la auditoría si cambió; Proveedores lo muestra. **Comprobantes adjuntos** en el mail a Blas/Belu: `notificar` del Apps Script recibe `adjuntos: [{ file_id, nombre }]` (hasta 15) y los adjunta desde Drive (`adjuntosDe(d)`, ver `apps-script-adjuntos.txt`); si el Apps Script no lo tiene, el mail sale igual con el link.
- 2026-12-02 · Portal: **sin sociedades generales**: Facturas, Asientos y Costos tienen cada una su lista de países en la ficha de la persona (accesos rápidos "Solo Argentina" / "Todas"). Se guarda en `usuario_sociedades_app`; `usuario_sociedades` queda como la unión (respaldo para quien todavía no se volvió a guardar). acceso-api sin cambios.
- 2026-12-02 · Facturas 2.20.0: **comprobantes de Tesorería**: "Subir comprobantes" (varios PDF juntos) → IA lee fecha, importe, beneficiario e IBAN (`/api/tesoreria/comprobante`) → se empareja con los pagos (IBAN+importe, proveedor+importe, o varias facturas del mismo proveedor que suman) → Clari confirma → `/api/tesoreria/pagar` con `grupos[].comprobante` guarda el PDF en Drive como `AAAA-MM-DD - Proveedor - Sociedad.pdf` (`lote_items.comprobante_file_id/_nombre`) y un solo mail por propuesta (`/api/tesoreria/avisar`). El mail lleva el link a la propuesta, donde cada pago tiene "📎 Comprobante" (`/api/pagos/items/:id/comprobante`); adjuntos en el mail requerirían cambiar el Apps Script. **Configuración → Para revisar** (`/api/admin/revision`): por qué caen las facturas de Argentina a revisar, por motivo, por forma de lectura y por proveedor (si ya aprendió).
- 2026-12-02 · Portal: "Usuarios" se actualiza sin saltos (si la lista no cambió no se redibuja; si cambió, mantiene lugar y foco; la primera vez muestra filas de espera). Sociedades por app con el mismo diseño que las generales (por región, en columnas).
- 2026-12-01 · **Sociedades por app** (acceso-api + portal): además de las sociedades generales de cada persona, Facturas, Asientos y Costos pueden tener las suyas (`usuario_sociedades_app`). `/verificar` y el canje del pase devuelven las de **esa app** si las tiene; si no, las generales. En Administrar usuarios, dentro de cada una de esas apps: "Usar las sociedades generales" (tildado por defecto) o elegir solo para esa app. Caso Clari: generales = Argentina; Facturas = Europa, Uruguay y USA (Tesorería).
- 2026-12-01 · Portal: la ventana de usuarios tiene una sola barra de desplazamiento (la del contenido); la página de atrás queda quieta mientras hay una ventana abierta.
- 2026-12-01 · Portal: "Usuarios" se abre al instante con la última lista (`herr.adm.cache`) y se actualiza por detrás. acceso-api: índice `idx_sesiones_usuario` (la lista calcula el último acceso de cada persona recorriendo `sesiones`, que nunca se borran).
- 2026-12-01 · Portal: **arranca al instante** con lo último guardado (`herr.yo.cache`: apps, nombre, sociedades) y consulta `/yo` por detrás; si cambió algo, se redibuja; si la sesión venció (401), recién ahí pide entrar. "Para hoy": si una app no contesta, se mantiene lo último que se sabía de ella (antes quedaba vacío y decía "Todo al día") y se vuelve a preguntar en la próxima visita.
- 2026-12-01 · **Tesorería** (Facturas 2.19.0, acceso-api, portal): permiso extra nuevo de Facturas "Tesorería (realiza los pagos aprobados)" (acceso-api lo suma solo a `apps.roles` de Facturas; `EXTRAS_APPS`). Quien lo tiene (hoy Clari) entra con rol `tesoreria` y solo ve **"Pagos a realizar"** (`/api/tesoreria`): lo aprobado por el Director de las **sociedades de afuera** que tiene tildadas, con IBAN, factura y Excel; marca los pagos (`/api/tesoreria/pagar`, fecha y referencia) y la propuesta se cierra sola. **Mails:** cuando el Director aprueba una propuesta de afuera, a todos los usuarios de Facturas con Tesorería (`usuarios.es_tesoreria`, se marca al entrar); cuando Tesorería marca pagos, a quien armó/envió la propuesta (Blas, Belu). "Para hoy" del portal también. **Argentina queda afuera** hasta ver con Shares las OP, retenciones y cheques (mail del 01/12).
- 2026-12-01 · Facturas 2.18.0: **lectura al instante de las facturas de afuera** con una cola de Cloudflare (Queue `facturas-lectura`, binding `LECTURA_EXT` en facturas-api, que también es su consumer; handler `queue` → `consumirColaLectura`). Al subir o "Volver a leer" se manda a la cola y se lee en segundos aunque se cierre la pantalla; si la cola no está, la lee el cron cada 5 min (respaldo). La pantalla de la factura se actualiza cada 5 s mientras se lee. "Subir facturas" deja elegir o arrastrar varios PDF juntos.
- 2026-12-01 · Asientos 1.8.1 / app 1.4.1: Argentina igual que afuera (una sola empresa, sin dar de alta ni quitar; solo se edita el ejercicio). Plan de cuentas: los asientos piden el **legajo** (hasta 3 dígitos) y `/supplier-invoices/concepts` trae el código de facturas (6 dígitos); el Worker prueba solo lectura `/accounting/accounts`, `/accounting/chart-of-accounts`, `/accounting/plan-cuentas`, `/accounting/cuentas` y `/accounts` y usa la primera con legajo; si ninguna, el plan queda opcional (Shares controla al recibir) o se sube el PlanCta en Excel. **Duda 3 para Shares:** endpoint del plan contable con legajo por sociedad. Salud: las fechas del ejercicio y el plan son opcionales (no marcan "Falta").
- 2026-12-01 · Asientos 1.8.0 / app 1.4.0: **no se elige empresa**: la de la sociedad elegida arriba se arma sola (afuera, con su nombre del portal y el año en curso; Shares corrige el año en el primer envío) y el plan de cuentas se trae solo de Shares si falta (`asegurarEmpresaSoc`, como mucho cada 6 h). Al importar ya no hay selector de empresa.
- 2026-12-01 · Costos 1.9.2: afuera, una factura es de materia prima según la **categoría de la cuenta en Facturas** ("Materia prima"; se sugiere sola por el nombre y se cambia en Facturas → Configuración → Cuentas). En Argentina sigue además el control por el nombre de la cuenta (materias primas / envases).
- 2026-12-01 · Guía de uso y Mi cuenta en todas las apps: Payway ("Cómo se usa" pasó a "Guía de uso"), Calidad (nuevas), Relevamientos (guía nueva en el menú y en Cuenta), Viáticos (guía y Mi cuenta en el panel de administración).
- 2026-12-01 · Revisión general de las apps: buscador igual en todas ("Buscar…", Ctrl K en la ayuda del campo); en Facturas, textos de pagos y análisis con "identificador fiscal"/"IBAN" para las sociedades de afuera y rol Consulta con nombre; Asientos 1.7.2 toma los nombres de las sociedades del portal (como Facturas y Costos).
- 2026-12-01 · **Argentina es una sola sociedad** (no "todas las empresas de Argentina"): en el selector de Facturas, Costos y Asientos y en Administrar usuarios del portal va sin aclaración; las de afuera muestran su país, nunca la sigla.
- 2026-12-01 · Asientos 1.7.0 (Worker) / app 1.3.0: el mismo selector de sociedad que Facturas y Costos (`?soc=`); inicio, asientos (con sus contadores), archivos, cola, empresas y Salud de la sociedad elegida; en una sociedad de afuera la "empresa" es la sociedad misma, sin CUIT ni sigla a la vista. Pestaña IA: meses desde noviembre 2026 (cuando arrancó el gasto) en todas las apps.
- 2026-11-30 · Pestaña IA igual en todas las apps: la tabla "Esta app, por sociedad" está siempre (si la app es solo de Argentina, una fila con su gasto). Costos 1.9.1 anota el costo de cada lectura por sociedad (tabla `gasto_ia`) y lo manda en `/api/salud/lectura` (`por_sociedad`).
- 2026-11-30 · Costos multi-país (costos-api 1.9.0, app 1.10.0) y Facturas 2.17.0 le pasa las facturas de afuera: precios por sociedad en su moneda y recetas por país (tablas propias por sociedad).
- 2026-11-30 · Plan de Costos multi-país (etapas 1 y 2) en el punto 11.
- 2026-11-30 · Facturas 2.16.0 / portal: "Para hoy" y buscador con todas las sociedades (links `#/soc/<SIGLA>/...`), guía para las sociedades de afuera. `gemini-luccianos` 1.4.1: un pedido cancelado o un modelo al que le tocó menos de 45 s ya no pausa la IA de todas las apps.
- 2026-11-30 · Salud e IA iguales en todas las apps (bloque común `saludHtml` / `iaHtml`): Facturas 2.15.0, Gastos, Viáticos, Costos, Asientos, Payway (Salud nueva) y Relevamientos 2.10 (Salud nueva, solo admin). `gemini-luccianos` 1.4.0 manda el historial de gasto por app de los últimos 6 meses.
- 2026-11-30 · Facturas 2.14.1: el plan de cuentas de afuera se guarda bien aunque tenga más de 100 cuentas (D1 acepta hasta 100 valores por consulta: nunca armar `IN (...)` con listas largas, siempre en tandas).
- 2026-11-30 · Facturas 2.14.0: Configuración → Salud ordenada (Conexiones · Datos) y sin la consulta lenta a la IA; pestaña **IA** con el gasto por sociedad y por app mes a mes (se guarda desde ahora) y los modelos en uso; Configuración instantánea (pantallas rápidas, recuerda la pestaña); barra de arriba sin el indicador de ARCA; plan de cuentas de afuera acepta más formas de respuesta y muestra el error de Shares.
- 2026-11-30 · Facturas 2.13.1: el padrón guarda su avance en cada paso y va al principio del cron (antes se trababa en "va por el N.º 1"); impagas de afuera antes que las de Argentina; la Salud de cada sociedad muestra los errores de Shares (plan de cuentas, impagas, padrón) y tiene botones para reintentar.
- 2026-11-30 · Facturas 2.13.0: las sociedades de afuera con el mismo menú, Inicio y Configuración que Argentina; gasto en lectura con IA por sociedad.
- 2026-11-30 · Facturas 2.12.0: agenda, propuestas, análisis de pagos y de compras para las sociedades de afuera (Daniel firma todas); selector nuevo sin siglas; se sacó la prueba de Salud.
- 2026-11-30 · Facturas 2.11.1: las facturas de afuera se leen por el cron y no con el navegador esperando (un corte pausaba la IA de todas las apps).
- 2026-11-30 · Facturas multi-país, parte A: selector de sociedad, subir PDF con lectura con IA, padrón de proveedores por sociedad y envío a Shares (punto 11). Duda 2 para Shares.
- 2026-11-27 · Facturas: prueba por país en Salud y lo aprendido de Shares para otros países (punto 11).
- 2026-11-27 · Asientos multi-país (paso 2).
- 2026-11-27 · Sociedades por persona en el portal y en acceso-api (multi-país, paso 1).
- 2026-11-27 · Definido el plan multi-país (punto 11).
- 2026-11-27 · Redibujo suave de las pantallas rápidas en todas las apps; en el portal, la ventana de usuarios ya no se cierra al seleccionar texto ni con Escape mientras se busca.
- 2026-11-27 · Robot de entregas: un solo zip a `herramientasluccianos`, Workers cerrados con candado, copia en `_sistema/workers`. Este documento pasa a vivir en `_sistema/SISTEMA.md`.
- 2026-11-26 · Las 8 apps atan a cada persona a su número del portal (`portal_id`): un cambio de mail ya no crea fichas nuevas. Relevamientos trae las personas del portal (`ACCESO_DB`).
- 2026-11-26 · Aviso de versión nueva, pantallas rápidas y tablas largas iguales en todas. Se sacaron las pestañas de usuarios de las apps. Viáticos con Inicio y el marco común.
- 2026-11-25 · Cloudflare pasa al plan Workers Paid. Lectura con IA unificada en `gemini-luccianos` (Facturas, Gastos, Viáticos, Costos). Claves viejas de las apps apagadas.
- 2026-11-24 · Lanzamiento del login único: bienvenida a todos, rol `consulta` para los socios.
- 2026-12-03 · **Facturas 2.24.1 (afuera)**: IVA al **0%** (esente / non imponibile / reverse charge) ya no frena: va a Shares como no gravado (ítem 3, `concepto_no_gravado`). **Los avisos de las facturas de afuera se guardan al controlarlas**: cuando cambian las reglas hay que subir `REPROCESO_EXT_VER` y el cron recontrola solo todas las de `ext_revisar` / `ext_lista` (`reprocesarExt`, una vez por versión). Así no quedan carteles viejos como "IVA pendiente de Shares".
- 2026-12-03 · **Facturas 2.24.2 (afuera)**: Shares rechazaba con "proveedor.condicion_iva no es un codigo permitido" cuando el proveedor se había reconocido sin condición de IVA (por impagas o por identificador fiscal). Antes de enviar, `completarCondIvaExt`: toma la del padrón; si no hay, la pide a Shares por número (`/supplier-invoices/provider?pais=&id=`); si tampoco, usa la más repetida entre los proveedores de esa sociedad; si no hay ninguna, frena con un mensaje claro. Los códigos numéricos van como número.
- 2026-12-03 · **Facturas 2.24.3 (afuera)**: si Shares rechaza `proveedor.condicion_iva`, se reintenta una vez con la condición que Shares ya aceptó en la última factura de afuera cargada (primero de la misma sociedad); si entra, se guarda en el padrón de ese proveedor. Si igual falla, el cartel muestra qué valor se mandó y cuál se probó, para consultarlo con Shares.
