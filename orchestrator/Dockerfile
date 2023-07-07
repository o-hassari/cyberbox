FROM golang:1-alpine as builder

RUN apk --no-cache --no-progress add ca-certificates tzdata make \
    && update-ca-certificates \
    && rm -rf /var/cache/apk/*

WORKDIR /go/src/orchestrator

COPY . .

RUN go mod download -x
RUN go build -o orchestrator main.go

FROM docker
COPY --from=builder /go/src/orchestrator/orchestrator .
COPY --from=builder /go/src/orchestrator/config ./config/
CMD [ "./orchestrator" ]

