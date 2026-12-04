FROM alpine@sha256:00bf191114badd78fb4f7e6bf660e95a73979d7c7dffe2a36b4a089ccbc017c8

RUN apk update && apk add tidyhtml
COPY tidy.config /

ENTRYPOINT ["tidy", "-config", "tidy.config"]
