FROM node:18-alpine

WORKDIR /app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar solo dependencias de producción sin scripts de ciclo de vida
RUN npm ci --omit=dev --ignore-scripts

# Copiar código y asignar permisos al usuario node
COPY src/ ./src/
COPY sql/ ./sql/
COPY uploads/ ./uploads/
RUN mkdir -p uploads/contracts && chown -R node:node /app

# Ejecutar sin privilegios root
USER node

EXPOSE 3000

CMD ["node", "src/app.js"]