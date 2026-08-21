# ---- Base image ----
FROM node:20-alpine AS base
WORKDIR /app

# ---- Dependencies ----
# ---- Dependencies ----
FROM base AS deps
COPY package.json package-lock.json ./
# Skip Cypress's binary download (not needed to build/run the app, and its
# postinstall download can fail in restricted/corporate networks).
ENV CYPRESS_INSTALL_BINARY=0
RUN npm ci

# ---- Build ----
FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
# Pick which env file to use at build time (dev/stage/prod), default to dev
ARG ENV_FILE=.env.dev
RUN cp ${ENV_FILE} .env.production
RUN npm run build

# ---- Runtime ----
FROM base AS runner
ENV NODE_ENV=production
ENV PORT=3000

RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

USER nextjs
EXPOSE 3000

CMD ["npm", "start"]
