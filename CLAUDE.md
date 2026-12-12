# Home app

App familiar de una sola página (Hoy, Estudio, Casa, Coche) en español y ruso, pensada para usarla en el iPhone como app de pantalla de inicio.

## Estructura
- `index.html`: toda la app (HTML, CSS y JS en un único archivo, sin build).
- `config.js`: URL y clave anon/publishable de Supabase (`window.HOME_CONFIG`). Esa clave puede ser pública; nunca pongas aquí la `service_role` ni la `secret`.
- `datos-privados/`: datos personales y SQL de Supabase. Está en `.gitignore` y **nunca se sube**, porque el repositorio de GitHub es público.
- `GUIA.md`: pasos para el usuario (Supabase, GitHub Pages, iPhone).

## Datos
- Supabase: una tabla `public.docs (path, coll, data jsonb, updated_at)` que imita la base de datos anterior de tipo documento. Rutas en uso: `garaje/ix35`, `casa/hogar`, `ajustes/familia`, `biblia/{p1,p2,juntos}`, `diario/<fecha>_<quien>`, `ideas/<id>`.
- `sbDb()` en `index.html` es el adaptador: `doc(path).set/delete/onSnapshot` y `collection(name).onSnapshot`, con Realtime.
- Acceso: hace falta iniciar sesión con correo y contraseña de Supabase Auth, y las políticas RLS solo dejan pasar a los correos de la tabla `public.familia`.
- `localStorage` (`fam:state`) es la copia local.

## Publicación
GitHub Pages desde la rama `main`, en la raíz del repositorio. No hay que compilar nada: basta con subir `index.html` y `config.js`.

## Al cambiar cosas
- No escribas nombres ni datos personales dentro del código: el repositorio es público y los datos viven en Supabase.
- Antes de subir, comprueba con `git status` que no aparece nada de `datos-privados/`.
