# TaciCloset

Armario digital privado para iPhone (app web instalable): prendas con fondo eliminado, conjuntos, calendario de looks, ideas según el tiempo, estadísticas, estilista IA opcional y prueba virtual.

## Publicar
- **GitHub Pages**: Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
  Dirección: `https://TU-USUARIO.github.io/tacicloset/`
- **Netlify**: Add new project → Import an existing project → GitHub → `tacicloset` → build command vacío, publish directory `.` → Deploy.

## Instalar en el iPhone
Safari → abrir la dirección → Compartir → **Añadir a pantalla de inicio**. Abrir siempre desde el icono.

## Datos y privacidad
Este repositorio solo contiene el código. Las prendas, fotos y claves de IA se guardan en el iPhone de quien usa la app (IndexedDB), nunca aquí.

## Actualizar
Sustituir `index.html` y cambiar `VERSION` en `sw.js`.

## Créditos
- Tiempo: [Open-Meteo](https://open-meteo.com) (uso no comercial).
- Quitar fondo: [@imgly/background-removal](https://github.com/imgly/background-removal-js) (AGPL-3.0), cargado desde jsDelivr.
- IA opcional: Google Gemini, OpenRouter o Claude con la clave propia de la usuaria.

Instrucciones completas en `LEEME.txt`.
