FROM python:3.15-alpine@sha256:f45f653bdb4fe612ace86462b88f185fbcd54d2a000bff80be87fc09e1605732

RUN pip install --upgrade pip

RUN apk update && apk add docker-cli

COPY . .

RUN pip install -r requirements.txt
CMD ["python", "app.py"]
