FROM ghcr.io/home-assistant/base-python:3.14-alpine3.24@sha256:69012ad2193f15b31ecb363d8dd9f3e8073f78d2cf4811b23951a6d5ee945974

WORKDIR /opt/evohome-helper

COPY ./rootfs/. ./

RUN chmod +x ./run.sh ./src/main.py
RUN pip3 install --no-cache-dir poetry \
    && poetry config virtualenvs.create false \
    && poetry install --only main --no-root --no-interaction --no-ansi

CMD [ "./run.sh" ]
