# 운영 배포용 화면 + HTTPS 프록시 이미지 (deploy/docker-compose.yml 에서 빌드).
# 화면을 빌드해 Caddy 에 넣고, Caddy 가 HTTPS 인증서를 자동으로 받아 /api 를 백엔드로 넘긴다.
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npx vite build

FROM caddy:2-alpine
COPY --from=build /app/dist /srv
