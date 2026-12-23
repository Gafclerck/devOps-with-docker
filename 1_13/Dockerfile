FROM golang:tip-alpine3.25

WORKDIR /usr/src/app

COPY . .

RUN go build

EXPOSE 8080

ENV PORT=8080 REQUEST_HOST=localhost:5001 REQUEST_ORIGIN=https://example.com


CMD ["./server"]