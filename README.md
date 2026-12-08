# ActaCYL · Beta 0.9.2

Prototipo web instalable (PWA) para la gestión de actas de voleibol 6x6 y minivoley 4x4 (benjamín y alevín).

> **Estado:** prototipo de evaluación. No está homologado ni debe utilizarse como acta oficial sin validación y autorización de la Federación correspondiente.

## Contenido del repositorio

- `index.html`: aplicación web.
- `manifest.webmanifest`: configuración de instalación PWA.
- `sw.js`: caché y funcionamiento básico sin conexión.
- `icon-192.png`, `icon-512.png`, `favicon.svg`: iconos.

## Funcionalidades incluidas

- Configuración de encuentro, equipos, plantillas, oficiales y datos de partido.
- Selector de disciplina: voleibol 6x6 o minivoley 4x4.
- Minivoley: un zaguero (zona 1), tres delanteros (zonas 4, 3 y 2) y rotación 1 → 4 → 3 → 2 → 1.
- Marcador, sets, registro de acciones por equipo y deshacer. Las sustituciones permiten seleccionar el dorsal que sale y el que entra; el sistema comprueba plantilla y alineación y actualiza la posición. Sanciones, incidencias, lesiones y retrasos permiten asociar un dorsal y describir el motivo. Los tiempos muertos se registran para el equipo seleccionado.
- Firmas dibujadas, impresión y exportación/importación JSON.
- Voleibol 6x6: set decisivo al mejor de cinco, quinto set a 15 y cambio de campo cuando un equipo llega a 8.
- Minivoley 4x4: set decisivo configurado como tercer set a 15 y cambio de campo cuando un equipo llega a 8.
- Los demás sets están configurados provisionalmente a 25 puntos, con diferencia de dos. Confirmar siempre las bases de cada competición.

## Registro de acciones

La interfaz utiliza un flujo por pasos: primero se selecciona una acción mediante tarjetas; después se elige el equipo y se muestran únicamente los campos necesarios. En sustituciones, los selectores separan jugadores que están en pista de los disponibles en banquillo.



En la pestaña Partido, elige el tipo de acción y el equipo implicado. Los campos se adaptan al tipo seleccionado:

- **Sustitución:** dorsal que sale y dorsal que entra. El jugador que sale debe estar en pista y el que entra debe estar en la plantilla y fuera de pista.
- **Tiempo muerto:** equipo solicitante y observación opcional.
- **Sanción, incidencia, lesión o retraso:** equipo, dorsal implicado opcional y detalle/motivo.

## Probar en local

No basta con abrir el archivo para probar todas las funciones PWA. Ejecuta un servidor estático desde esta carpeta, por ejemplo:

```bash
python3 -m http.server 8000
```

Después abre `http://localhost:8000` en el navegador. El service worker funciona en `localhost` o en un sitio servido mediante HTTPS.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube **todo el contenido de esta carpeta**, conservando los nombres y estructura.
2. En GitHub, entra en **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)` y guarda.
5. Espera a que GitHub Pages publique la web y abre la URL que te proporciona.
6. En Android, abre esa URL con Chrome y selecciona instalar/añadir a pantalla de inicio. En iPhone, abre con Safari → Compartir → Añadir a pantalla de inicio.

También se incluye un workflow opcional en `.github/workflows/pages.yml` para publicar mediante GitHub Actions. Si prefieres usarlo, activa **Settings → Pages → Source: GitHub Actions**.

## Datos y privacidad

Esta beta guarda datos en el almacenamiento local del navegador (`localStorage`). No hay servidor central, cuentas de usuario, sincronización entre dispositivos ni envío automático a la Federación. Los datos pueden perderse si se borra el almacenamiento del navegador; exporta copias JSON con frecuencia. No subas al repositorio actas reales, datos personales, firmas ni información de menores.

## Limitaciones conocidas

- No existe backend federativo ni marcador público sincronizado.
- No implementa autenticación, permisos, transmisión en directo ni recepción automática de actas.
- No valida íntegramente el reglamento: orden de saque, faltas de posición, reglas completas del líbero, sustituciones reglamentarias, sanciones y excepciones.
- La firma dibujada es una imagen almacenada localmente; no acredita identidad ni equivale por sí sola a una firma electrónica cualificada.
- El PDF/impresión es provisional y no reproduce necesariamente el formulario oficial.
- El número de jugadores y el tanteo deben contrastarse con las bases vigentes de cada categoría y competición.

## Antes de un piloto federativo

Realizar pruebas funcionales en Android/iOS y con árbitros; contrastar cada flujo con el reglamento y las bases de competición vigentes; revisar protección de datos, seguridad, conservación y acceso a actas; y obtener autorización federativa.

## Beta 0.9.3 — registro de acciones táctil

El panel de acciones se ha rediseñado para que el árbitro pueda registrar acciones con toques, sin escribir durante el partido. Selecciona una acción, el equipo y las opciones disponibles. Las sustituciones se registran seleccionando el dorsal que sale y el dorsal que entra; sanciones, incidencias, lesiones y retrasos utilizan opciones predefinidas. El texto libre queda reservado a las observaciones generales del acta, fuera del flujo rápido de acciones.

Para probar la versión nueva después de actualizar GitHub Pages, recarga la página. Si se había instalado como PWA, puede ser necesario cerrar y volver a abrir la aplicación para que el service worker descargue la nueva caché.
