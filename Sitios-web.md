# Sitios web 🟢

En **Sitios y apps → Nuevo sitio web** publicas una web en un dominio (o en `IP:puerto` si aún no tienes dominio). El panel crea la carpeta, configura Nginx, comprueba la configuración y la activa.

## Tipos de sitio

| Tipo | Úsalo para | Dónde van los ficheros |
|---|---|---|
| **HTML estático** | Webs hechas a mano, landings, plantillas HTML. | `/var/www/<dominio>/public/` |
| **PHP** | WordPress, Laravel, cualquier web PHP. Eliges la **versión de PHP** entre las instaladas; el panel marca las que no tienen el último parche de seguridad. | `/var/www/<dominio>/public/` |
| **React / Vue / Vite** | Webs que se "compilan" (`npm run build`). Se sirve el resultado y todas las rutas acaban en `index.html`. | `/var/www/<dominio>/public/` |
| **Proxy** | Publicar en tu dominio algo que ya escucha en un puerto del servidor (por ejemplo, un servicio en el 3000). | — |

> Para una **aplicación Node.js o Python** que tiene que estar encendida, usa **Nueva app** (ver [Aplicaciones](Aplicaciones)).

## Con dominio o sin dominio

- **Con dominio:** escribe `midominio.es`. Antes crea en tu DNS los registros **A** de `@` y `www` apuntando a la IP del servidor ([cómo](Dominios-y-SSL)).
- **Sin dominio (IP:Puerto):** marca esa opción y el panel asigna un puerto libre. Entrarás por `http://TU_IP:puerto`. Sin dominio **no hay HTTPS**.

## Cómo subir tu web

Al crear el sitio (o después) puedes elegir el **origen del código**:

1. **Archivo ZIP:** arrástralo a la zona de subida o haz clic para elegirlo. Se descomprime solo; si el ZIP trae una carpeta raíz, se "aplana".
2. **Archivos o carpeta:** sube ficheros sueltos o una carpeta entera tal cual.
3. **GitHub:** pega la URL del repositorio y la rama. Si es privado, añade un **token de acceso** (se guarda cifrado). El panel te da una **URL de webhook**: ponla en GitHub (*Settings → Webhooks*, tipo `application/json`) y cada `git push` actualizará la web sola.

También puedes subir o editar ficheros en cualquier momento desde **[Archivos](Archivos-terminal-y-logs)**.

## Después de crearlo

- Activa **HTTPS** en **SSL / HTTPS** ([guía](Dominios-y-SSL)).
- Cada sitio tiene sus propios **logs** (visitas y errores) en **Logs del sistema**.
- Si necesitas una base de datos (WordPress, por ejemplo), créala en **[Bases de datos](Bases-de-datos)**. Para WordPress es más fácil el **[Catálogo](Catalogo-y-n8n)**.

## Staging: probar cambios sin tocar la web real 🟡

Desde la 2.12, el botón **🧪 Staging** de un sitio crea una **copia de pruebas** en otro dominio (por ejemplo `staging.midominio.es`; antes crea su registro **A** apuntando al servidor).

1. Pulsa **🧪 Staging** y revisa el dominio propuesto.
2. Marca **Copiar también la base de datos** si tu web usa una (WordPress, tiendas…). Así el staging tiene la suya propia. **Sin copiarla, lo que hagas en el staging cambiaría la web real.** En WordPress, el `wp-config.php` del staging se ajusta solo para usar esa copia y su propio dominio.
3. Haz tus cambios en el staging. Los buscadores no lo indexan.
4. Cuando esté listo, pulsa **Publicar** en el staging. Sus ficheros pasan a producción con un cambio instantáneo.

Al publicar, producción **conserva** su `wp-config.php`, su `.env` y las imágenes que se hayan subido mientras tanto. **La base de datos de producción no se toca**: así no pierdes pedidos, comentarios ni usuarios nuevos. Si en el staging cambiaste contenido (textos de páginas, ajustes de WordPress…), repite esos cambios en producción.

¿Algo ha ido mal? El botón **↩** de producción **deshace la publicación** y vuelve a los ficheros de antes.

## Seguridad del sitio: límite, países y WAF 🟡

*Desde la 2.14.* El botón 🛡 de cada sitio abre tres protecciones que aplica Nginx:

| Protección | Qué hace | Recomendado |
|---|---|---|
| **Límite de peticiones por IP** | Cada visitante puede hacer N peticiones por segundo (con ráfagas de hasta 4×). El exceso recibe un error **429**. Frena bots y ataques de fuerza bruta. | `10` para una web normal; `0` lo desactiva. |
| **WAF básico** | Bloquea escáneres de vulnerabilidades (sqlmap, nikto, wpscan…), intentos típicos de inyección SQL/XSS en la URL y el acceso a `.env`, `.git` o copias `.sql`/`.bak`. | Actívalo siempre. |
| **Bloqueo por país** | *Bloquear* una lista de países, o *permitir solo* unos (códigos de 2 letras: `ES, PT, FR`). | Útil si tu público es de un país concreto. |

Para el bloqueo por país, la primera vez pulsa **Instalar**: el panel añade el módulo `geoip2` de Nginx y la base gratuita de países de [DB-IP](https://db-ip.com). Pulsa **Actualizar** una vez al mes para refrescarla.

- La validación de **Let's Encrypt** y las IPs sin país (tu red local, el propio servidor) **nunca** se bloquean, así que los certificados se siguen renovando.
- Si Nginx no aceptara las reglas, el panel **deja todo como estaba**.
- Las IPs que bloquea **Fail2Ban** se ven y se desbloquean en **Logs → Fail2Ban**.

## Seguridad de las webs PHP 🟡

Los sitios PHP vienen protegidos por defecto:
- No se puede ejecutar PHP en carpetas de subidas (`uploads`) ni acceder a ficheros ocultos (`.env`, `.git`…).
- El panel detecta versiones de PHP-FPM vulnerables (fallo conocido como *php2shell*), las parchea y aplica una configuración endurecida. Si hay alguna sin parchear, te avisa en las notificaciones.
