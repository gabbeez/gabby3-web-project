FROM nginxinc/nginx-unprivileged:1.27-alpine
USER 0
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client
COPY --chown=101:101 index.html //usr/share/nginx/html/index.html
USER 101
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]