# VS Code Web con Docker Compose

Despliegue listo para compartir de **[code-server](https://github.com/coder/code-server)**: una instancia de Visual Studio Code que corre en un contenedor Docker y se usa desde el navegador. Ideal para programar desde cualquier dispositivo (laptop, tablet, otro PC) contra un servidor central.

Usa la imagen mantenida por [LinuxServer.io](https://docs.linuxserver.io/images/docker-code-server/).

---

## Características

- VS Code completo accesible desde el navegador.
- Configuración, extensiones y código **persistentes** (sobreviven a reinicios y actualizaciones).
- Protegido por contraseña.
- Configurable mediante un único archivo `.env`.
- Sin estado en el repositorio: clónalo y arranca.

---

## Requisitos

- [Docker Engine](https://docs.docker.com/engine/install/) 20.10 o superior.
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (incluido como `docker compose`).

---

## Estructura del repositorio

```
.
├── docker-compose.yml   # definición del servicio
├── .env.example         # plantilla de variables (cópiala a .env)
├── .gitignore           # ignora .env y datos persistentes
└── README.md            # este archivo
```

Las carpetas `config/` y `workspace/` se crean automáticamente al primer arranque y **no** se versionan.

---

## Puesta en marcha

1. **Clona el repositorio**

   ```bash
   git clone <URL-DEL-REPO> vscode-server
   cd vscode-server
   ```

2. **Crea tu archivo de configuración**

   ```bash
   cp .env.example .env
   ```

3. **Edita `.env`** y define al menos `PASSWORD`. Para obtener tu `PUID`/`PGID`:

   ```bash
   id
   ```

4. **Levanta el servicio**

   ```bash
   docker compose up -d
   ```

5. **Abre VS Code** en tu navegador:

   ```
   http://localhost:8443
   ```

   (o `http://IP-DEL-SERVIDOR:8443` desde otro equipo) e ingresa la contraseña definida en `PASSWORD`.

---

## Variables de entorno

Todas se configuran en `.env` (ver `.env.example`):

| Variable        | Obligatoria | Por defecto             | Descripción                                              |
| --------------- | :---------: | ----------------------- | -------------------------------------------------------- |
| `PASSWORD`      |     Sí      | —                       | Contraseña de acceso a la interfaz web.                  |
| `SUDO_PASSWORD` |     No      | —                       | Contraseña para usar `sudo` dentro del contenedor.       |
| `PORT`          |     No      | `8443`                  | Puerto publicado en el host.                             |
| `PUID`          |     No      | `1000`                  | UID del usuario host (permisos de archivos).             |
| `PGID`          |     No      | `1000`                  | GID del grupo host.                                      |
| `TZ`            |     No      | `America/Lima`          | Zona horaria del contenedor.                             |

---

## Persistencia de datos

| Carpeta host  | Ruta en contenedor    | Contenido                                          |
| ------------- | --------------------- | -------------------------------------------------- |
| `./config`    | `/config`             | Ajustes de VS Code, extensiones y estado.          |
| `./workspace` | `/config/workspace`   | Tu código y proyectos (carpeta abierta por defecto).|

Coloca tus proyectos dentro de `workspace/` para que persistan.

---

## Comandos útiles

```bash
# Ver logs en vivo
docker compose logs -f

# Detener
docker compose down

# Actualizar a la última versión de la imagen
docker compose pull && docker compose up -d

# Reiniciar
docker compose restart
```

---

## Seguridad

- **Nunca subas tu archivo `.env`** al repositorio: contiene tus contraseñas. El `.gitignore` ya lo excluye.
- code-server solo cifra con HTTPS si lo pones detrás de un proxy inverso. Para exponerlo a Internet, usa un reverse proxy con TLS, por ejemplo:
  - [Nginx Proxy Manager](https://nginxproxymanager.com/)
  - [Traefik](https://doc.traefik.io/traefik/)
  - [Caddy](https://caddyserver.com/) (HTTPS automático)
- Usa una contraseña fuerte en `PASSWORD` y, si publicas el servicio, restringe el acceso (VPN, firewall o autenticación adicional en el proxy).

---

## Licencia

Se distribuye este repositorio bajo la licencia [MIT](https://choosealicense.com/licenses/mit/).
