# Publicación de imágenes Docker con GitHub Actions

Proyecto del bootcamp DevOps Engineer de EducaciónIT. En cada push a `main`, GitHub Actions construye la imagen de una API Node.js y la publica en Docker Hub.

La API es el ejemplo del curso ([repositorio original](https://github.com/edgaregonzalez/nodejs-helloworld-api)). Mi trabajo fue el `Dockerfile` y el workflow.

## Qué hace el pipeline

1. Descarga el código.
2. Prepara Buildx y QEMU para construir en varias arquitecturas: `amd64`, `arm64` y `arm/v7`.
3. Inicia sesión en Docker Hub con secretos de GitHub.
4. Construye y publica la imagen, etiquetada con el número de ejecución.

## Cómo usarlo

En local:

```bash
npm install
npm test
npm start
```

Con Docker:

```bash
docker build -t helloworld-app .
docker run -p 3000:3000 helloworld-app
```

La API responde en http://localhost:3000.

Para usar el workflow, crear los secretos `DOCKER_USERNAME` y `DOCKER_PASSWORD` en GitHub y cambiar el nombre de la imagen en `docker-publish.yml`.

## Tecnologías

Docker, GitHub Actions, Docker Hub, Node.js, Express, Jest
