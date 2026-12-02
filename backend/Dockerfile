# Build
FROM node:22 AS build

WORKDIR /app

# Copy package files and install all dependencies
COPY package.json ./
RUN npm install

# Copy source and build TypeScript -> dist
COPY . .
RUN npm run build

# Production
FROM node:22-slim AS production

WORKDIR /app

# Copy package files and install only production dependencies
COPY package.json ./
RUN npm install --omit=dev

# Copy built app and the schema file from the build stage
COPY --from=build /app/dist ./dist
COPY --from=build /app/src/db/schema.sql ./src/db/schema.sql

EXPOSE 5000

CMD ["npm", "start"]