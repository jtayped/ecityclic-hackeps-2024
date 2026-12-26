FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Next.js resolves the /api rewrite at build time.
ARG API_URL
RUN npm run build
CMD ["npm", "start"]
