FROM node:22-alpine
# Set the working directory
WORKDIR /app
# Copy the file from your host to your current location
COPY package.json ./
# Run the command inside your image filesystem
RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]


