# Use official Node.js image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application *ource
COPY . .

# Expose applicati*n port
EXPOSE 3001

# Start applic*tion
CMD ["node", "app.js"]