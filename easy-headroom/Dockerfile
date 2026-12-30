FROM node:22-slim
WORKDIR /app
# `npm ci` installs exactly what the lockfile pins, so a rebuild can't drift from what was tested.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY server.js .
CMD ["node", "server.js"]
