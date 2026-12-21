# ============================================
# Stage 1: Build con Node + Vite
# ============================================
FROM node:20-alpine AS builder

WORKDIR /app

# Cache de dependencias (incluye devDependencies para vite/tsc)
COPY package*.json ./
RUN npm ci

# Copia el código fuente y compila
COPY . .
RUN npm run build

# ============================================
# Stage 2: Serve con Nginx
# ============================================
FROM nginx:alpine AS runtime

RUN rm -f /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=10s --retries=3 --start-period=10s \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1/ || exit 1

CMD ["nginx", "-g", "daemon off;"]