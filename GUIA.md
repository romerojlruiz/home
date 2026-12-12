# Cómo poner tu app Home en GitHub con Supabase

En esta carpeta:

- **index.html** y **config.js**: la app, que es lo que se sube a GitHub.
- **datos-privados**: tus datos y el SQL para Supabase. **Nunca se sube a GitHub**, porque el repositorio será público. Git ya la ignora gracias al archivo `.gitignore`.

---

## Parte 1: Supabase (la base de datos)

1. Entra en **supabase.com** → **Start your project**. Lo más fácil es pulsar **Continue with GitHub** y usar la cuenta que acabas de crear.
2. La primera vez te pide crear una **organización**, que es solo una carpeta para tus proyectos:
   - Name: `Familia`, o el nombre que quieras.
   - Type: **Personal**.
   - Plan: **Free - $0/month**. No pide tarjeta.
   - Pulsa **Create organization**.
3. Pulsa **New project**:
   - Name: `home`
   - Database Password: pulsa **Generate a password** y guárdala en un sitio seguro.
   - Region: elige una de Europa, por ejemplo *West EU (Paris)* o *Central EU (Frankfurt)*.
   - Pulsa **Create new project** y espera 1 o 2 minutos.
4. En el menú de la izquierda, entra en **SQL Editor** → **New query**.
   - Abre el archivo `datos-privados/1-crear-base-de-datos.sql`, copia todo su contenido, pégalo y pulsa **Run**.
     (Este archivo ya trae tu correo. Si tu esposa va a usar la app, sigue la nota que hay dentro del archivo.)
   - Abre otra **New query**, pega todo el contenido de `datos-privados/2-importar-mis-datos.sql` y pulsa **Run**. Esto copia tus datos actuales: coche, casa, Biblia y texto diario.
5. Crea tu usuario: **Authentication** → **Users** → **Add user** → **Create new user**.
   - Pon tu correo (el mismo del archivo SQL) y una contraseña.
   - Marca **Auto Confirm User** y pulsa **Create user**.
6. Opcional, para más seguridad: **Authentication** → **Sign In / Providers** → desactiva **Allow new users to sign up** → **Save**.
7. Busca los dos datos de conexión en **Project Settings** (la rueda dentada) → **API** o **Data API / API Keys**:
   - **Project URL**, algo como `https://abcdxyz.supabase.co`
   - La clave **anon** o **publishable**, un texto largo.

   Pásamelos y te dejo `config.js` listo. También puedes pegarlos tú en `config.js`, en lugar de los textos `PEGA_AQUI_…`.
   Usa solo esa clave. **No uses la clave `service_role` ni la `secret`.**

## Parte 2: GitHub (donde estará la app)

1. En **github.com**, pulsa el **+** de arriba a la derecha → **New repository**.
   - Repository name: `home`
   - Elige **Public**. GitHub Pages es gratis solo con repositorios públicos. En el repositorio solo estará el código; tus datos se quedan en Supabase, protegidos con tu contraseña.
   - Pulsa **Create repository**.
2. En la página del repositorio vacío, pulsa el enlace **uploading an existing file**.
   - Si ya conectamos tu cuenta de GitHub en este Mac, me lo dices y subo yo los archivos.
   - Si no, arrastra `index.html` y `config.js` (este último ya con tus datos de Supabase) y pulsa **Commit changes**.
3. Ve a **Settings** → **Pages** (en el menú de la izquierda).
   - En *Source*, elige **Deploy from a branch**.
   - En *Branch*, elige **main** y **/ (root)**, y pulsa **Save**.
   - Espera 1 o 2 minutos y recarga la página. Arriba aparecerá tu enlace: `https://TU-USUARIO.github.io/home/`

## Parte 3: En el iPhone

1. Abre el enlace en **Safari**.
2. Entra con el correo y la contraseña del paso 5 de la Parte 1.
3. Pulsa **Compartir** → **Añadir a pantalla de inicio**.

---

### Cosas a tener en cuenta

- He exportado tus datos de la app de Claude a fecha de **12/12/2026**. Lo que anotes después en la app antigua de Claude no pasará a la nueva, así que a partir de ahora usa solo la nueva.
- El plan gratuito de Supabase **pausa el proyecto si pasa 1 semana sin usarse**. Si la usas a diario no pasará. Si alguna vez la app no carga, entra en supabase.com y pulsa **Restore project**.
- Para cambiar algo de la app más adelante, sube un `index.html` nuevo al repositorio con **Add file → Upload files**. Tus datos no se tocan.
- Para cerrar sesión, usa la rueda dentada de la app → **Cerrar sesión**.
