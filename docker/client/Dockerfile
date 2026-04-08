FROM node:22-alpine

WORKDIR /var/www

# Install dependencies needed for some npm packages
RUN apk add --no-cache libc6-compat

# Set user to node for security
USER node

# Expose the default Next.js port
EXPOSE 3000

CMD ["npm", "run", "dev"]
