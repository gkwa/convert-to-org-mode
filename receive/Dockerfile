FROM python:3.15-alpine@sha256:bbd1ee7fbacaa4773bb3043ab007801c98685f4b0098083e75e85b5a155e49cb

RUN pip install --upgrade pip

RUN apk update && apk add docker-cli

COPY . .

RUN pip install -r requirements.txt
CMD ["python", "app.py"]
