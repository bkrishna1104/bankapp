# Small image with Node.js 24 (LTS, supported until April 2028)
FROM node:24-alpine
WORKDIR /app

# Install the app's dependencies, then remove the package managers.
# The app only needs "node" to run; npm, yarn and corepack carry their own
# dependencies that security scanners would otherwise flag.
COPY package.json .
RUN npm install --omit=dev \
 && npm cache clean --force \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
           /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-*

# Copy the server and the website files
COPY server.js .
COPY public ./public

# Run as the "node" user (uid 1000), as a number so Kubernetes can verify it is not root
USER 1000

# The web server listens on port 3000
EXPOSE 3000
CMD ["node", "server.js"]