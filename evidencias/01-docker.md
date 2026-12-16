# Evidência 01 — Docker

* **Data:** 15/12/2026
* **Ambiente:** Ubuntu/WSL2 (Kernel `6.18.58.1-microsoft-standard-WSL2`) + Docker Desktop `4.102.0` (Docker Engine `29.10.1`)
* **Projeto:** Minha Jornada Full Stack (`~/jornada-fullstack`)

---

## 1. Arquivos criados

### `.dockerignore`

```text
.git
.github
node_modules
dist
evidencias
.env
.env.*
```

### `Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY src/ ./src/
COPY scripts/ ./scripts/
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
EXPOSE 80
```

---

## 2. Comandos executados e saídas reais

### Build da imagem

```bash
docker build -t jornada-fullstack:v1 .
```

```text
[+] Building 18.8s (15/15) FINISHED                                           docker:default
 => [internal] load build definition from Dockerfile                                    0.0s
 => [internal] load metadata for docker.io/library/nginx:1.27-alpine                    4.0s
 => [internal] load metadata for docker.io/library/node:22-alpine                       3.6s
 => [internal] load .dockerignore                                                       0.0s
 => [build 1/7] FROM docker.io/library/node:22-alpine                                  12.6s
 => [stage-1 1/2] FROM docker.io/library/nginx:1.27-alpine                             10.5s
 => [build 2/7] WORKDIR /app                                                            0.2s
 => [build 3/7] COPY package.json package-lock.json ./                                  0.0s
 => [build 4/7] RUN npm ci                                                              0.9s
 => [build 5/7] COPY src/ ./src/                                                        0.0s
 => [build 6/7] COPY scripts/ ./scripts/                                                0.0s
 => [build 7/7] RUN npm run build                                                       0.4s
 => [stage-1 2/2] COPY --from=build /app/dist/ /usr/share/nginx/html/                   0.0s
 => exporting to image                                                                  0.2s
 => => naming to docker.io/library/jornada-fullstack:v1                                 0.0s
```

### Imagem criada

```bash
docker images
```

```text
IMAGE                                        ID             DISK USAGE   CONTENT SIZE   EXTRA
jornada-fullstack:v1                         1e129e49e170       73.6MB           21MB
```

### Criação do container e teste HTTP 200

```bash
docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
curl -I http://localhost:18081
```

```text
78cb39a58168b1ae377bb74db8690d6b64f94e515b0e4149db81f334829354aa
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Tue, 15 Dec 2026 23:54:23 GMT
Content-Type: text/html
Content-Length: 2572
Last-Modified: Tue, 15 Dec 2026 23:53:41 GMT
Connection: keep-alive
ETag: "6b21d305-a0c"
Accept-Ranges: bytes
```

### Ciclo de vida (stop, ps -a, start e nova validação HTTP 200)

```bash
docker stop jornada-web
docker ps -a
```

```text
CONTAINER ID   IMAGE                  COMMAND                  CREATED              STATUS                     PORTS   NAMES
78cb39a58168   jornada-fullstack:v1   "/docker-entrypoint.…"   About a minute ago   Exited (0) 6 seconds ago           jornada-web
```

```bash
docker start jornada-web
curl -I http://localhost:18081
```

```text
jornada-web
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Tue, 15 Dec 2026 23:56:49 GMT
Content-Type: text/html
Content-Length: 2572
Last-Modified: Tue, 15 Dec 2026 23:53:41 GMT
Connection: keep-alive
ETag: "6b21d305-a0c"
Accept-Ranges: bytes
```

### Validação no navegador

* Acesso em `http://localhost:18081` validado com exibição de **11 módulos**, **372h** e filtro por **React** retornando **2 módulos**. *(Se desejar, adicione aqui o print da página ou salve a imagem na pasta `evidencias/`.)*

---

## 3. Explicações

* **Por que usar Node.js e Nginx em estágios diferentes (*multi-stage build*):** O Node.js é necessário apenas no primeiro estágio (`build`) para executar `npm ci` e `npm run build`, gerando os arquivos estáticos em `/app/dist/`. No segundo estágio, usamos o Nginx (`nginx:1.27-alpine`) apenas para copiar e servir esses arquivos prontos. Assim, a imagem final fica muito menor, mais segura e sem ferramentas de build desnecessárias em execução.
* **Diferença entre imagem e container:** A **imagem** (`jornada-fullstack:v1`) é o pacote imutável gerado a partir do `Dockerfile`, contendo o sistema de arquivos e a configuração da aplicação. O **container** (`jornada-web`) é uma instância em execução criada a partir dessa imagem, com seu próprio ciclo de vida (pode ser iniciado, parado e removido sem apagar a imagem).