# Dockerfile - Hardened Node.js Application
# This is an example of a production-ready, security-hardened Dockerfile
# following best practices for container security

# Stage 1: Builder
FROM node:20-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm ci --only=production && \
    npm cache clean --force

# Copy application source
COPY . .

# Build application (if needed)
RUN npm run build --if-present

# Stage 2: Runtime
FROM node:20-alpine

# Set metadata labels
LABEL maintainer="devops@example.com"
LABEL description="Hardened Node.js application with security best practices"
LABEL version="1.0.0"

# Set working directory
WORKDIR /app

# Create non-root user for running the application
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy only necessary files from builder stage
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/src ./src

# Switch to non-root user
USER nodejs

# Expose port (document which port your app uses)
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD node -e "require('http').get('http://localhost:8080/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Run application
# Use exec form to ensure proper signal handling
CMD ["node", "dist/index.js"]

# Security best practices applied:
# 1. Multi-stage build - reduces final image size
# 2. Alpine base image - minimal attack surface
# 3. Non-root user - limits container compromise impact
# 4. Explicit file copying - no unnecessary files in image
# 5. npm ci instead of npm install - reproducible builds
# 6. Health check - enables orchestrator monitoring
# 7. Metadata labels - improves image documentation
# 8. Read-only filesystem support (can be enabled at runtime)
