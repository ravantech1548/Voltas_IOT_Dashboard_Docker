FROM node:18-alpine

WORKDIR /app

# Install tzdata for timezone support
RUN apk add --no-cache tzdata

COPY package*.json ./

RUN npm install

COPY . .

RUN chmod +x start.sh

EXPOSE 5000

CMD ["./start.sh"]
