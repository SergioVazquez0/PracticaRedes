# Imagen de la versión Local de la aplicación (apartado 3.1)
# Solo se copian los ficheros *.js y *.json (ver también .dockerignore)
FROM node:22-alpine

WORKDIR /app

# 1) Dependencias: se copian primero los *.json para aprovechar la caché de capas
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# 2) Código de la aplicación
COPY *.js ./

# Puerto interno en el que escucha el servidor (app.js lee PORT)
ENV PORT=3000 \
    NODE_ENV=production
EXPOSE 3000

# No ejecutar como root
USER node

CMD ["node", "app.js"]
