FROM node:26-trixie-slim

WORKDIR /usr/src/app

COPY package.json ./
RUN npm install --omit=dev

COPY . .

ENV NODE_ENV=production
EXPOSE 3001

CMD ["node", "app.js"]
