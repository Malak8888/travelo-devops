FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.30-alpine-slim

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# IMPORTANT : tous les dossiers requis par nginx
RUN mkdir -p /var/cache/nginx /var/run /var/log/nginx /run && \
    chown -R appuser:appgroup /var/cache/nginx /var/run /var/log/nginx /run /usr/share/nginx/html

COPY --from=builder /app/build /usr/share/nginx/html

RUN chown -R appuser:appgroup /usr/share/nginx/html

USER appuser

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]