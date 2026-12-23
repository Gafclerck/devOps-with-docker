FROM ubuntu:24.04

WORKDIR /usr/src/app

COPY . .

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash

RUN apt-get update && apt-get install -y nodejs npm

RUN npm install

RUN npm run build

RUN npm install -g serve

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]