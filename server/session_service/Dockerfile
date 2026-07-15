# Use lightweight Node.js 24 Alpine image
FROM node:24-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm ci --omit=dev

# Copy application source
COPY . .

# Expose application port
EXPOSE 3000

# Start application
CMD ["npm", "start"]