# Práctica Final Docker

## Descripción

Esta aplicación es un proyecto web simple que usa Docker para ejecutar un servidor Node.js. La aplicación está contenida en la carpeta `app` y expone una página estática en `app/public/index.html`.

La imagen Docker se construye a partir de `app/Dockerfile`, y el contenedor ejecuta `server.js` para servir el contenido.

## Estructura del proyecto

- `app/`
  - `Dockerfile` - define la imagen Docker para la aplicación
  - `package.json` - dependencias y scripts de Node.js
  - `server.js` - servidor web que sirve los archivos estáticos
  - `public/index.html` - página web que se muestra en el navegador
- `docker-compose.yml` - configuración de Docker Compose para levantar el servicio
- `start.sh` - script que simplifica el despliegue de la aplicación

## Despliegue

Para iniciar la aplicación, usa el script `start.sh` desde la raíz del proyecto:

```bash
./start.sh
```

Este script se encarga de levantar el servicio definido en `docker-compose.yml` y dejar la aplicación corriendo en un contenedor Docker.

## Uso

Una vez iniciado el despliegue, abre tu navegador y visita:

```text
http://localhost:3000
```

Allí podrás ver la página web servida por el servidor Node.js dentro del contenedor Docker.
