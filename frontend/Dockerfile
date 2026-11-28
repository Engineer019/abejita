FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 5173

# --host 0.0.0.0 es el paso clave: sin él, la página sale en blanco fuera del contenedor
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]