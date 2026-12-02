# Parte remota: despliegue en alwaysdata (apartado 3.2)

```
Remote/
├── app.js              # servidor Express; lee PORT e IP que fija alwaysdata
├── package.json        # dependencia: express ^5
└── package-lock.json
```

`app.js` ya está preparado para alwaysdata: escucha en `process.env.PORT` y en
`process.env.IP`, las dos variables que la plataforma inyecta en el proceso.
No hay que modificar el código.

En los pasos, `<cuenta>` es el nombre de la cuenta de alwaysdata.

## 1. Crear la cuenta gratuita

1. Entrar en <https://www.alwaysdata.com/en/> → **Sign up**.
2. Elegir el plan **Free** (100 MB, sin tarjeta).
3. Escoger el nombre de cuenta: será también el subdominio del sitio
   gratuito, `https://<cuenta>.alwaysdata.net`.
4. Confirmar el correo y entrar en el panel (<https://admin.alwaysdata.com>).

## 2. Subir los ficheros

Solo hacen falta `app.js`, `package.json` y `package-lock.json` (no se sube `node_modules`).

**Opción A, SFTP/SCP** (los datos están en *Remote access → SSH* del panel):

```powershell
scp app.js package.json package-lock.json <cuenta>@ssh-<cuenta>.alwaysdata.net:~/www/
```

Antes hay que activar el acceso por contraseña del usuario SSH en
*Remote access → SSH → editar usuario → "Enable password login"*.

**Opción B, sin terminal:** *Remote access → SSH* → enlace **Web SSH**, o el
gestor de ficheros por FTP (*Remote access → FTP*), y subir los tres ficheros a `www/`.

## 3. Instalar dependencias

Por SSH (o Web SSH):

```bash
ssh <cuenta>@ssh-<cuenta>.alwaysdata.net
cd ~/www
npm ci --omit=dev          # o: npm install
```

## 4. Configurar el sitio como Node.js

Panel → **Web → Sites** → editar el sitio por defecto `<cuenta>.alwaysdata.net`
(o *Add a site* y añadir esa dirección):

| Campo | Valor |
|---|---|
| Addresses | `<cuenta>.alwaysdata.net` |
| Type | **Node.js** |
| Command | `node app.js` |
| Working directory | `www` |
| Node.js version | la más reciente de la lista (Express 5 necesita Node ≥ 18) |
| Environment | (vacío: `PORT` e `IP` los pone alwaysdata) |

Guardar. alwaysdata arranca el proceso y hace de proxy inverso desde el puerto 80/443
hasta el `PORT` interno que asigna a la app.

Si se cambia el código, hay que reiniciar el sitio (*Sites* → botón **Restart**).

## 5. Comprobación

```powershell
curl.exe https://<cuenta>.alwaysdata.net
# Redes IA - Remote
```

Si no responde, los registros están en `~/admin/logs/sites/` (por SSH) o en
*Sites → Logs* del panel.

## Por qué funciona (para la memoria)

- La app no fija puerto ni IP: alwaysdata ejecuta el comando del sitio con
  `IP` (dirección interna) y `PORT` (puerto asignado) en el entorno, y el
  servidor HTTP de la plataforma reenvía las peticiones del dominio
  `<cuenta>.alwaysdata.net` a ese `IP:PORT`. Es el mismo papel que hará nginx
  en el apartado 3.3.
- HTTPS lo da la propia plataforma con un certificado Let's Encrypt del
  dominio `*.alwaysdata.net`.
- Esta URL es la que usará el proxy nginx del apartado 3.3 para la ruta "remote".
