# First Docker Image - Node.js

Proyecto para crear una imagen Docker que ejecute una app Node.js.

## Contenido
- `app.js` - servidor HTTP que responde "Hello, Docker!"
- `Dockerfile` - especificación para construir la imagen
- `screenshots/` - evidencia solicitada

## Instrucciones rápidas
1. Build: `docker build -t first-docker-app .`
2. Run: `docker run -d -p 3000:3000 --name first-docker-container first-docker-app`
3. Abrir: http://localhost:3000 → debe mostrar `Hello, Docker!`

## DockerHub
- DockerHub username: `<TU_DOCKERHUB_USUARIO>`
- (Imagen subida a DockerHub): `https://hub.docker.com/r/<TU_DOCKERHUB_USUARIO>/first-docker-app`


## Link al repo
https://github.com/<TU_GITHUB_USUARIO>/first-docker-image
