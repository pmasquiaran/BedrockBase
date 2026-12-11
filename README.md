# Base Bedrock

Plantilla para dejar un Bedrock nuevo con el núcleo en `web/cms`. Se copian tres ficheros sobre el proyecto y la carpeta de instalación se indica con Composer, sin reemplazar el `composer.json`.

```text
bedrock-base/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── config/application.php
└── web/index.php
```

- `web/index.php` carga `cms/wp-blog-header.php`.
- `config/application.php` define `ABSPATH` como `web/cms/` y lee `JWT_AUTH_SECRET_KEY` desde `.env`. Si esa variable no está, el sitio no arranca.
- `.env.example` es la plantilla de variables. El `.env` de cada sitio se rellena en local y no se versiona.

El directorio público del servidor es `web/`. `WP_HOME` es la URL que llega a esa carpeta.

## 1. Crear el proyecto

En la carpeta donde vivirá el sitio:

```bash
composer create-project roots/bedrock mi-sitio --no-install
cd mi-sitio
```

`--no-install` descarga Bedrock y deja las dependencias sin instalar. Así el núcleo todavía no existe y el paso 3 lo coloca directamente en `web/cms`.

## 2. Copiar los ficheros

Sustituye `/ruta/bedrock-base` por la ruta real de esta plantilla.

```bash
cp /ruta/bedrock-base/web/index.php web/index.php
cp /ruta/bedrock-base/config/application.php config/application.php
cp /ruta/bedrock-base/.env.example .env.example
cp .env.example .env
```

`config/environments/` se queda como lo trae Bedrock. Esos ficheros ajustan depuración e indexación según `WP_ENV`.

## 3. Instalar el núcleo en web/cms

```bash
composer config extra.wordpress-install-dir web/cms
composer install
```

El primer comando escribe solo esa clave en el `composer.json` del proyecto. El segundo instala WordPress en `web/cms`. No hay que renombrar `web/wp`.

## 4. Completar .env

Crea en MySQL o MariaDB una base vacía y un usuario con permiso sobre ella. Después edita `.env`.

Obligatorias:

| Variable | Valor |
|---|---|
| `DB_NAME` | Nombre de la base vacía |
| `DB_USER` | Usuario de esa base |
| `DB_PASSWORD` | Contraseña de ese usuario |
| `WP_HOME` | URL pública del sitio, por ejemplo `https://ejemplo.cl/mi-sitio` |
| `WP_SITEURL` | Se deja como `"${WP_HOME}/cms"` |
| `JWT_AUTH_SECRET_KEY` | Clave distinta en cada sitio. No reutilizarla |

También hay que reemplazar las ocho sales (`AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY`, `AUTH_SALT`, `SECURE_AUTH_SALT`, `LOGGED_IN_SALT`, `NONCE_SALT`). Se generan en https://roots.io/salts.html.

El resto tiene valor de partida y se cambia cuando el sitio lo necesita:

| Variable | Valor de partida | Efecto |
|---|---|---|
| `DB_HOST` | `localhost` | Servidor de la base. Si aparece el error mysqli 2002, usa `127.0.0.1` |
| `DB_PREFIX` | `wp_` | Prefijo de las tablas. Distinto en cada sitio si varias instalaciones comparten la misma base |
| `WP_ENV` | `development` | `development` muestra errores. En el servidor público usa `production` |
| `WPLANG` | `es_ES` | Idioma de WordPress |
| `WP_DEFAULT_THEME` | comentada | Tema inicial. Si se omite, queda `twentytwentyfive` |

`DB_PREFIX` también nombra las tablas de usuarios: `{prefijo}usuarios` y `{prefijo}usuariometadatos`. Con `wp_` son `wp_usuarios` y `wp_usuariometadatos`.

`.env` queda fuera de Git. Bedrock ya lo ignora en el proyecto nuevo. `.env.local` es opcional: si existe, sus claves sustituyen a las de `.env` y tampoco se versiona. No hace falta crearlo para instalar.

## 5. Instalar WordPress desde el navegador

1. Comprueba que el dominio o el virtual host entrega la carpeta `web/` y que `WP_HOME` es exactamente esa URL.
2. Abre `WP_HOME` en el navegador.
3. WordPress muestra el instalador en español. No pide los datos de la base: los lee de `.env`.
4. Completa el título del sitio, el nombre de usuario, la contraseña y el correo del administrador.
5. Al terminar, el sitio queda en `WP_HOME` y el escritorio en `WP_SITEURL/wp-admin`, es decir en `.../cms/wp-admin`.

El usuario administrador se guarda en la tabla `{prefijo}usuarios`.

## Si Bedrock ya se instaló

Si `composer create-project` se ejecutó sin `--no-install`, el núcleo ya está en `web/wp`. Después de copiar los ficheros y completar `.env`:

```bash
mv web/wp web/cms
composer config extra.wordpress-install-dir web/cms
```

`composer config` no mueve ficheros ni vuelve a descargar WordPress. El traslado lo hace `mv`. A continuación se abre `WP_HOME` y se sigue el paso 5.
