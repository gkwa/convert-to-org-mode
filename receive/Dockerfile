FROM python:3.15-alpine@sha256:054632d15e82d6f4a4e032f48dae000b34c13c813c2b21aae99ec9238301b709

RUN pip install --upgrade pip

RUN apk update && apk add docker-cli

COPY . .

RUN pip install -r requirements.txt
CMD ["python", "app.py"]
