FROM node:16-alpine AS build-stage

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:16-alpine
WORKDIR /usr/src/app
RUN npm install -g serve
COPY --from=build-stage /usr/src/app/build ./build

EXPOSE 5001
CMD ["serve", "-s", "-l", "5001", "build"]