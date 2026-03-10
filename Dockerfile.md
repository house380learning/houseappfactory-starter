```markdown
# Build stage
FROM golang:1.20-alpine AS builder
WORKDIR /src
COPY . .
RUN apk add --no-cache git
RUN go build -o /out/houseappfactory ./cmd/houseappfactory

# Final stage
FROM alpine:3.18
RUN apk add --no-cache ca-certificates
COPY --from=builder /out/houseappfactory /usr/local/bin/houseappfactory
ENTRYPOINT ["/usr/local/bin/houseappfactory"]

```
