# deps runs on the build host's native arch: pnpm 12's Rust binary dies with
# SIGILL under QEMU (multi-arch publish). It installs the *target* arch's
# native packages (sharp, next-swc) via --cpu/--os/--libc instead.
# hadolint ignore=DL3029
FROM --platform=$BUILDPLATFORM node:23-alpine AS deps
ARG TARGETARCH
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# pnpm version comes from package.json "packageManager" (single source of truth);
# npm (not corepack) runs pnpm 12's install script that fetches its native binary.
# hadolint ignore=DL3016
RUN npm install -g "$(node -p "require('./package.json').packageManager")" \
 && pnpm install --frozen-lockfile --os=linux --libc=musl \
      --cpu="$([ "$TARGETARCH" = amd64 ] && echo x64 || echo "$TARGETARCH")"

FROM node:23-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ARG BUILD_MODE=server
ENV NEXT_BUILD_MODE=${BUILD_MODE}
ENV CI=true
RUN npm run build

FROM node:23-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
# Patch Alpine packages newer than the base image; drop npm/corepack/yarn, the
# standalone server only needs `node` and their bundled deps carry most CVEs.
# hadolint ignore=DL3017
RUN apk upgrade --no-cache \
 && rm -rf /usr/local/lib/node_modules /opt/yarn-* \
      /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg
RUN addgroup --system --gid 1001 nodejs && adduser --system --uid 1001 nextjs
RUN mkdir -p /app/uploads /app/outputs && chown -R nextjs:nodejs /app/uploads /app/outputs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
CMD ["node", "server.js"]
