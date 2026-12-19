# Use official lightweight Node.js 20 Alpine image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Set production environment
ENV NODE_ENV=production

# Copy dependency manifests
COPY package*.json ./

# Install production dependencies only
RUN npm ci --omit=dev || npm install --omit=dev

# Copy application source code
COPY . .

# Google Cloud Run dynamically assigns PORT (defaults to 8080)
ENV PORT=8080
EXPOSE 8080

# Start server using the standard Node command
CMD ["node", "server.js"]
