# Etapa 1: Construcción
FROM node:20-alpine AS builder

WORKDIR /app

ARG VITE_API_URL=http://localhost:4000
ENV VITE_API_URL=${VITE_API_URL}

# Copiar package.json y package-lock.json para respetar versiones bloqueadas
COPY package*.json ./

# Instalar dependencias bloqueadas sin ejecutar scripts arbitrarios
RUN npm ci --ignore-scripts

# Copiar código fuente y construir
COPY . .
RUN npm run build

# Etapa 2: Producción (corre con usuario sin privilegios root)
FROM nginxinc/nginx-unprivileged:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]