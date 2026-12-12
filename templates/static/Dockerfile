FROM nginx:stable-alpine

# Copie este Dockerfile para a raiz do projeto. Se a saída estiver em dist/,
# passe --build-arg SITE_ROOT=dist no build/Compose.
ARG SITE_ROOT=.
COPY ${SITE_ROOT}/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
