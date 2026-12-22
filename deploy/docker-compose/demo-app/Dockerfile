FROM golang:1.26.0-alpine3.23 AS builder
WORKDIR /app
COPY go.mod main.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o demo-app main.go

FROM alpine:3.23.8
RUN apk --no-cache add ca-certificates curl \
  && addgroup -S app \
  && adduser -S -G app app
WORKDIR /app
COPY --from=builder --chown=app:app /app/demo-app ./demo-app
USER app
EXPOSE 8080
HEALTHCHECK --interval=5s --timeout=3s --retries=3 CMD curl -fsS http://localhost:8080/healthz || exit 1
CMD ["./demo-app"]
