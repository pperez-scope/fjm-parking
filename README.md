# Parking Juan March — app de gestión

App para gestionar las plazas de parking que cede la Fundación Juan March a Scope. Reutiliza el mismo proyecto de Firebase que ya tienes de la app de plazas propias, así que no hace falta crear nada nuevo ahí.

## Reglas de plazas (ya programadas)

- **Lunes a viernes:** 2 plazas por la mañana, 3 por la tarde.
- **Sábado:** 3 plazas por la mañana, 0 por la tarde.
- **Domingo:** sin acceso.
- **Festivos** (Comunidad de Madrid + festivos locales de la ciudad de Madrid): sin acceso, cualquier día de la semana que sea.

Cualquiera puede coger una plaza libre de una franja, y liberar la suya si al final no la necesita. Cuando una franja está completa, la app muestra un texto con la dirección de email a la que escribir para pedir una plaza extra.

## 1 — Firebase: no hay que crear nada nuevo

Esta app usa el mismo proyecto `scope-parking` que ya configuraste, guardando sus datos en una ruta distinta (`juanmarch/...`) para no mezclarse con las plazas propias. El `firebaseConfig` ya viene relleno en el `index.html` con tus datos.

Como las reglas de la base de datos ya están abiertas (`.read: true, .write: true`) para todo el proyecto, no necesitas tocar nada en la consola de Firebase.

## 2 — Aviso de "plaza extra" por email

Cuando una franja está completa, la app no envía ningún correo automático: simplemente muestra un texto con la dirección `pperez@scopeproducciones.com` (como enlace `mailto:`, con el asunto ya rellenado con el día y la franja) para que quien necesite una plaza extra te escriba directamente. Si en algún momento quieres cambiar esa dirección, busca `REQUEST_EMAIL_TO` en `index.html`.

## 3 — Subir a GitHub Pages

Igual que con la otra app: crea un repositorio nuevo (por ejemplo `parking-juanmarch`), sube estos 6 archivos a la raíz —`index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`— y activa **Settings → Pages → Deploy from a branch → main / (root)**.

En 1-2 minutos tendrás tu enlace: `https://tu-usuario.github.io/parking-juanmarch/`.

## 4 — Instalar en el móvil

Igual que la otra app: Android (Chrome) → menú ⋮ → "Instalar aplicación". iPhone (Safari) → compartir → "Añadir a pantalla de inicio".

## Mantenimiento: qué tendrás que actualizar con el tiempo

- **Festivos de años siguientes:** en `index.html`, busca la constante `HOLIDAYS` y añade las fechas de 2027 en adelante en cuanto la Comunidad de Madrid y el Ayuntamiento las publiquen (suele ser en septiembre/octubre del año anterior). Formato `"YYYY-MM-DD"`.
- **Si cambia el número de plazas** que os cede la Fundación: edita la función `capacityFor()` en el mismo archivo — ahí están los números de plazas por franja y día de la semana.
