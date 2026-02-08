FROM node:18-alpine

WORKDIR /app

# Copy only dependency files first (better caching)
COPY package.json package-lock.json ./

# Install only production dependencies
RUN npm ci --only=production

# Copy rest of the app
COPY . .

# Set production mode
ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "server.js"]
