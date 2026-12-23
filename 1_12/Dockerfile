FROM ubuntu:24.04

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates && \
    curl -fsSL https://deb.nodesource.com/setup_16.x -o /tmp/setup_16.x && \
    bash /tmp/setup_16.x && \
    rm -f /tmp/setup_16.x && \
    apt-get install -y --no-install-recommends nodejs && \
    rm -rf /var/lib/apt/lists/*

RUN npm install -g serve

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]