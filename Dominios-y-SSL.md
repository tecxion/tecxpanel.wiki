# Dominios y SSL (HTTPS) 🟢

## 1. Apuntar un dominio al servidor

En el panel de tu registrador (IONOS, Namecheap, Cloudflare…), zona DNS:

| Tipo | Nombre | Valor |
|---|---|---|
| A | `@` | IP del VPS |
| A | `www` | IP del VPS |

- **Elimina** otros registros A/AAAA de `@` y `www` que apunten a otro sitio.
- Si tu registrador añadió un **AAAA** (IPv6) por defecto y tu VPS no lo usa, **bórralo**: Let's Encrypt prueba primero por IPv6 y fallaría.
- Para un subdominio (por ejemplo `app.midominio.es`), crea un A con nombre `app`.

Comprueba que ya apunta (desde tu ordenador o el servidor):
```bash
dig +short midominio.es
```
Debe devolver la IP de tu VPS.

## 2. Emitir el certificado

En **SSL / HTTPS → Emitir certificado nuevo**, escribe el dominio y pulsa **Emitir**. El panel:

1. **Comprueba antes** (desde la 2.7) que:
   - el dominio y `www` apuntan a la IP del servidor,
   - no hay un registro **AAAA** que lleve a otro sitio,
   - no pasa por el **proxy de Cloudflare** (nube naranja),
   - el **puerto 80** está abierto en el firewall.
   
   Si algo falla, te explica qué corregir y **no pide el certificado**, así no gastas intentos.
2. Pide el certificado a Let's Encrypt, lo instala en Nginx y fuerza la redirección a HTTPS.

Los certificados **se renuevan solos** antes de caducar. En **SSL / HTTPS** ves todos, con los días que les quedan, y puedes **renovar** o **eliminar** cualquiera. Si activas las [notificaciones](Notificaciones-y-Telegram), te avisan cuando quedan 15, 7 y 1 día.

## 3. Si Let's Encrypt te bloquea

El error `too many failed authorizations` significa que hubo **5 intentos fallidos en una hora**. Let's Encrypt te bloquea durante esa hora.

1. Espera a la hora que indica el mensaje.
2. Corrige la causa (casi siempre DNS, un AAAA ajeno, Cloudflare o el puerto 80).
3. Si quieres probar sin gastar intentos, en el servidor:
   ```bash
   certbot certonly --nginx -d midominio.es -d www.midominio.es --dry-run
   ```

## Cloudflare 🟡

- Para **emitir** el certificado, pon los registros en **gris** ("DNS only").
- Después puedes activar la nube naranja si quieres; en Cloudflare usa el modo SSL **Full (strict)**.
- El correo **siempre** en gris (ver [Correo](Correo)).

## Certificado wildcard (`*.midominio.es`) 🟡

*Desde la 2.13.* Un único certificado para el dominio **y todos sus subdominios**. Let's Encrypt lo valida con un registro TXT (reto DNS-01) que el panel crea él solo usando la API de tu proveedor de DNS, así que el DNS del dominio tiene que estar en **Cloudflare** o **IONOS**. No hace falta el puerto 80 ni que el dominio apunte ya al servidor.

1. **Consigue la credencial**
   - **Cloudflare**: *My Profile → API Tokens → Create Token*, plantilla **Edit zone DNS**, limitada a tu zona.
   - **IONOS**: crea una API key en *developer.hosting.ionos.es*. Se pega entera: `prefijo.secreto`.
2. En **SSL / HTTPS → Certificado wildcard**, elige el proveedor, pega la credencial y pulsa **Guardar credencial**. El panel la prueba contra la API y la guarda cifrada.
3. Escribe el dominio (`midominio.es`) y pulsa **Emitir wildcard**. Tarda unos minutos: el panel espera a que el TXT se vea en los DNS de la zona y lo borra al terminar. El certificado se llama `wildcard.midominio.es`.
4. En la lista, **Usar en sitio** lo activa en un subdominio que ya exista en *Sitios web* (por ejemplo `blog.midominio.es`), con redirección a HTTPS.

Se **renueva solo**, igual que los demás. Ojo: `*.midominio.es` cubre `blog.midominio.es` pero **no** `a.blog.midominio.es`.

## HTTPS para el propio panel

```bash
sudo txpl panel:ssl panel.midominio.es
```
(Antes, crea el registro A `panel` → IP del VPS.)

## Registros DNS desde el panel (2.18)

Si el DNS de tu dominio está en **Cloudflare** o **IONOS**, la página **DNS** del menú gestiona sus registros sin entrar en el proveedor.

1. Conecta la cuenta con su credencial de API (la misma que en el certificado wildcard; si ya la pusiste, aparece directamente).
2. Elige el dominio: verás todos sus registros.
3. **Añadir registro**: tipo (A, AAAA, CNAME, MX, TXT o CAA), nombre (`www`, `@` para el dominio raíz) y contenido. **IP de este servidor** rellena la IP para apuntar un subdominio a tu VPS.
4. El lápiz edita el contenido, TTL, prioridad (MX) y, en Cloudflare, el proxy. La papelera lo borra.

> Los registros NS y SOA se muestran pero no se pueden tocar desde el panel. Cambiar o borrar un registro afecta al momento a lo que dependa de él (web, correo). Para emitir SSL por HTTP deja el proxy de Cloudflare apagado (nube gris).
