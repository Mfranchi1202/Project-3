FROM golang:1.22-alpine AS builder

WORKDIR /app

COPY go.mod ./
COPY main.go ./

RUN CGO_ENABLED=0 GOOS=linux go build -o go-api .

FROM alpine:3.20

WORKDIR /app

COPY --from=builder /app/go-api .

EXPOSE 9090

CMD ["./go-api"]