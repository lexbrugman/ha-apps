FROM ghcr.io/home-assistant/base-python:3.15-alpine3.24@sha256:7257c9f4583decb5ebf0d233f2b9e3ebfbbda70feddac1a1cea2e244b290d5b5

WORKDIR /opt/evohome-helper

COPY ./rootfs/. ./

RUN chmod +x ./run.sh ./src/main.py
RUN pip3 install --no-cache-dir poetry \
    && poetry config virtualenvs.create false \
    && poetry install --only main --no-root --no-interaction --no-ansi

CMD [ "./run.sh" ]
