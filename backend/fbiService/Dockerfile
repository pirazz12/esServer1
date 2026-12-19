FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY backend/fbiService/ .
EXPOSE 3002
CMD ["node", "src/server.js"]