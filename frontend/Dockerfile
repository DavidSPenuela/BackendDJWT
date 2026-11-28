FROM node:20-alpine

WORKDIR /app

# Primero package.json: la capa de "npm install" se reutiliza si no cambian las dependencias
COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

# --host 0.0.0.0 es la clave: sin esto Vite solo escucha dentro del contenedor y el navegador ve la página en blanco
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
