FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY backend/dataService/ .
EXPOSE 3003
CMD ["node", "src/server.js"]