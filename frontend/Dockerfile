# syntax=docker/dockerfile:1

FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --no-audit --no-fund

# ---- development: Vite dev server with hot reload --------------------------
FROM node:22-alpine AS development
WORKDIR /app
ENV NODE_ENV=development
COPY --from=deps /app/node_modules ./node_modules
COPY package.json vite.config.ts tsconfig.json eslint.config.js index.html ./
COPY src ./src
EXPOSE 5173
CMD ["npm", "run", "dev"]

# ---- builder ---------------------------------------------------------------
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Vite inlines every VITE_* variable into the bundle *at build time*, so the
# API origin has to be present here. Setting it on the running container does
# nothing: the value is already baked into the JavaScript.
#
# Left empty, `src/lib/api.ts` falls back to http://localhost:8000 — right for
# a developer, and a deployed site that calls the visitor's own machine. Any
# image built for a host must therefore pass this:
#   docker build --build-arg VITE_API_BASE_URL=https://api.example.com .
ARG VITE_API_BASE_URL
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}

RUN npm run build

# ---- production: static files behind nginx ---------------------------------
FROM nginx:1.27-alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY security-headers.conf /etc/nginx/snippets/security-headers.conf
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=5s CMD wget -qO- http://localhost/ >/dev/null || exit 1
