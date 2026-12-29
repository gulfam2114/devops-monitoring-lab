FROM node:26-trixie-slim

WORKDIR /usr/src/app

COPY app/package.json app/yarn.lock* ./
RUN npm install --omit=dev

COPY app/ .

ENV NODE_ENV=production
EXPOSE 3001

CMD ["node", "app.js"]
