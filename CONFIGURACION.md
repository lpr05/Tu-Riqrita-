# Puesta en marcha de Tu Riqurita

## Enlaces previstos
- Portada: https://lpr05.github.io/Tu-Riqrita-/\n- Catálogo: https://lpr05.github.io/Tu-Riqrita-/catalogo.html
- Administración: https://lpr05.github.io/Tu-Riqrita-/admin.html

## 1. Publicar la web
En GitHub, abre **Settings → Pages** y selecciona la rama `main` y la carpeta `/(root)`. Guarda y espera a que GitHub Pages publique el sitio.

## 2. Preparar la base de datos
Tu Riqurita usa tablas con prefijo `tr_` para mantener sus datos separados de otros proyectos que puedas tener en Supabase.
1. Crea un proyecto Supabase para Tu Riqurita.
2. Abre **SQL Editor → New query**.
3. Copia y ejecuta todo el contenido de `supabase-schema.sql`.

## 3. Conectar ambas páginas
En Supabase abre **Project Settings → API** y copia el Project URL y la clave pública **anon** (publishable/anon).
En los archivos `catalogo.html` y `admin.html`, sustituye:
- `https://qkzxgpskuuunffrlekmt.supabase.co` por el Project URL.
- `sb_publishable_Sdo8r7E_XSKbEfeCWXJVlQ_BqvwySCc` por la clave pública anon.

No pongas nunca la clave `service_role` en estos archivos ni la compartas.

## 4. Crear tu acceso administrativo
1. En Supabase abre **Authentication → Users → Add user**.
2. Crea tu correo y contraseña administrativa.
3. Copia el UUID de ese usuario.
4. En SQL Editor ejecuta, sustituyendo el UUID:
   `insert into public.tr_admin_users(user_id) values('UUID_DEL_USUARIO');`
5. Entra en el enlace de administración con ese correo y contraseña.

## 5. Configurar la tienda
Desde administración podrás establecer la tasa CUP por USD y el WhatsApp de pedidos. Después crea las categorías con sus fotos y añade los productos. No hay productos ni precios de ejemplo cargados.

## Importante
- Los precios de los productos se guardan en CUP; el catálogo calcula su equivalente en USD con la tasa que configures.
- Cada pedido guarda una copia de la tasa, moneda, método de pago, artículos y total para conservar el historial.
- El catálogo es público. La administración exige autenticación y una cuenta incluida en `tr_admin_users`.
